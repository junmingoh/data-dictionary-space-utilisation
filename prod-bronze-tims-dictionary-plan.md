# Plan: TIMS Bronze Data Dictionary (`s3://prod-bronze-tims`)

## Purpose

Build a practical, evidence-based guide to what is in the TIMS bucket, which Parquet dataset should be treated as the starting point, what each field means, and how the data changes from March through December 2026. The guide should help a reader navigate and safely approach the bucket; it is not a claim that any dataset is already validated for downstream use.

## Reference material and scope

- `prod-bronze-erms.md` and `prod-bronze-erms-exploration.md` are examples of the desired depth and useful methods: bucket inventory, authoritative-source assessment, field definitions, grain/key checks, schema eras, temporal drift, data quality, and practical usage notes.
- `ERMS_Bronze_Data_Dictionary (1).xlsx` shows a compact workbook format that can be reused: structure at a glance, field dictionary, and code/reference sheet.
- The AWS screenshots show account `5590-5022-3736`, region `ap-southeast-1`, bucket `prod-bronze-tims`, and `tims-parquet/year=2026/`. The March screenshot confirms `tims-parquet/year=2026/month=03/day=01/StudentClassChanges.parquet`, last modified March 1, 2026 at 21:58:24 (UTC+08:00), about 1.0 MB. The user reports that a `StudentClassChanges.parquet` file exists in each month. Exact day partitions, object sizes, and March–December availability still need inventory.

The attached documents contain ERMS-specific findings and recommendations. Treat those as examples, not TIMS facts or instructions to carry out AWS changes. Validate every TIMS claim against TIMS metadata and Parquet contents.

## Working hypotheses to validate first

1. The monthly comparison target is `StudentClassChanges.parquet`, under a date-partitioned `tims-parquet/year=2026/month=MM/day=DD/` path. March is confirmed at `day=01`; check other months rather than assuming the same day.
2. Howard’s “studentlatest” may refer to another starting source/table or may be the latest StudentClassChanges export. Find its exact spelling and location, then clarify how it relates to these monthly files before treating it as the canonical starting point.
3. Compare the `StudentClassChanges.parquet` object from each available `month=03` through `month=12` folder. If a month has multiple day folders or files, choose a consistent monthly snapshot rule (such as the latest valid object) and state it. Determine whether the files are full snapshots or increments before interpreting row changes.

## Work plan

### 1. Map the bucket and locate the starting dataset

Create a read-only inventory of top-level prefixes and relevant objects, especially every `StudentClassChanges.parquet`: key, size, last-modified date, format, partition path, and object count/total size by prefix. Record empty or missing months, multiple day partitions, and unexpected files.

Then locate “studentlatest” using exact S3 object names, Glue table locations, and related prefix names. Also confirm whether it is the same dataset as `StudentClassChanges.parquet`. Record:

- Exact bucket/key and Glue database/table, if present.
- Whether it is a standalone latest export, a pointer/alias, or a dated snapshot.
- Object count, size, modification time, Parquet row/column counts, compression, and physical field types.
- Producer or refresh schedule only where metadata/configuration supports the claim.
- Relationship to `tims-parquet/year=2026/month=...` (same dataset, downstream output, or unrelated).

Deliverable: a source-selection note that names the proposed authoritative TIMS starting point and lists evidence plus unresolved questions.

### 2. Establish dataset grain and field profile

Profile the proposed “studentlatest” Parquet before trying to define fields. Establish what one row represents, candidate business keys, repeated rows, exact duplicates, null/blank rates, and whether student-level data is actually one row per student. Document nested fields and multiple files/row groups where applicable.

For every field, capture:

| Dictionary item | What to record |
|---|---|
| Field name and position | Exact physical name and ordinal |
| Physical type | Parquet type and logical annotation, if any |
| Proposed meaning | Plain-language meaning, marked as confirmed or inferred |
| Example/value shape | Non-sensitive pattern or approved categorical examples |
| Completeness | Null/blank percentage and denominator |
| Distinctness | Distinct count or useful categorical profile, where safe |
| Key/grain role | Candidate identifier, join key, or level in the hierarchy |
| Caveats | Sentinel values, type inconsistencies, duplicates, or ambiguity |
| Temporal status | Stable, added, removed, renamed, retyped, or value-shifted |

