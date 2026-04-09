FROM apache/gravitino:1.2.0

# PostgreSQL JDBC driver — required for JDBC catalog backend
# Gravitino Iceberg AWS bundle — required for S3/MinIO storage support
RUN set -ex && \
    wget -q -O /root/gravitino/iceberg-rest-server/libs/postgresql-42.7.3.jar \
      https://jdbc.postgresql.org/download/postgresql-42.7.3.jar && \
    wget -q -O /root/gravitino/iceberg-rest-server/libs/gravitino-iceberg-aws-bundle-1.2.0.jar \
      https://repo1.maven.org/maven2/org/apache/gravitino/gravitino-iceberg-aws-bundle/1.2.0/gravitino-iceberg-aws-bundle-1.2.0.jar

# Bake config files into the image (bind-mounts fail because the startup
# script rewrites configs in place and needs to delete/recreate the file)
COPY gravitino.conf /root/gravitino/conf/gravitino.conf
COPY gravitino-iceberg-rest-server.conf /root/gravitino/conf/gravitino-iceberg-rest-server.conf
