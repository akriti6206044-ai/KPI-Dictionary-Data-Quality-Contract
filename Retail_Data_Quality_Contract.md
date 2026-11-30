# Retail Orders — Data Quality Contract

**Status:** Proposed contract; business owner approval required  
**Dataset:** `retail-orders-raw.csv` and accompanying data dictionary  
**Decision owner:** Head of Commerce / Sales Operations (proposed; confirm)  
**Operational data owner:** Source-system / data-pipeline owner (to be named)  
**KPI consumers:** Commerce, Sales Operations, Finance, Payments, Pricing  
**Expected cadence:** Daily refresh; daily monitoring

## 1. Purpose and scope
This contract establishes the minimum quality conditions for using retail order data in operational and commercial reporting. The source contains order identifier, order date, customer segment, city, product category, quantity, unit price, discount percentage, and payment status. The supplied starter sample has 12 rows and intentionally contains defects.

## 2. KPI conventions
- **Primary grain:** one distinct `order_id` per order. The source has no order-line identifier; do not treat repeated rows as separate order lines without confirmation.
- **Value calculation:** gross value = quantity × unit price; net value = gross value × (1 − discount_pct / 100).
- **Paid revenue:** sum net value for normalized `Paid` statuses only. `Pending`, `Failed`, and `Refunded` are not paid revenue; refunds should be reported separately.
- **Missing discount:** do not replace missing values with 0 unless the business owner approves and records the rationale.
- **Currency:** INR is a working assumption; confirm currency with the data owner.
- **Normalization:** trim whitespace and standardize categorical capitalization for testing/reporting while preserving raw source values.

## 3. Quality dimensions and thresholds

| Dimension | Check | Threshold / gate | Failure action |
|---|---|---|---|
| Completeness | Required fields populated: order_id, order_date, customer_segment, city, category, quantity, unit_price, payment_status | At least 98% per field; key/date/value fields should be 100% for published records | Quarantine affected records; owner reviews; annotate impacted KPI coverage |
| Uniqueness | `order_id` unique at order grain | 0 duplicate IDs in published order-level table | Block order-count and value KPIs; investigate/reconcile duplicate IDs |
| Validity | `order_date` parses and is >= 2025-01-01 and not in future | >= 99%; invalid records excluded pending correction | Quarantine invalid dates; escalate to source owner |
| Validity | `quantity` is numeric, whole number, and > 0 | 100% of published records | Exclude invalid records from units and monetary KPIs; repair upstream |
| Validity | `unit_price` numeric and >= 0 | 100% of published records | Exclude invalid records from monetary KPIs; repair upstream |
| Validity | `discount_pct` numeric and between 0 and 100 | >= 99%; missing value requires explicit approval | Net-value and discount KPIs held for unresolved records; no silent zero-fill |
| Validity | `payment_status` in Paid, Pending, Failed, Refunded after normalization | 100% | Hold payment KPIs; map or correct status with Payments owner |
| Consistency | `customer_segment` in Student, Fresher, Professional; category in Learning Kit, Course Access, Mentor Session | 100% after normalization | Map only with approved mapping; otherwise flag and escalate |
| Consistency | City is non-empty text | 100% for city-based reporting | Exclude from city breakdown; source owner correction |
| Freshness | Latest available order date no more than 2 days old (proxy) | <= 2 days | Mark dashboard stale; alert pipeline owner and data consumer |
| Reconciliation | Distinct orders and sums reconcile to approved source extract | Difference = 0 after documented duplicate resolution | Hold publication and reconcile |

## 4. Monitoring and escalation
1. Run the notebook on each daily load and retain the quality result and exception CSV.
2. **Severity 1 / publication blocker:** duplicate order IDs, invalid quantity/price, invalid payment status, or failed reconciliation. Stop affected KPI publication and notify the Data Owner and KPI owner immediately.
3. **Severity 2 / metric limitation:** missing/invalid discount, city, or segment/category values. Publish only unaffected metrics, clearly disclose exclusions, and raise a ticket to the relevant owner within one business day.
4. **Freshness failure:** label the dashboard “stale,” notify the pipeline owner, and provide an ETA; do not present the latest data as current.
5. A waiver must include approver, reason, affected fields/KPIs, expiration date, and a remediation ticket. Waivers do not alter raw data.

## 5. Responsibilities
- **Commerce Analytics Lead:** maintains KPI definitions, transformations, and report annotations.
- **Finance Owner:** approves Paid Revenue, AOV, and refund treatment.
- **Payments Owner:** owns payment-status mapping and failure-rate denominator.
- **Pricing Owner:** approves discount semantics and discount-rate reporting.
- **Source/Pipeline Owner:** corrects upstream defects and freshness incidents.
- **Decision Owner:** accepts the contract and any exceptions.

## 6. Known limitations in the supplied sample
- A duplicate `order_id` is present; order grain must be enforced.
- There is no line ID, customer ID, or ingestion timestamp.
- Date formats are mixed and at least one date is unparseable.
- Quantity includes a nonnumeric and a negative value.
- Discount includes a missing value and a value above 100.
- City is missing on a row.
- Payment and segment casing vary.
- Because the file is a small starter sample, observed failure rates should not be interpreted as production performance.

## 7. Proof artifacts
- `Retail_KPI_Dictionary.xlsx`: KPI definitions, source dictionary, and assumptions.
- `Retail_Data_Profile_Quality_Checks.ipynb`: executable profile and checks.
- Notebook outputs: `retail_quality_check_results.csv` and `retail_row_exceptions.csv`.