Keep the documentation zero-PII: do not include student names, IDs, contact details, row samples containing personal data, or unrestricted raw values. Use aggregates, masked patterns, and approved non-PII code values.

### 3. Compare March through December 2026

Inventory all available month folders from `month=03` through `month=12`, then select the `StudentClassChanges.parquet` object for each month. March is confirmed at `day=01`; if a month has multiple day folders or matching objects, use a consistent rule (for example, the latest successfully written snapshot in that month) and state it. If only some months exist, show the gap rather than silently filling it.

Compare each monthly sample for:

- **Schema drift:** added/dropped/renamed fields, field order, physical type and logical type changes.
- **Volume drift:** rows, files, bytes, row-group counts, distinct candidate keys, duplicate rates.
- **Completeness drift:** null/blank rates for key and important fields.
- **Value drift:** categorical value additions/removals, sentinel changes, range/format shifts, and distribution changes using aggregates.
- **Key/grain drift:** whether candidate keys remain unique and whether row meaning/cardinality changes.
- **Operational gaps:** missing months, late/irregular arrivals, unexpected file formats, or partition naming changes.

Classify each finding as structural, operational, value-distribution, or unresolved. A schema match alone is not proof of semantic stability. When monthly exports are cumulative, compare key sets and changes between months; when incremental, compare monthly increments and avoid treating row-count growth as drift.

Deliverable: a month-by-month drift matrix with one row per month and a concise change log between adjacent months.

### 4. Explain how to approach the bucket

Add a short “how to use this bucket” section with:

- Recommended entry point and why it is preferred.
- Prefix map: authoritative/current, history, derived/latest, reference, temporary, or unknown (labels based on evidence).
- Safe partition and snapshot selection approach.
- Grain and key cautions, including any duplicate/fan-out risks.
- Known limitations and unanswered business definitions.
- Distinction between raw Bronze fields and any typed/cleaned downstream product.

Do not promote a Glue table or “latest” prefix as authoritative solely because its name sounds current; verify freshness, schema, row coverage, and producer linkage.

## Proposed outputs

1. `prod-bronze-tims.md` — user-facing bucket/data dictionary: overview, inventory, source recommendation, data grain, full field dictionary, code references, and approach notes.
2. `prod-bronze-tims-exploration.md` — evidence report: March–December drift, data quality results, methods, caveats, and questions for TIMS owners.
3. Optional workbook modeled on the ERMS workbook: “Structure at a Glance”, “Field Dictionary”, and “Codes & Drift” sheets. Generate it after the profile is stable so the Markdown and workbook agree.
4. Optional reproducible profiling script and a metadata-only monthly manifest. Store no raw student-level extracts in the documentation.

## Suggested report tables

### Monthly snapshot inventory

| Month | Selected object(s) | Modified date | Rows | Columns | Size | Candidate key uniqueness | Notes |
|---|---|---|---:|---:|---:|---:|---|

### Drift summary

| Transition | Schema changes | Row/key change | Completeness/value changes | Classification | Follow-up |
|---|---|---|---|---|---|

### Field dictionary

| # | Field | Type | Meaning/status | Filled % | Key/grain role | Values/pattern | Caveat |
|---:|---|---|---|---:|---|---|---|

## Questions to resolve during discovery

- What exact object/table did Howard mean by “studentlatest”, and is it a TIMS-produced latest snapshot or a downstream joined dataset?
- Does `month=03` exist, and are month folders snapshots, daily partitions, or increments?
- What is the intended TIMS record grain and the business definition of the candidate student key?
- Are there known refresh schedules, source-system release dates, or intentional historical backfills that explain row/value changes?
- Which fields and code meanings can the TIMS owner confirm? Keep inferred definitions visibly labeled until confirmed.

## Completion criteria

The plan is complete when the exact starting object is identified with evidence, each available March–December month is accounted for, the monthly comparison uses equivalent snapshots, field definitions distinguish confirmed from inferred meaning, and the resulting guide gives a reader a safe, concise route into the bucket without exposing PII.
