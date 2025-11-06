# API Reference

This document specifies the stable HTTP/REST and internal RPC interfaces for PricePulse. It focuses on the canonical DTOs, endpoint contracts, expected behavior, and operational signals required to integrate connectors, model servers, the pricing engine, and the audit/publishing layers.

---

## Authentication and Security

- **Auth method**: Bearer tokens using OAuth 2.0 or short-lived service tokens. Clients must present an Authorization header: `Authorization: Bearer <token>`.
- **Transport**: TLS required for all endpoints.
- **Scopes and roles**:
  - **ingest:write** for connectors that push raw events.
  - **model:predict** for model-serving calls.
  - **pricing:execute** for services that request price computations.
  - **audit:write** for services that append to the audit log.
  - **admin:config** for config and policy changes.
- **Secrets**: No API keys or secrets in repo. Use environment-backed secret stores recommended by deployment guides.
- **Rate limiting**: Per-client limits configurable via config.yaml. Clients should honor 429 responses and backoff.

---

## Core DTOs

All DTOs are strongly typed and carry a version field. Use JSON for payloads and ISO 8601 for timestamps. Each DTO includes a top-level `schema_version` and `request_id`.

- **FeatureVector**

  - **Fields**: `schema_version`, `request_id`, `entity_id`, `features`, `timestamp`.
  - **Notes**: `features` is a flat map of string keys to numeric/string values.

- **PriceProposal**

  - **Fields**: `schema_version`, `request_id`, `entity_id`, `base_price`, `proposed_price`, `currency`, `policy_id`, `model_version`, `confidence`, `reason_codes`, `timestamp`.
  - **Notes**: `reason_codes` is a list of short strings describing applied rules.

- **ModelPrediction**

  - **Fields**: `schema_version`, `request_id`, `model_version`, `scores`, `confidence`, `explainability_summary`, `timestamp`.
  - **Notes**: `scores` is a map for multi-output models. `explainability_summary` is optional and may be sampling-enabled.

- **AuditRecord**

  - **Fields**: `schema_version`, `request_id`, `entity_id`, `inputs_hash`, `model_version`, `policy_id`, `final_price`, `decision_path`, `flags`, `timestamp`.
  - **Notes**: Sensitive fields must be hashed or tokenized before persisting.

- **ConnectorEvent**
  - **Fields**: `schema_version`, `request_id`, `source`, `payload`, `received_at`.
  - **Notes**: Normalized canonical form produced by connectors after schema validation.

---

## REST Endpoints

Base path for the service is `/api/v1/pricepulse`. All endpoints return JSON. Successful responses use 2xx codes and include `request_id` echoed back.

### Data Ingestion

- POST /ingest/event

  - **Purpose**: Accept a canonical ConnectorEvent from connectors or ingestion adapters.
  - **Body**: ConnectorEvent.
  - **Behavior**: Validates schema, enqueues or persists raw event, returns `202 Accepted` with `request_id`.
  - **Idempotency**: Clients should include `request_id` to enable deduplication.

- POST /ingest/batch
  - **Purpose**: Bulk ingest multiple ConnectorEvent objects.
  - **Body**: array of ConnectorEvent.
  - **Behavior**: Partial success allowed. Response includes per-item status.

### Model Serving

- POST /models/{model_name}/predict

  - **Purpose**: Get ModelPrediction for a FeatureVector.
  - **Body**: FeatureVector.
  - **Query params**: `explain=true|false` to request additional explainability when supported.
  - **Response**: ModelPrediction.
  - **SLAs**: Servers should return within configured inference latency or return 503 for overload.

- GET /models/{model_name}/metadata
  - **Purpose**: Retrieve model_version, training metadata, and performance metrics.

### Pricing Engine

- POST /pricing/compute

  - **Purpose**: Produce a PriceProposal given features or a ModelPrediction.
  - **Body**: FeatureVector or ModelPrediction with `input_type` indicating which was passed.
  - **Response**: PriceProposal.
  - **Behavior**: Engine must validate constraints from ethics layer before returning final proposal. Engine returns `412 Precondition Failed` if constraints block the proposal and includes `reason_codes`.

- POST /pricing/dryrun
  - **Purpose**: Evaluate policies without publishing or writing audit records.
  - **Body**: same as /pricing/compute.
  - **Response**: PriceProposal with `dryrun=true`.

### Ethics and Audit

