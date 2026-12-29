# ERMS Bronze Exploration & PLA Usability Report (`s3://prod-bronze-erms`)

> **Audit Date:** 2026-11-23 | **Scope:** Full S3 inventory (689 objects, 4.43 GiB), Glue catalog (`erms` DB + crawlers + 8 views), all 396 `erms-parquet/` Parquet footers (`2025-10-23` .. `2026-11-23`), deep zero-PII profiling of 35 downloaded S3 samples including latest `broadsheet_20261123.parquet` (`332,476` rows × `67` cols, `4,965` students, `24` programmes, `147` intakes).  
> **Companion Artifacts:** [ERMS Data Dictionary](prod-bronze-erms.md) | [Zero-PII Profiling Script](../../scripts/profile_erms_bronze.py)

---

## Executive Verdict

This report answers the three core feasibility questions for adopting `s3://prod-bronze-erms` as the authoritative exam-results backbone for `imu-pla-sagemaker`:

| Question | Verdict | Summary of Empirical Evidence |
|---|---|---|
| **1. Is it stable across cohorts & time?** | **Conditionally Stable (Era 10 only; NOT immutable)** | **Schema:** After 9 breaking refactors between Oct 2025 and Mar 2026, Era 10 (`2026-03-12` .. `2026-11-23`, 257 consecutive days) has had **zero schema drift** (67 all-string columns).<br>**Cohorts & Time:** **Not uniform across cohorts** (2021–2022 cohorts have 0%–4.9% broadsheet GPA coverage vs. 46.9%–67.7% for 2023–2026), **not uniform across programmes** (`Broadsheet not calculated` ranges from 0% to 100%), **`student_current_intake` is overwritten on 44.21% of rows** (severe cohort leakage), and **`Final Broadsheet` records mutate retroactively** across snapshots. |
| **2. Is it clean?** | **No — Raw Bronze requires a strict Silver cleaning layer** | **13 verified defect classes** in the latest snapshot: all columns stored as `string`; `broadsheet_cgpa > 4.0` (`4.86–8.00`, 87 Pharmacy students); `broadsheet_gpa = 4.04` (1 Chinese Med student); percentage marks up to `22,220%`; critical `module_gp` vs. `module_gpa` naming trap; 246 exact duplicates + 17 surrogate-ID collisions + 211 multi-CGPA `Final Broadsheet` keys; mixed `PASS/P` & `FAIL/F`; malformed semesters (`"0"`, `"2"`); non-breaking space `\u00a0` in assessment names; ambiguous `OR` grade; duplicate `program_id` (`18`/`489`); and broken Glue views + 2.54 GiB (`2,596 MiB`) `temp/` bloat with unredacted SLIM PII CSV. |
| **3. Can PLA use it — and how?** | **YES — High-Value Upgrade over `*_semester_combined.xlsx` once cleaned** | **Strongly recommended to replace legacy Excel workbooks**, provided PLA builds a deterministic **Bronze → Silver layer**. ERMS uniquely unlocks: (a) **verified credit-hour & grade-point rollups** (`tgp/clc == gpa` & `ctgp/cclc == cgpa` at **100.00%** accuracy) solving PLA's projected-CGPA blocker; (b) **100%-clean 11-digit `student_emplid`** join keys; and (c) **ICA/EOS/REOS + component/child-component + AVR signals** that transform PLA from coarse semester-GPA regression into granular, actionable early-warning study support. |

---

## Part 1: Stability & Cohort / Temporal Drift

### 1.1 Schema & Operational Stability (10 Eras across 396 Daily Snapshots)

Full footer inspection of all **396** files under `s3://prod-bronze-erms/erms-parquet/` (`2025-10-23` to `2026-11-23`) shows:
- **Near-continuous daily ingestion:** Only **1 missing partition date** in 397 calendar days (`2026-02-08`).
- **All-string Parquet storage:** Every column in every file across all 10 eras is written as Arrow `string` (no typed integers, floats, dates, or booleans).
- **Two distinct stability regimes:**
  - **Volatile Bootstrap Period (Eras 1–9, `2025-10-23` .. `2026-03-11`, 139 files):** 9 schema changes (`40 → 43 → 57 → 58 → 58 → 60 → 52 → 52 → 66` cols), wide row-count swings (`61k → 312k → 84k` in Oct–Nov 2025; `124k → 182k → 125k` on Mar 3–6, 2026), and transient duplicate spikes (`9,344` in Era 1; `2,024` in Era 9).
  - **Stable Production Regime (Era 10, `2026-03-12` .. `2026-11-23`, 257 files):** **Zero schema drift** (fixed 67 columns) and near-monotonic growth (min `135,580`; starting at `135,586` rows / `3,748` students / `23` programmes / `117` intakes up to `332,476` rows / `4,965` students / `24` programmes / `147` intakes). Only one large legitimate step-up occurred (`2026-08-26 → 27`, `+18.49%`, `+46.6k` rows during bulk historical/semester release).
