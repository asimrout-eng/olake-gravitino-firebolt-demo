# PostgreSQL CDC → Apache Iceberg → Gravitino REST → Firebolt

End-to-end Change Data Capture (CDC) pipeline that replicates PostgreSQL data into Apache Iceberg tables stored on MinIO (S3-compatible), with Apache Gravitino exposing the Iceberg JDBC catalog as a REST API — enabling Firebolt Core to read the tables. Fully on-premise, runs locally via Docker.

---

## Architecture

```
                         Fully On-Premise

PostgreSQL (Source DB)                         PostgreSQL (JDBC Catalog)
     port 5431            writes metadata           port 5433
         │               (JDBC, no change)  ┌──────────┐
         │  WAL CDC              ┌─────────▶│  iceberg  │
         │                       │          │  tables   │
         ▼                       │          └──────────┘
   ┌───────────┐                 │                ▲
   │   OLake   │─────────────────┤                │ reads metadata
   │   (CDC    │                 │                │ from JDBC backend
   │  Pipeline)│                 │          ┌─────┴──────────────┐
   └───────────┘                 │          │  Apache Gravitino  │
         │                       │          │  REST: port 9002   │
         │  writes Parquet       │          │  Mgmt:  port 8090  │
         │                       │          └─────┬──────────────┘
         ▼                       ▼                │         ▲
   ┌───────────────┐       ┌───────────┐          │         │
   │     MinIO     │       │   MinIO   │◀─────────┘         │
   │ (S3-compatible│       │           │  resolves file      │
   │  port 19000)  │       │           │  locations          │
   └───────────────┘       └───────────┘               CATALOG = REST
                                                       HTTP API
                                                            │
                                                      ┌─────┴─────┐
                                                      │  Firebolt │
                                                      │  (Query   │
                                                      │  Engine)  │
                                                      └───────────┘
```

| Service | Role | Host Port |
|---|---|---|
| primary-postgres | PostgreSQL source with WAL logical replication | 5431 |
| iceberg-postgres | PostgreSQL JDBC catalog (Iceberg metadata) | 5433 |
| minio | MinIO S3-compatible object storage (Parquet files) | 19000 (API) / 19001 (Console) |
| gravitino | Apache Gravitino Iceberg REST catalog server | 8090 (Mgmt) / 9002 (REST API) |
| olake-ui | OLake web UI (configure sources, destinations, jobs) | 8000 |
| demo-temporal | Temporal workflow engine (OLake internal) | — |
| demo-olake-temporal-worker | Executes OLake sync jobs via Docker socket | — |

---

## How It Works

1. OLake reads CDC events from PostgreSQL via WAL logical replication.
2. OLake writes Parquet data files to MinIO and registers Iceberg table metadata in the PostgreSQL JDBC catalog — no changes to OLake are needed.
3. Apache Gravitino proxies the same JDBC catalog as an Iceberg REST API, with `s3-secret-key` credential vending for MinIO.
4. Firebolt Core connects to Gravitino via `CREATE LOCATION ... CATALOG = REST` and reads the Iceberg tables with vended MinIO credentials.

---

## Prerequisites

- Docker Desktop 4.x or later (includes Compose V2)
- 8 GB RAM available for Docker
- Ports available: 5431, 5433, 8000, 8090, 9002, 19000, 19001

---

## Quick Start

### Step 1 — Start All Services

```bash
git clone https://github.com/<your-org>/olake-gravitino-demo.git
cd olake-gravitino-demo
make up
```

This starts 11 containers: source PostgreSQL, JDBC catalog PostgreSQL, MinIO, OLake (UI + Temporal + Worker), and Apache Gravitino. Wait ~90 seconds for all services to become healthy.

The `data-loader` container automatically creates three demo tables in the source database:

| Table | Rows | Description |
|---|---|---|
| customers | 10 | Customer profiles across 10 countries |
| orders | 12 | Purchase orders linked to customers |
| products | 10 | Product catalog with pricing and stock |

### Step 2 — Open OLake UI

Navigate to http://localhost:8000 and log in:

| Field | Value |
|---|---|
| Username | admin |
| Password | password |

### Step 3 — Configure Source (PostgreSQL CDC)

1. Sidebar: Sources → + Create Source
2. Select Postgres connector (latest version)
3. Fill in:

