# Methods, dashboard design & calculated fields

## Scope and definitions

- One row = one claim record; a patient ID may appear in many records.
- Treatment category = `Category_Name`; procedure = `Surgery_Name` (administrative labels).
- Out-of-district record = normalised patient-origin district differs from hospital district. This is a label comparison; it does not establish motivation, distance, or access barriers.
- Claimed amount = sum of `Claim_Amount`, reported in ₹ crore (÷ 10,000,000). It is not verified settled expenditure.

## Dashboard — "District Treatment Demand"

Four KPI cards (claim records, distinct patient IDs, claimed amount ₹ crore, out-of-district share) above five analytical views: specialty ranking (parameter-driven), district specialty-mix heatmap, out-of-district share by origin, origin→hospital district flow matrix, and top procedures. Filters for hospital type, patient district and category name update cards and views together; comparisons must use consistent selections.

## Story — "District Treatment Demand"

Sequenced narrative: statewide specialty demand → volume vs claimed amount → district treatment mix → cross-district patterns and destinations → procedure-level demand → data-quality limits. Each step states what the measure can and cannot support.

## Worksheets

| Worksheet | Structure | Reading note |
|---|---|---|
| KPI-Claim Records / KPI-Unique IDs | Single-value KPIs | Records ≠ distinct patients |
| KPI-Claimed Amount | Single-value KPI (₹ crore) | Claimed, not settled |
| KPI-Out of District Share | Single-value KPI | 55.28% unfiltered |
| Specialty Ranking | Bars by category, selected metric | Parameter switches records ↔ ₹ crore |
| Claim Volume vs Claimed Amount | Dual measure panes | Separate axes; leaders differ |
| District Specialty Mix | District × category heatmap | Within-district share, FIXED denominator |
| Out-of-District Share by Origin | District comparison vs overall line | Label mismatch, not causal |
| Origin to Hospital District Flow | Square matrix | Diagonal = same-district |
| Top Procedures | Ranked category + procedure | Distinct IDs / amount in tooltip |

## Calculated fields

| Field | Formula | Purpose |
|---|---|---|
| Claim Records | `COUNT([Patient_ID])` | Row count (no missing IDs) |
| Distinct Patient IDs | `COUNTD([Patient_ID])` | Unique IDs in view context |
| Claimed Amount (₹ Crore) | `SUM([Claim_Amount]) / 10000000` | Financial scale |
| Outside Home District Flag | `IF LOWER(TRIM([Patient_District])) <> LOWER(TRIM([Hospital_District])) THEN 1 ELSE 0 END` | Row-level mismatch |
| Out-of-District Claims | `SUM([Outside Home District Flag])` | Cross-district count |
| Out-of-District Claim Share | `SUM(flag) / COUNT([Patient_ID])` | Cross-district share |
| District Claim Denominator | `{ FIXED [Patient_District] : COUNT([Patient_ID]) }` | Stable LOD denominator for district mix |
| Specialty Rank within District | `RANK_DENSE(COUNT([Patient_ID]), 'desc')` | Within-district ranking |
| Specialty Share of District Claims | `COUNT([Patient_ID]) / MIN([District Claim Denominator])` | Heatmap measure |
| Selected Specialty Metric | `CASE [p View Metric] WHEN "Claim Records" THEN COUNT([Patient_ID]) WHEN "Claimed Amount (₹ Crore)" THEN SUM([Claim_Amount])/10000000 END` | Parameter-driven ranking |

## Data-quality checks

182,021 rows, 24 fields; dates 2015-01-02 to 2015-12-11 with no October claim dates (coverage gap, not imputed); zero missing values in patient ID, both districts, category, procedure, claim amount and claim date; 3 missing discharge dates; 123 excess exact-duplicate rows in 120 groups retained for lack of a claim key; 10 patient-origin vs 23 hospital-district labels; no population/enrolment denominator, so district results are counts and shares of records only. Headline totals were recomputed outside Tableau before charting.

## Privacy

The source data are patient-level health records. Only aggregated tables and charts are published in this repository; the raw dataset and packaged workbook are withheld.