- **Glue Catalog Drift & Broken Views:** Because Glue crawler `erms-parquet` merges schemas across all partitions, **`erms.obeerms_parquet` exposes 109 columns** (67 active + 42 deprecated columns that are `NULL` since Mar 12, 2026). All **8 Glue virtual views** in `erms` were built during Era 6 and are **completely broken** against live schemas (see [Data Dictionary §2](prod-bronze-erms.md#2-aws-glue-catalog--athena-views)).

### 1.2 Retroactive Mutations Inside Era 10 (`Final Broadsheet` Is NOT Immutable)

Tracking `(student_emplid, broadsheet_intake_name, broadsheet_semester)` across 4 Era-10 checkpoints proves that **historical rows labeled `Final Broadsheet` still change months later**:

| Snapshot Transition | Common Student-Sem Keys | Disappeared Keys (Mostly Uncalculated) | Added Keys | Keys Already `Final Broadsheet` at Start | `Final Broadsheet` **GPA Mutated** | `Final Broadsheet` **CGPA Mutated** |
|---|---:|---:|---:|---:|---:|---:|
| `2026-03-12` → `2026-08-01` | 5,201 | 314 (`304` uncalc, `10` Initial) | 2,187 | 779 | **240 (30.8%)** | **273 (35.0%)** |
| `2026-08-01` → `2026-10-01` | 7,320 | 68 (`67` uncalc, `1` Final) | 1,287 | 1,700 | **42 (2.5%)** | **133 (7.8%)** |
| `2026-10-01` → `2026-11-23` | 8,557 | 50 (`49` uncalc, `1` Final) | 606 | 2,575 | **4 (0.2%)** | **119 (4.6%)** |

> **PLA Implication:** Even `Final Broadsheet` records undergo retroactive CGPA recalculations (e.g., resits, appeals, credit transfers, or upstream formula fixes). PLA training datasets must **pin a specific dated snapshot** (or store frozen as-of feature cuts) to ensure reproducible experiments and prevent retroactive label leakage.

### 1.3 Cohort Overwrite & Leakage Hazard (`44.21%` Mismatch!)

Comparing `student_current_intake` against `broadsheet_intake_name` on the `201,013` rows where both are populated reveals a **44.21% mismatch (`88,867` rows)**:

| Mismatch Root Cause | Rows | Share of Mismatches | Mechanism & Top Examples |
|---|---:|---:|---|
| **Foundation → Degree progression** | **78,391** | **88.21%** | Foundation (`FD`/`FA`) alumni keep their historical Foundation broadsheets, while ERMS overwrites `student_current_intake` with their new Degree cohort (`FD->ME`: 22,559; `FD->BP`: 9,089; `FD->FS`: 7,928; `FD->DT`: 6,199; `FD->BM`: 6,012; `FD->CH`: 5,156; `FD->CM`: 4,199; `FD->PC`: 4,115; `FD->DN`: 3,530). |
| **Same-program deferral / repeat** | 9,106 | 10.25% | Student moved to a later intake within the same programme (e.g., `FD->FD`: 5,791). |
| **Cross-program transfer** | 1,370 | 1.54% | Student transferred between degree programmes. |

Additional cross-level intake/semester shifts exist legitimately for cross-cohort/repeat modules:
- `broadsheet_intake_name != module_intake_name`: **12.47%** (`22,636 / 181,463`)
- `module_intake_name != exam_intake_name`: **2.93%** (`7,800 / 266,277`)
- `enrollment_semester == broadsheet_semester`: **100.00% agreement** (`0` mismatches); `exam_semester == component_semester`: **100.00%**; `component_semester == child_component_semester`: **100.00%**.

> **Hard Rule:** **NEVER group, filter, or split historical exams by `student_current_intake`.** Using `student_current_intake` leaks future degree admission/progression back into Foundation/earlier-semester records and misattributes 72,078 Foundation in Science rows to degree cohorts!

### 1.4 Cross-Programme Completeness (All 24 Programmes in `broadsheet_20261123.parquet`)

> **Correction to Earlier Notes (`CMS-AOS-meeting.txt`):** **`DENTISTRY` IS present in `prod-bronze-erms`** — `2,587` rows, `189` distinct students, intakes `DT125`/`DT225`/`DT126`/`DT226` (plus 21 rows tagged `FD125`), semesters `S1`–`S3`, broadsheet GPA `0.00–4.00` (56.9% calculated, 43.1% uncalculated).

| # | Programme (`program_name`) | Rows | Students | BS Sems | BS GPA/Cred Pop % | `Not Calc` % | Mod Grade % | Exam Grade % | Comp Grade % | Child Comp % | `hist=Yes` Rows | Notable Defects (`>4`, `OR`, `AVR`) |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | `FOUNDATION IN SCIENCE` | 156,366 | 1,847 | 3 | 69.4% | 30.6% | 81.0% | 90.7% | 90.7% | 12.1% | 23,657 | 2 `program_id`s (`18`,`489`), 246 exact dups, `OR`:667, `AVR`:2,141 |
| 2 | `BACHELOR OF PHARMACY (HONS)` | 32,089 | 413 | 5 | 78.6% | 21.4% | 92.3% | 100.0% | 100.0% | 1.7% | 10,128 | **`CGPA>4`: 1,413 (`BP124` S2)**, 166 multi-CGPA Final keys, `AVR`:5 |
| 3 | `BS IN BIOMEDICAL SCIENCE` | 26,821 | 231 | 5 | 63.8% | 36.2% | 86.0% | 85.5% | 86.1% | 0.0% | 7,446 | `OR`:5, `AVR`:1 |
| 4 | `DIETETICS WITH NUTRITION` | 18,615 | 190 | 7 | 75.9% | 24.1% | 91.5% | 98.2% | 98.2% | 7.2% | 3,461 | 37 multi-CGPA Final keys, `mod_sem='0'`:72, `OR`:9, `AVR`:9 |
| 5 | `CHIROPRACTIC` | 18,250 | 328 | 3 | **4.7%** | **95.3%** | 53.5% | 88.6% | 91.2% | 5.6% | 386 | Nearly all broadsheets uncalculated; `OR`:40, `AVR`:28 |
| 6 | `MEDICINE` | 12,173 | 1,022 | 3 | 55.0% | 45.0% | 85.1% | 91.2% | 91.0% | 0.0% | 1,132 | Integrated medical curriculum; `OR`:4, `AVR`:72 |
| 7 | `PHARMACEUTICAL CHEMISTRY` | 11,972 | 212 | 5 | **18.3%** | **81.7%** | 51.7% | 80.9% | 81.7% | 0.0% | 371 | 1,239 `module_gpa` mismatches, 38 `exam_pct>100`, `OR`:17 |
| 8 | `NURSING` | 9,319 | 182 | 5 | 52.5% | 47.5% | 62.9% | 72.9% | 74.8% | 21.1% | 185 | `AVR`:50 |
| 9 | `CHINESE MEDICINE` | 8,919 | 153 | 6 | **19.2%** | **80.8%** | 77.5% | 97.6% | 98.1% | 16.3% | 404 | **`GPA>4`: 24 (`CM123` S5)**, `exam/comp_sem='2'`, `mod_sem='0'`, `AVR`:7 |
| 10 | `FOUNDATION IN ARTS` | 6,669 | 134 | 3 | 55.7% | 44.3% | 70.3% | 98.7% | 99.1% | 3.8% | 16 | All 9 `child_pct>100` (max 22,220%), `OR`:3, `AVR`:52 |
| 11 | `PSYCHOLOGY` | 6,270 | 159 | 5 | **31.9%** | **68.1%** | 83.6% | 99.9% | 99.5% | 0.0% | 1,026 | `OR`:2, `AVR`:38 |
| 12 | `BACHELOR OF NURSING (HONS)-ODL` | 5,699 | 94 | 3 | **30.3%** | **69.7%** | 78.8% | 93.6% | 97.4% | 53.1% | 0 | Highest child-component rate (53.1%); `OR`:4, `AVR`:6 |
| 13 | `MED BIOTECHNOLOGY` | 5,178 | 85 | 7 | 66.2% | 33.8% | 83.9% | 84.4% | 85.7% | 14.3% | 1,863 | `mod_sem='0'`:10 |
| 14 | `BS IN BIOVET SC (HONS)` | 2,788 | 58 | 6 | 75.6% | 24.4% | 97.6% | 99.0% | 99.0% | 0.0% | 438 | `OR`:3 |
| 15 | `DENTISTRY` | 2,587 | 189 | 3 | 56.9% | 43.1% | 81.5% | 96.8% | 96.6% | 0.0% | 269 | **Confirmed present (`DT125`–`DT226`, `S1`–`S3`)**; `AVR`:4 |
| 16 | `BBA WITH HEALTHCARE MANAGEMENT` | 2,371 | 42 | 5 | 84.2% | 15.8% | 84.8% | 100.0% | 100.0% | 0.0% | 272 | 5 multi-CGPA Final keys |
| 17 | `MASTER OF CLINICAL PSYCHOLOGY` | 2,211 | 91 | 1 | **22.7%** | **77.3%** | 92.8% | 96.3% | 97.3% | 0.0% | 0 | `OR`:18 |
| 18 | `MASTER OF COUNSELLING` | 1,779 | 71 | 4 | 73.0% | 27.0% | 67.3% | 100.0% | 100.0% | 0.0% | 0 | Clean |
| 19 | `DIGITAL HEALTH (HONS)` | 1,640 | 45 | 5 | 65.1% | 34.9% | 76.1% | 99.4% | 99.4% | 0.0% | 180 | Clean |
| 20 | `MBA IN HEALTHCARE MANAGEMENT` | 252 | 44 | 0 | **0.0%** | **100.0%** | 78.6% | 64.3% | 64.3% | 0.0% | 0 | No calculated broadsheets |
| 21 | `BACHELOR IN COSMETIC SCIENCE` | 214 | 8 | 2 | 100.0% | 0.0% | 100.0% | 100.0% | 100.0% | 0.0% | 46 | Very small N (8 students) |
| 22 | `MSC IN ACUPUNCTURE` | 160 | 10 | 1 | **11.2%** | **88.8%** | 57.5% | 87.5% | 87.5% | 0.0% | 0 | Very small N (10 students) |
| 23 | `BSC (HONS) IN FOOD SCIENCE` | 131 | 2 | 3 | 100.0% | 0.0% | 100.0% | 100.0% | 100.0% | 6.1% | 0 | Very small N (2 students) |
| 24 | `DBA IN HEALTHCARE MANAGEMENT` | 3 | 1 | 0 | **0.0%** | **100.0%** | 100.0% | 100.0% | 100.0% | 0.0% | 0 | 1 student, no broadsheets |

### 1.5 Cross-Cohort-Year Completeness

Grouping by intake year extracted from `student_current_intake` shows ERMS broadsheet coverage only becomes reliable starting with **2023+ cohorts**:

| Cohort Year | Rows | Distinct Students | Cohorts | Programmes | BS GPA/CGPA/TCR Pop % | `Not Calc` % | Mod Grade % | Exam Grade % | Comp Grade % | Child Comp % | `historical_data='Yes'` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **2021** | 2,699 | 162 | 7 | 5 | **0.0%** | 100.0% | 5.0% | 95.3% | 96.5% | 9.7% | 0 |
| **2022** | 10,158 | 288 | 13 | 10 | **4.9%** | 95.1% | 66.6% | 99.5% | 99.8% | 14.6% | 0 |
| **2023** | 26,098 | 457 | 21 | 15 | **46.9%** | 53.1% | 76.7% | 88.3% | 89.1% | 4.9% | 7,723 (29.6%) |
| **2024** | 64,399 | 868 | 29 | 20 | **54.8%** | 45.2% | 71.5% | 92.0% | 92.8% | 6.7% | 12,987 (20.2%) |
| **2025** | 118,329 | 1,425 | 34 | 21 | **67.7%** | 32.3% | 79.7% | 91.3% | 91.2% | 10.6% | 19,117 (16.2%) |
| **2026** | 110,365 | 1,749 | 42 | 19 | **66.0%** | 34.0% | 89.3% | 91.0% | 91.6% | 8.5% | 11,453 (10.4%) |
| **2027** | 428 | 16 | 1 | 1 | **0.0%** | 100.0% | 100.0% | 100.0% | 99.1% | 0.0% | 0 |

---

## Part 2: Cleanliness & Data Quality Audit

### 2.1 Empirical Data Quality Defect Register (`broadsheet_20261123.parquet`)

| # | Severity | Defect / Finding | Exact Scope & Metrics | Root Cause / Impact on PLA |
|---:|:---:|---|---|---|
| **1** | **CRITICAL** | **`broadsheet_cgpa > 4.0` bug** | **1,413 rows / 87 students**, range **`4.86–8.00`**, 100% in `BACHELOR OF PHARMACY (HONS)` (`BP124`, `S2`, `Initial Broadsheet`). | All 1,413 rows have `broadsheet_ctgp = broadsheet_cclc = broadsheet_ctcr = 0.0`, indicating an upstream ERMS CGPA sum/doubling bug (likely summing two semesters' GPAs instead of averaging). Corrupts CGPA regression loss if unguarded. |
| **2** | **CRITICAL** | **`broadsheet_gpa > 4.0` bug** | **24 rows / 1 student**, value **`4.04`**, `CHINESE MEDICINE` (`CM123`, `S5`, `Initial Broadsheet`). | `broadsheet_tgp = 64.7` divided by `broadsheet_clc = 16.0` = `4.04375` (impossible on 4.0 scale; `tgp` exceeds `4.0 * 16 = 64.0`). |
| **3** | **CRITICAL** | **`module_gp` vs. `module_gpa` naming trap & 2,230 formula mismatches** | `module_gp` is `0.0–4.0` grade point; `module_gpa` is **weighted quality points** (`0.0–80.0`, 258,347 rows > 4.0). Matches `module_gp * module_contact_hours` on **99.163%** (`264,047 / 266,277`), with **2,230 mismatches** (max diff `48.0`) in Pharm Chem (1,239), Pharmacy (620), Chinese Med (329), Psychology (42). | Any engineer treating `module_gpa` as a 0–4 GPA will silently blow up features/models. Rename to `module_quality_points` in Silver and audit the 2,230 mismatches. |
| **4** | **CRITICAL** | **Cohort overwrite / leakage (`student_current_intake`)** | **88,867 / 201,013 rows (44.21%)** differ from `broadsheet_intake_name` (88.21% Foundation→Degree progression). | Leaks future degree admission into historical records; misclassifies Foundation rows into Degree cohorts. |
| **5** | **HIGH** | **Impossible percentage marks (`> 100%`) & dead `exam_total_paper_mark`** | `exam_percentage_mark > 100`: **43 rows** (max `3,703.33%`; Pharm Chem 38, Nursing-ODL 4, Chiro 1). `component_percentage_mark > 100`: **72 rows** (max `7,406.67%`; FIS 38, PC 19, FIA 6, NUODL 4, CH 3, BP 2). `child_component_percentage_mark > 100`: **9 rows** (max **`22,220.0%`**, `child_component_weightage_mark` max `1,111.0`, 100% FIA). Also `exam_total_paper_mark == 0.0` on **99.0%** (`301,104 / 304,082`) of populated rows. | Extreme outliers will distort MinMax/z-score scaling and linear/tree splits. Quarantine any `*_percentage_mark > 100.0` (set to `NULL` + flag). Drop `exam_total_paper_mark`. |
| **6** | **HIGH** | **Duplicates, surrogate-ID collisions & multi-CGPA `Final Broadsheet` keys** | **246 exact dup rows** (100% FIS, 0 child components); **17 non-exact surrogate-ID collisions** (all 11 IDs identical, differing only on `child_component_assessment_name`); **40,482 natural-key dups** (12.18%); **211 `Final Broadsheet` `(student, bs_intake, bs_sem)` keys** have >1 distinct `broadsheet_cgpa` (Pharmacy 166, Dietetics 37, BBAHM 5, Biomed 3 — **all 211 have >1 `broadsheet_mark_id`**), plus 11 multi-GPA keys and 485 keys whose GPA changes across broadsheet lifecycle stages. | Naive aggregation (`AVG`/`SUM`) over raw ERMS rows double-counts marks and confuses multiple `broadsheet_mark_id` versions. Requires explicit grain splitting and deterministic deduplication. |
| **7** | **HIGH** | **Broadsheet enum drift & missing `Post BOE Final Broadsheet`** | Live enums: `Broadsheet not calculated` (131,463; 39.54%), `Initial Broadsheet` (99,811), `Final Broadsheet` (91,063), `Post BOE Initial Broadsheet` (10,139). **`Post BOE Final Broadsheet` = 0 rows.** | Title Case (`Post BOE`) breaks legacy ALL-CAPS `'POST-BOE'` filters in Glue views/scripts; pipelines expecting `Post BOE Final` will return empty sets. |
| **8** | **HIGH** | **Grade code `OR` is NOT purely a pass** | `0` rows in `module_grade`/`component_grade`, **526 rows in `exam_grade`** (423 FIS, 40 Chiro, 18 MCP, 17 PC, etc.) and **313 in `child_component_grade`**. For the 526 `exam_grade='OR'` rows, paired `module_grade` is **`F` on 137 rows**, blank on 231, `A–D` on 158. | Disproves the prior unverified assumption in `pla-mm-metrics-dashboard` that `OR` can safely be treated as a pass. Must keep `OR` as a distinct category until Exam Unit clarifies its meaning. |
| **9** | **MEDIUM** | **AVR flags & status heterogeneity** | Clean `Yes`/`No` AVR flags (`module`: 766, `exam`: 1,427, `component`: 1,379, `child`: 226; **2,413 any-AVR rows / 336 students**, 89% in FIS). `'AVR'` also appears inside `module_grade` (776), `exam_grade` (1,295), and `*_status`; `'ABSENT'` appears on 9 `child_component_status` rows. | Must separate `AVR` from academic failure (`F`) — an excused medical absence is not a low-aptitude failure, though repeated AVR is a valuable student-support signal. |
| **10** | **MEDIUM** | **Mixed `module_status` codes (`PASS/P`, `FAIL/F`)** | `PASS` (194,365) & `P` (60,974); `FAIL` (7,979) & `F` (2,183); `AVR` (766). `P`/`F` occurs in **both** `historical_data='Yes'` (32.9k) and `'No'` (30.2k). | Filters checking `module_status == 'PASS'` silently drop 23.9% of passing modules! Normalize `P -> PASS`, `F -> FAIL`. |
| **11** | **MEDIUM** | **Malformed semester codes & null enrollments** | `module_semester == '0'` (204 rows, all `SS`/`SS1` across DN/CM/PC/MB); `exam_semester == '2'` (95 rows, CM/PC); `component_semester == '2'` (46 rows, CM); 6 rows with `NULL` `enrollment_id`/`enrollment_semester`. | Standardize `"2" -> "S2"`, recover `"0"` from `enrollment_semester` (`SS`/`SS1`), and isolate the 6 null-enrollment rows. |
| **12** | **MEDIUM** | **Whitespace, NBSP (`\u00a0`) & casing variants** | `component_assessment_name`: **4,993 rows** with leading/trailing whitespace incl. **`"REFLECTION\u00a0"` (1,197) vs `"REFLECTION"` (152)** and `"ORAL PRESENTATION"` (8,323) vs `"Oral Presentation"` (17). `module_title`: 302 leading/trailing ws, 695 double-ws, 2 variant pairs. `child_component_assessment_name`: 2 casing pairs (`Practical Report 1/2`). | Breaks group-bys and assessment-type pivoting unless `\u00a0` is replaced with ASCII space and text is trimmed + case-normalized. |
| **13** | **LOW** | **Duplicate `program_id` & Clean `student_emplid`** | `FOUNDATION IN SCIENCE` maps to 2 `program_id`s (`18`, `489`). Positive finding: **`student_emplid` is 100.00% clean** (`332,476 / 332,476` match `^\d{11}$`, all start with `000`, 0 nulls, 0 apostrophes). Note 4,965 IDs vs 4,950 distinct `student_name`s. | Never join on `student_name`; normalize programme grouping on `program_name` (or map `489 -> 18`). |

### 2.2 Proven Credit-Hour & GPA Arithmetic Verification

Deduplicating `broadsheet_20261123.parquet` to student-broadsheet-stage records (`11,571` total; `7,190` calculated) yields an unambiguous mathematical definition of ERMS credit and GPA columns:

| Identity Tested | Applicable Broadsheets | Exact Match (`≤ 0.015`) | Max Abs Diff | Conclusion |
|---|---:|---:|---:|---|
| `broadsheet_tgp / broadsheet_clc == broadsheet_gpa` | 5,860 | **5,860 (100.00%)** | **0.005** | **Exact rounding identity.** `broadsheet_clc` is the true GPA credit denominator. |
| `broadsheet_ctgp / broadsheet_cclc == broadsheet_cgpa` | 5,872 | **5,872 (100.00%)** | **0.005** | **Exact rounding identity.** `broadsheet_cclc` is the true CGPA credit denominator. |
| `broadsheet_tgp / broadsheet_tcr == broadsheet_gpa` | 7,188 | 6,816 (94.82%) | 0.889 | Fails whenever uncalculated/pass-fail/exempt credits exist (`clc < tcr` on 1,701 broadsheets; `clc > tcr` on 0). |
| `broadsheet_ctgp / broadsheet_ctcr == broadsheet_cgpa` | 6,794 | 6,170 (90.82%) | 14.750 | Fails on uncalculated cumulative credits (`cclc < ctcr` on 1,484 broadsheets; **anomaly: `cclc > ctcr` on 62 broadsheets**). |

### 2.3 Storage Governance, Downstream Drift & Security Findings

1. **`temp/` Bloat & Unredacted PII Exposure (`2.54 GiB` / `2,596 MiB` = `57.2%` of bucket):** `s3://prod-bronze-erms/temp/combined/` contains 105 stale Oct-2025 Athena CSVs including a `1.58 GiB` (`1,617.03 MiB`) cartesian join and a **`157.10 MiB` full unredacted SLIM PII CSV** (`nricpsprt`, `birthdate`, `address1..4`, `mobile`, `homephone`, `emer_phone`). Recommend purging `temp/` after confirming no active consumers.
2. **No S3 Versioning or Lifecycle Policies:** `prod-bronze-erms` has versioning unset and no lifecycle policy (396 daily cumulative snapshots grow indefinitely at ~`230 MiB`/month). Recommend enabling versioning or Glacier transition for snapshots >90 days while retaining monthly/semester frozen baselines.
3. **Downstream `latest/MM_Combined.parquet` Drift:** Drops child components & IDs without deduplication (`36,365` exact duplicate rows) and is missing `1,139` rows / `2` students vs. `broadsheet_20261123.parquet`. Do not use as a PLA source.
4. **Cross-Repo Security Alert (flagged during companion `datalake` review):** Hardcoded AWS access keys exist in the sibling `datalake` repository (`MM_Interim_Solution/1Processed_MM_Combined_GUI.py` L36–37) — **rotate and remove immediately** via the data engineering team.

---

## Part 3: Actionable PLA Usage Blueprint for `imu-pla-sagemaker`

### 3.1 Bronze → Silver Cleaning & Typing Contract

Before any PLA model or feature pipeline reads ERMS, enforce a deterministic **Silver transformation contract** (implementable as a Glue/PySpark job or local preprocessing module targeting future `s3://prod-silver-erms/`):

1. **Snapshot Partition Pinning:** Read **only Era-10 snapshots (`partition_date >= 2026-03-12`)**. Pin explicit `year/month/day` partition dates for reproducible model runs; never run `SELECT *` across unpartitioned `erms.obeerms_parquet`.
2. **String & Unicode Sanitization:** Replace `\u00a0` (NBSP) with ASCII space, collapse repeated internal whitespace, `.strip()` all strings, and uppercase canonical categorical columns (`component_assessment_name`, `child_component_assessment_name`, `module_subject`).
3. **Strict Typing & Rename Guardrails:**
   - Keep `student_emplid` (`^\d{11}$`) and `module_catalog_number` as `string`.
   - Cast `*_id` to `int64`/`int32`, `*_absent_with_valid_reason` and `historical_data` to `boolean`, and numeric measures to `float32`.
   - **Explicitly rename `module_gpa` → `module_quality_points`** so no downstream consumer mistakes it for a 0–4 GPA. Drop `exam_total_paper_mark` (99% dummy `0.0`) and `student_name` (PII) from ML feature tables.
4. **Domain Standardization & Quarantine Rules:**
   - Normalize `module_status`: `{"P": "PASS", "F": "FAIL"}`.
   - Normalize semesters: `"2" -> "S2"` in `exam_semester`/`component_semester`; recover `module_semester == "0"` from `enrollment_semester` (`SS`/`SS1`). Parse into `(semester_track ∈ {REGULAR, SHORT}, semester_num)` instead of blind `.replace("S", "")`.
   - Canonicalize `program_id`: treat `program_name` as the primary programme key (or map `489 -> 18` for Foundation in Science).
   - **Range quarantine (nullify + emit `dq_flag`):** `broadsheet_gpa > 4.0`, `broadsheet_cgpa > 4.0`, `*_percentage_mark > 100.0`, or `broadsheet_cgpa > 0 & broadsheet_cclc == 0 & broadsheet_ctgp == 0` (catches all 1,413 `BP124` S2 rows and 24 `CM123` S5 rows automatically).
   - **Preserve special codes:** Keep `OR` distinct from `PASS`/`FAIL` and keep `AVR` distinct from academic failure (`F`).

### 3.2 Grain Separation & Safe Deduplication

Split the 67-column denormalized broadsheet into **4 normalized Silver tables** (never aggregate marks directly on the raw 332k-row table):

| Silver Table | Canonical Grain (Primary Key) | Deduplication / Resolution Rule | Primary PLA Use |
|---|---|---|---|
| **`silver_broadsheet_semester`** | `(student_emplid, broadsheet_intake_name, broadsheet_semester)` | Exclude `Broadsheet not calculated`; rank `broadsheet_type_description` (`Initial: 1 < Post BOE Initial: 2 < Final: 3`); tie-break the 211 multi-CGPA `Final Broadsheet` keys by **`MAX(broadsheet_mark_id)`** (and flag `has_multi_bs_id`). | Semester GPA / CGPA target labels, credit loads (`clc`, `tcr`, `cclc`, `ctcr`), deterministic projected-CGPA rollup. |
| **`silver_module_results`** | `(student_emplid, module_mark_id)` (or `(student_emplid, module_intake_name, module_semester, module_id, module_type_description)`) | Deduplicate exact rows first; take latest `broadsheet_type_description` rank per `module_mark_id`. Separate `ICA/EOS` vs `REOS`. | Prior-term module failure counts, mean `module_gp`, credit-weighted difficulty, module-level prediction targets. |
| **`silver_exam_results`** | `(student_emplid, exam_mark_id)` | Deduplicate per `exam_mark_id`; preserve `exam_type_description` (`ICA`, `EOS`, `REOS`) and `exam_weightage`. | Formative (`ICA`) vs. summative (`EOS`) gap features, resit (`REOS`) incidence & recovery trajectories, M1–M4 academic risk metrics. |
| **`silver_component_results`** *(+ optional `silver_child_component_results`)* | `(student_emplid, component_mark_id)` *(leaf: all 11 surrogate IDs + normalized `child_component_assessment_name`)* | Drop the 246 exact duplicates; normalize `\u00a0` & casing before aggregating component scores/fail rates. | Early-warning mid-semester ICA diagnostics (`MCQ`, `SAQ`, `CLASS TEST`, `PRACTICAL REPORT`, `OSCE`/`OSPE`), M5 `CWR%`. |

### 3.3 Leakage Prevention Rules (Three Mandatory Controls)

1. **Eliminate Cohort Leakage (`student_current_intake`):** Always use `broadsheet_intake_name` (semester level) or `exam_intake_name` (assessment level) as the student's historical cohort. Never join or partition historical features on `student_current_intake`.
2. **Eliminate Temporal / Retroactive-Mutation Leakage:** Because `Final Broadsheet` GPAs/CGPAs mutate across dates and `REOS` results post after initial broadsheets, train and backtest using **frozen dated snapshots** (e.g., features as of semester *t* cut-off predicting semester *t+1* finalized outcome) — never mix `REOS` or post-term `EOS` scores into mid-semester early-warning features.
3. **Eliminate Student-Split Leakage:** Replace `GPAmodel.ipynb`'s random 80/20 row split (which leaks a student's semesters across train and test) with **chronological cohort-semester splits** (as prototyped in `notebook/Experiments/next_term_gpa.py`) and **`GroupKFold(groups=student_emplid)`** for cross-validation.

### 3.4 Programme-Stratified Modeling Tiers

Do **not** fit a single undifferentiated GPA model across all 24 programmes. Stratify by broadsheet completeness, curriculum structure, and sample size:

| Tier | Programmes | Rationale & Recommended PLA Approach |
|---|---|---|
| **Tier 1 — Primary GPA/CGPA Forecasting** | `FOUNDATION IN SCIENCE` (1,847 stu), `BACHELOR OF PHARMACY (HONS)` (413), `BS IN BIOMEDICAL SCIENCE` (231), `DIETETICS WITH NUTRITION` (190), `MED BIOTECHNOLOGY` (85), `MASTER OF COUNSELLING` (71), `BS IN BIOVET SC (HONS)` (58), `DIGITAL HEALTH (HONS)` (45), `BBA WITH HEALTHCARE MANAGEMENT` (42) | High broadsheet completeness (`63.8%–84.2%`), multi-semester progression (`3–7` sems), clean 4.0-scale GPA/CGPA (after quarantining `BP124` S2 `CGPA > 4.0`). Train programme-aware or programme-stratified next-term GPA + deterministic CGPA projection models (cohorts `>= 2023`). |
| **Tier 2 — Conditional / Specialized Curriculum** | `MEDICINE` (1,022 stu, 55% calc), `DENTISTRY` (189 stu, 57% calc), `NURSING` (182 stu, 53% calc), `FOUNDATION IN ARTS` (134 stu, 56% calc) | Integrated/clinical assessment rules (Medicine/Dentistry) or higher uncalculated share. Validate grading & progression rules with faculties before pooling with Tier 1; prioritize **component/exam failure risk** alongside or ahead of GPA regression. |
| **Tier 3 — Module / Component Risk Only (Do NOT use for Broadsheet GPA Forecasting)** | `CHIROPRACTIC` (95.3% uncalc), `PHARMACEUTICAL CHEMISTRY` (81.7%), `CHINESE MEDICINE` (80.8%), `MASTER OF CLINICAL PSYCHOLOGY` (77.3%), `BACHELOR OF NURSING (HONS)-ODL` (69.7%), `PSYCHOLOGY` (68.1%), `MSC IN ACUPUNCTURE` (88.8%), `MBAHM` / `DBAHM` (100%), plus tiny-N (`CS` 8 stu, `FSI` 2 stu) | Broadsheet GPA/CGPA is mostly `Broadsheet not calculated`, **yet `exam_grade` & `component_grade` are 81%–100% populated!** Serve these programmes with **module/component early-warning risk scores** (ICA component failure rate, EOS failure / REOS probability, AVR flags) instead of GPA forecasting. |

### 3.5 High-Value PLA Study-Support Features Unlocked by ERMS

Moving from 10-column semester Excel summaries (`*_semester_combined.xlsx`) to the 4-level ERMS hierarchy unlocks high-signal, pedagogically actionable features:
1. **Deterministic Projected-CGPA Rollup (Solves `PLA-CGPA-Forecast` Blocker):** Instead of training a separate noisy CGPA model (currently unregistered in SageMaker Model Registry), predict next-term `GPA_{t+1}` and compute deterministic projected CGPA using verified ERMS accumulators:
   $$\widehat{\text{CGPA}}_{t+1} = \frac{\text{broadsheet\_ctgp}_t + \widehat{\text{GPA}}_{t+1} \cdot \text{planned\_clc}_{t+1}}{\text{broadsheet\_cclc}_t + \text{planned\_clc}_{t+1}}$$
   where `planned_clc_{t+1}` is derived from `module_contact_hours` of enrolled calculated modules.
2. **Mid-Semester Early Warning (Pre-EOS):** Aggregate `ICA` `component_percentage_mark` and `component_status == 'FAIL'` (and `child_component_*` where populated) by assessment modality (`MCQ`/`CLASS TEST` vs. `PRACTICAL REPORT`/`OSPE`/`ASSIGNMENTS`) to flag struggling students **before** End-of-Semester exams.
3. **Formative vs. Summative Gap:** `mean(ICA exam_percentage_mark) - mean(EOS exam_percentage_mark)` in prior semesters distinguishes strong coursework performers who underperform under timed exam conditions (targeted exam-skills coaching).
4. **Resit (`REOS`) & Recovery Trajectory:** Prior `REOS` sitting counts (`exam_type_description == 'REOS'`), `REOS` pass/fail outcomes, and post-resit grade bounce-back — directly aligning SageMaker PLA with `pla-mm-metric-testing` (`RER%`, `PRRR%`, `PRFR%`, `ARI`, `CWR%`).
5. **AVR & Credit-Load Stress Signals:** `any_avr` history (distinguishing excused disruptions from academic struggle), `broadsheet_tcr` vs `broadsheet_clc` ratio, high-credit module exposure (`module_contact_hours >= 4`), and semester-over-semester GPA momentum (`gpa_t - gpa_{t-1}`, `min_module_gp`, `module_gp_std`).

### 3.6 Migration Path from `*_semester_combined.xlsx` (`DatasetTransformation.ipynb`)

| Legacy `DatasetTransformation.ipynb` Field / Assumption | Direct Era-10 ERMS Replacement | Improvement / Bug Fixed |
|---|---|---|
| `exam_results/*_semester_combined.xlsx` (7 manual workbooks, inconsistent sheet names, phantom `Unnamed: 10`) | `silver_broadsheet_semester` from `s3://prod-bronze-erms/erms-parquet/` | Automated daily Parquet snapshots covering **24 programmes** (incl. Dentistry & Foundation) instead of 7 manual Excel files. |
| `student_id.zfill(11)` | `student_emplid` (already 100% `^\d{11}$`) | Zero formatting drift; direct join to SLIM & Library. |
| `cohort` | `broadsheet_intake_name` | Eliminates manual sheet naming & prevents `student_current_intake` overwrite leakage. |
| `semester` (drops `SS1`/`SS*`, strips `"S"` to `int`) | `broadsheet_semester` parsed into `(track, sem_num)` | Preserves short-semester outcomes without breaking numeric ordering. |
| `gpa`, `cgpa` (filters `gpa > 0 & cgpa > 0`) | `broadsheet_gpa`, `broadsheet_cgpa` (range-checked `0.0–4.0`) + `tgp/clc/ctgp/cclc` | Retains legitimate `0.0` fail rows when `clc > 0`; filters out `> 4.0` upstream bugs; unlocks credit-weighted CGPA projection. |
| `is_resit`, `is_repeat`, `repeat_attempt_no` (dropped in `DatasetTransformation.ipynb`) | Derived from `exam_type_description == 'REOS'` + cross-intake module repeats (`module_intake_name != broadsheet_intake_name`) | Preserves resit/repeat risk features cleanly. |
| Known notebook bugs (`acad_prog` renamed to `gender` L280–290; `eng_test` typo in `DupTrainingSampleTransformation.ipynb` L1643) | Fix alongside ERMS ingestion refactor | Prevents silent feature corruption in downstream Canvas/sklearn training. |

### 3.7 Cross-Source Join Strategy

- **SLIM Demographics, English & Pre-U (`s3://prod-pla/student-info-latest/`):** Join `silver_broadsheet_semester.student_emplid` → `emplid` (zero-padded 11-digit string). Deduplicate SLIM to 1 row/student (or as-of `STRM`) before joining. Preserve raw English sub-scores (`WRITE/SPEAK/LISTEN/READ`) and unconverted pre-U routes as planned in `TODO.md`.
- **Academic Advisor (`StudentProgramInfo.parquet`):** Join `student_emplid == EMPLID` after deduplicating `StudentProgramInfo` by `MAX(STRM)` and converting blank advisor strings to `NULL` (enables advisor-level Mentor-Mentee drilldowns).
- **Attendance (`compulsory`/`non-compulsory` parquets):** Join on `(student_emplid, module_subject + module_catalog_number)` against `(StudentID.lstrip("'").zfill(11), ModuleCode.strip())`. Track coverage explicitly (historically ~73.6% compulsory / 24.6% non-compulsory overlap).
- **Library Recommendations (`koha-enriched-with-student.parquet`):** Join on 11-digit `student_emplid == student_id`; replace Excel CGPA top-25% cutoff with cleaned `silver_broadsheet_semester.broadsheet_cgpa` (post-quarantine).

### 3.8 Open Business-Rule Questions for Exams Unit / ERMS Owners

Before finalizing Silver transformation rules and faculty-facing PLA scores, confirm these 8 open items with the Examination Unit & Data Engineering:
1. **`OR` grade semantics:** What does `OR` mean in `exam_grade` (526 rows, 137 paired with `module_grade='F'`) and `child_component_grade` (313 rows) — *Oral Resit*, *Override*, *Other Result*, or *Out of Range*?
2. **Root cause of `> 4.0` broadsheets:** Why do 87 `BP124` S2 `Initial Broadsheet` students have `broadsheet_cgpa` in `4.86–8.00` with `ctgp=cclc=ctcr=0`, and why does 1 `CM123` S5 student have `tgp=64.7 / clc=16.0 = 4.04`?
3. **Multiple `broadsheet_mark_id`s on `Final Broadsheet`:** For the 211 `Final Broadsheet` keys with >1 distinct `broadsheet_cgpa` and >1 `broadsheet_mark_id`, is `MAX(broadsheet_mark_id)` guaranteed to be the latest authoritative calculation?
4. **Why `Final Broadsheet` mutates retroactively:** Under what business events (appeals, REOS, late grades, credit exemptions) does a `Final Broadsheet` GPA/CGPA change after publication, and will `Post BOE Final Broadsheet` ever be populated?
5. **`cclc > ctcr` (62 broadsheets) & `module_gpa` mismatches (2,230 rows):** Why can cumulative calculated credits exceed cumulative total credits, and why does `module_gpa` deviate from `module_gp * module_contact_hours` in Pharm Chem / Pharmacy / Chinese Med / Psychology?
6. **Repeat, Failure & Exemption Credit Policy:** When a student fails and repeats a module (or passes `REOS` capped at `C`), how do `broadsheet_cclc` and `broadsheet_ctgp` treat the original attempt vs. repeat attempt? (Required for exact projected-CGPA rollups.)
7. **High `Broadsheet not calculated` programmes:** For Chiropractic (95.3%), Pharm Chem (81.7%), Chinese Med (80.8%), Psychology (68.1%), and MBAHM/DBAHM (100%), are broadsheets calculated outside ERMS or deferred to specific progression gates?
8. **Governance & Roadmap:** Confirm approval to purge `s3://prod-bronze-erms/temp/` (`2.54 GiB` / `2,596 MiB` incl. `157.10 MiB` unredacted SLIM PII CSV), drop/fix the 8 broken `erms` Glue views, and align timeline for `prod-silver-erms` and Q1 2027 CMS + AOS migration.

---

## Local Sample Manifest & Reproducibility

Representative read-only S3 samples (**35 data files, 65.01 MiB**, plus **2 zero-PII audit metadata JSONs**) are stored locally under the **gitignored** path:

```text
data/input-candidate/prod-bronze-erms/s3-samples/
├── erms-parquet/                       # 17 snapshots spanning all 10 schema eras + Era-10 checkpoints
│   ├── broadsheet_20251023.parquet     # Era 1 start (40 cols)
│   ├── broadsheet_20251104.parquet     # Era 1 end   (40 cols)
│   ├── broadsheet_20251105.parquet     # Era 2       (43 cols)
│   ├── broadsheet_20251106.parquet     # Era 3 start (57 cols)
│   ├── broadsheet_20251124.parquet     # Era 3 end   (57 cols)
│   ├── broadsheet_20251125.parquet     # Era 4 start (58 cols)
│   ├── broadsheet_20251128.parquet     # Era 5 start (58 cols)
│   ├── broadsheet_20260209.parquet     # Era 5 end   (58 cols)
│   ├── broadsheet_20260210.parquet     # Era 6 start (60 cols)
│   ├── broadsheet_20260305.parquet     # Era 6 end   (60 cols)
│   ├── broadsheet_20260306.parquet     # Era 7 start (52 cols)
│   ├── broadsheet_20260309.parquet     # Era 8 start (52 cols)
│   ├── broadsheet_20260311.parquet     # Era 9       (66 cols)
│   ├── broadsheet_20260312.parquet     # Era 10 start (67 cols)
│   ├── broadsheet_20260801.parquet     # Era 10 Aug checkpoint
│   ├── broadsheet_20261001.parquet     # Era 10 Oct checkpoint
│   └── broadsheet_20261123.parquet     # Era 10 latest audited snapshot (332,476 rows x 67 cols)
├── latest/MM_Combined.parquet          # 331,337 rows x 25 cols
├── latest-obe/latest-obe.parquet       # 214,867 rows x 11 cols (stale Jul 2026)
├── program-list/                       # SLIM_Intake_ProgName_List.csv, erms-module-list.csv
├── my-imu/latest/                      # 9 legacy school-split parquets (Oct 2025)
├── temp/erms_manual/                   # 5 legacy Oct-2025 typed test parquets
└── _audit_metadata/                    # download_manifest.json, erms_profile_summary.json
```

*(Note: Pre-existing local files in `data/input-candidate/prod-bronze-erms/erms-parquet/` were preserved untouched; `/data/` is ignored by `.gitignore`.)*

### Re-Running the Zero-PII Profiler Locally

To reproduce the schema-era inventory, 67-column profile, cohort-consistency analysis, and core DQ/arithmetic checks offline (strictly read-only, zero AWS calls, zero PII printed):

```bash
python scripts/profile_erms_bronze.py \
  --sample-dir data/input-candidate/prod-bronze-erms/s3-samples \
  --out-json data/input-candidate/prod-bronze-erms/s3-samples/_audit_metadata/local_repro_profile.json
```
