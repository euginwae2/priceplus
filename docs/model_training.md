### Model Training Guide

This document describes recommended processes, conventions, and tooling for training models used by PricePulse (demand prediction, willingness-to-pay, anomaly detection). It explains component responsibilities, reproducibility practices, evaluation criteria, deployment readiness checks, and MLOps integrations. Where behavior is product- or jurisdiction-specific, I call out open questions and ambiguities that must be resolved by stakeholders.

---

## 1 Training objectives and model types

- Demand predictor

  - Objective: Forecast short-term demand per entity (SKU, route, room) at required granularity and horizon (e.g., next 5–30 minutes, hourly).
  - Outputs: expected demand and uncertainty (point forecast + confidence).
  - Use: feeding pricing decisions and inventory controls.

- Willingness-to-pay (WTP) estimator

  - Objective: Estimate distribution or quantiles of customers’ maximum willingness to pay for an offer.
  - Outputs: score or probability-of-purchase as function of price; optionally conditional demand curves.
  - Use: personalized pricing, elasticity estimation.

- Anomaly detector
  - Objective: Detect input or model-output anomalies (competitor feed spikes, implausible demand, covariate shift).
  - Outputs: binary/score, reason codes for audit.
  - Use: alerting, reject or flag suspicious PriceProposals.

Justification: Separating responsibilities makes evaluation clearer and reduces coupling; each model type has different data frequency, loss functions, and latency/throughput constraints.

---

## 2 Data sources, labeling, and preprocessing

- Canonical inputs

  - Use the canonical ConnectorEvent → FeatureVector pipeline from src/data_ingestion to standardize raw inputs.
  - Persist raw events to the Raw Data Lake to enable reprocessing and forensic audits.

- Labeling and targets

  - Demand: label with realized sales/requests within prediction horizon; include canceled/returned adjustments.
  - WTP: derive labels from historical transactions by observing accepted offers vs. denied offers; where unavailable, use A/B price experiments to collect signals.
  - Anomaly: use historical incidents + synthetic anomalies to build training sets.

- Preprocessing best practices
  - Centralize transforms in feature pipelines (not notebooks): scaling, categorical encodings, time-based features, lag features, rolling statistics. Implement the same logic for offline training and online feature serving.
  - Persist feature definitions and feature schema in versioned artifacts (feature_metadata.json).
  - Avoid leakage: ensure training windows do not include data from the prediction horizon and respect event time ordering.

Justification: Strong separation between raw data, feature pipelines, and models ensures offline/online parity and reproducibility.

Ambiguities: How to handle returns/refunds across verticals; exact business definition of “realized demand” must be agreed per product.

---

## 3 Experimentation, pipelines, and artifact management

- Experiment tracking

  - Use an experiment tracking tool (MLflow, Weights & Biases, or equivalent) to log parameters, metrics, artifacts, and random seeds. Each run must record: dataset version, feature schema hash, model code git SHA, hyperparameters, training start/end times, and evaluation metrics.

- Reproducible pipelines

  - Build training pipelines as code (src/ml_models/trainers/) and orchestrate via CI/CD or pipeline runners (Airflow, Prefect, or Kubeflow). Pipelines should:
    1. Pull immutable datasets or dataset snapshot IDs.
    2. Compute features using the canonical offline feature pipeline.
    3. Train model with fixed random seed and deterministic settings where possible.
    4. Evaluate on holdout and backtest splits.
    5. Register model artifact with metadata.json and performance metrics in Model Registry.

- Model artifacts and registry
  - Store artifacts in an immutable registry (cloud object store + metadata DB or dedicated model registry). Metadata must include training data hash, feature schema hash, evaluation metrics, owner, and rollback instructions.

Justification: Tracking and immutable artifacts enable rollbacks, reproducibility, and accountable model lifecycle.

Open question: Which specific registry and orchestration platform will the organization adopt? This affects integration details and storage conventions.

---

## 4 Evaluation, validation, and fairness tests

- Evaluation slices and metrics

  - Use time-aware train/validation/test splits and rolling backtests to estimate production performance and stability.
  - Suggested metrics:
    - Demand: MAE, RMSE, MAPE (with caution for near-zero flows), calibration metrics for probabilistic forecasts.
    - WTP: AUC/ROC for purchase prediction, log-loss, calibration, and policy-driven revenue simulation (expected revenue under candidate pricing).
    - Anomaly: precision@k, recall, false alarm rate, time-to-detection.

- Business-level validation

  - Run offline policy simulators: apply candidate model predictions to historical periods and compute estimated revenue, conversion, and fairness metrics. Report uplift vs. baseline and downside risk.
  - Fairness tests: unit tests asserting configured fairness knobs (max_price_variance_by_segment) are respected in simulated outcomes. Add CI checks for regression in fairness-sensitive metrics.

- Robustness and stress tests
  - Test under feature drift scenarios, missing features, and delayed inputs. Ensure models degrade gracefully (confidence drops) and system falls back to conservative_mode where necessary.

Justification: Combining statistical and business-level evaluation ensures models not only fit data but also behave acceptably when used in pricing decisions.