| Field | Value |
|---|---|
| Source Name | demo-postgres |
| Host | host.docker.internal |
| Port | 5431 |
| Database | demo |
| Username | olake |
| Password | password |
| SSL Mode | disable |
| Update Method | CDC |
| Replication Slot | olake_slot |
| Publication | olake_pub |

4. Click Test Connection (should return SUCCEEDED)
5. Click Create Source

> Why `host.docker.internal`? OLake spawns connector containers via Docker socket. These sibling containers are outside the Compose network, so they reach other services through the host.

### Step 4 — Configure Destination (Iceberg + JDBC Catalog + MinIO)

1. Sidebar: Destinations → + Create Destination
2. Select Apache Iceberg connector (latest version)
3. Set Catalog Type to JDBC
4. Fill in JDBC catalog details:

| Field | Value |
|---|---|
| Destination Name | demo-iceberg-minio |
| JDBC URL | jdbc:postgresql://host.docker.internal:5433/iceberg?sslmode=disable |
| Catalog Name | olake_iceberg |
| JDBC Username | iceberg |
| JDBC Password | password |

5. Fill in S3 / MinIO storage details:

| Field | Value |
|---|---|
| Iceberg S3 Path (Warehouse) | s3a://warehouse |
| S3 Endpoint | http://host.docker.internal:19000 |
| Use SSL for S3 | false (unchecked) |
| Use Path Style for S3 | true (checked) |
| AWS Access Key | admin |
| AWS Secret Key | password |
| AWS Region | us-east-1 |

> The "AWS" Access Key / Secret Key are MinIO local credentials, not real AWS credentials. They match the MINIO_ROOT_USER / MINIO_ROOT_PASSWORD in docker-compose.yml.

6. Click Test Connection (should return SUCCEEDED)
7. Click Create Destination

### Step 5 — Create a Job

1. Sidebar: Jobs → + Create Job
2. Fill in:

| Field | Value |
|---|---|
| Job Name | postgres-to-iceberg-cdc |
| Source | demo-postgres |
| Destination | demo-iceberg-minio |
| Frequency | Manual (or Every 6 Hours) |

3. Click Next
4. Select all three streams: customers, orders, products
5. For each stream: Sync Mode = Full Refresh + CDC, Normalization = Enabled
6. Click Create Job

### Step 6 — Run the First Sync

1. On the Jobs page, find postgres-to-iceberg-cdc
2. Click the three-dot menu → Sync Now
3. Wait for status: Pending → Running → Completed (~30 seconds)

### Step 7 — Verify Gravitino REST API

```bash
make verify-gravitino
```

Or manually:

```bash
# List namespaces (should show the OLake namespace)
curl -s http://localhost:9002/iceberg/v1/namespaces | python3 -m json.tool

# List tables
curl -s http://localhost:9002/iceberg/v1/namespaces/postgrestoicebergcdc_demo_public/tables | python3 -m json.tool

# Load a table with vended credentials
curl -s -H "X-Iceberg-Access-Delegation: vended-credentials" \
  http://localhost:9002/iceberg/v1/namespaces/postgrestoicebergcdc_demo_public/tables/customers \
  | python3 -m json.tool
```

Expected: all 3 tables visible, credential vending returns `s3.access-key-id` and `s3.secret-access-key`.

### Step 8 — Connect Firebolt Core

```sql
CREATE LOCATION olake_iceberg_loc
WITH
  SOURCE = ICEBERG
  CATALOG = REST
  CATALOG_OPTIONS = (
    URL = 'http://<GRAVITINO_HOST>:9002/iceberg'
    WAREHOUSE = 'olake_iceberg'
  );

-- Query a table
SELECT * FROM READ_ICEBERG(
  LOCATION => 'olake_iceberg_loc',
  NAMESPACE => 'postgrestoicebergcdc_demo_public',
  TABLE => 'customers'
) LIMIT 10;

-- Create a view for convenience
CREATE VIEW customers AS
  SELECT * FROM READ_ICEBERG(
    LOCATION => 'olake_iceberg_loc',
    NAMESPACE => 'postgrestoicebergcdc_demo_public',
    TABLE => 'customers'
  );

SELECT * FROM customers WHERE country = 'USA';
```

Replace `<GRAVITINO_HOST>` with the IP or hostname of the machine running this demo.

### Step 9 — Test CDC (Incremental Changes)

```bash
make cdc-test
```

