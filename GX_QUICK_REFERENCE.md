# Great Expectations — Quick Reference

## One-Liner Definitions

| Layer | Goal | Key Expectation |
|-------|------|-----------------|
| **Bronze** | Raw data landed safely | `tenant_id NOT NULL` (security) |
| **Silver** | Clean, type-casted data | `gender IN {M, F, O, U}`, `admit_date IS DATE` |
| **Gold** | Published, business-ready | `admission_id NOT NULL` & unique, PHI present |
| **Summary** | Aggregated, PHI-free | `admission_count > 0`, `LOS >= 0` |

---

## File Structure

```
00_gx_setup.ipynb                 ← Start here: Initialize GX
01_gx_bronze_ingestion.ipynb      ← Ingest + validate bronze
02_gx_silver_validation.ipynb     ← Clean + validate silver
03_gx_gold_admissions.ipynb       ← Publish + validate gold admissions
04_gx_gold_summary.ipynb          ← Aggregate + validate gold summary
05_gold_governance_masking.ipynb  ← Apply masking & RLS (unchanged)

GX_IMPLEMENTATION_GUIDE.md        ← Full guide with examples
GX_QUICK_REFERENCE.md             ← This file
```

---

## Common SQL Queries

### View Latest Validation Run
```sql
SELECT DISTINCT run_id FROM control.gx_validation_results 
ORDER BY run_id DESC LIMIT 1;

-- Then use that run_id:
SELECT expectation_name, passed, result_type
FROM control.gx_validation_results
WHERE run_id = '...'
ORDER BY table_name, expectation_name;
```

### Success Rate by Layer
```sql
SELECT 
    layer,
    ROUND(100.0 * SUM(CASE WHEN passed THEN 1 ELSE 0 END) / COUNT(*), 1) as success_pct
FROM control.gx_validation_results
WHERE validation_timestamp >= CURRENT_DATE - INTERVAL 7 DAY
GROUP BY layer;
```

### All Failed Expectations
```sql
SELECT layer, table_name, expectation_name, result_type, validation_timestamp
FROM control.gx_validation_results
WHERE passed = false
ORDER BY validation_timestamp DESC
LIMIT 20;
```

### Quarantine Rate (Silver)
```sql
SELECT 
    (SELECT COUNT(*) FROM silver.admissions_quarantine) as quarantined,
    (SELECT COUNT(*) FROM silver.admissions_valid) as valid,
    ROUND(100.0 * 
        (SELECT COUNT(*) FROM silver.admissions_quarantine) /
        ((SELECT COUNT(*) FROM silver.admissions_quarantine) +
         (SELECT COUNT(*) FROM silver.admissions_valid))
    , 1) as quarantine_pct;
```

---

## Notebook Flow

```
START: 00_gx_setup.ipynb
  ↓
  Creates:
    - /tmp/gx_data_context (GX config)
    - control.gx_validation_results (audit log)
    - Expectation suite definitions
  ↓
RUN: 01_gx_bronze_ingestion.ipynb
  ├─ Read tenant configs
  ├─ Ingest CSVs → bronze table
  ├─ Run bronze_admissions_raw_suite
  └─ Log results to control table
  ↓
RUN: 02_gx_silver_validation.ipynb
  ├─ Read bronze table
  ├─ Type-cast & cleanse
  ├─ Split into valid / quarantine
  ├─ Run silver_admissions_valid_suite
  └─ Log results to control table
  ↓
RUN: 03_gx_gold_admissions.ipynb
  ├─ Read silver valid table
  ├─ Add admission_id (SHA256 hash)
  ├─ Write to gold.admissions
  ├─ Run gold_admissions_suite
  └─ Log results to control table
  ↓
RUN: 04_gx_gold_summary.ipynb
  ├─ Read silver valid table
  ├─ Aggregate by tenant, department
  ├─ Write to gold.admissions_summary
  ├─ Run gold_admissions_summary_suite
  └─ Log results to control table
  ↓
RUN: 05_gold_governance_masking.ipynb
  ├─ Apply column-level masking (patient_id, patient_name, DOB)
  ├─ Apply row-level security (tenant_id)
  └─ (No GX changes needed)
  ↓
DONE ✅
```

---

## Debugging Tips

### "Table not found" error
```python
# Always use full path: catalog.schema.table
spark.table("healthcare_dev.bronze.admissions_raw")  # ✅
spark.table("admissions_raw")                        # ❌
```

### Validation not being logged
```python
# Ensure control table exists:
spark.sql(f"DESCRIBE TABLE {control_validation_results}")

# Check JSON serialization:
json.dumps(result_dict)  # Must be string, not dict
```

### Great Expectations not found
```bash
%pip install great-expectations==0.17.12
# Then restart kernel
```

