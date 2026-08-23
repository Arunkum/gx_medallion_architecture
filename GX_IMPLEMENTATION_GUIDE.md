# Great Expectations Implementation Guide
## Multi-Tenant Medallion Architecture (Bronze → Silver → Gold)

---

## 📋 Overview

This guide implements **Great Expectations (GX)** for comprehensive data quality validation across your medallion architecture. Rather than simple if/then validation rules, GX provides:

- **Reusable expectation suites** that document data contracts
- **Centralized validation results** in a control table for monitoring
- **Deep insights** into data quality metrics at each layer
- **Audit trail** of all validation runs for compliance

### What's New?

| File | Purpose |
|------|---------|
| `00_gx_setup.ipynb` | Initialize GX, create control tables, define expectation suites |
| `01_gx_bronze_ingestion.ipynb` | Ingest raw data + run bronze-layer validations |
| `02_gx_silver_validation.ipynb` | Clean/cast + run silver-layer validations |
| `03_gx_gold_admissions.ipynb` | Create gold admissions table + run business logic validations |
| `04_gx_gold_summary.ipynb` | Create PHI-free summary + validate aggregations |
| `05_gold_governance_masking.ipynb` | Apply masking & RLS (unchanged) |

---

## 🏗️ Architecture: GX Validation Layers

```
┌─────────────────────────────────────────────────────────────────┐
│                     BRONZE LAYER (Raw)                          │
│  ✓ Tenant ID not null (security critical)                       │
│  ✓ Key columns present (patient_id, admit_date)                 │
│  ✓ Row count >= 1                                               │
│  ✓ Tenant ID length validation                                  │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                     SILVER LAYER (Clean)                        │
│  ✓ All bronze checks PLUS:                                      │
│  ✓ Data types correct (gender, admit_date as DATE)              │
│  ✓ Gender ∈ {M, F, O, U}                                        │
│  ✓ Date format yyyy-MM-dd                                       │
│  ✓ discharge_date NOT before admit_date                         │
│  ✓ Split: valid → silver.admissions_valid                       │
│  ✓         invalid → silver.admissions_quarantine               │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                     GOLD LAYER (Published)                      │
│                                                                  │
│  GOLD.ADMISSIONS (row-level, PHI unmasked)                      │
│  ✓ admission_id (SHA256) not null                               │
│  ✓ admission_id is 64 char (hex)                                │
│  ✓ admission_id has high cardinality (unique)                   │
│  ✓ PHI columns present (patient_id, patient_name, DOB)          │
│                                                                  │
│  GOLD.ADMISSIONS_SUMMARY (PHI-free, aggregated)                 │
│  ✓ Aggregation integrity (admission_count > 0)                  │
│  ✓ LOS calculations valid (avg_length_of_stay >= 0)             │
│  ✓ No nulls in group-by columns (tenant_id, department)         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

### Step 1: Initialize Great Expectations
```bash
# Run this notebook first to set up the GX context and control tables
jupyter notebook 00_gx_setup.ipynb
```

**What it does:**
- Creates `/tmp/gx_data_context` (in-memory GX configuration)
- Creates `control.gx_validation_results` table to log all validations
- Defines expectation suites for each layer (bronze, silver, gold)

### Step 2: Run the Pipeline

Execute notebooks **in order**:

```bash
1. 01_gx_bronze_ingestion.ipynb        # Ingest + bronze validation
2. 02_gx_silver_validation.ipynb       # Cleanse + silver validation
3. 03_gx_gold_admissions.ipynb         # Gold admissions + validation
4. 04_gx_gold_summary.ipynb            # Gold summary + validation
5. 05_gold_governance_masking.ipynb    # Masking & RLS (from original)
```

### Step 3: Query Validation Results

```sql
-- View all validation results
SELECT * FROM healthcare_dev.control.gx_validation_results;

-- Check validation success rate by layer
SELECT 
    layer,
    SUM(CASE WHEN passed THEN 1 ELSE 0 END) as passed_expectations,
    COUNT(*) as total_expectations,
    ROUND(100.0 * SUM(CASE WHEN passed THEN 1 ELSE 0 END) / COUNT(*), 1) as success_percent
FROM healthcare_dev.control.gx_validation_results
GROUP BY layer;

-- Find failed validations
SELECT 
    run_id,
    validation_timestamp,
    table_name,
    expectation_name,
    result_type