This inserts 3 new rows, updates 2 rows, and deletes 1 row in the source PostgreSQL. Then trigger another sync in OLake UI (Sync Now). OLake captures only the changed rows.

---

## Verify Data

```bash
# Check MinIO files + JDBC catalog + source row counts
make verify

# Check Gravitino REST API + credential vending
make verify-gravitino
```

---

## Credential Vending

Gravitino is configured with `s3-secret-key` credential provider. When a client (like Firebolt Core) requests vended credentials via the `X-Iceberg-Access-Delegation: vended-credentials` header, Gravitino returns static MinIO S3 credentials in the table response.

This is the key configuration that enables Firebolt Core to work with on-premise MinIO (no AWS STS required):

```properties
gravitino.iceberg-rest.credential-providers = s3-secret-key
gravitino.iceberg-rest.s3-access-key-id = admin
gravitino.iceberg-rest.s3-secret-access-key = password
```

---

## Connection Reference

### PostgreSQL Source

| Parameter | Value |
|---|---|
| Host | host.docker.internal |
| Port | 5431 |
| Database | demo |
| Username | olake |
| Password | password |
| Update Method | CDC |
| Replication Slot | olake_slot |
| Publication | olake_pub |

### Iceberg Destination (JDBC Catalog + MinIO)

| Parameter | Value |
|---|---|
| Catalog Type | jdbc |
| JDBC URL | jdbc:postgresql://host.docker.internal:5433/iceberg?sslmode=disable |
| Catalog Name | olake_iceberg |
| JDBC Username | iceberg |
| JDBC Password | password |
| Warehouse Path | s3a://warehouse |
| S3 Endpoint | http://host.docker.internal:19000 |
| Path Style | true |
| AWS Access Key | admin |
| AWS Secret Key | password |

### Gravitino Iceberg REST API

| Parameter | Value |
|---|---|
| Management API | http://localhost:8090 |
| Iceberg REST | http://localhost:9002/iceberg/v1/ |
| JDBC Backend | iceberg-postgres:5432/iceberg |
| Catalog Name | olake_iceberg |
| Credential Vending | s3-secret-key |

---

## Makefile Commands

```
make up                Start all services (OLake + Gravitino)
make status            Check all container status
make logs-loader       Show data-loader logs (seeded data)
make cdc-test          Insert CDC test rows into source Postgres
make verify            Verify Iceberg files in MinIO + JDBC catalog
make verify-gravitino  Verify Gravitino REST API + credential vending
make psql-src          Open psql on source Postgres
make psql-cat          Open psql on JDBC catalog Postgres
make logs              Tail all container logs
make logs-gravitino    Tail Gravitino logs
make down              Stop all containers
make clean             Stop + remove all volumes
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Source test fails: "role olake does not exist" | Wrong port (5432 instead of 5431) | Use port 5431 |
| Source test fails: "hostname resolving error" | Container name used instead of host | Use `host.docker.internal` |
| Destination test fails: "NoSuchBucket" | MinIO warehouse bucket missing | Check `mc` container: `docker logs mc` |
| Gravitino 400: "null in uri is invalid" | JDBC settings not in gravitino.conf | Rebuild: `docker compose build gravitino` |
| Gravitino returns catalog-backend=memory | Docker startup script overrode config | Set `GRAVITINO_ICEBERG_REST_CATALOG_BACKEND=jdbc` env var |
| Port 19000 already in use | Another MinIO or service on that port | `docker ps` to find conflict, stop it |
| OLake tables not visible in Gravitino | catalog-backend-name mismatch | Must be `olake_iceberg` in both OLake and Gravitino |

---

## Resources

- [OLake Documentation](https://olake.io/docs/getting-started/quickstart/)
- [OLake GitHub](https://github.com/datazip-inc/olake)
- [Apache Gravitino Documentation](https://gravitino.apache.org/docs/1.2.0/)
- [Gravitino Iceberg REST Service](https://gravitino.apache.org/docs/1.2.0/iceberg-rest-service/)
- [Gravitino Credential Vending](https://gravitino.apache.org/docs/next/security/credential-vending/)
- [Firebolt CREATE LOCATION (Iceberg)](https://docs.firebolt.io/reference-sql/commands/data-definition/create-location-iceberg)
- [Apache Iceberg](https://iceberg.apache.org/)
- [MinIO Documentation](https://min.io/docs/minio/linux/index.html)
