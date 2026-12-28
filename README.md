# Medallion Data Warehouse Design

**Data engineering · CDC · Dimensional modeling · Business intelligence**

A reference architecture for transforming transactional events into reliable analytics in a fictional insurance domain. The design separates raw event capture, reusable business entities and consumption-ready analytical models.

> **Portfolio scope:** This is a conceptual, anonymized reference design, not a production deployment. All entities, identifiers, examples and amounts are illustrative. No employer schemas, source files, customer records, credentials or infrastructure details are included.

## Architecture overview

```mermaid
flowchart LR
    A[Transactional source] --> B[CDC and event stream]
    B --> C[Bronze: immutable events]
    C --> D[Silver: validated entities]
    D --> E[Gold: facts and dimensions]
    E --> F[Reporting marts and BI]
    C --> Q[Quarantine and replay]
    D --> Q
    M[Data quality and orchestration] -.-> C
    M -.-> D
    M -.-> E
```

| Layer | Responsibility | Row grain | Example approach |
|---|---|---|---|
| Bronze | Preserve a replayable source record | One captured change event | CDC, append-only landing |
| Silver | Standardize reusable business entities | Explicit business key or event key | Idempotent transformations and validation |
| Gold | Publish consistent analytical measures | Explicit fact or aggregate grain | Star schema, materialized reporting views |

## 1. Bronze — raw and replayable

The Bronze layer captures source events without imposing reporting definitions. Keep source metadata and change operations alongside the payload so downstream results can be reproduced.

| Dataset | Grain | Representative fields |
|---|---|---|
| bronze_policy_event | One policy change event | event_id, policy_key, operation, source_position, before_payload, after_payload, source_ts, ingested_at, schema_version |
| bronze_billing_event | One billing change event | event_id, billing_key, operation, source_position, payload, source_ts, ingested_at |
| bronze_claim_event | One claim change event | event_id, claim_key, operation, source_position, payload, source_ts, ingested_at |

**Design decisions**
- Initial snapshot followed by CDC; retain source offsets and schema versions for restart and replay.
- Append events; keep insert, update and delete semantics instead of overwriting history.
- Use stable event identities and source-specific ordering (not arrival timestamp alone). Handle retries and out-of-order delivery explicitly.
- Partition by ingestion date; quarantine invalid envelopes separately. Restrict raw access and apply an explicit retention policy.
- Monitor offset lag, ingestion freshness, duplicate event identities, parse failures and source-to-landed event counts.

## 2. Silver — standardized business model

Silver is organized around business entities and their relationships rather than dashboard-specific tables. Each dataset has a deliberate grain and a documented contract.

| Entity | Primary business key | Grain | Key relationships |
|---|---|---|---|
| silver_policy | policy_key | One current policy | product_key, customer_key |
| silver_policy_history | policy_key + version_no | One effective policy version | policy_key, valid_from, valid_to |
| silver_customer | customer_key | One pseudonymous customer | segment_code |
| silver_product | product_key | One product | product_category |
| silver_premium_movement | movement_key | One signed billing movement | policy_key, movement_date, signed_amount |
| silver_claim | claim_key | One claim | policy_key, reported_date, status |
| silver_claim_payment | payment_key | One claim payment | claim_key, payment_date, amount |

```mermaid
erDiagram
    SILVER_CUSTOMER ||--o{ SILVER_POLICY : holds
    SILVER_PRODUCT ||--o{ SILVER_POLICY : defines
    SILVER_POLICY ||--o{ SILVER_POLICY_HISTORY : versions
    SILVER_POLICY ||--o{ SILVER_PREMIUM_MOVEMENT : generates
    SILVER_POLICY ||--o{ SILVER_CLAIM : covers
    SILVER_CLAIM ||--o{ SILVER_CLAIM_PAYMENT : settles
```

**Transformation contract**
1. Parse and validate the event against a versioned schema; standardize timestamps, codes and fixed-precision monetary values.
2. Deduplicate by stable event identity. Use the source position to resolve the latest state of each entity; maintain version history where needed.
3. Handle deletes and corrections according to the entity contract; never silently drop financial reversals.
4. Check key uniqueness, required fields and relationships. Quarantine or flag records with unresolved reference keys; retry after late-arriving dimensions are available.
5. Publish a consistent batch/watermark only after reconciliation. Record row counts, rejected records and lineage for each run.