Ambiguity: The mapping from model outputs to revenue impact requires product-specific conversion functions and operational parameters (price elasticity models) that must be defined per use case.

---

## 5 Deployment and serving

- Serving contracts

  - Production-serving component (src/ml_models/serving) must expose a predict API returning scores, confidence, model_version, and a small explainability summary when sampled. Predictions must be deterministic for the same inputs and model_version.
  - Include health, metadata, and metrics endpoints.

- Latency and scaling constraints

  - Classify models by required latency tier:
    - Low-latency: inference 95th percentile < 100 ms (for real-time price compute).
    - Batch/nearline: minutes to hours acceptable for periodic repricing.
  - Use batching, caching (feature-value or prediction cache), and asynchronous pre-scoring where appropriate.

- Canarying and rollout
  - Use staged rollouts: shadow mode → small-traffic canary → monitor revenue and fairness metrics → ramp. Use automated monitors and kill switches to revert on regressions.

Justification: Clear serving contracts and rollout practices reduce risk from model-induced regressions and ensure latency SLOs are observable and enforced.

Open question: Which orchestration for model serving (KServe, TorchServe, custom Flask/FastAPI) is preferred? This will determine containerization and autoscaling setup.

---

## 6 Monitoring, drift detection, and retraining

- Production monitoring

  - Track model-level metrics: inference latency, input feature distribution summaries, output distribution, model confidence, and prediction rate.
  - Track business-level metrics: revenue delta, conversion rate, acceptance rate, and fairness_violation_count.

- Drift detection and triggers

  - Implement automated checks: distributional drift (KS/JS for numeric features), feature missingness, label drift for retrainable labels. Set thresholds that trigger alerts and candidate retrains or human review.

- Retraining strategy
  - Define retraining cadence: scheduled (e.g., weekly) for high-frequency domains or event-triggered when drift exceeds threshold. Maintain a reproducible pipeline that can retrain on the latest snapshot and evaluate against historical backtests.

Justification: Continuous monitoring and automated retraining pipelines support model freshness and reduce degradation over time.

Ambiguity: Retrain frequency, retrain data window size, and acceptable drift thresholds are business-specific and depend on data velocity and cost constraints.

---

## 7 Reproducibility, governance, and compliance

- Immutable provenance

  - Every model must include provenance metadata: git SHA, training data snapshot ID/hash, feature schema hash, hyperparameters, and seed. Store these in metadata.json in the registry.

- Approval workflow for promotion

  - Define gates for model promotion: automated tests (unit + fairness + business-simulated uplift), code review, and approver sign-off. Promotion creates a release entry and activates the model for serving under a stable alias (e.g., demand-predictor:prod → model_version).

- Data retention and privacy
  - Training artifacts must respect data retention policies; any PII in training data must be handled according to privacy rules (pseudonymization, limited retention). Document consent provenance where customer data is used.

Justification: Governance ensures traceability and provides the ability to investigate regressions or compliance inquiries.

Open question: Who are approvers for model promotion, and what SLAs govern their responsibilities?

---

## 8 Practical examples and quick commands

- Example local training (developer machine)

```bash
# run inside repo root
python -m src.pricepulse.ml_models.trainers.demand_trainer \
  --config config/config.dev.yaml \
  --data-snapshot-id snap_2025_11_01 \
  --output-dir artifacts/demand/snap_2025_11_01
```

- Registering a model artifact (pseudo)

```bash
pricepulse-register-model \
  --artifact artifacts/demand/snap_2025_11_01/model.tar.gz \
  --metadata artifacts/demand/snap_2025_11_01/metadata.json
```

Justification: Provide reproducible CLI examples aligned with repo layout to accelerate developer onboarding.

Ambiguity: CLI names, flags, and registry APIs depend on chosen tooling and will be implemented in tandem with platform decisions.

---

## 9 Open questions and areas requiring decisions

- Model registry choice (MLflow vs custom vs cloud-managed) and integration details.
- Which features are allowed in WTP models (sensitive attributes, proxies) based on legal/regulatory review.
- Retrain cadence and acceptable latency for model updates.
- Sampling rate for full explainability artifacts and storage location for heavy explain outputs.
- Exact business loss functions for WTP (revenue maximization vs conversion uplift) and how those map to offline simulators.

These decisions should be captured as product and legal requirements before production rollout.

---

## 10 Recommended next steps

- Implement a minimal reproducible training pipeline in src/ml_models/trainers that produces versioned artifacts and metadata.
- Add experiment tracking (MLflow/W&B) and integrate with CI to enforce unit + fairness tests.
- Define and document model promotion gates and approvers in CONTRIBUTING.md and in ops runbooks.
- Build a small backtest harness that converts model outputs into simulated price proposals and computes revenue/fairness impact.

Justification: These steps provide a pragmatic path from experimentation to production while enforcing reproducibility and ethical guardrails.

---

This guide balances practical MLOps patterns with the specific needs of pricing models while surfacing the product and legal choices that cannot be resolved by engineering alone.
