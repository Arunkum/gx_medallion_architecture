# 🎯 Great Expectations for Medallion Architecture — START HERE

**Congratulations!** You now have a complete, production-ready Great Expectations implementation for your multi-tenant healthcare medallion pipeline.

---

## 📋 What You Have

### ✅ 6 Notebooks (Ready to Upload to Databricks)

| # | Notebook | Purpose | Status |
|---|----------|---------|--------|
| 0️⃣  | `00_gx_setup.ipynb` | Initialize GX, create control tables, define expectations | **RUN FIRST** |
| 1️⃣  | `01_gx_bronze_ingestion.ipynb` | Ingest raw CSV data + bronze-layer validation | Run 2nd |
| 2️⃣  | `02_gx_silver_validation.ipynb` | Cleanse + silver-layer validation + quarantine | Run 3rd |
| 3️⃣  | `03_gx_gold_admissions.ipynb` | Row-level gold table + business logic validation | Run 4th |
| 4️⃣  | `04_gx_gold_summary.ipynb` | Aggregated, PHI-free gold table + validation | Run 5th |
| 5️⃣  | `05_gold_governance_masking.ipynb` | Column masking & row-level security (unchanged) | Run 6th |

### 📚 3 Documentation Files

| File | Purpose | Read When |
|------|---------|-----------|
| **README_GX_IMPLEMENTATION.md** | Complete overview, architecture, quick start | 👈 **READ FIRST** |
| **GX_QUICK_REFERENCE.md** | One-page cheat sheet, common queries, debugging | Use daily |
| **GX_IMPLEMENTATION_GUIDE.md** | Deep dives, best practices, monitoring, troubleshooting | Reference |

---

## 🚀 Quick Start (5-10 minutes)

### Step 1: Read the Overview
```
Open: README_GX_IMPLEMENTATION.md
Skim the first 3 sections (What's Included, Why Great Expectations, Quick Start)
Time: 3 minutes
```

### Step 2: Upload to Databricks
```
1. Download all 6 .ipynb files
2. In your Databricks workspace, create folder: /Workspace/healthcare_dev/medallion_gx/
3. Upload all 6 notebooks to that folder
Time: 2 minutes
```

### Step 3: Run Setup
```
1. Open: 00_gx_setup.ipynb
2. Run all cells (skip the markdown explanations on first pass)
3. Watch the output — it should say "Great Expectations context initialized"
Time: 2 minutes
```

### Step 4: Run the Pipeline
```
Execute in order:
  01_gx_bronze_ingestion.ipynb
  02_gx_silver_validation.ipynb
  03_gx_gold_admissions.ipynb
  04_gx_gold_summary.ipynb
  05_gold_governance_masking.ipynb

Each notebook takes ~1 minute
Time: 5 minutes
```

### Step 5: Verify Results
```sql
-- In a SQL cell, run:
SELECT 
    layer,
    expectation_suite_name,
    COUNT(*) as total_checks,
    SUM(CASE WHEN passed THEN 1 ELSE 0 END) as passed_checks
FROM healthcare_dev.control.gx_validation_results
GROUP BY layer, expectation_suite_name;
```

You should see validation results for all layers (bronze, silver, gold).

---

## 🎓 Understanding the Implementation

### What Changed?

Your original architecture **stays the same**. We added Great Expectations **on top**:

```
BEFORE:
  01_bronze_ingestion.ipynb
    ├─ Ingest raw CSVs
    └─ (No validation logged)
  
  02_silver_validation.ipynb
    ├─ Apply validation rules
    └─ (Results printed, not logged)

AFTER:
  00_gx_setup.ipynb
    └─ Initialize GX + create control.gx_validation_results table
  
  01_gx_bronze_ingestion.ipynb
    ├─ Ingest raw CSVs
    ├─ Run GX bronze_admissions_raw_suite
    └─ Log results → control.gx_validation_results  ✨ NEW
  
  02_gx_silver_validation.ipynb
    ├─ Apply validation rules
    ├─ Run GX silver_admissions_valid_suite
    └─ Log results → control.gx_validation_results  ✨ NEW
```

### Key New Features

1. **Centralized Control Table** — All validation results logged to `control.gx_validation_results`
2. **Audit Trail** — Every run gets a UUID (run_id) for traceability
3. **Reusable Expectations** — Defined once, used everywhere
4. **Monitoring Dashboard** — Query the control table to track data quality over time