## 3. Gold — analytical data marts

Use conformed dimensions and atomic transaction facts as the analytical foundation. Add wide views or aggregates only where they simplify BI queries or improve measured performance.

| Model | Grain | Core measures or attributes |
|---|---|---|
| dim_date | One calendar day | date_key, day, month, year |
| dim_product | One product version | product_sk, category, valid_from, valid_to |
| dim_customer | One customer version | customer_sk, segment, valid_from, valid_to |
| fact_premium_movement | One premium movement | movement_key, date_key, product_sk, customer_sk, signed_amount |
| fact_claim_payment | One claim payment | payment_key, date_key, product_sk, customer_sk, paid_amount |
| mart_premium_daily | One date and product | net_written_premium, movement_count |
| mart_claims_paid_daily | One date and product | claim_payments, payment_count |

```mermaid
flowchart TB
    D[dim_date] --> P[fact_premium_movement]
    B[dim_product] --> P
    C[dim_customer] --> P
    D --> K[fact_claim_payment]
    B --> K
    C --> K
    P --> M[mart_premium_daily]
    K --> N[mart_claims_paid_daily]
```

**Grain and metric governance**
- Written premium is the signed sum of billing movements, including reversals. It is not necessarily earned premium or cash collected.
- Paid claims use payment date and are modeled independently of premium movements. Do not join atomic facts directly: aggregate each fact to a common grain first.
- For historical reporting, resolve dimension surrogate keys as of the fact's business date. Prevent overlapping effective intervals.
- Define every KPI's date basis, filters, currency and aggregation rules before publication. Refresh Gold from a verified Silver watermark.

### Worked synthetic example

| movement_key | policy_key | movement_type | signed_amount |
|---|---|---|---:|
| M001 | P001 | ISSUE | 120.00 |
| M002 | P001 | REVERSAL | -20.00 |

Expected net written premium for P001: **100.00 accounting units**. Two claims or multiple policy versions must not multiply these amounts. The source-to-Gold reconciliation for this fixture must return the same total at every relevant grain.

Illustrative aggregate (SQL; adapt syntax to the target engine):

```sql
SELECT date_key, product_sk,
       SUM(signed_amount) AS net_written_premium,
       COUNT(*) AS movement_count
FROM fact_premium_movement
GROUP BY date_key, product_sk;
```

## 4. Operational and quality design

| Gate | Expected result |
|---|---|
| Bronze replay | Reprocessing an identical event range produces the same Silver state |
| Silver key check | Zero duplicate business/event keys at the declared grain |
| Reference integrity | Unresolved keys are tracked; no unexplained orphans |
| History check | No overlapping effective intervals for a business key |
| Financial reconciliation | Signed amounts match approved source totals for the same scope |
| Gold fan-out check | Dimension joins do not increase atomic fact row counts |
| Freshness | Each mart reports its latest successful watermark and run time |

Orchestrate ingestion, validation, transformation and publication with dependency-aware jobs. Retain run identifiers, failure details and reconciliation evidence. Design incremental loads to be restartable; rebuild affected partitions from Bronze when necessary. Use least-privilege roles and keep raw personal identifiers outside the analytical serving layer.

## 5. Technology options

A potential implementation could use Debezium and Kafka for CDC, object storage with a table format for durable landing, dbt or SQL transformations for Silver and Gold, a columnar analytical database such as StarRocks for BI serving, and Airflow for orchestration. These are illustrative choices, not a claim about a deployed system. The logical model remains independent of specific tools.

## Status and next steps

- [x] Architecture, layer responsibilities and representative data model
- [x] Grain, lineage, metric definitions and quality gates
- [ ] Synthetic fixtures and executable transformation pipeline
- [ ] Automated tests and performance validation
- [ ] BI dashboard demonstration

**Author:** Sajjad Khosroabadi