FROM healthcare_dev.control.gx_validation_results
WHERE passed = false
ORDER BY validation_timestamp DESC;
```

---

## 📊 Expectation Suites by Layer

### Bronze Layer: `bronze_admissions_raw_suite`

**Purpose:** Baseline validation on raw ingestion.  
**Key Checks:**
- `expect_table_row_count_to_be_between` — At least 1 row ingested
- `expect_table_columns_to_match_set` — All 11 columns present
- `expect_column_values_to_not_be_null` — tenant_id, patient_id, admit_date not null
- `expect_column_value_lengths_to_be_between` — tenant_id ≤ 50 chars

**Why not stricter?**  
Data is raw CSV. We don't validate types or date logic yet; we just ensure structural integrity and the critical `tenant_id` tag is present (security).

---

### Silver Layer: `silver_admissions_valid_suite`

**Purpose:** Strict validation after type-casting and cleansing.  
**Key Checks:**
- All bronze checks (inherited)
- `expect_column_values_to_be_in_set` — gender ∈ {M, F, O, U}
- `expect_column_values_to_match_regex` — admit_date matches yyyy-MM-dd
- Type validation — all date columns successfully parsed to DATE type

**Failure Handling:**  
Records that fail any check are split into `silver.admissions_quarantine` for later analysis.

---

### Gold Layer: `gold_admissions_suite`

**Purpose:** Business logic validation on published row-level table.  
**Key Checks:**
- `expect_column_values_to_not_be_null` — admission_id is the source of truth
- `expect_column_value_lengths_to_be_between` — admission_id is exactly 64 chars (SHA256 hex)
- Implicit uniqueness — high cardinality of admission_id
- PHI columns present — ensures no accidental redaction before governance step

**Gold Summary Suite: `gold_admissions_summary_suite`**
- Row count > 0 (at least one tenant×department combo)
- admission_count > 0 (can't aggregate zero admissions)
- avg_length_of_stay >= 0 (non-negative)
- No nulls in grouping columns (tenant_id, department)

---

## 🔧 How GX Expectations Work

Each expectation is a **data contract** defined as JSON:

```python
{
    "expectation_type": "expect_column_values_to_be_in_set",
    "kwargs": {
        "column": "gender",
        "value_set": ["M", "F", "O", "U"]
    }
}
```

When executed:
1. GX evaluates the expectation against the data
2. Returns `{"success": true/false, "result": {...}}`
3. Results are logged to `control.gx_validation_results`
4. You can set rules: *if validation fails, stop pipeline* or *quarantine and alert*

---

## 📈 Monitoring & Alerting

### Query 1: Daily Validation Health

```sql
SELECT 
    DATE(validation_timestamp) as validation_date,
    layer,
    expectation_suite_name,
    COUNT(*) as total_checks,
    SUM(CASE WHEN passed THEN 1 ELSE 0 END) as passed_checks,
    ROUND(100.0 * SUM(CASE WHEN passed THEN 1 ELSE 0 END) / COUNT(*), 1) as success_pct
FROM healthcare_dev.control.gx_validation_results
WHERE validation_timestamp >= CURRENT_DATE - INTERVAL 7 DAY
GROUP BY validation_date, layer, expectation_suite_name
ORDER BY validation_date DESC, layer;
```

### Query 2: Failed Expectations Last Run

```sql
SELECT 
    run_id,
    table_name,
    expectation_name,
    result_details
FROM healthcare_dev.control.gx_validation_results
WHERE passed = false
  AND run_id = (SELECT MAX(run_id) FROM healthcare_dev.control.gx_validation_results)
ORDER BY table_name, expectation_name;
```

### Query 3: Expectation Trend (Quarantine Rate)

```sql
SELECT 
    DATE(validation_timestamp) as run_date,
    'silver_quarantine_rate' as metric,
    ROUND(100.0 * 
        (SELECT COUNT(*) FROM healthcare_dev.silver.admissions_quarantine) /
        (SELECT COUNT(*) FROM healthcare_dev.silver.admissions_valid + 
         SELECT COUNT(*) FROM healthcare_dev.silver.admissions_quarantine)
    , 2) as pct
FROM healthcare_dev.control.gx_validation_results
WHERE layer = 'silver'
  AND expectation_name = 'expect_table_row_count_to_be_between'
GROUP BY run_date
ORDER BY run_date DESC;
```

---

## 🛠️ Common Customizations

### Add a Custom Expectation

To add a new check (e.g., *phone numbers must match a regex*):

```python
new_expectation = {
    "expectation_type": "expect_column_values_to_match_regex",
    "kwargs": {
        "column": "contact_phone",
        "regex": r"^\+?1?\d{9,15}$"
    }
}

