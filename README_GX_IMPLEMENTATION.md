# Great Expectations Implementation for Medallion Architecture

> **Transform your simple validation rules into enterprise-grade data quality monitoring with Great Expectations**

This package contains a complete implementation of Great Expectations (GX) for your multi-tenant, medallion-architecture healthcare pipeline. Instead of ad-hoc validation logic scattered across notebooks, you now have centralized, auditable, reusable data quality contracts.

---

## 📦 What's Included

### Notebooks (Execute in Order)

| File | Purpose | Duration |
|------|---------|----------|
| `00_gx_setup.ipynb` | Initialize GX context, create control tables, define expectation suites | ~2 min |
| `01_gx_bronze_ingestion.ipynb` | Ingest raw CSV data + run bronze-layer validations | ~1 min |
| `02_gx_silver_validation.ipynb` | Cleanse & type-cast + run silver-layer validations (includes quarantine) | ~1 min |
| `03_gx_gold_admissions.ipynb` | Create row-level gold table + run business logic validations | ~1 min |
| `04_gx_gold_summary.ipynb` | Create aggregated, PHI-free gold table + validate aggregations | ~1 min |
| `05_gold_governance_masking.ipynb` | Apply column-level masking & row-level security (unchanged from original) | ~1 min |

### Documentation

| File | Purpose |
|------|---------|
| `GX_IMPLEMENTATION_GUIDE.md` | Comprehensive guide with architecture diagrams, monitoring queries, best practices |
| `GX_QUICK_REFERENCE.md` | One-page cheat sheet with common queries, debugging, and expectation types |
| `README_GX_IMPLEMENTATION.md` | This file |

---

## 🎯 Why Great Expectations?

### Before (Simple Validation)
```python
# Scattered, hard to reuse, no audit trail
if col("tenant_id").isNull():
    status = "INVALID"
if not col("gender").isin(["M", "F", "O", "U"]):
    status = "INVALID"
# ... repeated across notebooks
```

### After (Great Expectations)
```python
# Centralized, reusable, fully audited
expectations_suite = {
    "bronze": [column_not_null("tenant_id"), ...],
    "silver": [column_in_set("gender", ["M", "F", "O", "U"]), ...],
    "gold": [column_unique_count("admission_id"), ...]
}

validation_result = validator.validate(expectation_suite)
# Results logged to control.gx_validation_results
```

### Benefits

✅ **Audit Trail** — Every validation result logged with timestamp and run ID  
✅ **Reusability** — Define expectations once, use everywhere  
✅ **Monitoring** — Query validation health across all layers, build dashboards  
✅ **Scalability** — Add new expectations without touching transformation code  
✅ **Compliance** — Prove data quality to auditors with timestamped evidence  

---

## 🚀 Quick Start (5 Minutes)

### 1. Upload to Databricks

```bash
# Copy all .ipynb files to your Databricks workspace
# Recommended location: /Workspace/healthcare_dev/medallion_gx/
```

### 2. Run Setup

Open `00_gx_setup.ipynb` and run all cells. This creates:
- GX data context at `/tmp/gx_data_context`
- Control table: `healthcare_dev.control.gx_validation_results`
- Expectation suite definitions for all layers

### 3. Run the Pipeline

Execute notebooks in order (1 → 5):

```
Run 01_gx_bronze_ingestion.ipynb
  ↓
Run 02_gx_silver_validation.ipynb
  ↓
Run 03_gx_gold_admissions.ipynb
  ↓
Run 04_gx_gold_summary.ipynb
  ↓
Run 05_gold_governance_masking.ipynb
```

### 4. Check Results

```sql
SELECT * FROM healthcare_dev.control.gx_validation_results;
```

---

## 📊 Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                    BRONZE LAYER (Raw CSV)                        │
│                                                                   │
│  ✓ Tenant ID not null         [CRITICAL]                         │
│  ✓ Key columns present         [SECURITY]                        │
│  ✓ Row count >= 1              [DATA]                            │
│  └→ Expectations logged to control.gx_validation_results          │
└────────────────────────────────┬─────────────────────────────────┘
                                 │
                                 ▼
┌──────────────────────────────────────────────────────────────────┐
│                   SILVER LAYER (Clean)                           │
│                                                                   │
│  ✓ All bronze checks PLUS:                                       │
│  ✓ Data types correct                                            │
│  ✓ Gender ∈ {M, F, O, U}                                         │
│  ✓ Date format valid                                             │
│  ✓ No date ordering issues                                       │
│  ├→ VALID records → silver.admissions_valid                      │
│  ├→ INVALID records → silver.admissions_quarantine               │
│  └→ Expectations logged to control.gx_validation_results         │
└────────────────────────────────┬─────────────────────────────────┘
                                 │
                                 ▼
