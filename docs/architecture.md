### Overview

This document describes the high-level architecture for PricePulse, the open-source framework for real-time, ML-driven pricing. It explains component responsibilities, data flows, design decisions, and rationale for key tradeoffs. It also highlights open questions and areas where the implementation must make policy or product choices.

---

### Architectural diagram

A compact ASCII diagram showing major components and paths.

```
  External Sources
  (APIs, Streams, DBs, Events)
            │
            ▼
      Data Ingestion Layer
            │
            ▼
       Raw Data Lake
            │
            ▼
      Feature Engineering
      & Feature Store
            │
            ├──► Model Training / Experimentation
            │        │
            │        ▼
            │   Model Registry
            │
            ▼
     Model Serving / Predictor
            │
            ▼
       Pricing Engine Core
       (Policy Manager + Optimizer)
            │
            ├──► Ethics Layer / Audit Log
            │
            └──► Publisher / API / Sink
                   │
                   ▼
             Monitoring Systems
      (Metrics, Traces, Logs, Dashboards)
```

---

### Component responsibilities

#### Data Ingestion Layer

- **Role**: Connects to external data sources (competitor APIs, inventory DBs, event streams, webhooks) and normalizes events into canonical DTOs.
- **Key features**: Connector interface, batching and streaming adapters, backpressure handling, schema validation.
- **Justification**: Decouples unreliable external feeds from downstream logic and enables independent development of new connectors.

#### Raw Data Lake

- **Role**: Durable storage for raw events and historical snapshots used for reprocessing and audits.
- **Justification**: Preserves provenance; enables model retraining and forensic audits after incidents.

#### Feature Engineering and Feature Store

- **Role**: Transformations, feature computation, and low-latency serving of features for inference and training.
- **Justification**: Separating feature compute from models improves reproducibility, enables offline/online parity, and supports caching for low-latency inference.

#### Model Training and Registry

- **Role**: Offline pipelines for training demand and willingness-to-pay models, experiment tracking, model validation, and artifact/version registry.
- **Justification**: MLOps best practice to separate experimentation (notebooks) from reproducible pipeline code and to version artifacts for rollback.

#### Model Serving / Predictor

- **Role**: Host production models with batching, caching, and a simple prediction API that returns scores + metadata (confidence, schema).
- **Justification**: A thin serving layer isolates model framework choices, allows request batching, and returns model metadata required by the ethics/audit layer.

#### Pricing Engine Core

- **Role**: Policy Manager that composes policies (rule-based, demand-based, personalized), runs goal optimizer, and outputs PriceProposal DTOs without I/O side effects.
- **Justification**: Keeping decision logic pure improves testability and reduces accidental side effects; publishing is delegated.

#### Ethics Layer and Audit Log

- **Role**: Constraint checker to block policies that violate configured fairness rules; append-only audit log that persists inputs, model outputs, policy IDs, and final price decisions.
- **Justification**: Provides transparency, enables automated fairness tests and external audits, and serves compliance needs.

#### Publisher and API

- **Role**: Responsible for safely publishing price updates to external systems, handling retries, rate limiting, and fallbacks.
- **Justification**: Isolating external effects protects decision logic and centralizes operational concerns.

#### Observability and Monitoring

- **Role**: Metrics, traces, structured logs, alerting, dashboards, and audit query capabilities.
- **Justification**: Critical for debugging pricing impacts, revenue regressions, and fairness violations.

#### Infrastructure Services

- **Examples**: Kafka or managed streaming for events, object store for artifacts and audit logs, Redis or feature store for low-latency features, Postgres for transactional metadata, Prometheus + Grafana for metrics.
- **Justification**: Provides a clear mapping to deployable components while allowing flexibility in managed vs self-hosted choices.

---

### Data flow and latency modes

- **Synchronous low-latency path**: Ingest → Feature Store (cached) → Model Serving → Pricing Engine → Publisher. Target latency budgets should be set based on use case (example targets in Appendix).
- **Asynchronous path**: For heavy compute or long optimizations, run model scoring or batch re-pricing offline and publish periodic updates.
- **Reprocessing path**: Raw Data Lake → Recompute features → Retrain models or backfill audit records.

