
# Banking × Big Data Starter (Kafka + Flink + Postgres + ClickHouse + MinIO)

A minimal, production-lean starter to explore real-time banking analytics & fraud rules with Kafka + Flink SQL.

## What you get
- **Kafka (Confluent)** + **Schema Registry** + **Kafka UI**
- **Flink 1.19.1** (JobManager/TaskManager/SQL client) with **Kafka connectors auto-downloaded**
- **Postgres 16** (ops DB), **ClickHouse** (OLAP), **MinIO** (S3-compatible) — ready to extend
- Example **Flink SQL** job for velocity & device-geo mismatch alerts

## Prereqs
- Docker Desktop or Docker Engine + Compose
- Internet access for images & connector jars

## Quickstart
```bash
# 1) Build Flink image (downloads connectors) & start stack
docker compose build flink-jobmanager
docker compose up -d

# 2) Create topics
./scripts/create-topics.sh

# 3) Seed reference/device profiles
./scripts/produce-device.sh

# 4) Start the Flink SQL job (runs statements in sql/alerts.sql)
./scripts/sql-client.sh

# 5) Send sample auth events
./scripts/produce-auth.sh

# 6) Watch alerts
./scripts/tail-alerts.sh
```

## UIs
- Flink Web UI: http://localhost:8081
- Kafka UI: http://localhost:8080
- Schema Registry: http://localhost:8082
- MinIO: http://localhost:9001 (login `minio` / `minio12345`)

## Notes
- Kafka broker for local producers: `localhost:9092`
- In-cluster bootstrap (Flink, etc.): `kafka:29092`
- The SQL uses **JSON** for simplicity; you can switch to Avro/Protobuf + Schema Registry.
- Exactly-once pipelines require checkpointing (enabled via FLINK_PROPERTIES).

## Next steps
- Add Iceberg + Trino if you want a lakehouse: mount a REST catalog or Hive Metastore, add Iceberg runtime jar.
- Add Feast for features (online Redis/Cassandra, offline MinIO Iceberg).

---

### Troubleshooting
- **Port 9092 already in use**: stop any local Kafka/Redpanda or change the mapping in `docker-compose.yml`.
- **SQL Client can't find connector**: confirm the build step ran and jars exist in `/opt/flink/lib` inside the Flink containers.
- **Schema Registry 8081 vs Flink 8081**: Schema Registry is mapped to host **8082** to avoid conflict.

Enjoy!
