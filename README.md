# PostgreSQL CDC → Apache Iceberg → Gravitino REST → Firebolt Core

End-to-end Change Data Capture (CDC) pipeline: PostgreSQL → OLake → Iceberg on MinIO → Apache Gravitino REST catalog → Firebolt Core. Fully on-premise, runs locally via Docker.

---

## Architecture

```
PostgreSQL (Source)          PostgreSQL (JDBC Catalog)
    port 5431                     port 5433
        │                    ┌──────────────┐
        │  WAL CDC           │  iceberg db  │
        ▼                    └──────┬───────┘
  ┌───────────┐                     │ reads metadata
  │   OLake   │                     │
  │   (CDC)   │                     ▼
  └─────┬─────┘            ┌────────────────────┐
        │                  │  Apache Gravitino   │
        │  writes Parquet  │  REST: port 9002    │──── OAuth2 ──── sample-auth-server
        ▼                  │  Mgmt:  port 8090   │                    port 8177
  ┌───────────┐            └────────┬───────────┘
  │   MinIO   │                     │
  │  port     │◀────────────────────┘
  │  19000    │  vends s3 credentials
  └───────────┘
        ▲
        │  reads Parquet via s3://
  ┌─────┴─────┐
  │  Firebolt │
  │  Core     │
  │  port 3473│
  └───────────┘
```

| Service | Role | Host Port |
|---|---|---|
| primary-postgres | Source DB with WAL logical replication | 5431 |
| iceberg-postgres | JDBC catalog metastore (Iceberg metadata) | 5433 |
| minio | S3-compatible object storage (Parquet files) | 19000 / 19001 |
| sample-auth-server | OAuth2 token server (JWT issuer for Gravitino) | 8177 |
| gravitino | Apache Gravitino Iceberg REST catalog | 8090 / 9002 |
| olake-ui | OLake web UI | 8000 |

---

## Quick Start

### Step 1 — Start All Services

```bash
git clone https://github.com/asimkumarrout/olake-gravitino-firebolt-demo.git
cd olake-gravitino-firebolt-demo
make up
```

Wait ~90 seconds for all 12 containers to become healthy.

### Step 2 — Configure OLake (Source + Destination + Job)

Open http://localhost:8000 (login: `admin` / `password`).

**Source (PostgreSQL CDC):**

| Field | Value |
|---|---|
| Host | host.docker.internal |
| Port | 5431 |
| Database | demo |
| Username | olake |
| Password | password |
| Update Method | CDC |
| Replication Slot | olake_slot |
| Publication | olake_pub |

**Destination (Iceberg + JDBC + MinIO):**

| Field | Value |
|---|---|
| Catalog Type | jdbc |
| JDBC URL | jdbc:postgresql://host.docker.internal:5433/iceberg?sslmode=disable |
| Catalog Name | olake_iceberg |
| JDBC Username / Password | iceberg / password |
| Warehouse Path | s3a://warehouse |
| S3 Endpoint | http://host.docker.internal:19000 |
| Path Style | true |
| AWS Access Key / Secret | admin / password |

Create a job, select all 3 tables (customers, orders, products), and run Sync Now.

### Step 3 — Verify Gravitino REST API

```bash
# List namespaces
curl -s http://localhost:9002/iceberg/v1/namespaces | python3 -m json.tool

# List tables in the OLake namespace
curl -s http://localhost:9002/iceberg/v1/namespaces/postgrestoicebergcdc_demo_public/tables | python3 -m json.tool

# Load table with vended credentials
curl -s -H "X-Iceberg-Access-Delegation: vended-credentials" \
  http://localhost:9002/iceberg/v1/namespaces/postgrestoicebergcdc_demo_public/tables/customers \
  | python3 -c "import json,sys; d=json.load(sys.stdin); print(json.dumps(d.get('config',{}), indent=2))"
```

Expected vended credentials:
```json
{
  "s3.access-key-id": "admin",
  "s3.secret-access-key": "password",
  "s3.endpoint": "http://minio:9000",
  "s3.path-style-access": "true"
}
```

### Step 4 — Verify OAuth2 Flow

```bash
# Get a token from the sample auth server
curl -s -X POST \
  'http://localhost:8177/oauth2/token?grant_type=client_credentials&client_id=test&client_secret=test&scope=test' \
  | python3 -m json.tool

# Use it to authenticate to Gravitino REST API
TOKEN=$(curl -s -X POST 'http://localhost:8177/oauth2/token?grant_type=client_credentials&client_id=test&client_secret=test&scope=test' \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['access_token'])")

curl -s http://localhost:9002/iceberg/v1/config \
  -H "Authorization: Bearer $TOKEN" | python3 -m json.tool
```

### Step 5 — Start Firebolt Core

```bash
# Start Firebolt Core on the same Docker network as the other services
docker run --detach --name firebolt-core --hostname firebolt-core \
    --security-opt seccomp=unconfined \
    --ulimit memlock=8589934592:8589934592 \
    --publish 127.0.0.1:3473:3473 \
    --network olake-demo-network \
    --mount type=bind,src=$(pwd)/firebolt-core-config.json,dst=/firebolt-core/config.json,readonly \
    ghcr.io/firebolt-db/firebolt-core:preview-rc
```