┌──────────────────────────────────────────────────────────────────┐
│                    GOLD LAYER (Published)                        │
│                                                                   │
│  GOLD.ADMISSIONS (Row-level, PHI unmasked)                       │
│  ✓ admission_id not null & unique (SHA256)                       │
│  ✓ admission_id length = 64                                      │
│  ✓ PHI columns present                                           │
│                                                                   │
│  GOLD.ADMISSIONS_SUMMARY (PHI-free aggregation)                  │
│  ✓ admission_count > 0                                           │
│  ✓ avg_length_of_stay >= 0                                       │
│  ✓ No nulls in grouping columns                                  │
│  └→ Expectations logged to control.gx_validation_results         │
└──────────────────────────────────────────────────────────────────┘
```

---

## 📝 Control Table: `gx_validation_results`

Every validation run logs results here:

```sql
-- Schema
CREATE TABLE healthcare_dev.control.gx_validation_results (
    run_id STRING,                      -- UUID for this run
    validation_timestamp TIMESTAMP,     -- When validation ran
    table_name STRING,                  -- admissions_raw, admissions_valid, etc.
    layer STRING,                       -- bronze, silver, gold
    expectation_suite_name STRING,      -- bronze_admissions_raw_suite, etc.
    expectation_name STRING,            -- expect_column_values_to_not_be_null, etc.
    passed BOOLEAN,                     -- true = expectation met, false = failed
    result_type STRING,                 -- 'passed', 'failed', 'skipped'
    element_count LONG,                 -- Total rows evaluated
    success_count LONG,                 -- Rows matching expectation
    unexpected_count LONG,              -- Rows NOT matching expectation
    success_percent DOUBLE,             -- % rows passing
    result_details STRING               -- Full result as JSON
);
```

### Example Query: Latest Run Status

```sql
SELECT 
    layer,
    expectation_name,
    passed,
    unexpected_count
FROM healthcare_dev.control.gx_validation_results
WHERE run_id = (SELECT MAX(run_id) FROM healthcare_dev.control.gx_validation_results)
ORDER BY layer, expectation_name;
```

---

## 🔍 Key Expectations by Layer

### Bronze Layer
- `expect_table_row_count_to_be_between` — Row count >= 1
- `expect_table_columns_to_match_set` — All 11 columns present
- `expect_column_values_to_not_be_null` — tenant_id, patient_id, admit_date not null
- `expect_column_value_lengths_to_be_between` — tenant_id <= 50 chars

### Silver Layer
- All bronze checks (inherited)
- `expect_column_values_to_be_in_set` — gender ∈ {M, F, O, U}
- `expect_column_values_to_match_regex` — admit_date matches yyyy-MM-dd
- Implicit type checks (DATE columns successfully parsed)

### Gold Admissions Layer
- `expect_column_values_to_not_be_null` — admission_id not null
- `expect_column_value_lengths_to_be_between` — admission_id is exactly 64 chars
- Implicit uniqueness — admission_id has high cardinality

### Gold Summary Layer
- `expect_table_row_count_to_be_between` — At least one tenant×department combo
- `expect_column_values_to_be_between` — admission_count >= 1, avg_LOS >= 0
- `expect_column_values_to_not_be_null` — No nulls in tenant_id, department

---

## 🛠️ Customization

### Add a New Expectation

```python
# In any notebook, after creating the expectation suite:
from great_expectations.core.expectation_configuration import ExpectationConfiguration

new_expectation = ExpectationConfiguration(
    expectation_type="expect_column_values_to_match_regex",
    kwargs={
        "column": "gender",
        "regex": r"^[MFOUmfou]$"
    }
)

your_suite.add_expectation(new_expectation)
```

### Stop Pipeline on Critical Failure

```python
if not validation_result.success:
    # Check for critical failures
    critical = [r for r in validation_result.results 
                if not r.success and "tenant_id" in str(r.expectation_config)]
    
    if critical:
        raise Exception("🛑 Critical: tenant_id validation failed. Stopping pipeline.")
    else:
        print("⚠️  Warning: Non-critical validation failures.")
```

### Change Catalog Name

Every notebook has:
```python
dbutils.widgets.text("catalog", "healthcare_dev", "Catalog")
catalog = dbutils.widgets.get("catalog")
```

If your catalog is different, either:
1. Change the default: `"healthcare_dev"` → `"your_catalog"`
2. Or pass it at runtime via the widget

---

## 📈 Monitoring & Alerting

### Query 1: Daily Validation Trend

```sql
SELECT 
    DATE(validation_timestamp) as run_date,
    layer,
    ROUND(100.0 * 
        SUM(CASE WHEN passed THEN 1 ELSE 0 END) / COUNT(*), 1) as success_pct
FROM healthcare_dev.control.gx_validation_results
WHERE validation_timestamp >= CURRENT_DATE - INTERVAL 30 DAY
GROUP BY run_date, layer
ORDER BY run_date DESC, layer;
```

### Query 2: Find All Failures

```sql
SELECT 
    run_id,
    validation_timestamp,
    layer,
    table_name,
    expectation_name,
    unexpected_count
