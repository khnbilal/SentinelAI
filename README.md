# SentinelAI

<img width="1099" height="708" alt="Screenshot 2026-12-05 at 3 18 14 PM" src="https://github.com/user-attachments/assets/9998bfa8-957b-4d19-8476-735f48f78f41" />

### AI-Assisted Incident Detection, Correlation and Root Cause Analysis

SentinelAI is an AI-assisted reliability engineering system designed to detect abnormal application behaviour, correlate operational signals, and accelerate incident investigation.

The system monitors application and database telemetry, identifies anomalies using machine learning, and correlates related signals to determine potential root causes.

It combines conventional observability tools with anomaly detection, dependency-aware correlation, and Retrieval-Augmented Generation (RAG) to turn raw monitoring data into actionable incident context.

When an incident is detected, SentinelAI retrieves relevant operational runbooks and historical incident information to generate an evidence-backed summary. Suggested remediation actions are presented for human review and approval rather than executed autonomously.

## Problem Context

Traditional monitoring systems rely heavily on static thresholds and predefined alert rules.

While effective for known failure conditions, these approaches can struggle with changing traffic patterns, correlated failures, and incidents involving multiple services or infrastructure components.

SentinelAI explores a more contextual approach to incident management by combining:

- Multi-metric anomaly detection.
- Temporal correlation of operational signals.
- Dependency-aware root cause ranking.
- Runbook retrieval and contextual incident summaries.
- Human-approved remediation workflows.

## Architecture Overview

The system is built around a monitored application, a telemetry pipeline, an incident detection engine, and an AI-assisted investigation layer.

**1. Application and Telemetry**

A FastAPI-based shop application backed by PostgreSQL serves as the monitored workload.

Prometheus, Loki, OpenTelemetry, and PostgreSQL exporters collect application, infrastructure, and database telemetry.

**2. Anomaly Detection**

A machine learning detector based on Scikit-learn's Isolation Forest evaluates multiple operational metrics to identify deviations from normal behaviour.

Its performance is evaluated against a static-threshold baseline.

**3. Incident Correlation and Root Cause Analysis**

A correlation engine analyses metric onset times and service dependencies to rank potential root causes.

Instead of treating every alert independently, it attempts to identify the operational signal most likely associated with the underlying failure.

**4. RAG-Based Investigation**

A local LLM powered by Ollama works with LlamaIndex and ChromaDB to retrieve relevant runbooks and historical incident context.

The system uses retrieved evidence to generate structured incident summaries and remediation recommendations.

**5. Human Approval and Auditability**

Incident summaries and proposed actions are exposed through a web interface or Slack integration.

Remediation is restricted to predefined, allowlisted actions. Human approval is required before execution, with decisions recorded in an audit log.

## Key Engineering Capabilities

**Intelligent Anomaly Detection**
- Multi-dimensional metric analysis using Isolation Forest.
- Detection of abnormal application and database behaviour.
- Static-threshold baseline for comparative evaluation.
- Evaluation using precision, recall, F1-score, and false-positive rates.

**Incident Correlation and Root Cause Analysis**
- Temporal correlation of telemetry signals.
- Dependency-aware incident investigation.
- Root cause ranking based on signal onset and relationships.
- Evidence-driven incident context.

**AI-Assisted Incident Investigation**
- Local LLM inference using Ollama.
- Retrieval-Augmented Generation with LlamaIndex.
- Vector-based runbook retrieval using ChromaDB.
- Contextual incident summaries and remediation suggestions.
- Evidence-grounded responses rather than unrestricted command generation.

**Operational Integration**
- Prometheus-based monitoring and Alertmanager integration.
- Centralized logs through Loki.
- OpenTelemetry instrumentation.
- Slack webhook and web-based incident notifications.
- PostgreSQL-backed incident and approval records.

**Remediation Safety**
- Human-in-the-loop approval workflow.
- Allowlisted remediation operations.
- Structured action validation.
- Incident and remediation audit logging.

## Technology Stack

| Area | Technologies |
|---|---|
| Application | Python, FastAPI, SQLAlchemy |
| Database | PostgreSQL |
| Monitoring | Prometheus |
| Logging | Loki |
| Telemetry | OpenTelemetry |
| Database Monitoring | postgres_exporter |
| Anomaly Detection | Scikit-learn, Isolation Forest |
| Correlation | Python, Dependency Graph |
| LLM Runtime | Ollama |
| RAG Framework | LlamaIndex |
| Vector Database | ChromaDB |
| Alerting | Alertmanager, Slack Webhooks |
| Load and Failure Testing | k6 |
| Containerization | Docker, Docker Compose |

## Incident Detection and Response Workflow

1. The monitored application generates operational telemetry.
2. Prometheus and Loki collect metrics and logs.
3. The anomaly detector evaluates incoming metrics.
4. Detected anomalies are passed to the correlation engine.
5. The correlation engine ranks potential root causes.
6. Relevant runbooks and previous incidents are retrieved through the RAG pipeline.
7. The LLM generates an evidence-backed incident summary.
8. The incident is presented through the web interface or Slack.
9. An operator reviews and approves any proposed remediation.
10. The incident, approval decision, and action outcome are recorded.

## Failure Simulation and Evaluation

SentinelAI uses controlled fault injection to validate its detection and investigation capabilities.

| Scenario | Investigation Objective |
|---|---|
| Database connection exhaustion | Identify connection-related anomalies |
| Slow database queries | Correlate query latency with application latency |
| CPU saturation | Detect resource utilisation anomalies |
| Increased application errors | Identify abnormal error-rate behaviour |
| Combined failures | Evaluate multi-signal correlation |

Model performance is evaluated using labelled incident scenarios and a static-threshold baseline.

Key evaluation metrics include:

- Incident detection rate.
- False positives per day.
- Mean time to detect (MTTD).
- Root cause top-1 and top-2 accuracy.
- Runbook retrieval Hit@3.
- Incident summary quality.
- Invalid or unsupported remediation recommendations.

Results should be published with actual test data and measured outcomes.

## Design Principles

**Evidence over assumptions:** Incident summaries should be grounded in telemetry and retrieved operational documentation.

**Human oversight:** AI-generated remediation recommendations require explicit approval.

**Measurable reliability:** Detection performance must be evaluated against a baseline using labelled failure scenarios.

**Operational transparency:** Incidents, decisions, and remediation actions should be traceable.

## License

MIT License