### Validator can't find table
```python
# Use batch_data directly instead of RuntimeBatchRequest:
df = spark.table(table_name)
validator = data_context.get_validator(batch_data=df)
```

---

## Common Expectation Types

| Expectation | Example | Use Case |
|-------------|---------|----------|
| `expect_table_row_count_to_be_between` | `min_value=1, max_value=None` | "At least 1 row" |
| `expect_table_columns_to_match_set` | `column_set=[...]` | "All expected columns present" |
| `expect_column_values_to_not_be_null` | `column="tenant_id"` | "No nulls in critical column" |
| `expect_column_values_to_be_in_set` | `column="gender", value_set=["M","F","O","U"]` | "Valid enum values" |
| `expect_column_values_to_match_regex` | `column="date", regex="^\d{4}-\d{2}-\d{2}$"` | "Date format validation" |
| `expect_column_values_to_be_between` | `column="LOS", min_value=0` | "Numeric range" |
| `expect_column_value_lengths_to_be_between` | `column="id", min_value=64, max_value=64` | "Length check (e.g., SHA256)" |
| `expect_column_unique_value_count_to_be_between` | `column="admission_id", min_value=1` | "Cardinality check" |

---

## Key Columns to Protect

| Column | Why | Checked At |
|--------|-----|-----------|
| `tenant_id` | Multi-tenant security boundary | Bronze (must not be null) |
| `patient_id` | PII/PHI | Silver (not null), Gold (not null) |
| `admit_date` | Business logic (date ordering) | Silver (not null, IS DATE, before discharge_date) |
| `admission_id` | Primary key | Gold (not null, length=64) |

---

## Run ID Tracking

Every validation run gets a UUID:

```python
run_id = str(uuid.uuid4())  # e.g., "a1b2c3d4-e5f6-4789-0123-456789abcdef"
```

Use this to correlate all expectations in a single run:

```sql
WHERE run_id = 'a1b2c3d4-e5f6-4789-0123-456789abcdef'
```

---

## When to Stop the Pipeline

If these expectations fail, **stop immediately**:

```python
CRITICAL_EXPECTATIONS = {
    "bronze": ["expect_column_values_to_not_be_null[tenant_id]"],
    "silver": ["expect_column_values_to_not_be_null[patient_id]"],
    "gold": ["expect_column_values_to_not_be_null[admission_id]"]
}

if any critical expectation fails:
    raise Exception("🛑 CRITICAL validation failure. Pipeline halted.")
```

---

## When to Warn and Continue

If these expectations fail, **log alert but continue**:

```python
WARNING_EXPECTATIONS = {
    "silver": ["expect_column_values_to_be_in_set[gender]"],  # Quarantine handles this
    "gold": ["expect_table_row_count_to_be_between[summary]"]  # No rows this period?
}

if any warning expectation fails:
    print("⚠️  WARNING: " + warning_message)
    # Send alert to data team, but continue
```

---

## Integration with Your BI Tools

### Query from Tableau, PowerBI, etc.

```sql
SELECT 
    DATE(validation_timestamp) as date,
    layer,
    ROUND(100.0 * SUM(CASE WHEN passed THEN 1 ELSE 0 END) / COUNT(*), 1) as success_pct
FROM control.gx_validation_results
GROUP BY date, layer
ORDER BY date DESC
```

Create a dashboard showing validation health by layer over time.

---

## Useful Spark Functions in Notebooks

```python
# Get all tables in a schema
spark.sql(f"SHOW TABLES IN {catalog}.bronze").display()

# Get table metadata
spark.sql(f"DESCRIBE TABLE EXTENDED {catalog}.bronze.admissions_raw").display()

# Count rows by tenant
spark.table(f"{catalog}.gold.admissions") \
    .groupBy("tenant_id") \
    .count() \
    .display()

# Find nulls
spark.table(f"{catalog}.bronze.admissions_raw") \
    .filter(F.col("tenant_id").isNull()) \
    .count()
```

---

## Memory Aids

**BRONZE** — **B**aseline ✓ tenant_id present  
**SILVER** — **S**afe (Structured) ✓ types correct, quarantine invalid  
**GOLD** — **G**reat (Grant-ready) ✓ admission_id unique, PHI OK  

---

## Next Steps

1. **Run 00_gx_setup.ipynb** to initialize everything
2. **Run 01–05 notebooks** in order, daily or on-demand
3. **Query control.gx_validation_results** weekly for trends
4. **Add alerts** if failure rates spike
5. **Customize expectations** as business rules evolve
6. **Document** any new expectations in your runbook

---

## Reference

- **Full Guide:** `GX_IMPLEMENTATION_GUIDE.md`
- **Setup:** `00_gx_setup.ipynb`
- **Notebooks:** `01_gx_*.ipynb` through `05_gold_governance_masking.ipynb`