### Step 6 — Query Iceberg from Firebolt Core (file-based workaround)

The file-based approach works today:

```sql
SELECT *
FROM READ_ICEBERG(
  URL => 's3://warehouse/postgrestoicebergcdc_demo_public/customers/metadata/00001-xxxxx.metadata.json',
  AWS_ACCESS_KEY_ID => 'admin',
  AWS_SECRET_ACCESS_KEY => 'password'
)
LIMIT 10;
```

To find the current metadata path, query the Gravitino REST API:

```bash
curl -s http://localhost:9002/iceberg/v1/namespaces/postgrestoicebergcdc_demo_public/tables/customers \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['metadata-location'])"
```

Replace `s3a://` with `s3://` in the returned path when using it in Firebolt Core.

---

## Known Limitation: REST Catalog + MinIO on Firebolt Core

### Summary

Firebolt Core (preview-rc) cannot combine REST Iceberg catalogs with `default_s3_endpoint_override`. This prevents using Gravitino (or any REST catalog) with on-premise S3-compatible storage.

### What Works

| Approach | OAuth to Catalog | S3 to MinIO | Result |
|---|---|---|---|
| File-based catalog + `default_s3_endpoint_override` | N/A | Works | Data returned successfully |
| REST catalog + OAuth (no `default_s3_endpoint_override`) | Works | Fails (routes to AWS S3) | 9-12s timeout |
| REST catalog + OAuth + `default_s3_endpoint_override` | Blocked | Blocked | Instant rejection (0.02s) |

### Detailed Behavior

**With `default_s3_endpoint_override` in config.json:**

Any `READ_ICEBERG` query that targets a REST catalog URL (`http://...`) is immediately rejected:

```
"Accessing S3-compatible object stores through custom endpoints only
 suports access key and secret as credentials. Other types of
 authentication are not supported."
```

This happens in ~0.02 seconds, before Firebolt even contacts the catalog. It applies regardless of which credentials are provided (OAuth, AWS, both, or none).

**Without `default_s3_endpoint_override`:**

Firebolt Core successfully authenticates to Gravitino via OAuth, retrieves table metadata and vended credentials (including `s3.endpoint = http://minio:9000`). However, Firebolt ignores the vended `s3.endpoint` and tries to reach the default AWS S3 endpoint, causing a ~9-12 second timeout.

### Root Cause

Firebolt Core does not honor the `s3.endpoint` field from REST catalog vended credentials, and its only alternative for custom S3 endpoints (`default_s3_endpoint_override`) blocks REST catalog queries entirely.

### Reproduction

Start Firebolt Core with `default_s3_endpoint_override`:

```json
{
    "nodes": [{ "host": "localhost" }],
    "default_s3_endpoint_override": "http://minio:9000"
}
```

Then run any of these queries (all fail identically):

```sql
-- Test 1: OAuth credentials
SELECT * FROM READ_ICEBERG(
    URL => 'http://gravitino:9001/iceberg',
    NAMESPACE => 'postgrestoicebergcdc_demo_public',
    TABLE => 'customers',
    OAUTH_CLIENT_ID => 'test',
    OAUTH_CLIENT_SECRET => 'test',
    OAUTH_SCOPE => 'test',
    OAUTH_SERVER_URL => 'http://sample-auth-server:8177/oauth2/token'
) LIMIT 1;
-- Result: Instant rejection (0.02s)

-- Test 2: AWS credentials only
SELECT * FROM READ_ICEBERG(
    URL => 'http://gravitino:9001/iceberg',
    NAMESPACE => 'postgrestoicebergcdc_demo_public',
    TABLE => 'customers',
    AWS_ACCESS_KEY_ID => 'admin',
    AWS_SECRET_ACCESS_KEY => 'password'
) LIMIT 1;
-- Result: Instant rejection (0.02s)

-- Test 3: No credentials at all
SELECT * FROM READ_ICEBERG(
    URL => 'http://gravitino:9001/iceberg',
    NAMESPACE => 'postgrestoicebergcdc_demo_public',
    TABLE => 'customers'
) LIMIT 1;
-- Result: Instant rejection (0.02s)

-- Test 4: File-based (WORKS - proving MinIO access is fine)
SELECT * FROM READ_ICEBERG(
    URL => 's3://warehouse/postgrestoicebergcdc_demo_public/customers/metadata/00001-fbcbf31f-079e-4775-ab66-e8f090acb4b2.metadata.json',
    AWS_ACCESS_KEY_ID => 'admin',
    AWS_SECRET_ACCESS_KEY => 'password'
) LIMIT 10;
-- Result: SUCCESS - returns all customer rows
```

Now remove `default_s3_endpoint_override` and retry:

```sql
-- Test 5: REST catalog + OAuth, no S3 override
SELECT * FROM READ_ICEBERG(
    URL => 'http://gravitino:9001/iceberg',
    NAMESPACE => 'postgrestoicebergcdc_demo_public',
    TABLE => 'customers',
    OAUTH_CLIENT_ID => 'test',
    OAUTH_CLIENT_SECRET => 'test',
    OAUTH_SCOPE => 'test',
    OAUTH_SERVER_URL => 'http://sample-auth-server:8177/oauth2/token'
) LIMIT 1;
-- Result: "Ensure that the provided credentials have the necessary
--          permissions to access this resource." (9-12s timeout)
-- Firebolt authenticated to Gravitino OK, got vended s3.endpoint,
-- but ignored it and tried AWS S3 instead.
```

### Proposed Fix (Feature Request)

Any of these would resolve the issue:

**Option A (preferred):** Honor the `s3.endpoint` field from REST catalog vended credentials (the `config` section of the Iceberg REST loadTable response). When the catalog vends `s3.endpoint = http://minio:9000`, use it for S3 data file access.

**Option B:** Allow `default_s3_endpoint_override` to coexist with REST catalogs. The S3 endpoint (for data files) and catalog auth type (OAuth) are independent concerns.

**Option C:** Add an `S3_ENDPOINT` parameter to `READ_ICEBERG` / `CREATE LOCATION` for explicit S3 endpoint configuration.

### Business Impact

On-premise customers with S3-compatible storage (MinIO, Cloudflare R2) cannot use any Iceberg REST catalog (Apache Gravitino, Apache Polaris, Tabular, Snowflake Open Catalog, Nessie). This blocks: CDC → Iceberg on MinIO → REST Catalog → Firebolt Core.

---

## OAuth2 Setup

This demo includes a pre-configured OAuth2 server (`datastrato/sample-authorization-server:0.3.0`) from the official Apache Gravitino documentation.

| Parameter | Value |
|---|---|
| Token endpoint | http://localhost:8177/oauth2/token |
| JWKS endpoint | http://localhost:8177/oauth2/jwks |
| Client ID | test |
| Client Secret | test |
| Scope | test |

Gravitino validates JWT tokens via JWKS (dynamically fetched public keys). This enables Firebolt Core to authenticate using:

```sql
OAUTH_CLIENT_ID => 'test',
OAUTH_CLIENT_SECRET => 'test',
OAUTH_SCOPE => 'test',
OAUTH_SERVER_URL => 'http://sample-auth-server:8177/oauth2/token'
```

---

## Makefile Commands

```
make up                Start all services (OLake + Gravitino + Auth Server)
make status            Check all container status
make cdc-test          Insert CDC test rows into source Postgres
make verify            Verify Iceberg files in MinIO + JDBC catalog
make verify-gravitino  Verify Gravitino REST API + credential vending
make psql-src          Open psql on source Postgres
make psql-cat          Open psql on JDBC catalog Postgres
make logs              Tail all container logs
make down              Stop all containers
make clean             Stop + remove all volumes
```

---

## File Structure

```
.
├── docker-compose.yml              # All 12 services
├── firebolt-core-config.json       # Firebolt Core config (default_s3_endpoint_override)
├── Makefile                        # Helper commands
├── gravitino/
│   ├── Dockerfile                  # Custom image: base + JDBC driver + AWS bundle + configs
│   ├── gravitino.conf              # Server config (OAuth + Iceberg REST + S3/MinIO)
│   └── gravitino-iceberg-rest-server.conf  # Standalone REST server config (backup)
├── scripts/
│   ├── wait-healthy.sh
│   ├── cdc-test.sh
│   ├── verify-minio.sh
│   └── verify-gravitino.sh
└── README.md
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Source test: "role olake does not exist" | Wrong port | Use port 5431 (not 5432) |
| Gravitino 401 with Bearer token | OAuth not configured or token invalid | Check JWKS endpoint is reachable |
| Gravitino 404: "NoSuchCatalogException" | WAREHOUSE param sent to auxiliary mode | Use empty WAREHOUSE or omit it |
| "custom endpoints only supports access key" | Firebolt Core limitation | See Known Limitation section above |
| 9-12s timeout on READ_ICEBERG | Firebolt ignoring vended s3.endpoint | See Known Limitation section above |

---

## Resources

- [OLake Documentation](https://olake.io/docs/getting-started/quickstart/)
- [Apache Gravitino 1.2.0 Docs](https://gravitino.apache.org/docs/1.2.0/)
- [Gravitino Iceberg REST Service](https://gravitino.apache.org/docs/1.2.0/iceberg-rest-service/)
- [Gravitino Authentication](https://gravitino.apache.org/docs/1.2.0/security/how-to-authenticate/)
- [Firebolt Core Operations](https://docs.firebolt.io/firebolt-core/firebolt-core-operation)
- [Firebolt READ_ICEBERG](https://docs.firebolt.io/reference-sql/functions-reference/iceberg/read_iceberg)
- [Firebolt CREATE LOCATION (Iceberg)](https://docs.firebolt.io/reference-sql/commands/data-definition/create-location-iceberg)
- [Apache Iceberg REST Spec](https://github.com/apache/iceberg/blob/main/open-api/rest-catalog-open-api.yaml)
