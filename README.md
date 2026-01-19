# Real-Time Fraud Detection Pipeline

**Assignment:** DE Academy - System Design  
**Company:** ABC FinTech  
**Solo Project:** Keith

## 📋 Project Overview

This project implements a real-time fraud detection pipeline for ABC FinTech, a global digital payments company processing millions of transactions daily.

### Business Problem
- **Current:** Hourly batch fraud detection (60-minute delay)
- **Impact:** Fraudulent transactions complete before detection
- **Consequences:** Financial loss, customer dissatisfaction, regulatory risk

### Objectives
1. **Sub-second fraud detection** - Detect fraud in < 5 seconds (from 60 minutes)
2. **Event-driven alerts** - Auto-block suspicious transactions pre-settlement
3. **Complete lineage** - Full traceability for regulatory audits (PCI DSS, AML, GDPR)
4. **Elastic scalability** - Handle unpredictable transaction surges
5. **Unified data lake** - Long-term storage, analytics, model retraining

## 📊 Data Sources

| Source | Type | Volume | Format | Latency Requirement |
|--------|------|--------|--------|---------------------|
| POS System | Real-time | 1-2M events/day | JSON | Sub-second |
| Payment APIs | Real-time | Card/Wallet/P2P | JSON | Millisecond scoring |
| Mobile App | Real-time | iOS/Android | JSON | Sub-second |
| E-commerce Merchant | Real-time | Web/App/Gateway | JSON | Sub-second |
| Partner APIs | Real-time | Banking/AML/Identity | JSON | Sub-second |

**Peak Volume:** ~1 TB/day  
**Growth Projection:** 3-5x over 3 years (new regions, IoT, digital wallets)

## 🎯 Key Differences from Data Lake Project

| Aspect | Data Lake (Retail) | Fraud Detection (FinTech) |
|--------|-------------------|---------------------------|
| **Primary Focus** | Batch + Real-time hybrid | Pure real-time streaming |
| **Latency** | 1 hour acceptable | < 5 seconds required |
| **Use Case** | Analytics, reporting | Fraud prevention, blocking |
| **Architecture** | Medallion (Bronze/Silver/Gold) | Stream processing + ML scoring |
| **Compliance** | PII masking | PCI DSS, AML, GDPR |
| **Action** | Insights for decisions | Auto-block transactions |

## 🏗️ Architecture Approach

### Key Components to Design:
1. **Ingestion Layer** - Kafka/Kinesis for real-time streams
2. **Stream Processing** - Flink/Spark Streaming for fraud scoring
3. **ML Scoring Engine** - Real-time model inference
4. **Alert & Action** - Auto-blocking + notifications
5. **Data Lake** - Long-term storage for retraining
6. **Compliance** - Encryption, masking, audit trails

## 📁 Project Structure

```
fraud_detection_project/
├── docs/               # Documentation
├── architecture/       # Architecture diagrams and design
├── scripts/           # Implementation scripts
├── diagrams/          # Architecture diagrams (draw.io files)
└── README.md          # This file
```

## 🎯 Success Metrics

| Metric | Current | Target |
|--------|---------|--------|
| Fraud Detection Latency | ~60 minutes | < 5 seconds |
| False Positive Rate | TBD | < 1% |
| System Uptime | TBD | 99.9% |
| Transaction Throughput | TBD | 1-2M events/day |

## 📝 Use Cases

### 1. Real-time Fraud Scoring
- Sub-second latency for all payment events
- ML model inference on streaming data
- Risk score calculation

### 2. Auto-blocking Suspicious Transactions
- Pre-settlement blocking
- Event-driven alerts to fraud analysts
- Automatic transaction holds

### 3. Anomaly Detection
- User session pattern analysis
- Behavioral biometrics
- Device fingerprinting

## 👥 Primary Users

- **Fraud Analysts** - Review flagged transactions
- **Data Scientists** - Train and deploy ML models
- **Risk & Compliance Teams** - Audit trails and reporting
- **Operations Teams** - Monitor system health

## 🔒 Compliance Requirements

- **PCI DSS** - Encrypt PAN, CVV
- **AML** - Anti-money laundering checks
- **GDPR** - Data privacy and masking
- **Audit Trails** - Complete lineage for all events

## 📚 Next Steps

1. Review assignment requirements
2. Design streaming architecture
3. Choose tech stack (Kafka vs Kinesis, Flink vs Spark Streaming)
4. Document in `architecture/design.md`
5. Create architecture diagram
6. **Save solution video for validation after your design**
