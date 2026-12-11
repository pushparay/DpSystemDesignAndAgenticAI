---
title: Cloud & open-source reference map
slug: reference-map
track: system-design
order: 16
level: intermediate
minutes: 20
summary: The same building block on AWS, GCP, Azure and in open source, plus reference architectures per rung. Seeds a filterable table on the site.
tags: [aws, gcp, azure, open-source, reference]
updated: 2026-12-11
---

> Verify service names and GA status before publishing; clouds rename things often.

| Building block | AWS | GCP | Azure | Open source / other |
|---|---|---|---|---|
| CDN / edge | CloudFront, Lambda@Edge | Cloud CDN, Media CDN | Front Door | Cloudflare, Fastly, Varnish |
| DNS / global LB | Route 53, Global Accelerator | Cloud DNS, Global LB (anycast) | Traffic Manager, Front Door | — |
| L7 LB / gateway | ALB, API Gateway | Cloud LB, Apigee, API Gateway | App Gateway, APIM | Envoy, NGINX, Kong, Traefik |
| Containers | EKS, ECS, Fargate | GKE, Cloud Run | AKS, Container Apps | Kubernetes, Nomad |
| Serverless functions | Lambda | Cloud Run functions | Functions | Knative, OpenFaaS |
| Relational | RDS, Aurora (PG/MySQL), Aurora Serverless v2 | Cloud SQL, AlloyDB | Azure DB for PostgreSQL Flexible, Azure SQL | Postgres, MySQL, Vitess, Citus, PgBouncer |
| Distributed SQL | Aurora DSQL | Spanner | Cosmos DB for PostgreSQL | CockroachDB, YugabyteDB, TiDB |
| KV / wide-column | DynamoDB, Keyspaces | Bigtable, Firestore | Cosmos DB | Cassandra, ScyllaDB, HBase, FoundationDB |
| Document | DocumentDB | Firestore | Cosmos DB | MongoDB, Couchbase |
| Cache | ElastiCache (Valkey/Redis/Memcached), MemoryDB | Memorystore | Azure Cache for Redis / Managed Redis | Valkey, Redis, Memcached, Dragonfly |
| Search | OpenSearch Service | Vertex AI Search | AI Search | OpenSearch, Elasticsearch, Vespa, Solr |
| Vector | S3 Vectors, OpenSearch, Aurora pgvector | Vertex AI Vector Search, AlloyDB ScaNN | AI Search, Cosmos DB vector | pgvector, Milvus, Qdrant, Weaviate, LanceDB |
| Queue | SQS | Cloud Tasks, Pub/Sub | Service Bus, Queue Storage | RabbitMQ, NATS, Redis Streams |
| Event log | MSK, Kinesis | Pub/Sub, Managed Kafka | Event Hubs | Kafka, Redpanda, Pulsar, WarpStream |
| Stream processing | Managed Flink, Kinesis Analytics | Dataflow (Beam), Managed Flink | Stream Analytics, HDInsight | Flink, Kafka Streams, Spark, RisingWave |
| CDC | DMS | Datastream | — | Debezium |
| Object storage | S3 (Standard → Glacier), S3 Express, S3 Tables | GCS | Blob / ADLS Gen2 | MinIO, Ceph |
| Warehouse / lakehouse | Redshift, Athena, Glue, Lake Formation, EMR | BigQuery, BigLake, Dataproc | Synapse / Fabric | Iceberg, Delta, Hudi, Spark, Trino, Snowflake, Databricks, ClickHouse |
| Real-time OLAP | — (ClickHouse/Pinot on EC2) | — | ADX (Kusto) | Pinot, Druid, ClickHouse, StarRocks |
| Workflow | Step Functions, MWAA | Workflows, Composer | Logic Apps, Data Factory | Temporal, Airflow, Dagster, Prefect |
| Observability | CloudWatch, X-Ray, Managed Prometheus/Grafana | Cloud Monitoring/Trace | Monitor, App Insights | OpenTelemetry, Prometheus, Grafana, Loki, Tempo, Jaeger |
| Secrets / KMS | Secrets Manager, KMS | Secret Manager, KMS | Key Vault | Vault |
| LLM / AI platform | Bedrock, SageMaker | Vertex AI | Azure AI Foundry / OpenAI | vLLM, SGLang, Ray, KServe |

## Reference stacks per rung (opinionated defaults)

- **Startup (≤1M users):** Vercel/Render/Cloud Run + Postgres (Neon/Supabase/RDS) + Redis (Upstash/ElastiCache) + S3/R2 + Postgres-backed jobs + PostHog + BigQuery/MotherDuck.
- **Growth (10M):** Kubernetes (EKS/GKE) + Aurora/AlloyDB + Valkey cluster + OpenSearch + MSK/Confluent + Debezium + Snowflake/BigQuery/Databricks + Temporal + OTel/Grafana.
- **Scale (100M+):** cells on k8s across 2–3 regions, sharded Postgres/MySQL (Vitess/Citus/proxy) or Spanner/CockroachDB/DSQL for core, DynamoDB/Scylla for high-QPS KV, Kafka + Flink, Iceberg lakehouse on S3 with Trino/Spark, Pinot/ClickHouse for real-time analytics.
