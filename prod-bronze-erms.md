# Data Dictionary: `s3://prod-bronze-erms`

> **Audit Snapshot Date:** 2026-11-23 (`erms-parquet/year=2026/month=11/day=23/broadsheet.parquet`)  
> **AWS Account / Region:** `559050223736` (`ap-southeast-1`) | **Glue Database:** `erms`  
> **PII Policy:** Zero-PII documentation — schemas, abstract regex patterns, non-PII categorical codes, counts, percentages, and aggregate ranges only.  
> **Companion Artifacts:** **[Formatted Era-10 Excel Dictionary (`ERMS_Bronze_Data_Dictionary.xlsx`)](ERMS_Bronze_Data_Dictionary.xlsx)** | **[Bronze → Silver Cleaning Ledger (`prod-bronze-erms-cleaning.md`)](../data-cleaning/prod-bronze-erms-cleaning.md)** | [ERMS Stability, Cleanliness & PLA Usability Report](prod-bronze-erms-exploration.md) | [`scripts/profile_erms_bronze.py`](../../scripts/profile_erms_bronze.py) | [`scripts/clean_erms_bronze.py`](../../scripts/clean_erms_bronze.py)

---

## 1. Bucket Overview & Storage Inventory

`s3://prod-bronze-erms` is the raw Bronze landing bucket for IMU's Examination Results Management System (ERMS) broadsheet exports, plus several interim/legacy exports and reference CSVs.

- **Total Objects / Size (2026-11-23):** **689 objects**, **4.43 GiB** (`4,758,153,162` bytes)
- **File Extensions:** `.parquet` (470), `.csv` (107), `.metadata` (105), folder markers (7)
- **Encryption:** `AES256` with S3 Bucket Key enabled (`SSE-C` blocked)
- **Governance Gaps:** **Bucket Versioning is Unset (`{}`)** and **No Lifecycle Configuration (`NoSuchLifecycleConfiguration`)** is configured.

### Top-Level Prefix Inventory

| Prefix | Objects | Size (MiB) | Share of Bucket | Date Span (UTC) | Status & Role |
|---|---:|---:|---:|---|---|
| `erms-parquet/` | 396 | 1,937.61 | 42.7% | `2025-10-23` .. `2026-11-22` | **Active authoritative source.** Daily full snapshots (`year=YYYY/month=MM/day=DD/broadsheet.parquet`, Snappy-compressed, all columns Arrow `string`). Only 1 missing date in 397 days: **`2026-02-08`**. |
| `latest/` | 1 | 0.98 | <0.1% | `2026-11-22` | **Active derived dataset.** Single file `MM_Combined.parquet` (331,337 rows × 25 cols) produced by Lambda `prod-erms-mm-combined` for Mentor-Mentee tooling (joins SLIM `advisor_email`, drops child components). |
| `latest-obe/` | 2 | 0.75 | <0.1% | `2026-07-23` | **Stale.** `latest-obe.parquet` (214,867 rows × 11 cols, Arrow `large_string`, 68,783 exact duplicate rows). Not updated since Jul 2026. |
| `program-list/` | 3 | 0.10 | <0.1% | `2026-08-04` | **Static reference CSVs.** `SLIM_Intake_ProgName_List.csv` (565 rows) and `erms-module-list.csv` (1,298 rows). |
| `my-imu/` | 69 | 2.26 | <0.1% | `2025-07-11` .. `2025-10-03` | **Stale legacy.** Pre-ERMS-parquet school-split MyIMU exports (`my-imu/latest/` 9 parquets + `my-imu/parquet/` 58 historical parquets). |
| `temp/` | 218 | **2,596.02** | **57.2%** | `2025-10-07` .. `2025-10-24` | **Stale bloat & PII hazard (2.54 GiB).** `temp/combined/` (2,595.80 MiB; 105 Athena query CSVs + 105 `.metadata`, incl. a 1,617.03 MiB cartesian join CSV and a 157.10 MiB unredacted SLIM PII CSV) and `temp/erms_manual/` (0.23 MiB; 5 Oct-2025 manually converted parquets). |

### Partition Growth (`erms-parquet/`)

Daily snapshots grow steadily as new semesters and cohorts accumulate (each partition is a **cumulative snapshot**, not a daily delta):
- `2025-10` (9 files, 0.51–2.01 MiB/file) → `2026-01` (31 files, 3.61–4.12 MiB/file) → `2026-06` (30 files, 4.73–5.34 MiB/file) → `2026-11` (23 files, 7.57–7.83 MiB/file; latest `broadsheet_20261123.parquet` = `8,201,883` bytes, `332,476` rows × `67` cols).
- Written daily at ~`16:00 UTC` (midnight MYT) using `parquet-cpp-arrow version 21.0.0` with `SNAPPY` compression.

---

## 2. AWS Glue Catalog & Athena Views

### Glue Tables & Crawlers Referencing `s3://prod-bronze-erms`

| Database.Table | Type | S3 Location | Crawler & Schedule | Columns | Partitions / Rows | Status |
|---|---|---|---|---:|---:|---|
| **`erms.obeerms_parquet`** | `EXTERNAL_TABLE` | `s3://prod-bronze-erms/erms-parquet/` | `erms-parquet` (`cron(30 02 * * ? *)`, 10:30 AM MYT daily) | **109** (`string`) | 396 partitions (`year`/`month`/`day`), ~74.80M cumulative rows | **Active** — unioned schema retains **42 deprecated/renamed columns** from Eras 1–9 alongside 67 active Era-10 columns (`UPDATE_IN_DATABASE` / `DEPRECATE_IN_DATABASE`). |
| **`erms.latest`** | `EXTERNAL_TABLE` | `s3://prod-bronze-erms/latest/` | `erms-mm-combine` (`cron(00 00 * * ? *)`, 8:00 AM MYT daily) | 25 (`string`) | Unpartitioned, 331,337 rows | **Active** — reflects `latest/MM_Combined.parquet`. |
| `erms.mm_erms_manual` | `EXTERNAL_TABLE` | `s3://prod-bronze-erms/temp/erms_manual/` | `erms_manual_crawler` (inactive) | 41 (typed) | 5 partitions (Oct 2025), 10,818 rows | **Stale legacy.** |
| `erms.erms_slim_combine` | `EXTERNAL_TABLE` | `s3://prod-bronze-erms/temp/combined/` | Manual CTAS (`2025-10-08`) | 22 | Unpartitioned | **Stale legacy** (points at Athena CSV dump prefix with Parquet SerDe). |
| `slim.mm_erms_parquet` | `EXTERNAL_TABLE` | `s3://prod-bronze-erms/erms-parquet/` | `erms_slim_crawler` (unscheduled; last run `2025-12-26`) | 61 (`string`) | 65 partitions (`2025-10-23`..`2025-12-26`), 6.92M rows | **Stale legacy.** Do not query. |

### Stale / Broken Virtual Views in Glue `erms` Database

All **8 Presto/Athena `VIRTUAL_VIEW` objects** in `erms` (created Feb–Mar 2026 during Era 6) are **broken against live Era-10 schemas** and must not be consumed by PLA:

| View Name | Last Updated | Root Cause of Breakage / Defects |
|---|---|---|
| `erms.latest_broadsheet_prod` | `2026-03-05` | Queries `erms.latest` for 5 Era-6 column names that no longer exist (`intake_name`, `broadsheet_type`, `module_exam_type_description`, `exam_assessment_name`, `cgpa`); uses wrong ALL-CAPS casing `'POST-BOE Initial Broadsheet'` instead of live `'Post BOE Initial Broadsheet'`. |
| `erms.cgpa_nofilter`, `erms.gpa_nofilter` | `2026-03-03` | Depend on broken `latest_broadsheet_prod`, select nonexistent `student_name_erms` and dropped `intake_name` (`cgpa_nofilter` also selects dropped `cgpa`), filter with typo `'Broadsheet no calculated'` (missing `t`), and rank `'Final Broadsheet'` (1) **below** `'Post BOE Initial Broadsheet'` (2). |
| `erms.test_gpa_nofilter` | `2026-03-03` | Depends on broken `latest_broadsheet_prod`, selects nonexistent `student_name_erms` and dropped `intake_name`, and ranks `'Final Broadsheet'` (1) **below** `'Post BOE Initial Broadsheet'` (2). *(Filters only `broadsheet_gpa IS NOT NULL AND broadsheet_gpa <> ''`; does not carry the `'Broadsheet no calculated'` typo.)* |
| `erms.latest_gpa`, `erms.latest_cgpa`, `erms.latest_gpa_greaterthan4`, `erms.latest_cgpa_greaterthan4` | `2026-02-26` | Depend on broken `latest_broadsheet_prod` and reference nonexistent `student_name_erms` and dropped `intake_name`; additionally `latest_cgpa*` select dropped `cgpa` (while `latest_gpa*` select `broadsheet_gpa`). *(Note: the existence of `*_greaterthan4` views confirms the upstream GPA/CGPA > 4.0 bug was known since Feb 2026.)* |

---

## 3. Schema Evolution Timeline (10 Eras across 396 Partitions)