FROM healthcare_dev.control.gx_validation_results
WHERE passed = false
ORDER BY validation_timestamp DESC
LIMIT 50;
```

### Query 3: Quarantine Rate (Silver)

```sql
SELECT 
    (SELECT COUNT(*) FROM healthcare_dev.silver.admissions_quarantine) as quarantined,
    (SELECT COUNT(*) FROM healthcare_dev.silver.admissions_valid) as valid,
    ROUND(100.0 * 
        (SELECT COUNT(*) FROM healthcare_dev.silver.admissions_quarantine) /
        ((SELECT COUNT(*) FROM healthcare_dev.silver.admissions_quarantine) +
         (SELECT COUNT(*) FROM healthcare_dev.silver.admissions_valid))
    , 1) as quarantine_pct;
```

---

## 🐛 Troubleshooting

### "ModuleNotFoundError: No module named 'great_expectations'"

```python
%pip install great-expectations==0.17.12
# Then restart kernel
```

### "Table not found" Error

```python
# WRONG:
spark.table("admissions_raw")

# CORRECT:
spark.table("healthcare_dev.bronze.admissions_raw")
```

### Validation Results Not Appearing

```sql
-- Check table exists:
DESCRIBE TABLE healthcare_dev.control.gx_validation_results;

-- Check for recent results:
SELECT COUNT(*) FROM healthcare_dev.control.gx_validation_results;

-- Check latest run:
SELECT DISTINCT run_id FROM healthcare_dev.control.gx_validation_results 
ORDER BY run_id DESC LIMIT 1;
```

### GX Context Error: "No such file or directory"

This is normal on Databricks (ephemeral filesystem). The code handles it by using in-memory context. If you see this:

```python
from great_expectations.data_context import DataContext
from great_expectations.data_context.types.base import DataContextConfig

data_context = DataContext(
    config=DataContextConfig(
        store_backend_defaults={
            "root_directory": "/tmp/gx_data_context"
        }
    )
)
```

---

## 📚 Next Steps

1. **Upload all notebooks** to your Databricks workspace
2. **Run `00_gx_setup.ipynb`** to initialize
3. **Run notebooks 01–05** in order, daily or on-demand
4. **Set up a job** to run the pipeline on a schedule
5. **Query `control.gx_validation_results`** weekly to monitor health
6. **Add dashboard** in Tableau/PowerBI showing validation trends
7. **Document** any custom expectations you add

---

## 📖 Reference Files

- **GX_IMPLEMENTATION_GUIDE.md** — Full guide with architecture, queries, best practices
- **GX_QUICK_REFERENCE.md** — One-page cheat sheet with common patterns
- **Notebooks** — Runnable code with detailed markdown explanations

---

## 🎓 Key Concepts

| Term | Meaning |
|------|---------|
| **Expectation** | A single data quality check (e.g., "gender must be in {M, F, O, U}") |
| **Expectation Suite** | A collection of related expectations (e.g., all silver-layer checks) |
| **Validator** | The engine that runs expectations against data |
| **Batch** | A slice of data to validate (e.g., a table, a query result) |
| **Run ID** | A UUID that groups all expectations in a single run |
| **Result** | The outcome of running an expectation (passed, failed, skipped) |

---

## 💡 Pro Tips

1. **Use run IDs to correlate results**
   ```sql
   WHERE run_id = '...'  -- All expectations from this run
   ```

2. **Track quarantine trends**
   - High quarantine rate = investigate upstream data quality
   - Use trend analysis to spot anomalies

3. **Build your own dashboard**
   - Connect Tableau/PowerBI to `control.gx_validation_results`
   - Show success % by layer over time
   - Alert when success % drops below threshold

4. **Version your expectations**
   - Add `expectation_suite_name` with version: `bronze_v1`, `bronze_v2`, etc.
   - Track changes in schema over time

5. **Integrate with your alerting**
   ```python
   if not validation_result.success:
       send_slack_message(f"🚨 Validation failed in {layer} layer")
   ```

---

## ✅ Validation Checklist

Before going to production:

- [ ] Run `00_gx_setup.ipynb` successfully
- [ ] Run `01_gx_bronze_ingestion.ipynb` successfully
- [ ] Check `control.gx_validation_results` has data
- [ ] Run `02_gx_silver_validation.ipynb` successfully
- [ ] Verify quarantine table has invalid records
- [ ] Run `03_gx_gold_admissions.ipynb` successfully
- [ ] Run `04_gx_gold_summary.ipynb` successfully
- [ ] Run `05_gold_governance_masking.ipynb` successfully
- [ ] Query validation results to confirm all layers logged
- [ ] Set up daily job to run full pipeline
- [ ] Add monitoring dashboard

---

## 🤝 Support & Questions

Refer to:
1. **GX_QUICK_REFERENCE.md** for common queries and debugging
2. **GX_IMPLEMENTATION_GUIDE.md** for deep dives and best practices
3. **Individual notebook markdown cells** for step-by-step explanations

---

## 📄 License & Attribution

Built with **Great Expectations** (https://greatexpectations.io/) — an open-source Python library for data quality.

---

**Happy validating! 🎉**

Your data quality is now observable, auditable, and scalable.
