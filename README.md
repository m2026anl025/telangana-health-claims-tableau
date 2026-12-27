# Telangana Health Claims 2015 — Tableau Dashboard & Story

An individual Tableau project by **Sagnik Deb** (M.Sc. Analytics, TISS Mumbai) analysing **182,021 health-insurance claim records** from a state government scheme in Telangana (2015) — where treatment demand concentrates, where the claimed money goes, and how often care is delivered outside a patient's home district.

> **Data note:** the source dataset contains patient-level health records, so it is **not** published here. This repository shares the analysis design, aggregated results and chart images only — no patient-level data.

## Headline numbers

| Measure | Value |
|---|---|
| Claim records | 182,021 |
| Distinct patient IDs | 108,202 |
| Total claimed amount | ₹437.07 crore |
| Treated outside home district | 100,621 records (**55.3%**) |
| Patient-origin / hospital districts | 10 / 23 |

## Questions I set out to answer

1. Which treatment categories contribute the largest number of claim records?
2. Do high-volume categories also carry the largest claimed amounts?
3. How does the treatment-category mix vary across patient-origin districts?
4. How often do patient-origin and hospital-district labels differ — overall and by district?
5. Which hospital districts receive the cross-district claims?
6. Which procedures have the most records, and how do counts compare with distinct patients?
7. What data-quality checks must precede any interpretation?

## Key findings

**Volume ≠ money.** Medical Oncology leads by volume (32,079 records, 17.6%), followed by Poly Trauma (16.3%) and Nephrology (15.9%) — together 49.8% of all records. But **Cardiac & Cardiothoracic Surgery leads claimed amount at ₹107.57 crore (24.6%)** while ranking only 5th by volume; Medical Oncology is just 3.9% of claimed amount. Planning capacity and planning budgets need different rankings.

![Specialties by claim records](images/specialty-volume.png)

![Specialties by claimed amount](images/specialty-claimed-amount.png)

**District mix differs.** Medical Oncology is the leading category in 6 of 10 origin districts, Poly Trauma in 2, Nephrology in 2. Hyderabad-origin claims are strikingly nephrology-heavy (32.1% of the district's records).

![District specialty mix](images/district-specialty-mix.png)

**Care crosses districts — toward Hyderabad.** 55.3% of records have different patient-origin and hospital-district labels, from 16.1% (Hyderabad origin) to **88.6% (Adilabad)**. Among cross-district records, Hyderabad is the destination in 61,605 and Ranga Reddy in 22,584 — together 83.7%. This describes where care is labelled as delivered, not why patients travel.

![Out-of-district share by origin](images/out-of-district-share.png)

![Cross-district destinations](images/cross-district-destinations.png)

**Repeat care inflates procedure counts.** Maintenance Hemodialysis is the top procedure label (25,935 records but only 5,246 distinct IDs — 4.94 records per ID, reflecting repeated sessions), ahead of long-bone fracture correction (24,976 records, 23,892 IDs). Record counts are not patient counts.

![Top procedures](images/top-procedures.png)

## What I built in Tableau

- **Dashboard — "District Treatment Demand"**: four KPI cards (claim records, distinct patient IDs, claimed amount in ₹ crore, out-of-district share), specialty ranking, district specialty-mix heatmap, out-of-district comparison, origin→hospital district flow matrix, and top-procedures view.
- **Story — "District Treatment Demand"**: a sequenced narrative from statewide demand → volume-vs-money → district mix → cross-district flows → procedures → limitations.
- **Parameter — `p View Metric`**: switches the specialty ranking between *Claim Records* and *Claimed Amount (₹ Crore)* via a `CASE` calculated field, so one view serves both questions.
- **Filters**: hospital type, patient district, category name, applied consistently across KPI cards and views.
- **Calculated fields**: claim-record and distinct-ID counts, claimed amount in crore, normalised out-of-district flag (`LOWER(TRIM(...))` comparison), out-of-district share, an LOD district denominator `{ FIXED [Patient_District] : COUNT([Patient_ID]) }` for stable within-district shares, dense specialty rank within district, and the parameter-driven selected metric. Full reference in `docs/methods-and-calculated-fields.md`.

## Data checks I ran before trusting the numbers

- 182,021 rows × 24 fields; claim dates 2 Jan–11 Dec 2015, with **no October dates** — treated as a coverage gap, not imputed.
- No missing values in the seven key analysis fields; 3 missing discharge dates (not used in demand measures).
- **123 exact duplicate-looking rows** in 120 groups — retained, because there is no unique claim key to adjudicate them; totals state this choice.
- Claim records vs distinct IDs kept separate throughout (108,202 IDs recur across 182,021 records).
- District labels normalised (trim + case) before comparing origin vs hospital district; totals recomputed independently of the workbook.

## Limitations

Results describe recorded claim activity in this extract — not disease prevalence (no population/enrolment denominator), not final scheme expenditure (claimed amount ≠ settled payment), and not reasons for cross-district care. Category/procedure labels are administrative, not a clinical taxonomy.

## Repository contents

- `results/` — aggregated summary tables (KPIs, specialty, district, procedure, flow matrix, district mix)
- `images/` — the six analysis charts
- `docs/` — methods, calculated-field reference, dashboard/story design and data-quality notes