- POST /audit/record

  - **Purpose**: Append an AuditRecord. Only audit writer role should call.
  - **Body**: AuditRecord.
  - **Behavior**: Append-only semantics. Returns `201 Created` and `record_id`.

- GET /ethics/constraints

  - **Purpose**: Read the currently enforced constraints and knobs (e.g., max_variance_by_segment).
  - **Response**: JSON config.

- POST /ethics/validate
  - **Purpose**: Validate a proposed PriceProposal against current constraints.
  - **Body**: PriceProposal.
  - **Response**: `{allowed: true|false, violations: [...]}`.

### Publisher and Admin

- POST /publisher/publish

  - **Purpose**: Publish a PriceProposal to an external sink (catalog, API).
  - **Body**: PriceProposal.
  - **Behavior**: Publisher handles retries, rate limits, and returns final publish status.

- GET /admin/config
  - **Purpose**: Retrieve runtime config with fields filtered by caller role.
  - **Security**: Only `admin:config` scoped tokens allowed.

---

## Error Handling and Observability

- **Error format**

  - Standard error response: `{ "request_id", "code", "message", "details" }`.
  - **Common HTTP codes**
    - 200/201/202 success variants.
    - 400 Bad Request for schema validation errors with field-level details.
    - 401 Unauthorized for missing/invalid tokens.
    - 403 Forbidden for insufficient scope.
    - 404 Not Found when resource missing.
    - 412 Precondition Failed when ethics constraints block a decision.
    - 429 Too Many Requests when rate limit hit with `Retry-After`.
    - 503 Service Unavailable for overloaded model servers or publisher backends.

- **Tracing and metrics**

  - Each endpoint must accept `X-Trace-Id` and propagate it to downstream systems.
  - Emit the following metrics:
    - **price_proposals_total** labeled by `policy_id`, `region`.
    - **model_inference_latency_ms** labeled by `model_name`.
    - **publish_failure_rate** labeled by `sink`.
    - **ethics_violation_count** labeled by `constraint_id`.

- **Logging**
  - Structured JSON logs with `request_id`, `timestamp`, `span_id`, `component`, and `level`.
  - Sensitive values redacted or hashed.

---

## Examples

- Predict then price example (pseudo-HTTP)

```http
POST /api/v1/pricepulse/models/demand_predictor/predict
Authorization: Bearer <token>

{ "schema_version": "1", "request_id": "req-123", "entity_id": "sku-7", "features": { "hour": 14, "stock": 12 }, "timestamp": "2025-11-05T23:44:00Z" }
```

Response returns ModelPrediction which you pass to:

```http
POST /api/v1/pricepulse/pricing/compute
Authorization: Bearer <token>

{ "schema_version":"1", "request_id":"req-123", "input_type":"model_prediction", "model_version":"v1.2.3", "scores":{...} }
```

---

## Justification and Design Decisions

- **REST-first, lightweight RPC compatibility** chosen for broad interoperability with connectors and model servers. JSON payloads and strongly typed DTOs provide clear contracts and easy debugging.
- **Separated endpoints for predict, compute, dryrun, and publish** to enforce single-responsibility and enable safe staged deployments and canary testing.
- **Explicit ethics endpoints** decouple constraint evaluation from pricing code and let external auditors and dashboards retrieve rules.
- **Schema versioning and request_id** everywhere enable safe evolution of DTOs, idempotency, and straightforward tracing across services.
- **Dry-run route** supports experimentation, testing, and policy verification without side effects.

---

## Open Questions and Ambiguities

- **Transport alternatives**: Should some high-throughput, low-latency paths use gRPC or binary protocols rather than HTTP JSON? Decision depends on deployment environments and latency needs.
- **Explainability payload size**: How often should `explainability_summary` be returned inline versus via a sampled async store to avoid latency spikes?
- **Audit write latency**: Is synchronous auditing required before publishing a price, or can audit writes be eventual? Product and compliance teams must choose.
- **Backpressure semantics for ingestion**: What exact guarantees does the ingest API provide for ordering and at-least-once vs exactly-once delivery? Implementation tradeoffs must be chosen and documented.
- **Multi-tenant considerations**: How are tenant boundaries enforced in API paths and data visibility? Additional headers or tenant-scoped tokens may be required.
- **Rate limits and SLA tiers**: The config supports per-client rate limits, but policy for tiering and enforcement is product-specific.

---