Scanning all 396 Parquet footers in `erms-parquet/` revealed **10 distinct schema eras** (not 4). Every single column across all 396 files is physically stored as Arrow `string`.

| Era | Date Span | Files | Cols | Row Range | Key Schema Changes vs. Previous Era |
|---:|---|---:|---:|---:|---|
| **1** | `2025-10-23` .. `2025-11-04` | 13 | 40 | 61,138 – 312,408 | Initial flat export (`intake_name`, `semester`, `contact_hours`, `exam_assessment_name`, `*_absent`, unprefixed `clc..cgpa`, `broadsheet_gpa`). Severe row swings & exact duplicates (9,344 → 1,026). |
| **2** | `2025-11-05` | 1 | 43 | 63,166 | Added `broadsheet_semester`, `student_schedules_status`, `student_schedules_ID`. |
| **3** | `2025-11-06` .. `2025-11-24` | 19 | 57 | 77,858 – 79,252 | Added 15 surrogate IDs (`student_schedule_id`, `student_id`, `module_id`, `intake_id`, `program_id`, `program_intake_id`, `broadsheet_mark_id`, `module_mark_id`, `exam_map_id`, `enrollment_id`, `component_map_id`, `component_assessment_id`, `exam_assessment_id`, `component_mark_id`, `exam_mark_id`) + numeric `broadsheet_type` (`""`, `"0"`, `"1"`); dropped Era-2 `student_schedules_*`. Exact duplicates drop to 0. |
| **4** | `2025-11-25` .. `2025-11-27` | 3 | 58 | 79,703 – 79,876 | Added `module_status_pass_fail`. |
| **5** | `2025-11-28` .. `2026-02-09` | 73 | 58 | 81,364 – 115,124 | Renamed `semester` → `current_semester`. |
| **6** | `2026-02-10` .. `2026-03-05` | 24 | 60 | 116,398 – 182,426 | Added `enrollment_semester`, `broadsheet_type_description` (text labels), `historical_data`, `module_exam_type_description`, `exam_type_description`; dropped `student_schedule_id`, `student_id`, `current_semester`. Column order changed; temporary 182k row spike on Mar 4–5. |
| **7** | `2026-03-06` .. `2026-03-08` | 3 | 52 | 125,462 | Short-lived unprefixed refactor: introduced `student_current_intake`, `student_ACAD_LEVEL_BOT`, `{broadsheet,module,exam}_intake_name`, and unprefixed `full_mark/gp/gpa/grade/status/weightage/total_paper_mark/weightage_mark/percentage_mark/total_mark`; dropped 23 prefixed cols. |
| **8** | `2026-03-09` .. `2026-03-10` | 2 | 52 | 126,821 | Standardized prefixes: `broadsheet_{clc,cclc,tcr,ctcr,tgp,ctgp,cgpa}`, `module_contact_hours`, `module_status`, `{module,exam,component}_absent_with_valid_reason`, `student_current_semester`; restored prefixed `module_*`/`exam_*`/`component_*` marks; dropped `exam_assessment_{id,name}`, `component_{map_id,assessment_id,name}`, `*_absent`, `student_ACAD_LEVEL_BOT`, and Era-7 unprefixed columns. |
| **9** | `2026-03-11` | 1 | 66 | 135,414 | Restored `enrollment_semester` (dropping `student_current_semester`); replaced `module_exam_type_description` with `module_type_description` + `component_type_description`; added per-level `{module,exam,component}_semester`, `component_status`, and all **9 `child_component_*` columns**. Brief spike of 2,024 exact duplicates. |
| **10** | **`2026-03-12` .. `2026-11-23`** | **257** | **67** | **135,580 – 332,476** | Restored `component_assessment_id`. **Zero schema drift for 257 consecutive days (~8.5 months).** Authoritative production schema. |

### Complete Rename & Deprecation Map (42 Deprecated Columns in Glue `erms.obeerms_parquet`)

Because Glue `erms.obeerms_parquet` unions schemas across all 396 partitions, queries against `erms.obeerms_parquet` see **109 columns** (`67` active Era-10 + `42` deprecated columns that are `NULL` for all partitions `>= 2026-03-12`):

| Deprecated Column Name | Eras Present | Disposition / Era-10 Equivalent |
|---|---|---|
| `intake_name` | 1–6 | Split into `student_current_intake`, `broadsheet_intake_name`, `module_intake_name`, `exam_intake_name` |
| `intake_id` | 3–6 | Replaced by `program_intake_id` |
| `semester` | 1–4 | Renamed `current_semester` (Era 5) → `enrollment_semester` (Era 6, 9–10) |
| `current_semester` | 5 | Renamed `enrollment_semester` (Era 6, 9–10) |
| `student_ACAD_LEVEL_BOT` *(Glue: `student_acad_level_bot`)* | 7 | Transient SLIM academic-level column; replaced by `student_current_semester` (Era 8) → `enrollment_semester` (Era 9–10) |
| `student_current_semester` | 8 | Renamed back to `enrollment_semester` (Era 9–10) |
| `student_schedules_ID` *(Glue: `student_schedules_id`)*, `student_schedules_status` | 2 | Transient Era-2 columns; replaced by `student_schedule_id` (Era 3–5), then dropped |
| `student_schedule_id`, `student_id` | 3–5 | Dropped in Era 6 (`enrollment_id` & `student_emplid` retained) |
| `broadsheet_type` | 3–6 | Numeric stage code (`""`, `"0"`, `"1"`); replaced by `broadsheet_type_description` |
| `contact_hours` | 1–7 | Renamed `module_contact_hours` |
| `clc`, `cclc`, `tcr`, `ctcr`, `tgp`, `ctgp`, `cgpa` | 1–7 | Prefixed to `broadsheet_clc`, `broadsheet_cclc`, `broadsheet_tcr`, `broadsheet_ctcr`, `broadsheet_tgp`, `broadsheet_ctgp`, `broadsheet_cgpa` |
| `module_status_pass_fail` | 4–6 | Renamed `module_status` (Era 8–10) |
| `module_exam_type_description` | 6–8 | Renamed `module_type_description` (Era 9–10) |
| `exam_assessment_id`, `exam_assessment_name`, `exam_assessment` | 3–7 / 1–7 / 1–6 | Dropped in Era 7–8; exam category now in `exam_type_description` (`ICA`/`EOS`/`REOS`) |
| `exam_absent`, `component_absent` | 1–7 | Replaced by `exam_absent_with_valid_reason`, `component_absent_with_valid_reason` (+ module/child AVR flags) |
| `component_map_id`, `component_name`, `component_assessment`, `component_assessment_description`, `component_total_mark`, `component_weightage` | 3–7 / 1–7 / 1–6 | Dropped in Era 7–8 (`component_assessment_id`, `component_assessment_name`, and `component_{total_paper,weightage,percentage}_mark` retained) |
| `full_mark`, `gp`, `gpa`, `grade`, `status`, `weightage`, `total_paper_mark`, `weightage_mark`, `percentage_mark`, `total_mark` | 7 | Transient 3-day unprefixed Era-7 aliases; reverted to `module_*`/`exam_*`/`component_*` prefixed names in Era 8 |

---

## 4. Complete Column-by-Column Dictionary (67 Active Era-10 Columns)

All metrics below are empirically profiled on the latest snapshot `erms-parquet/year=2026/month=11/day=23/broadsheet.parquet` (**332,476 raw rows × 67 columns** → **317,483 post-cleaning flat rows × 86 typed columns** in `silver_erms_clean_flat.parquet`, **4,965 distinct students**, **24 programmes**, **135 valid exam intakes / 147 `student_current_intake` codes**).  
**Physical Type:** Every raw Bronze column is physically stored as Arrow `string` (`missing %` = `NULL` + empty string + whitespace-only; in Era 10, missing values are stored cleanly as true Parquet `NULL` with `0` empty strings and `0` sentinel tokens like `"N/A"`/`"NULL"`). For a visual, filterable Era-10 field guide, open **[`ERMS_Bronze_Data_Dictionary.xlsx`](ERMS_Bronze_Data_Dictionary.xlsx)**.

### 4.0 Curriculum Structure Boundary (`OBE-CLO-PLO-Attainment` Alignment: 22 Standard vs. 2 MPU-Only Programmes)