---

## 📊 Control Table: Your New Superpower

All validation results are logged here:

```sql
SELECT * FROM healthcare_dev.control.gx_validation_results;
```

Columns:
- `run_id` — UUID grouping all expectations in one run
- `validation_timestamp` — When this validation ran
- `layer` — bronze, silver, or gold
- `table_name` — admissions_raw, admissions_valid, etc.
- `expectation_name` — What was checked (e.g., "expect_column_values_to_not_be_null")
- `passed` — true = expectation met, false = expectation failed
- `unexpected_count` — How many rows failed this expectation
- `result_details` — Full result as JSON (for deep debugging)

### Example: Find All Failures

```sql
SELECT 
    run_id,
    layer,
    table_name,
    expectation_name,
    unexpected_count
FROM healthcare_dev.control.gx_validation_results
WHERE passed = false
ORDER BY layer;
```

### Example: Success Rate by Layer

```sql
SELECT 
    layer,
    ROUND(100.0 * SUM(CASE WHEN passed THEN 1 ELSE 0 END) / COUNT(*), 1) as success_pct
FROM healthcare_dev.control.gx_validation_results
WHERE validation_timestamp >= CURRENT_DATE - INTERVAL 7 DAY
GROUP BY layer;
```

---

## 🔐 Security & Governance (Unchanged)

Your masking and row-level security still work the same way:

```
📝 gold.admissions table contains UNMASKED PHI
   ↓
🔒 governance.mask_string() + governance.tenant_row_filter()
   applied at QUERY TIME
   ↓
✅ Users see appropriate data based on their group membership
```

**Note:** Notebook `05_gold_governance_masking.ipynb` is **unchanged** from your original. Great Expectations doesn't interfere with masking; it validates that PHI columns exist before masking is applied.

---

## 🛠️ What Each Notebook Does

### `00_gx_setup.ipynb` ⚙️
- Creates GX data context at `/tmp/gx_data_context`
- Creates control table `healthcare_dev.control.gx_validation_results`
- Defines expectation suites for each layer
- **Run this once** to initialize everything

### `01_gx_bronze_ingestion.ipynb` 📥
- Reads active tenant configs from control table
- Ingests each tenant's CSV to bronze table
- **Runs 6 Great Expectations checks:**
  - Row count >= 1
  - All 11 columns present
  - tenant_id, patient_id, admit_date not null
  - tenant_id length <= 50 chars
- Logs results to control table

### `02_gx_silver_validation.ipynb` 🧹
- Cleanses and type-casts bronze data
- Applies business rules (gender must be M/F/O/U, etc.)
- Splits into valid and quarantine tables
- **Runs 7 Great Expectations checks**
- Logs results to control table

### `03_gx_gold_admissions.ipynb` ⭐
- Creates row-level gold table with admission_id (SHA256 hash)
- **Runs 7 Great Expectations checks:**
  - admission_id not null & exactly 64 chars
  - PHI columns present
  - High cardinality of admission_id
- Logs results to control table
- **PHI is written UNMASKED** (masking applied in step 5)

### `04_gx_gold_summary.ipynb` 📊
- Aggregates by tenant and department
- Calculates admission count and length of stay
- Creates PHI-free table (no patient details)
- **Runs 7 Great Expectations checks**
- Logs results to control table
- **No masking needed** (PHI was never included)

### `05_gold_governance_masking.ipynb` 🔒
- Applies column-level masking to gold.admissions
- Applies row-level security (tenant isolation)
- **This notebook is UNCHANGED** from your original
- Uses Great Expectations data (from step 3) to validate that PHI columns exist before masking

---

## 📈 Monitoring Your Data Quality

### Daily Dashboard Query

```sql
-- Run this daily to see validation trends
SELECT 
    DATE(validation_timestamp) as run_date,
    layer,
    ROUND(100.0 * SUM(CASE WHEN passed THEN 1 ELSE 0 END) / COUNT(*), 1) as success_pct,
    SUM(CASE WHEN NOT passed THEN 1 ELSE 0 END) as failed_checks
FROM healthcare_dev.control.gx_validation_results
WHERE validation_timestamp >= CURRENT_DATE - INTERVAL 30 DAY
GROUP BY run_date, layer
ORDER BY run_date DESC, layer;
```

### Create a Tableau/PowerBI Dashboard

