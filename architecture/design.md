# Architecture Design Document

## Overview
Real-time fraud detection pipeline for ABC FinTech processing 1-2M transactions/day with sub-second latency.

## Current State (Problems)
- **Batch Processing:** Hourly ETL jobs (60-minute delay)
- **Infrastructure:** On-prem Hadoop cluster (limited autoscaling)
- **Detection:** Post-authorization fraud checks
- **Alerts:** Manual dashboards and emails
- **Reporting:** Daily Tableau refresh

## Future State Architecture

### 1. Ingestion Layer
**Decision Point:** Kafka vs Kinesis vs Pub/Sub
- [ ] Apache Kafka (self-managed)
- [ ] AWS Kinesis (managed)
- [ ] Google Cloud Pub/Sub (managed)

**Requirements:**
- Sub-second latency
- 1-2M events/day throughput
- Exactly-once semantics
- Replay capability for model retraining

### 2. Stream Processing Layer
**Decision Point:** Flink vs Spark Streaming vs Kafka Streams
- [ ] Apache Flink (true streaming)
- [ ] Spark Structured Streaming (micro-batch)
- [ ] Kafka Streams (lightweight)

**Processing Steps:**
- Event enrichment (user history, device fingerprint)
- Feature engineering for ML model
- Real-time aggregations (velocity checks)
- Windowing operations (session analysis)

### 3. ML Scoring Engine
**Decision Point:** Where to run ML inference?
- [ ] In-stream (Flink ML, Spark MLlib)
- [ ] External service (SageMaker, Vertex AI)
- [ ] Embedded model (PMML, ONNX)

**Requirements:**
- Millisecond inference latency
- Model versioning
- A/B testing capability
- Real-time model updates

### 4. Decision & Action Layer
**Components:**
- **Rules Engine:** Business rules (velocity, geo-location)
- **Risk Scoring:** ML model output + rules
- **Action Router:** 
  - Auto-block (high risk)
  - Flag for review (medium risk)
  - Allow (low risk)

### 5. Alert & Notification
- [ ] Real-time alerts to fraud analysts
- [ ] Dashboard for monitoring
- [ ] Integration with case management system

### 6. Data Lake / Storage
**Hot Path (Real-time):**
- [ ] Redis/DynamoDB for feature store
- [ ] Time-series DB for metrics

**Cold Path (Batch):**
- [ ] S3/GCS for raw events
- [ ] Snowflake/BigQuery for analytics
- [ ] Model retraining pipeline

### 7. Compliance & Governance
**Requirements:**
- [ ] PCI DSS: Encrypt PAN, CVV at rest and in transit
- [ ] AML: Integration with watchlist databases
- [ ] GDPR: Data masking, right to deletion
- [ ] Audit Trails: Complete lineage (Kafka offset tracking)

## Technology Stack (To Be Decided)

### Option A: AWS-based
- Ingestion: Kinesis Data Streams
- Processing: Flink on EMR / Kinesis Data Analytics
- ML: SageMaker real-time endpoints
- Storage: S3 + Athena + Redshift
- Alerts: SNS + Lambda

### Option B: GCP-based
- Ingestion: Pub/Sub
- Processing: Dataflow (Apache Beam)
- ML: Vertex AI
- Storage: GCS + BigQuery
- Alerts: Cloud Functions

### Option C: Hybrid/Open Source
- Ingestion: Kafka
- Processing: Flink
- ML: Custom service (FastAPI + TensorFlow Serving)
- Storage: S3 + Snowflake
- Alerts: Custom notification service

## Key Design Decisions

### 1. Exactly-Once vs At-Least-Once Processing
**Decision:** [ ] To be determined
**Trade-offs:** Latency vs accuracy

### 2. Stateful vs Stateless Processing
**Decision:** [ ] Stateful (need session windows, user history)
**Implications:** State management, checkpointing

### 3. Hot vs Cold Path
**Decision:** [ ] Both required
- Hot: Real-time scoring
- Cold: Historical analysis, model training

### 4. Synchronous vs Asynchronous ML Inference
**Decision:** [ ] To be determined
**Trade-offs:** Latency vs throughput

## Non-Functional Requirements

### Performance
- Latency: < 5 seconds (p99)
- Throughput: 1-2M events/day (peak: 3-5M)
- Availability: 99.9% uptime

### Scalability
- Auto-scaling based on event volume
- Handle 3-5x growth over 3 years

### Security
- Encryption at rest and in transit
- RBAC for data access
- Audit logging

## Diagrams
_Add architecture diagrams here using draw.io_

## Open Questions
- [ ] What ML models are currently used for fraud detection?
- [ ] What is the current false positive rate?
- [ ] What is the acceptable false positive rate?
- [ ] What is the budget for cloud infrastructure?
- [ ] Are there existing integrations with partner APIs?