> **CRITICAL PROGRAMME SCOPE BOUNDARY:** Cross-referencing all 24 ERMS programmes against IMU's `OBE-CLO-PLO-Attainment` `programme_registry.csv` (`result_profile` ∈ `{standard, hybrid, integrated}`) proves that **`s3://prod-bronze-erms` only captures `standard` modular course and broadsheet results (`22` of `24` programmes)**:
> - **`22` `Standard` Modular Programmes (`3,754` exclusive + Foundation-progression students; `305,341` cleaned rows):** Full modular subject coverage (`module_code`), `ICA`/`EOS`/`REOS` exam sittings, component marks, and (where calculated by the Exam Unit) semester `broadsheet_gpa` / `broadsheet_cgpa`.
> - **`MEDICINE` (`ME`, `hybrid` curriculum — `1,022` students; `12,173` raw / `10,142` cleaned rows) & `DENTISTRY` (`DT`, `integrated` curriculum — `189` students; `2,587` raw / `2,000` cleaned rows):**
>   1. **`100.0%` General-Studies (`MPU3*`) Only:** Every single Medicine and Dentistry row in ERMS covers **only `9` `MPU3*` compulsory general-studies modules** (`MPU3142`, `MPU3182`, `MPU3192`, `MPU3192-LR`, `MPU3202`, `MPU3232`, `MPU3262`, `MPU3302`, `MPU3412`) — **`0` core `MED*` or `DNT*` professional/clinical courses** appear in ERMS (matching `OBE-CLO-PLO-Attainment`'s MPU-only cohort overrides `ME123` and `DT123_MPU`).
>   2. **`0.0%` Genuine Medicine/Dentistry Broadsheet GPAs:** Neither programme produces a credit-bearing semester GPA in ERMS. Across raw `MEDICINE` (`6,698` populated broadsheet rows) and `DENTISTRY` (`1,471` populated broadsheet rows), **`100%` of positive pre-cleaning GPAs were leaked Foundation in Science (`FD*`) broadsheets** (`2,973` ME + `809` DT rows purged/stripped in Silver `STEP_10`), while all remaining native `ME*`/`DT*` broadsheet headers (`3,725` ME + `662` DT rows) are zero-calculated-credit pass/fail MPU rows (`broadsheet_clc == 0.0`, `broadsheet_gpa == 0.00`, nullified in `STEP_15`). Core Medicine and Dentistry assessments must be sourced from OAS / OBE clinical assessment feeds, not ERMS.
> - **Companion Excel Coverage Metrics (`ERMS_Bronze_Data_Dictionary.xlsx`, Sheet 3 Table 3B):** Both per-programme coverage percentages are computed at the **cleaned flat leaf-row grain** on `silver_erms_clean_flat.parquet` (`317,483` rows after `STEP_01`–`STEP_18`):
>   - **`Clean Broadsheet %`** = `count(broadsheet_gpa IS NOT NULL) / count(clean flat rows)` — measures valid, credit-bearing semester GPA coverage (`0.00–4.00`) after `STEP_10` foreign broadsheet stripping and `STEP_15` `broadsheet_clc == 0` / out-of-range nullification (so `MEDICINE` and `DENTISTRY` score `0.00%` even where zero-credit MPU `broadsheet_mark_id` headers exist).
>   - **`Exam Filled %`** = `count(exam_mark_id IS NOT NULL) / count(clean flat rows)` — measures populated exam sitting coverage (`ICA`, `EOS`, or `REOS`), independent of broadsheet calculation.
>   - *(Grain note: because the denominator is cleaned leaf rows, modules with more components carry slightly higher weight; for student-semester coverage in modeling, deduplicate to `(student_emplid, program_name, exam_semester)` first.)*

### 4.1 Student, Enrollment & Programme Metadata (8 Columns)

| # | Column Name | Raw Type | Recommended Silver Type | Missing % | Distinct | Format Regex / Non-PII Values | Business Semantics | Known Traps & Caveats |
|---:|---|---|---|---:|---:|---|---|---|
| 1 | `program_name` | `string` | `string` (categorical) | 0.00% | 24 | 24 uppercase programme names (e.g., `FOUNDATION IN SCIENCE`, `BACHELOR OF PHARMACY (HONS)`, `MEDICINE`, `DENTISTRY`) | Programme title of the module/broadsheet record. Matches 24/24 in `program-list/` CSVs. | **Curriculum boundary:** `22` `Standard` modular programmes vs. **`MEDICINE` (`hybrid`) & `DENTISTRY` (`integrated`) which contain only `9` `MPU3*` modules (`0` core `MED*`/`DNT*` courses, `0.0%` valid broadsheet GPA)**. Also maps 24 names to 25 raw `program_id`s (`489 -> 18` merged in `STEP_07`). |
| 2 | `program_id` | `string` | `int64` | 0.00% | 25 | `^\d{1,3}$` (`1` .. `493`) | ERMS internal programme surrogate key. | **`FOUNDATION IN SCIENCE` maps to both `18` and `489`** (`23,236` rows). Silver `STEP_07` remaps `489 -> 18` to enforce a strict `24:24` (`1:1`) bijection with `program_name`. |
| 3 | `program_intake_id` | `string` | `int64` | 0.00% | 135 | `^\d{3,4}$` (`340` .. `3926`) | ERMS internal surrogate ID for `(program, intake)` offering. | 135 distinct IDs (exact 1:1 count parity with `135` distinct `exam_intake_name`s) vs. 147 `student_current_intake` and 67 `broadsheet_intake_name`. |
| 4 | `student_current_intake` | `string` | `dropped` (`STEP_09`) | 0.00% | 147 | `^[A-Z]{2,5}\d{3,4}[A-Z]?$` (len 5–8; e.g., `BM124`, `BP124`, `FD125`, `NUODL124`, `PMHS926`) | Student's **current** active intake/cohort code at snapshot extraction time. | **CRITICAL LEAKAGE TRAP (`44.21%` raw / `44.19%` post-dedup mismatch vs `broadsheet_intake_name`; `32.22%` vs `exam_intake_name`):** Overwritten in place when Foundation students progress to Degree (`FD -> ME`, `FD -> BP`, etc.) or defer/transfer! **Dropped in Silver `STEP_09`** — always use `exam_intake_name` (or cleaned `broadsheet_intake_name`). |
| 5 | `student_emplid` | `string` (PII) | `string` (fixed 11-char) | 0.00% | 4,965 | `^\d{11}$` (100% start with `000`, len 11) | Primary student identifier (PeopleSoft/SLIM `EMPLID`). | **100.00% join-clean** (0 nulls, 0 non-digits, 0 leading apostrophes). Keep as `string` (never cast to `int64`, which strips leading `000`). PII — redact/hash in external ML exports. |
| 6 | `student_name` | `string` (PII) | `dropped` (`STEP_03` PII) | 0.00% | 4,950 | Free-text PII (len 5–65; 27 rows with double spaces) | Student full name from ERMS. | **Direct PII — dropped in Silver `STEP_03`.** Note `4,950` distinct names for `4,965` IDs (`15` homonym collisions; never join on name). |
| 7 | `enrollment_id` | `string` | `int64` | 0.00% (6 nulls) | 54,884 | `^\d{5,6}$` (`10707` .. `148263`) | ERMS student-module/term enrollment surrogate key. | 6 rows have `NULL` `enrollment_id` and `enrollment_semester` (flagged via `dq_missing_enrollment_header` in `STEP_08`). |
| 8 | `enrollment_semester` | `string` | `string` (ordered cat.) | 0.00% (6 nulls) | 16 | `S1`..`S10`, `SS`, `SS1`..`SS5` (`S1`: 121,441; `S2`: 77,057; `S3`: 69,453; `SS*`: 8,260) | Academic semester recorded on the enrollment header (see [§4.7 `PSXLATITEM` Table](#47-official-peoplesoft-psxlatitem-semester-codes--verified-rollup-formulas)). Aligns 100.00% with `broadsheet_semester` when populated. | **RETROACTIVE MUTATION TRAP:** Mutated in place on **`248` historical `enrollment_id`s** (out of `29,961` common IDs) between `2026-03-12` and `2026-11-23` (`CH225` `S1 -> S3` on `210` enrollments, `MCP` `S4 -> S5` on `31`, `S1 -> S2` on `7`) and differs from `exam_semester` on `2,602` rows (`605` enrollments). **Use immutable `exam_semester` (`0` mutations) as the historical assessment term key**, and never blindly `.replace('S','')` to `int` (crashes on `SS*`). |

### 4.2 Broadsheet Header & Credit / GPA / CGPA Rollups (13 Columns)

> **Structural Null Rule:** All 11 broadsheet measure/key columns (`#14–16`, `#19–26`) are **jointly `NULL` on the exact same 131,463 rows (39.54%)** where `broadsheet_type_description == "Broadsheet not calculated"`.

| # | Column Name | Raw Type | Recommended Silver Type | Missing % | Distinct | Format Regex / Non-PII Values & Ranges | Business Semantics | Known Traps & Caveats |
|---:|---|---|---|---:|---:|---|---|---|
| 14 | `broadsheet_mark_id` | `string` | `int64` | 39.54% | 7,480 | `^\d{2,5}$` (`10` .. `11397`) | Surrogate key of a computed broadsheet record. | **211 `Final Broadsheet` `(student, broadsheet_intake, broadsheet_semester)` keys have multiple `broadsheet_mark_id`s** with differing `broadsheet_cgpa` — tie-break using `MAX(broadsheet_mark_id)`. |
| 15 | `broadsheet_semester` | `string` | `string` | 39.54% | 11 | `S1`..`S7`, `SS`, `SS1`..`SS3` | Semester for which the broadsheet GPA/CGPA was calculated. | `NULL` when `Broadsheet not calculated`. 100% agrees with `enrollment_semester` when populated; differs from `module_semester` on 117 rows (0.06%). |
| 16 | `broadsheet_intake_name` | `string` | `string` | 39.54% | 67 | `^[A-Z]{2,5}\d{3,4}[A-Z]?$` (len 5–8) | Cohort header attached to the calculated semester broadsheet. | **CROSS-PROGRAMME CARTESIAN-JOIN BUG (`19,117` raw / `19,115` post-dedup rows across `454` Foundation↔Degree students):** Upstream export joins broadsheets on `(student_emplid, semester)` **without constraining `program_id`**, attaching Foundation `FD*` GPAs onto Degree modules (incl. Medicine/Dentistry!) and Degree broadsheets onto historical Foundation modules (`12,526` Cartesian duplicate rows across `3,121` duplicated `exam_mark_id`s dropped in `STEP_10a` + `6,589` singleton foreign rows [`4,385` unique] rescued across **`1,719` singleton `exam_mark_id`s** by stripping foreign `broadsheet_*` to `NULL` in `STEP_10b`). Safe as a broadsheet cohort key **only after `STEP_10` cleaning**; use `exam_intake_name` for assessment cohorting. |
| 17 | `broadsheet_type_description` | `string` | `string` (ordinal enum) | 0.00% | 4 | `Broadsheet not calculated` (131,463), `Initial Broadsheet` (99,811), `Final Broadsheet` (91,063), `Post BOE Initial Broadsheet` (10,139) | Lifecycle stage of the semester broadsheet (ranked `0..3` in Silver `STEP_12`). | **Title Case (`Post BOE`), NOT ALL-CAPS (`POST-BOE`).** **`Post BOE Final Broadsheet` has 0 rows.** `Final Broadsheet` is **not immutable** across snapshots. Multiple stages coexist per `(student, intake, semester)` (2,322 keys). |
| 18 | `historical_data` | `string` | `bool` | 0.00% | 2 | `No` (281,196; 84.58%), `Yes` (51,280; 15.42%) | Flags backfilled / historical broadsheet records vs. live ERMS-processed records. | Appears **only** in 2023–2026 cohorts (0 rows in 2021, 2022, 2027). Does not cleanly isolate legacy `P`/`F` codes (both `Yes` and `No` have `P`/`F`). |
| 19 | `broadsheet_clc` | `string` | `double` | 39.54% | 21 | `^\d+\.\d+$`; range `0.0`–`21.0`, median `16.0` (23,562 raw rows = `0.0`) | **Semester Calculated Credits** — credit hours counted in the semester GPA denominator. | **Verified formula:** `broadsheet_tgp / broadsheet_clc == broadsheet_gpa` (**100.00%**, 5,860/5,860 when `clc > 0`, max diff `0.005`). Always `<= broadsheet_tcr`. **Zero-credit rule (`STEP_15`):** When `broadsheet_clc == 0` (`23,562` raw rows; `6,907` post-`STEP_10` `gpa=0.00` + `9,508` stale `gpa>0`), broadsheets reflect uncalculated/exempt/pass-fail loads (e.g., MPU-only) and `broadsheet_gpa` must be set to `NULL` — whereas `broadsheet_clc > 0` with `gpa == 0.00` (`1,268` rows / `32` broadsheets) is a **genuine `0.00` fail**! |
| 20 | `broadsheet_cclc` | `string` | `double` | 39.54% | 67 | `^\d+\.\d+$`; range `0.0`–`117.0`, median `18.0` (23,442 raw rows = `0.0`) | **Cumulative Calculated Credits** — cumulative credit hours counted in CGPA denominator. | **Verified formula:** `broadsheet_ctgp / broadsheet_cclc == broadsheet_cgpa` (**100.00%**, 5,872/5,872 when `cclc > 0`, max diff `0.005`). When `broadsheet_cclc == 0` (`23,442` raw rows; `6,787` `cgpa=0.00` + `9,508` `cgpa>0` incl. all `1,413` `BP124` S2 `CGPA > 4.0` rows), `broadsheet_cgpa` must be set to `NULL` (`STEP_15`), preserving `522` genuine `0.00` CGPA fail rows (`cclc > 0`). Minor anomaly: `cclc > ctcr` on 62 broadsheet keys. |
| 21 | `broadsheet_tcr` | `string` | `double` | 39.54% | 21 | `^\d+\.\d+$`; range `0.0`–`21.0`, median `16.0` (12 rows = `0.0`) | **Semester Total Credits** — all attempted/registered semester credits (including uncalculated/pass-fail/exempt). | `clc < tcr` on 1,701 / 7,190 broadsheets (`tgp / tcr` matches GPA only 94.82% of the time). Use `broadsheet_clc`, not `tcr`, for GPA/CGPA rollups. |
| 22 | `broadsheet_ctcr` | `string` | `double` | 39.54% | 76 | `^\d+\.\d+$`; range `0.0`–`130.0`, median `18.0` (12,358 rows = `0.0`) | **Cumulative Total Credits** across semesters. | `cclc < ctcr` on 1,484 / 7,190 broadsheets; `ctcr == 0.0` on all 1,413 `BP124` S2 `cgpa > 4.0` bug rows. |
| 23 | `broadsheet_tgp` | `string` | `double` | 39.54% | 549 | `^\d+\.\d+$`; range `0.0`–`80.0`, median `57.9` (12,551 rows = `0.0`) | **Semester Total Grade Points** (sum of weighted quality points for calculated modules). | Numerator of `broadsheet_gpa = broadsheet_tgp / broadsheet_clc`. On the 1 `CM123` S5 bug student, `tgp = 64.7` with `clc = 16.0` → `4.04`. |
| 24 | `broadsheet_ctgp` | `string` | `double` | 39.54% | 1,687 | `^\d+\.\d+$`; range `0.0`–`463.8`, median `64.0` (23,970 rows = `0.0`) | **Cumulative Total Grade Points** across semesters. | Numerator of `broadsheet_cgpa = broadsheet_ctgp / broadsheet_cclc`. Directly enables deterministic projected-CGPA rollup in PLA! |
| 25 | `broadsheet_cgpa` | `string` | `double` | 39.54% | 334 | `^\d+\.\d+$`; p25 `2.98`, med `3.49`, p75 `3.85`, p99 `4.00`, **max `8.00`** | Cumulative Grade Point Average (0.00–4.00 scale). | **CRITICAL BUG & ZERO-CREDIT RULE:** **`1,413` rows / `87` students** have `broadsheet_cgpa > 4.0` (range **`4.86–8.00`**, `100%` `BP124` `S2` `Initial Broadsheet`, all with `ctgp=cclc=ctcr=0.0`). Silver `STEP_15` quarantines `<0`, `>4.0`, and `cgpa > 0 & cclc == 0` (`9,508` rows), sets `cclc == 0 & cgpa == 0.0` (`6,787` rows) to `NULL`, and **preserves `522` genuine `0.00` CGPA fail rows (`cclc > 0`)**. |
| 26 | `broadsheet_gpa` | `string` | `double` | 39.54% | 273 | `^\d+\.\d+$`; p25 `2.97`, med `3.53`, p75 `3.87`, p99 `4.00`, **max `4.04`** | Semester Grade Point Average (0.00–4.00 scale). | **BUG & GENUINE `0.00` FAIL DISTINCTION:** **`24` rows / `1` student** have `broadsheet_gpa = 4.04` (`CM123` `S5` `Initial Broadsheet`), plus `9,508` rows have `gpa > 0` with `clc == 0` (quarantined in `STEP_15`). When `broadsheet_clc == 0`, exported `0.00` (`6,907` post-`STEP_10` rows) means uncalculated/pass-fail and is set to `NULL` (`is_zero_clc_broadsheet`), whereas **`1,268` rows (`32` semester broadsheets) with `broadsheet_clc > 0 & broadsheet_tgp == 0` are genuine `0.00` academic failures** (never drop with `gpa > 0`!). |

### 4.3 Module Metadata & Module-Level Results (15 Columns)

| # | Column Name | Raw Type | Recommended Silver Type | Missing % | Distinct | Format Regex / Non-PII Values & Ranges | Business Semantics | Known Traps & Caveats |
|---:|---|---|---|---:|---:|---|---|---|
| 9 | `module_id` | `string` | `int64` | 0.00% | 608 | `^\d{4}$` (`3284` .. `5553`) | ERMS internal module surrogate ID. | 100% populated; 608 distinct modules matching `module_subject + module_catalog_number`. |
| 10 | `module_subject` | `string` | `string` | 0.00% | 26 | `^[A-Za-z]{2,3}$` (`FS`, `BPH`, `BBS`, `MPU`, `NDT`, `BNU`, `BPC`, `CH`, `BCM`, `FA`, `BCP`, `BBT`, `PS`, `BV`, `BA`, `MCP`, `MOC`, `BM`, `PSY`, `BDH`, `BCS`, `BSA`, `BRM`, `HSM`, `FSI`, `NBE`) | Module subject prefix. Concatenate `module_subject + module_catalog_number` to form `module_code`. | Clean uppercase alpha (0 nulls, 0 whitespace). |
| 11 | `module_catalog_number` | `string` | `string` | 0.00% | 296 | Mostly `^\d{4}$` (88.49%), plus 5–6 digit & alphanumeric codes (len 3–9) | Module catalog number (second half of `module_code`). | Keep as `string` — includes alphanumeric codes (6.23%) and leading zeros. |
| 12 | `module_title` | `string` | `string` | 0.00% | 530 | Free text (len 6–109; 528 trimmed-lower distinct) | Human-readable module title. | **Whitespace/casing defects:** 302 rows have leading/trailing spaces, 695 rows have double spaces/control chars, 2 variant pairs (`"Ethics and Laboratory Safety"` vs `"Ethics And..."`; `"Chinese Medicine Theory"` vs trailing space). |
| 13 | `module_contact_hours` | `string` | `double` (rename `module_credit_hours`) | 0.00% | 15 | `^\d{1,2}$`; range `0`–`20`, median `3` (`3`: 128k, `4`: 109k, `2`: 79k, `0`: 380) | **Module credit weight / credit hours** (despite the raw name `contact_hours`). | Empirically acts as the credit-hour multiplier in `module_gpa = module_gp * module_contact_hours` (`STEP_13` renames to `module_credit_hours`). 380 rows = `0` (non-credit/audit modules). |
| 27 | `module_mark_id` | `string` | `int64` | 19.91% | 44,360 | `^\d{5}$` (`16693` .. `93487`) | Surrogate key for a student's module-level mark record. | `NULL` on 66,199 rows (19.91%) where module grade has not yet been rolled up/tabulated. |
| 28 | `module_intake_name` | `string` | `string` | 19.91% | 120 | `^[A-Z]{2,5}\d{3,4}[A-Z]?$` | Cohort under which the module was taken. | Differs from `broadsheet_intake_name` on 12.47% of rows and from `exam_intake_name` on 2.93% (cross-cohort/repeat sittings). |
| 29 | `module_type_description` | `string` | `string` (enum) | 19.91% | 2 | `ICA/EOS` (264,341; 99.27%), `REOS` (1,936; 0.73%) | Module sitting type: regular (`ICA/EOS`) vs resit (`REOS`). | Only 1,936 `REOS` rows at module level vs 11,545 at `exam_type_description` (many REOS exams sit before module-level finalization). |
| 30 | `module_semester` | `string` | `string` | 19.91% | 17 | `S1`..`S10`, `SS`, `SS1`..`SS5`, **`"0"`** (204 rows) | Semester tag of the module mark. | **MALFORMED CODE:** `module_semester == "0"` on **204 rows** (all short semesters: `144` `SS` + `60` `SS1` across Dietetics, Chinese Med, Pharm Chem, Med Biotech; recovered from `exam_semester` in `STEP_08`). |
| 31 | `module_full_mark` | `string` | `double` | 19.91% | 4,574 | `^\d+\.\d+$`; range `0.0`–`100.0`, p25 `70.0`, med `78.67`, p75 `85.5` | Overall module percentage score (0–100 scale). | **Verified rollup:** `module_full_mark = ICA.exam_weightage_mark + EOS.exam_weightage_mark` (**`96%–100%` exact** across standard programmes; `99.0%–99.4%` overall on full-weight non-REOS standard modules). Clean range (`0` rows > 100.0; `1,387` rows = `0.0`). |
| 32 | `module_gp` | `string` | `double` (rename `module_grade_point`) | 19.91% | 11 | `{4.0, 3.7, 3.3, 3.0, 2.7, 2.3, 2.0, 1.7, 1.5, 1.0, 0.0}` | **Module Grade Point (0.0–4.0 scale)** corresponding to `module_grade`. | **CRITICAL NAMING TRAP:** **`module_gp` is the 0.0–4.0 grade point** — renamed `module_grade_point` in Silver `STEP_13` so it is never confused with `module_gpa`! |
| 33 | `module_gpa` | `string` | `double` (rename `module_quality_points`) | 19.91% | 78 | `^\d+\.\d+$`; range `0.0`–**`80.0`**, median `11.1`, **258,347 rows > 4.0** | **Module Weighted Quality Points** (`module_gp * module_contact_hours`), **NOT** a 0–4 GPA! | **CRITICAL NAMING TRAP:** Renamed `module_quality_points` in Silver `STEP_13`. Matches `module_gp * module_contact_hours` within `0.01` on **99.163%** (264,047 / 266,277) of raw rows; **2,230 mismatches** (max diff `48.0`, flagged `dq_module_quality_points_mismatch`) in Pharm Chem (1,239), Pharmacy (620), Chinese Med (329), Psychology (42). |
| 34 | `module_grade` | `string` | `string` (enum) | 19.92% | 12 | `A`, `A-`, `B+`, `B`, `B-`, `C+`, `C`, `C-`, `D+`, `D`, `F`, **`AVR`** (776) | Final module letter grade. | Contains non-letter code **`AVR`** (776 rows); **`OR` never appears here** (0 rows). 44 rows have `module_mark_id` populated but `module_grade` null. |
| 35 | `module_absent_with_valid_reason` | `string` | `bool` | 0.00% | 2 | `No` (331,710), `Yes` (766) | Flags whether student had Absent with Valid Reason (AVR) at module level. | Clean 2-value enum (`Yes`/`No`). Note 766 `Yes` vs 776 `module_grade == 'AVR'` (10-row discrepancy). |
| 36 | `module_status` | `string` | `string` (normalized enum) | 19.91% | 5 | `PASS` (194,365), `P` (60,974), `FAIL` (7,979), `F` (2,183), `AVR` (766) | Pass/fail outcome of the module. | **MIXED CODES:** Uses both `PASS`/`P` and `FAIL`/`F` across **both** `historical_data='Yes'` (32.9k `P/F`) and `'No'` (30.2k `P/F`). Must normalize `P -> PASS`, `F -> FAIL` in Silver. |

### 4.4 Exam-Level Results (11 Columns)

| # | Column Name | Raw Type | Recommended Silver Type | Missing % | Distinct | Format Regex / Non-PII Values & Ranges | Business Semantics | Known Traps & Caveats |
|---:|---|---|---|---:|---:|---|---|---|
| 37 | `exam_map_id` | `string` | `int64` | 0.00% | 3,063 | `^\d{2,4}$` (`36` .. `3881`) | Surrogate ID mapping a module offering to an exam category (`ICA`/`EOS`/`REOS`). | 100% populated; part of full surrogate hierarchy key. |
| 38 | `exam_intake_name` | `string` | `string` | 0.00% | 135 | `^[A-Z]{2,5}\d{3,4}[A-Z]?$` | **Authoritative historical sitting cohort** under which the exam was taken. | **`100.00%` populated**, **`0` mutations across `46,555` common `exam_mark_id`s** (`2026-03-12` → `2026-11-23`), **`135/135` valid** in `SLIM_Intake_ProgName_List.csv`, and **`100.0000%` (`0` mismatches) match to `program_name`**. Primary cohort key across assessment features; `~2.9%` of rows (`9,213` post-dedup / `9,099` clean rows across `183` students) reflect repeat/deferred sittings in a junior intake (`is_repeat_or_deferred_intake` vs `program_entry_intake` in `STEP_09`). |
| 39 | `exam_semester` | `string` | `string` | 0.00% | 17 | `S1`..`S10`, `SS`, `SS1`..`SS5`, **`"2"`** (95 rows) | **Authoritative immutable sitting semester** of the exam (see [§4.7 `PSXLATITEM` Table](#47-official-peoplesoft-psxlatitem-semester-codes--verified-rollup-formulas)). | **`100.00%` populated** and **mutated `0` times across `46,555` common `exam_mark_id`s** (`Mar → Nov 2026`, unlike `enrollment_semester` which mutated on `248` enrollments!). Only defect is malformed `"2"` (missing `"S"` prefix) on **95 rows** (Chinese Med 69, Pharm Chem 26; `95/95` confirmed `'S2'` and repaired in `STEP_08`). |
| 40 | `exam_type_description` | `string` | `string` (enum) | 0.00% (3 nulls) | 3 | `ICA` (209,583; 63.0%), `EOS` (111,345; 33.5%), `REOS` (11,545; 3.5%) | Exam category: In-Course Assessment (`ICA`), End-of-Semester (`EOS`), or Resit (`REOS`). | Core discriminator for formative vs. summative PLA features and academic-risk outcome states. |
| 41 | `exam_weightage` | `string` | `double` | 0.00% | 11 | `{10, 20, 25, 30, 35, 40, 50, 60, 70, 80, 100}` (2 decimals; med `50.00`) | Percentage weight of this exam category toward the module total. | Clean `10.00`–`100.00` (0 nulls, 0 zeros, 0 values > 100). |
| 42 | `exam_mark_id` | `string` | `int64` | 8.54% | 88,534 | `^\d{4,6}$` (`2713` .. `105560`) | Surrogate key for a student's exam-level result. | `NULL` on 28,394 rows (8.54%) where exam mark has not been entered/calculated. `100.00%` (`88,534`) preserved in Silver (`1,719` singleton cross-programme IDs rescued in `STEP_10b`). |
| 43 | `exam_total_paper_mark` | `string` | `dropped` (`STEP_16`) | 8.54% | 516 | `^\d+\.\d+$`; **99.0% literal `0.0`** (301,104/304,082), max **`173.0`** | Raw paper total at exam level (rarely populated; mostly dummy `0.0`). | **Dropped in Silver `STEP_16`** (`99.02%` raw / `98.98%` post-dedup zero, 31 rows > 100). Use `exam_percentage_mark` or `exam_weightage_mark`. |
| 44 | `exam_weightage_mark` | `string` | `double` | 8.54% | 6,245 | `^\d+\.\d+$`; range `0.0`–`100.0`, p25 `32.0`, med `42.02`, p75 `50.37` | Weighted contribution of this exam toward the 100-point module mark (`<= exam_weightage`). | **Verified rollups:** `exam_weightage_mark = SUM(component_weightage_mark)` (**`98.3%–99.6%` exact** on standard multi-component exams; `95.8%` across all `88,499` calculated exams), and `ICA.exam_weightage_mark + EOS.exam_weightage_mark = module_full_mark` (**`96%–100%` exact** on standard programmes). |
| 45 | `exam_percentage_mark` | `string` | `double` | 8.54% | 4,674 | `^\d+\.\d+$`; p25 `70.9`, med `80.35`, p75 `87.0`, p99 `98.0`, **max `3703.33`** | Student's percentage score on the exam (`0–100%` expected). | **OUTLIER BUG:** **43 rows > 100.0%** (max `3,703.33%`; Pharm Chem 38, Nursing-ODL 4, Chiropractic 1). Quarantined to `NULL` (`dq_exam_pct_quarantined`) in `STEP_16`. |
| 46 | `exam_grade` | `string` | `string` (enum) | 8.59% | 13 | `A`..`F`, **`AVR`** (1,295), **`OR`** (526) | Exam-level letter grade. | **CRITICAL SEMANTIC TRAP:** **`OR` (526 rows, 423 in FIS) is NOT purely a pass** — paired `module_grade` is **`F` on 137 rows**, blank on 231, `A–D` on 158! Requires Exam Unit definition. |
| 47 | `exam_absent_with_valid_reason` | `string` | `bool` | 0.00% | 2 | `No` (331,049), `Yes` (1,427) | Flags AVR at the exam sitting level. | Clean 2-value enum. Higher count than `exam_grade == 'AVR'` (1,295) by 132 rows. |

### 4.5 Component-Level Results (11 Columns)

| # | Column Name | Raw Type | Recommended Silver Type | Missing % | Distinct | Format Regex / Non-PII Values & Ranges | Business Semantics | Known Traps & Caveats |
|---:|---|---|---|---:|---:|---|---|---|
| 48 | `component_assessment_id` | `string` | `int64` | 0.29% | 217 | `^\d{1,3}$` (`4` .. `260`) | Surrogate ID for the assessment component type. | Missing on 965 rows (0.29%). Re-added in Era 10 (`2026-03-12`) after being dropped in Era 8–9. |
| 49 | `component_assessment_name` | `string` | `string` | 0.29% | 202 | Assessment types (top: `MCQ` 57.4k, `SAQ` 46.5k, `PRACTICAL REPORT` 28.4k, `CLASS TEST` 27.8k, `ASSIGNMENTS` 26.7k) | Name of the assessment component within `ICA`/`EOS`/`REOS`. | **NBSP & CASING BUG:** **4,993 rows** have leading/trailing whitespace including **non-breaking space `\u00a0`** (`"REFLECTION\u00a0"` 1,197 vs `"REFLECTION"` 152) and `"ORAL PRESENTATION"` (8,323) vs `"Oral Presentation"` (17). Normalize `\u00a0` → space, `.strip()`, `.upper()`. |
| 50 | `component_semester` | `string` | `string` | 0.29% | 17 | `S1`..`S10`, `SS`, `SS1`..`SS5`, **`"2"`** (46 rows) | Semester of the component assessment. **`100.00%` identical to `exam_semester`** whenever populated (immutable longitudinally). | **MALFORMED CODE:** `component_semester == "2"` on **46 rows** (all Chinese Medicine; repaired `'2' -> 'S2'` in `STEP_08`). |
| 51 | `component_mark_id` | `string` | `int64` | 7.77% | 197,332 | `^\d{3,6}$` (`683` .. `237387`) | Surrogate key for a student's component mark record. | `NULL` on 25,842 rows (exact match with `Component Not Calculated`). |
| 52 | `component_type_description` | `string` | `string` (enum) | 0.00% | 2 | `Component Calculated` (306,634; 92.23%), `Component Not Calculated` (25,842; 7.77%) | Whether the component mark has been calculated/published. | Clean 2-value flag; 1:1 with non-null `component_mark_id`. |
| 53 | `component_total_paper_mark` | `string` | `double` | 7.77% | 4,907 | `^\d+\.\d+$`; range `0.0`–`772.0`, med `30.0`, p75 `75.0`, p99 `100.0` | Raw score / paper denominator mark (715 rows > 100 — legitimate for >100-pt papers). | Do **not** assume max is 100; use `component_percentage_mark` for normalized scoring. |
| 54 | `component_weightage_mark` | `string` | `double` | 7.77% | 5,897 | `^\d+\.\d+$`; range `0.0`–`97.0`, med `17.5`, p75 `25.0` (len up to 15 due to float precision) | Weighted mark contributed by this component toward parent `exam_weightage_mark`. | **Verified rollup:** `SUM(component_weightage_mark) == exam_weightage_mark` (**`98.3%–99.6%` exact** across standard multi-component exams). Clean `0.0`–`97.0`. |
| 55 | `component_percentage_mark` | `string` | `double` | 7.77% | 3,977 | `^\d+\.\d+$`; p25 `70.0`, med `80.0`, p75 `90.0`, p99 `100.0`, **max `7406.67`** | Student's percentage score on the component (`0–100%` expected). | **OUTLIER BUG:** **72 rows > 100.0%** (max `7,406.67%`; FIS 38, Pharm Chem 19, FIA 6, Nursing-ODL 4, Chiro 3, Pharmacy 2). Quarantined to `NULL` (`dq_component_pct_quarantined`) in `STEP_16`. |
| 56 | `component_grade` | `string` | `string` (enum) | 8.19% | 11 | `A`, `A-`, `B+`, `B`, `B-`, `C+`, `C`, `C-`, `D+`, `D`, `F` | Component letter grade. | Clean 11-grade scale (0 `OR`, 0 `AVR` — AVR rows have `component_grade = NULL` and `component_status = 'AVR'`, explaining the 1,403-row gap vs `component_mark_id`). |
| 57 | `component_status` | `string` | `string` (enum) | 7.78% | 3 | `PASS` (285,624), `FAIL` (19,609), `AVR` (1,379) | Component pass/fail/AVR outcome. | Clean 3-value enum (no `P`/`F` ambiguity here). Useful fallback when `component_grade` is `NULL` (e.g., AVR). |
| 58 | `component_absent_with_valid_reason` | `string` | `bool` | 0.00% | 2 | `No` (331,097), `Yes` (1,379) | Flags AVR at the component level. | Clean 2-value enum; exact 1:1 match (`1,379`) with `component_status == 'AVR'`. |

### 4.6 Child-Component-Level Results (9 Columns)

> **Sparsity Note:** Child components only exist for multi-part assessments (populated on ~`8.8%` of rows overall; highest in Nursing-ODL 53.1%, Nursing 21.1%, Chinese Med 16.3%, Med Biotech 14.3%, FIS 12.1%; `0.0%` in Medicine, Dentistry, Biomed, Pharm Chem, Psychology).

| # | Column Name | Raw Type | Recommended Silver Type | Missing % | Distinct | Format Regex / Non-PII Values & Ranges | Business Semantics | Known Traps & Caveats |
|---:|---|---|---|---:|---:|---|---|---|
| 59 | `child_component_assessment_name` | `string` | `string` | **95.41%** | 31 | Top: `MCQ` (6,691), `SAQ` (5,921), `ASSIGNMENT 1/2`, `OSPE`, `Practical Report 1/2`, `DOPS 1..6` | Sub-component label within a parent component. | **Missing on 13,980 rows that DO have `child_component_mark_id`** *(while 34 rows have `child_component_assessment_name` populated with `child_component_mark_id` NULL; net difference 13,946)*. 2 casing pairs (`Practical Report 1/2` vs `PRACTICAL REPORT 1/2`). Also the sole differing column in all **17 non-exact surrogate-ID duplicate groups**. |
| 60 | `child_component_semester` | `string` | `string` | 91.05% | 14 | `S1`..`S10`, `SS1`..`SS4` | Semester of the child component. **`100.00%` identical to `component_semester` & `exam_semester`** whenever populated (`0` longitudinal mutations). | Clean (no `"0"` or `"2"`). Slightly more populated (29,741) than `child_component_mark_id` (29,215). |
| 61 | `child_component_mark_id` | `string` | `int64` | 91.21% | 10,335 | `^\d{3,5}$` (`231` .. `13438`) | Surrogate key for a child-component mark. | 10,335 distinct IDs across 29,215 populated rows (repeated across broadsheet lifecycle stages). |
| 62 | `child_component_total_paper_mark` | `string` | `double` | 91.21% | 136 | `^\d+\.\d+$`; range `0.0`–`100.0`, med `50.0` | Raw paper mark for child component. | Clean `0.0`–`100.0`. |
| 63 | `child_component_weightage_mark` | `string` | `double` | 91.21% | 477 | `^\d+\.\d+$`; p25 `6.0`, med `8.75`, p75 `10.0`, p99 `32.67`, **max `1111.0`** | Weighted mark contributed by child component. | **OUTLIER BUG:** 9 rows > 100.0 (max `1,111.0` in Foundation in Arts; quarantined to `NULL` in `STEP_16`). |
| 64 | `child_component_percentage_mark` | `string` | `double` | 91.21% | 242 | `^\d+\.\d+$`; p25 `65.0`, med `80.0`, p75 `90.0`, p99 `100.0`, **max `22220.0`** | Child-component percentage score (`0–100%` expected). | **OUTLIER BUG:** **9 rows > 100.0%** (max **`22,220.0%`**, 100% in `FOUNDATION IN ARTS`). Quarantined to `NULL` in `STEP_16`. |
| 65 | `child_component_grade` | `string` | `string` (enum) | 91.28% | 12 | `A`..`F`, **`OR`** (313) | Child-component letter grade. | Contains **`OR`** (313 rows). No `AVR` (null when AVR). |
| 66 | `child_component_status` | `string` | `string` (enum) | 91.22% | 4 | `PASS` (25,930), `FAIL` (3,050), `AVR` (217), **`ABSENT`** (9) | Child-component outcome status. | Only level containing **`ABSENT`** (9 rows — likely unexcused absence vs. `AVR`). |
| 67 | `child_component_absent_with_valid_reason` | `string` | `bool` | 0.00% | 2 | `No` (332,250), `Yes` (226) | Flags AVR at the child-component level. | Clean 2-value enum (`Yes` = 226 vs `child_component_status == 'AVR'` 217 + `'ABSENT'` 9 = 226!). |

### 4.7 Official PeopleSoft `PSXLATITEM` Semester Codes & Verified Rollup Formulas

#### A. Official PeopleSoft `PSXLATITEM` (`ACADEMIC_LEVEL` / `ACAD_LEVEL`) Semester Translation Table

All ERMS semester columns (`exam_semester`, `component_semester`, `child_component_semester`, `module_semester`, `broadsheet_semester`, `enrollment_semester`) inherit IMU PeopleSoft Campus Solutions (SLIM) **`PSXLATITEM`** (*PeopleSoft Translate Item* — the ERP's system code-to-label lookup table storing `XLATLONGNAME` / `XLATSHORTNAME` for active coded fields) definitions under `FIELDNAME IN ('ACADEMIC_LEVEL', 'ACAD_LEVEL')` and `EFF_STATUS = 'A'`, verified against local HR/Campus Solutions extract `DataForge/HRCSX/20260609/PSXLATITEM_202606091515.csv` *(note: `SS5` is absent from that June 2026 extract but appears in live ERMS Nursing-ODL records)*:

| ERMS Semester Code | Official `PSXLATITEM` / Deanery Definition | Silver `semester_track` | Silver `semester_number` | Chronology & Cleaning Rules (`STEP_08`) |
|---|---|---|---:|---|
| **`S1` .. `S10`** *(defined up to `S16`)* | **`Semester 1` .. `Semester 10`** *(PeopleSoft defines `S1..S16`)* | `REGULAR` | `1 .. 10` | Standard long semesters. Raw truncated `'2'` in `exam_semester` (`95` rows) and `component_semester` (`46` rows) is repaired `'2' -> 'S2'`. |
| **`SS`** | **`Short Semester`** *(unnumbered)* | `SHORT` | `<NA>` | Inter-semester short term (`4,796` post-dedup rows; e.g., Foundation / Degree summer or bridge terms). Raw `module_semester == '0'` (`144` rows) recovered to `'SS'`. |
| **`SS1` .. `SS4`** | **`Short Semester 1` .. `Short Semester 4`** | `SHORT` | `1 .. 4` | Numbered `PSXLATITEM` short semesters. Raw `module_semester == '0'` (`60` rows) recovered to `'SS1'`. |
| **`SS5`** | **`Short Semester 5`** *(confirmed in Nursing-ODL Year 5 Deanery Table 4)* | `SHORT` | `5` | Valid Year-5 short semester in `BACHELOR OF NURSING (HONS)-ODL`. |

> **Chronological Slot Caveat:** `SS` and `SS1..SS5` are **inter-semester short terms whose exact chronological position between regular `S*` semesters varies by programme curriculum** (e.g., `S1 → S2 → SS1 → S3` vs. `S1 → SS → S2`). Never strip `'S'` to cast directly to integer (`int(sem.replace('S',''))` crashes on `SS*`); always use immutable `exam_semester` together with Silver `(semester_track, semester_number)` or programme-specific curriculum sequences.

#### B. Empirically Verified Assessment & GPA Hierarchy Rollup Formulas

| Hierarchy Rollup Identity | Exact Formula | Empirical Match Rate (`broadsheet_20261123`) | Edge Cases & Silver Safeguards |
|---|---|---|---|
| **Component → Exam** | `exam_weightage_mark = SUM(component_weightage_mark)` | **`98.3%–99.6%` exact** on standard multi-component exams (`95.8%` across all `88,499` fully calculated exams) | Excludes rows where `component_type_description == 'Component Not Calculated'`. |
| **Exam (`ICA + EOS`) → Module** | `module_full_mark = ICA.exam_weightage_mark + EOS.exam_weightage_mark` | **`96%–100%` exact** across `22` `Standard` modular programmes (`99.0%–99.4%` overall across `37,380` full-weight non-REOS standard modules) | `REOS` resits replace/cap failed `EOS` marks under BOE rules rather than adding linearly. |
| **Module GP → Quality Points** | `module_gpa` *(Silver: `module_quality_points`)* `= module_gp × module_contact_hours` | **`99.16%` exact** (`264,047 / 266,277` raw rows within `0.01`) | `2,230` rows (`643` module records across Pharm Chem, Pharmacy, Chinese Med, Psychology) flagged `dq_module_quality_points_mismatch`. |
| **Module → Semester GPA** | `broadsheet_gpa = ROUND(broadsheet_tgp / broadsheet_clc, 2)` | **`100.00%` exact** (`5,860 / 5,860` broadsheets with `clc > 0`, max diff `0.005`) | When `broadsheet_clc == 0`, set `broadsheet_gpa = NULL` (`STEP_15`); when `clc > 0 & tgp == 0`, **`0.00` is a genuine academic fail** (`1,268` rows / `32` broadsheets). |
| **Semester → Cumulative CGPA** | `broadsheet_cgpa = ROUND(broadsheet_ctgp / broadsheet_cclc, 2)` | **`100.00%` exact** (`5,872 / 5,872` broadsheets with `cclc > 0`, max diff `0.005`) | Enables deterministic projected-CGPA calculation in PLA; `cclc == 0` (incl. `1,413` `BP124` S2 `CGPA > 4.0` bug rows) nullified in `STEP_15`. |

---

## 5. Secondary Prefixes Dictionary

### 5.1 `latest/MM_Combined.parquet` (Active — Mentor-Mentee Interim Export)
- **Stats (2026-11-22):** `331,337` rows × `25` `string` columns; **36,365 exact duplicate rows** (caused by dropping all 9 `child_component_*` columns and surrogate IDs without deduplicating); **1,139 fewer rows** and **2 fewer students** (`4,963` vs `4,965`) than `broadsheet_20261123.parquet` (deltas across FIS -743, Chiro -112, Biomed -66, Pharmacy -58, Chinese Med -56, FIA -49, Psych -48, Medicine -7).
- **Columns (25):** `student_emplid` (PII), `student_name` (PII), `enrollment_semester`, `program_name`, `module_subject`, `module_catalog_number`, `module_title`, `broadsheet_semester` (39.63% null), `broadsheet_intake_name`, `broadsheet_type_description`, `broadsheet_gpa`, `broadsheet_cgpa`, `module_intake_name`, `module_semester`, `module_type_description`, `module_grade`, `exam_intake_name`, `exam_semester`, `exam_type_description`, `exam_grade`, `component_assessment_name`, `component_type_description`, `component_grade`, `component_status`, **`advisor_email`** (PII, 0.36% missing, 296 distinct emails — joined from SLIM).
- **PLA Guidance:** **Do NOT use `latest/MM_Combined.parquet` for PLA.** It drops all credit/GP columns (`clc/cclc/tcr/ctcr/tgp/ctgp`), all numeric percentage/weightage marks, all AVR flags, all surrogate IDs, and introduces 36,365 duplicate rows.

### 5.2 `latest-obe/latest-obe.parquet` (Stale — Last Modified `2026-07-23`)
- **Stats:** `214,867` rows × `11` Arrow `large_string` columns; **68,783 exact duplicate rows**; `4,204` distinct students.
- **Columns (11):** `student_emplid`, `student_name`, `exam_intake_name`, `enrollment_semester`, `programme_name` (UK spelling!), `module_subject`, `module_catalog_number`, `module_title`, `component_assessment_name`, `component_percentage_mark`, `component_grade`.
- **PLA Guidance:** Stale one-off OBE extract; ignore.

### 5.3 `program-list/*.csv` (Static Reference Lookups — Last Modified `2026-08-04`)

| File | Rows × Cols | Columns | Coverage vs. `broadsheet_20261123.parquet` & Notes |
|---|---:|---|---|
| `SLIM_Intake_ProgName_List.csv` | 565 × 4 (`utf-8`, 0 dups) | `INTAKE`, `EFFDT`, `PROG_DESCR`, `ACAD_LEVEL_BOT` (6.55% null) | Matches **24/24** ERMS `program_name` (`PROG_DESCR` has 53 distinct), **`135/135` (`100.00%`) `exam_intake_name`s**, and **145/147** `student_current_intake`s (2 unmatched). Note: `EFFDT` is corrupted to literal `"00:00.0"` on all 565 rows (Excel export truncation). |
| `erms-module-list.csv` | 1,298 × 4 (`utf-8`, 0 dups) | `exam_intake_name`, `program_name`, `module_code`, `module_title` | Matches **24/24** `program_name`, **117/147** intakes (30 newer intakes missing since Aug 2026), and **564/608** `module_code`s (44 missing). |

### 5.4 `my-imu/` (Stale Legacy — `2025-07-11` .. `2025-10-03`)
- Contains `my-imu/latest/` (9 school-split parquets: `MASTER.parquet` [5,222 rows × 30 cols, 7 dups], `CPU.parquet` [1,186], `SACM.parquet` [912], `SOHS.parquet` [681, 18 dups], `SOPSS.parquet` [65], `SOBT.parquet` [63], `SOHS-REOS.parquet` [56], `REOS-Hold.parquet` [7], `Data Val List.parquet` [34 × 1]) and `my-imu/parquet/` (58 historical files).
- Legacy 29–30 column flat MyIMU schema (`Upload_Date`, `Release_Date`, `Student_ID`, `Name`, `Acad_Prog`, `Acad_Plan`, `Admit_Term`, `Req_Term`, `Semester`, `Cohort_Tag`, `Gender`, `Nationality`, `Sponsor`, `Module_Code`, `Module_Name`, `Assessment`, `Grade`, `Outcome`, `GPA`, `CGPA`, `Min`, `Max`, `Average`, `Stdev`, `Mentor`, `Programme_Name`, `Academic_Period`, `Credit_Unit`, `Remarks`, `School`). Discontinued Oct 2025.

### 5.5 `temp/` (Stale Bloat & Security Risk — `2025-10-07` .. `2025-10-24`)
- **`temp/combined/` (2,595.80 MiB / 2.54 GiB; 211 objects):** 105 uncleaned Athena query result CSVs + 105 `.metadata` files, including a **1,617.03 MiB (1.58 GiB)** cartesian ERMS×SLIM join CSV, two **406.98 MiB** join CSVs, and a **157.10 MiB unredacted SLIM PII CSV** (`Get latest dataset from bucket/...csv`) containing `nricpsprt`, `birthdate`, `address1..4`, `mobile`, `homephone`, `emer_phone`, `email_addr`. **Recommend immediate purge after Data Engineering confirmation.**
- **`temp/erms_manual/` (0.23 MiB; 5 Parquet files):** Early Oct 2025 manual Excel-to-Parquet tests (`BP124 1`, `FD125`, `FA125`, `FA125 Semester 2`) with inconsistent typed schemas (`int64`/`double`/`string`, `student_emplid` cast to `int64` dropping leading zeros, phantom column `exam_assessment_name.1`). Ignore and purge.

---

## 6. Data Grain, Hierarchical Keys & Cross-Source Join Keys

### 6.1 Denormalized Grain & Uniqueness Profile (`broadsheet_20261123.parquet`, 332,476 rows)

A single row in `erms-parquet/broadsheet.parquet` represents the **Cartesian/hierarchical join of 5 granularity levels**:
`Student × Enrollment × Broadsheet (Lifecycle Stage) × Module × Exam × Component × [Optional Child Component]`.

| Candidate Key | Columns | Unique Keys | Duplicate Rows | Dup Rate | Avg Rows / Key | Interpretation |
|---|---|---:|---:|---:|---:|---|
| **Full row** | All 67 columns | 332,230 | **246** | 0.074% | 1.00 | 246 exact duplicate rows (100% Foundation in Science, no child components). |
| **All 11 surrogate IDs** | `enrollment_id, program_id, program_intake_id, module_id, broadsheet_mark_id, module_mark_id, exam_map_id, exam_mark_id, component_assessment_id, component_mark_id, child_component_mark_id` | 332,213 | **263** | 0.079% | 1.00 | 246 exact dups + **17 non-exact collisions** differing solely in `child_component_assessment_name`. |
| **Mark IDs + Student** | `student_emplid` + 5 `*_mark_id`s | 309,774 | 22,702 | 6.828% | 1.07 | Insufficient when `*_mark_id`s are `NULL` (`Not Calculated` rows). |
| **Natural full hierarchy** | `student_emplid`, `broadsheet_*`, `module_*`, `exam_*`, `component_*`, `child_component_*` (15 natural cols) | 291,994 | **40,482** | **12.176%** | 1.14 | **Never deduplicate leaf rows on natural keys alone** — multiple components/assessments share names or have null child names. |
| **Natural module level** | `student_emplid, broadsheet_intake_name, broadsheet_semester, broadsheet_type_description, module_subject, module_catalog_number, module_type_description` | 74,490 | 257,986 | 77.595% | 4.46 | ~4.5 exam/component rows per student-module-stage. |
| **Student × Broadsheet Stage** | `student_emplid, broadsheet_intake_name, broadsheet_semester, broadsheet_type_description` | 11,571 | 320,905 | 96.520% | 28.73 | ~28.7 rows per student-semester-stage (`7,190` calculated broadsheets; `211` have >1 `broadsheet_cgpa` due to multiple `broadsheet_mark_id`s). |
| **Student × Broadsheet Semester** | `student_emplid, broadsheet_intake_name, broadsheet_semester` | **9,163** | 323,313 | 97.244% | 36.28 | Target grain for semester GPA/CGPA forecasting (`2,322` span >1 `broadsheet_type_description`). |

### 6.2 Cross-Source Join Keys

| Target System / Dataset | ERMS Join Key(s) | Target Join Key(s) | Join Hygiene & Normalization Rules |
|---|---|---|---|
| **SLIM (`s3://prod-pla/student-info-latest/slim-*-latest.parquet`)** | `student_emplid` (`string`, 11 digits) | `emplid` / `EMPLID` (`str.strip().str.zfill(11)`) | **100% format-clean in ERMS.** Deduplicate SLIM snapshot to 1 row/student or as-of term (`STRM`) before joining to prevent row fan-out. |
| **SLIM Program Info (`prod-bronze-slim/my-imu-studentprograminfo/latest/StudentProgramInfo.parquet`)** | `student_emplid` | `EMPLID` (dedup by `MAX(STRM)`) | Historical join rate ~96.2% in `pla-mm-metric-testing`; sanitize blank-string advisor fields (`"" -> NULL`). |
| **Attendance Parquets (MyIMU / Timetable)** | `(student_emplid, module_subject + module_catalog_number)` | `(StudentID.lstrip("'").zfill(11), ModuleCode.strip())` | Attendance `StudentID` carries a leading apostrophe (`'000...`) that must be stripped before joining. |
| **Library KOHA (`s3://prod-pla/library-latest/koha-enriched-with-student.parquet`)** | `student_emplid` | `student_id` (`.astype(str).str.strip().str.zfill(11)`) | Same 11-digit zero-padded ID format used in `Recommendation.ipynb`. |
| **Downstream PLA Splits (`s3://prod-pla/exam-results-latest/erms-*.parquet` & `gpa_cgpa_latest.parquet`)** | `(student_emplid, module_code, enrollment_semester)` / `(student_emplid, broadsheet_semester)` | `(student_emplid, module_code, enrollment_semester)` / `(student_id, semester)` | Downstream splits are derived daily from `erms.obeerms_parquet` via 5 Lambdas (1:00–1:10 PM MYT). Note `gpa_cgpa_latest.parquet` can contain duplicate `(student_id, semester)` rows across cohorts. |
| **OBE Gold (`s3://gold-erms-component-marks-grade/`)** | `(student_emplid, exam_intake_name, enrollment_semester, module_code, component_assessment_name)` | Same (via `transform-erms-obe-format` Lambda, 11:00 AM MYT) | Caution: `obe-project/README.md` documents `student_current_intake`, whereas live Lambda queries `exam_intake_name` (the latter is correct). |