1. Connect to your Databricks cluster
2. Query: `SELECT * FROM healthcare_dev.control.gx_validation_results`
3. Create visualizations:
   - Success % by layer over time
   - Failed expectations (last 7 days)
   - Quarantine rate trend (silver layer)

### Alert on Critical Failures

In your orchestration tool (e.g., Databricks Jobs, Airflow), add:

```python
# After running the pipeline:
critical_failures = spark.sql(f"""
    SELECT COUNT(*) as count
    FROM healthcare_dev.control.gx_validation_results
    WHERE passed = false
      AND expectation_name IN ('expect_column_values_to_not_be_null[tenant_id]',
                               'expect_column_values_to_not_be_null[patient_id]')
""").collect()[0]['count']

if critical_failures > 0:
    # Send alert to data team
    send_slack_message(f"🚨 Critical validation failures detected: {critical_failures}")
```

---

## 🎯 Expectations by Layer

### Bronze Layer: Raw Data Baseline

✅ **Checks:**
- Row count >= 1
- All 11 columns present (tenant_id, patient_id, admit_date, etc.)
- tenant_id NOT NULL (security critical)
- patient_id NOT NULL
- admit_date NOT NULL
- tenant_id length <= 50 chars

✅ **Why these checks?**
- We're at the boundary of the system; raw data might be incomplete
- We prioritize the security-critical `tenant_id` tag (without it, row-level security fails)
- We don't validate types yet; that's silver's job

### Silver Layer: Cleaned, Type-Casted Data

✅ **Checks:**
- All bronze checks (inherited)
- gender ∈ {M, F, O, U}
- admit_date matches format yyyy-MM-dd
- discharge_date NOT NULL if present
- No implicit failures in type-casting (dates successfully parsed)

✅ **Why these checks?**
- We've done the work to cleanse; now we validate that it worked
- Business rules are applied (valid gender values)
- Records that fail are quarantined, not silently dropped

### Gold Admissions Layer: Row-Level, Published

✅ **Checks:**
- admission_id NOT NULL (the primary key)
- admission_id length = 64 (SHA256 hex)
- admission_id has high cardinality (unique per admission)
- All PHI columns present (patient_id, patient_name, date_of_birth)

✅ **Why these checks?**
- admission_id is our join key downstream; it must be reliable
- PHI presence confirms the masking step will have data to mask
- We're not checking actual mask values; that's governance's job

### Gold Summary Layer: Aggregated, PHI-Free

✅ **Checks:**
- Row count >= 1 (at least one tenant×department combo)
- admission_count >= 1 (no zero-row aggregations)
- avg_length_of_stay >= 0 (non-negative)
- No nulls in tenant_id, department (grouping columns)

✅ **Why these checks?**
- Aggregation can fail silently (zero rows); we catch it
- LOS should never be negative
- Grouping columns must be present
- PHI validation not needed (PHI was never included)

---

## 🔍 Debugging Common Issues

### Issue: "No module named 'great_expectations'"

```python
%pip install great-expectations==0.17.12
# Then restart your kernel (Restart in top menu)
```

### Issue: "Table not found" when running notebooks

```python
# WRONG:
spark.table("admissions_raw")

# CORRECT:
spark.table("healthcare_dev.bronze.admissions_raw")
```

Ensure `healthcare_dev` is your correct catalog name. You can change it in `00_gx_setup.ipynb`:

```python
dbutils.widgets.text("catalog", "YOUR_CATALOG_NAME", "Catalog")
```

### Issue: Validation results not being logged

```sql
-- Check the control table exists and has data:
DESCRIBE TABLE healthcare_dev.control.gx_validation_results;

-- Check if there are any results:
SELECT COUNT(*) as row_count FROM healthcare_dev.control.gx_validation_results;

-- Check the latest run ID:
SELECT DISTINCT run_id FROM healthcare_dev.control.gx_validation_results 
ORDER BY run_id DESC LIMIT 5;
```

### Issue: Validation runs but expects more/fewer rows than expected

This usually means:
1. Bronze ingestion read fewer files than expected (check tenant config)
2. Silver quarantine is holding records (expected; inspect `silver.admissions_quarantine`)
3. Date logic filtered some records (e.g., discharge_date < admit_date)

Inspect each layer:

```sql
-- Check bronze
SELECT COUNT(*) as bronze_count FROM healthcare_dev.bronze.admissions_raw;

-- Check silver split
SELECT 
    'valid' as type,
    COUNT(*) as count
FROM healthcare_dev.silver.admissions_valid
UNION ALL
SELECT 
    'quarantine' as type,
    COUNT(*) as count
FROM healthcare_dev.silver.admissions_quarantine;

-- Check gold
SELECT COUNT(*) as gold_count FROM healthcare_dev.gold.admissions;
```

---

## 📚 Documentation Reference

### Quick Questions?
→ **GX_QUICK_REFERENCE.md** (one-page cheat sheet)

### Want the Full Picture?
→ **README_GX_IMPLEMENTATION.md** (comprehensive guide with diagrams)

### Need Deep Dives?
→ **GX_IMPLEMENTATION_GUIDE.md** (monitoring, best practices, customization)

### Questions About Specific Code?
→ **Read the markdown cells in each notebook** (detailed explanations)

---

## ✅ Implementation Checklist

- [ ] Read this file (you are here ✓)
- [ ] Read **README_GX_IMPLEMENTATION.md**
- [ ] Download all 6 .ipynb files
- [ ] Upload to Databricks in folder `/Workspace/healthcare_dev/medallion_gx/`
- [ ] Run `00_gx_setup.ipynb` successfully
- [ ] Run notebooks 01–05 in order
- [ ] Query `control.gx_validation_results` to verify data is being logged
- [ ] Review validation results and understand quarantine (if any)
- [ ] Set up a Databricks Job to run the full pipeline daily
- [ ] Create a monitoring dashboard in Tableau/PowerBI
- [ ] Share **GX_QUICK_REFERENCE.md** with your team

---

## 🎓 Key Concepts

- **Expectation:** A single data quality check (e.g., "gender must be M/F/O/U")
- **Expectation Suite:** A collection of related expectations (e.g., all silver-layer checks)
- **Validation:** Running an expectation suite against your data
- **Run ID:** A UUID that groups all expectations in a single validation run
- **Result:** The outcome of an expectation (passed, failed, skipped)
- **Control Table:** Where all validation results are logged for monitoring

---

## 🚀 Next: Production Deployment

Once you've tested locally:

1. **Schedule as a Databricks Job**
   - Trigger: Daily at 2 AM (after your data warehouse loads)
   - Notebooks: 00_gx_setup → 01 → 02 → 03 → 04 → 05 (in sequence)
   - Timeout: 30 minutes
   - Notifications: Slack/email on failure

2. **Set Up Alerts**
   ```sql
   -- In your alerting system:
   IF (SELECT COUNT(*) FROM control.gx_validation_results 
       WHERE passed = false 
       AND layer = 'bronze' 
       AND validation_timestamp > NOW() - INTERVAL 1 HOUR) > 0
   THEN send_alert("Bronze validation failed")
   ```

3. **Monitor Weekly**
   - Query validation trends
   - Review quarantine table
   - Adjust expectations as business rules evolve

---

## 💬 Questions?

1. **"How do I add a new expectation?"** → See GX_IMPLEMENTATION_GUIDE.md "Customization" section
2. **"How do I stop the pipeline on failure?"** → See GX_IMPLEMENTATION_GUIDE.md "Alerting" section
3. **"How do I integrate with Tableau?"** → See GX_QUICK_REFERENCE.md "Integration" section
4. **"How do I debug validation failures?"** → See GX_QUICK_REFERENCE.md "Debugging Tips" section

---

## 📄 File Manifest

```
00_START_HERE.md                    ← You are here!
README_GX_IMPLEMENTATION.md         ← Read this next
GX_QUICK_REFERENCE.md              ← Use this daily
GX_IMPLEMENTATION_GUIDE.md          ← Reference guide

00_gx_setup.ipynb                  ← Run this 1st
01_gx_bronze_ingestion.ipynb       ← Run this 2nd
02_gx_silver_validation.ipynb      ← Run this 3rd
03_gx_gold_admissions.ipynb        ← Run this 4th
04_gx_gold_summary.ipynb           ← Run this 5th
05_gold_governance_masking.ipynb   ← Run this 6th
```

---

## 🎉 Congratulations!

You now have enterprise-grade data quality monitoring for your medallion pipeline. Your data is observable, auditable, and compliant.

**Ready to get started?** 

→ Open `README_GX_IMPLEMENTATION.md` and follow the Quick Start section.

Good luck! 🚀