---

### Design decisions and justifications

- **Modularity and clear interfaces**  
  Use typed DTOs (Pydantic) and small interfaces for connectors, models, and policies. This isolates changes and enables plugin-style extensions.

- **Separate feature store from models**  
  Ensures offline/online parity, avoids leakage, and provides caching for low-latency inference.

- **Pure decision functions with side-effect shell**  
  Pricing logic returns PriceProposal objects; publishing is handled externally. This improves testability and makes it trivial to run A/B tests or dry-runs.

- **Model metadata in predictions**  
  Predictions must include model version, confidence, and feature schema hash so the ethics layer and audit logs can validate decisions and support rollbacks.

- **Append-only auditable logs**  
  Store decision inputs and outputs immutably to enable post-hoc analysis and compliance audits.

- **Config-driven ethics and constraints**  
  Policies for fairness and transparency are configuration-first so operators can adjust limits without code changes.

- **Versioned model artifacts and schema hashes**  
  For reproducibility and safe rollbacks after regression observations.

- **Observability by default**  
  Every decision should emit metrics and a trace span; write audits to durable storage with an index for quick queries.

---

### Security and privacy considerations

- **Secrets management**: Never store API keys or credentials in repo. Use Vault or cloud secrets and load them through environment-specific config.
- **PII handling**: Avoid storing raw PII in audit logs. Record identifiers as hashed or tokenized forms and maintain a policy for retention and deletion.
- **Access controls**: Restrict who can change ethics/config knobs in production via role-based access and require code reviews for policy changes that materially affect price variance.
- **Data residency and compliance**: Note that some jurisdictions may restrict how pricing personalization is allowed; include configuration hooks to disable personalization by geography.

---

### Open questions and ambiguity

- **Granularity of personalization**  
  How aggressive should personalized pricing be by default? Product teams must set safe defaults and conservative variance caps.

- **Audit storage technology**  
  Choice between append-only DB, object storage with index, or immutable ledger solutions requires tradeoffs between query latency and durability.

- **Fairness definitions and metrics**  
  The repo includes constraint machinery, but teams must decide legal and ethical definitions (e.g., equal price distribution vs equal revenue opportunity).

- **Realtime SLO targets**  
  Acceptable latency bounds depend on the vertical (ride-sharing vs travel). The architecture supports both low-latency and batch modes but product owners must choose targets.

- **Model explainability depth**  
  How much explainability is required per decision? SHAP summaries per request add cost and latency; a sampling strategy may be necessary.

- **Rollback procedures for model or policy failures**  
  Need operational runbooks and a model registry with automated rollback triggers based on monitoring signals.

- **Storage of trained model binaries**  
  Whether to use cloud model registries, object stores, or specialized model registries depends on user environment and governance requirements.

---

### Operational recommendations

- **CI and testing**: Add unit tests for pure logic, contract tests for connectors, and integration smoke tests that run a minimal pipeline in CI using test doubles for external services.
- **Canary and staged rollouts**: Deploy new models or policies to small traffic slices and monitor revenue and fairness metrics before full rollout.
- **Metric set to collect**: price_proposals_total; price_changes_by_policy; estimated_revenue_delta; fairness_violation_count; model_inference_latency; publish_failure_rate.
- **Incident runbooks**: Include procedures to toggle conservative mode, disable personalization, and roll back model versions.

---

### Appendix recommended targets and artifacts

- **Example SLOs**

  - Model inference 95th percentile < 100 ms for low-latency scenarios.
  - Decision compute and publish 95th percentile < 250 ms.
  - Audit write durability within 5 seconds of decision.

- **Essential artifacts**
  - config/config.yaml.example with ethics knobs and rate limits.
  - model registry with metadata.json including training data hash, feature schema hash, and performance metrics.
  - audit schema definition and sample queries in docs.

---

This architecture balances modularity, auditability, and low-latency requirements while leaving product-level policy choices explicit. The open questions section highlights where implementers must decide behavior that depends on legal, commercial, or operational context.