silver_suite.add_expectation(
    ExpectationConfiguration(**new_expectation)
)
```

### Add Severity Levels

Extend the control table to track which failures are *warnings* vs *critical stops*:

```sql
ALTER TABLE healthcare_dev.control.gx_validation_results
ADD COLUMN severity STRING,  -- 'critical', 'warning', 'info'
ADD COLUMN should_stop_pipeline BOOLEAN;
```

Then in your notebook:

```python
if validation_result.success:
    print("✅ All expectations passed. Proceeding...")
else:
    # Check if any CRITICAL failures
    critical_failures = [r for r in validation_result.results 
                         if not r.success and r.expectation_config.meta.get('severity') == 'critical']
    if critical_failures:
        raise Exception(f"🛑 Critical validation failures: {critical_failures}")
    else:
        print("⚠️  Warning-level failures only. Proceeding with caution...")
```

### Row Sampling (For Large Tables)

By default, GX validates **all rows**. For large datasets, sample first:

```python
# Sample 10% of rows for faster validation
sample_df = spark.table(table_name).sample(fraction=0.1, seed=42)

validator = data_context.get_validator(batch_data=sample_df)
validation_result = validator.validate(...)
```

---

## 🔐 Security & Governance

### Validation Audit Trail

The `control.gx_validation_results` table is itself a sensitive audit log. Protect it:

```sql
-- Only data-gov team can query validation results
ALTER TABLE healthcare_dev.control.gx_validation_results
GRANT SELECT ON TABLE healthcare_dev.control.gx_validation_results 
TO `data_governance_team`;
```

### Masking Applied **After** Gold Write

Recall: masking is applied in `05_gold_governance_masking`, **not** in the gold write step. So GX validates that PHI columns exist and are not null—masking is governance, not data pipeline.

```
✅ gold.admissions contains REAL patient_id, patient_name, DOB
   (written unmasked, for internal/authorized users)

✅ governance.mask_string() and governance.mask_date()
   applied at query time (users without PHI clearance see REDACTED)

✅ governance.tenant_row_filter()
   applied at query time (row-level security by tenant)
```

---

## 🐛 Troubleshooting

### Issue: "No module named 'great_expectations'"

**Solution:**
```python
%pip install great-expectations==0.17.12
```

### Issue: "RuntimeBatchRequest not found"

GX versions vary. Ensure you're using 0.17.x:

```python
import great_expectations as gx
print(gx.__version__)  # Should be 0.17.12
```

### Issue: Validation Results Not Logging

Ensure the control table exists and has correct schema:

```sql
DESCRIBE TABLE healthcare_dev.control.gx_validation_results;
```

Check that `datetime` is being serialized as string:

```python
"result_details": json.dumps(result)  # Convert dict → JSON string
```

### Issue: "Spark table not found"

Verify the full table name includes catalog and schema:

```python
# ❌ Wrong
spark.table("admissions_raw")

# ✅ Correct
spark.table("healthcare_dev.bronze.admissions_raw")
```

---

## 📚 Further Reading

- **Great Expectations Docs:** https://docs.greatexpectations.io/
- **Expectation Gallery:** https://greatexpectations.io/expectations/
- **Databricks Integration:** https://docs.databricks.com/en/notebooks/index.html

---

## 🎯 Summary: Best Practices

1. **Start loose, tighten over time**  
   Bronze layer has minimal checks. As data flows through layers, expectations become stricter.

2. **Separate validation from transformation**  
   GX validates; separate SQL/Spark logic transforms and quarantines.

3. **Log everything**  
   The `control.gx_validation_results` table is your audit trail. Query it regularly.

4. **Use expectations as contracts**  
   Document what each layer *should* look like in the expectation suite, not just in comments.

5. **Alert on critical failures**  
   If tenant_id is ever null at bronze, stop the pipeline—don't let bad multi-tenant data propagate.

6. **Tier expectations by severity**  
   Not all failures should be fatal. Some are warnings; some halt the pipeline.

---

## 📋 Checklist: Implementing GX in Your Pipeline

- [ ] Run `00_gx_setup.ipynb` to initialize
- [ ] Run `01_gx_bronze_ingestion.ipynb`
- [ ] Query `control.gx_validation_results` to verify logging
- [ ] Run `02_gx_silver_validation.ipynb`
- [ ] Check quarantine table for invalid records
- [ ] Run `03_gx_gold_admissions.ipynb` and `04_gx_gold_summary.ipynb`
- [ ] Run `05_gold_governance_masking.ipynb` (unchanged)
- [ ] Set up a daily job to query validation health
- [ ] Add alerts for critical failures (e.g., tenant_id nulls)
- [ ] Document any custom expectations in your runbooks

---

**Questions?** Refer to each notebook's markdown cells for step-by-step explanations.
