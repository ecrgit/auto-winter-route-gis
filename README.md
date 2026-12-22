# Semi-Automated Municipal Plow Route Engine

Identified a bottleneck in a 50+ hour municipal operations workflow and independently developed an 11-tab Excel GIS topology QA engine, transforming raw ArcGIS attribute exports into print-ready winter route sheets in under five minutes per route.

**[View the Interactive Case Study →](https://ecrgit.github.io/auto-winter-route-gis/)**

---

## Key Impact

| Metric | Legacy Manual Workflow | Automated GIS Pipeline |
| :--- | :--- | :--- |
| **Production Time** | 1–2 hours per route across 47 separate workbooks | Under 5 minutes per route from 1 reusable master workbook |
| **Operational Scale** | Ad-hoc manual formulas + formatting and repeated Excel outline subtotals per file | 47 winter routes standardized on one pipeline with automated formulas, attribution & guardrails |
| **Data & Calculation Accuracy** | Street labels and subtotals were prone to misalignment, creating potential calculation errors. | Automated data matching ensures street labels, measurements, and subtotals remain correctly aligned. |
| **Mileage Reconciliation** | Manual summing and hardcoded patch rows causing double-counted totals | Automated centreline & lane-km parity against GIS Lane KM (0.00 km variance) |
| **Endpoint QA** | Required visual map review and hand-typed FROM/TO limits | Automated node-degree detection (`endpoint_count != 2` flagged on `Review`) pulled straight from the data |
| **Output Format** | Inconsistent sheets with clipped Wingdings checkboxes and manual shading | Standardized formatting and shading automatically applied |
| **Schema & Network Resilience** | Fixed-column sheets that break on GIS column shifts, data updates, and split road names | 9-header `Checks` gate (`PASS/STOP`), header-driven `INDEX/MATCH`, and `Combination_Overide` for split streets |
| **Data Hygiene & Versioning** | Hand-typed street typos, trailing spaces, static pasted km, and shared-drive version sprawl | Direct GIS attribute ingestion with recalculated lane-km from 1 blank, never-saved-over master file |
| **Training & Handoff** | Relied on one staff member who knew the process to update all routes and retrain staff/students each season | Simple paste-and-export workflow with a 1-page SOP; senior review only needed when `Checks` or `Review` flags a new exception |

*100% Distance Measurement Accuracy (0.00 km variance across 853 street pairs) · 47 standardized routes · ~91% streets identified, automatically matched and paired.*

---

## 01 → 06 Automated Workbook Pipeline

<img src="assets/diagram-pipeline.png" alt="Six-stage automated workbook breakdown from 01 Ingest to 06 Output" width="100%">

| Stage | Workbook Tab(s) | Automated Function |
| :--- | :--- | :--- |
| **01 Ingest** | `Raw_GIS_Paste` | Processes up to 10,000 raw GIS attribute rows and 30+ columns, no manual organization required. |
| **02 Schema Gate** | `Checks`, `Start_Here` | Validates all 9 required GIS headers (`PASS`/`STOP`) and pulls matching route segments from `Start_Here!B5`. |
| **03 Normalize** | `_Normalized` | Automatically organizes GIS fields by header name so column shifts never break lookups, converts `SHAPE.STLength()` to centreline km, and cross-checks `Lane KM`. |
| **04 Topology QA** | `_Route_Original`, `Review` | Counts degree-1 `Start Node` / `End Node` endpoints via `COUNTIFS` + `AGGREGATE` and flags any street where `endpoint_count != 2` (`SEE REVIEW`). |
| **05 Flags** | `Endpoint_Overrides`, `Combination_Overide`, `Endpoint_Combiner` | Applies audited overrides (~9% of pairs) and merges split road names while asserting `ABS(Original_KM - Combined_KM) < 0.00001`. |
| **06 Output** | `Route` | Builds a print-ready operator route sheet with sign-off header and reconciled totals for PDF export. |

---

## Node-Degree Endpoint QA

<img src="assets/diagram-node-degree.png" alt="Node-degree endpoint flagging diagram showing 91 percent automatic sync and 9 percent controlled overrides" width="100%">

The city’s plow route sheets were historically built and updated one by one. Updates, irregular geometries like ramps, loops, crescents, split street names, and GIS attribute quirks required this manual process to be redone manually.

Rather than spending staff hours manually re-checking every street during annual updates, the workbook isolates only the ~9% that actually break and routes them through audited override tables. Once an edge case is identified and overridden the first time, it stays saved in the master workbook and resolves automatically for next year, so staff only have to review genuinely new exceptions.

---

## Before & After (Blue 1)

**Before — Legacy Manual Route Sheet**

<img src="assets/legacy-before-route-sheet.png" alt="Legacy manual winter route Excel sheet for Blue Route 1 with outline subtotals, clipped Wingdings checkboxes, and repeated unmerged rows" width="520">

**After — New Route Sheet (Blue 1)**

<img src="assets/blue_1_cleaned.png" alt="Standardized print-ready Blue 1 operator route sheet with 21 streets and reconciled centreline and lane-km totals" width="520">

---

## Download

- **Blank Workbook Template (formulas only):** [`workbook/plow-route-engine-sample.xlsx`](workbook/plow-route-engine-sample.xlsx) — blank, formulas-only Excel template with no municipal GIS data included.
