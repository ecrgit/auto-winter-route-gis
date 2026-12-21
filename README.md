# Semi-Automated Municipal Plow Route Engine

Self-directed project that streamlined a 50+ hour municipal operations workflow, via an 11-tab Excel GIS topology QA engine, transforming raw ArcGIS attribute exports into print-ready winter route sheets in under five minutes per route.

**[View the Interactive Case Study →](https://ecrgit.github.io/auto-winter-route-gis/)**

---

## Key Impact

| Metric | Legacy Manual Workflow | Automated GIS Pipeline |
| :--- | :--- | :--- |
| **Production Time** | 1–2 hours per route across 45+ separate workbooks | Under 5 minutes per route from 1 reusable master workbook |
| **Operational Scale** | Ad-hoc manual formulas + formatting and repeated Excel outline subtotals per file | 45+ winter routes standardized on one pipeline with automated formulas, attribution & guardrails |
| **Label & Subtotal Integrity** | Collapsed subtotals prone to street-label shifts and cross-wired ranges | Separated ingest, normalization, and output tabs (`INDEX/MATCH`) preventing row shifts |
| **Mileage Reconciliation** | Manual summing and hardcoded patch rows causing double-counted totals (3 conflicting sums) | Automated centreline & lane-km parity against GIS Lane KM (0.00 km variance) |
| **Endpoint QA** | Required visual map review and hand-typed FROM/TO limits | Automated node-degree detection (`endpoint_count != 2` flagged on `Review`) pulled straight from the data |
| **Output Format** | Inconsistent sheets with clipped Wingdings checkboxes and manual shading | Audited overrides (`Original KM == Combined KM`) feeding print-ready PDFs |
| **Schema & Network Resilience** | Fixed-column sheets that break on GIS column shifts, data updates, and split road names | 9-header `Checks` gate (`PASS/STOP`), header-driven `INDEX/MATCH`, and `Combination_Overide` for split streets |
| **Data Hygiene & Versioning** | Hand-typed street typos, trailing spaces, static pasted km, and shared-drive version sprawl | Direct GIS attribute ingestion with recalculated lane-km from 1 blank, never-saved-over master file |
| **Training & Handoff** | Relied on one staff member who knew the process to update all routes and retrain staff/students each season | Simple paste-and-export workflow with a 1-page SOP; senior review only needed when `Checks` or `Review` flags a new exception |

*100% GIS Lane KM accuracy (0.00 km variance) across 853 street pairs (~91% auto-resolved, ~9% exception-controlled).*

---

## 01 → 06 Automated Workbook Pipeline

<img src="assets/diagram-pipeline.png" alt="Six-stage automated workbook breakdown from 01 Ingest to 06 Output" width="100%">

| Stage | Workbook Tab(s) | Automated Function |
| :--- | :--- | :--- |
| **01 Ingest** | `Raw_GIS_Paste` | Accepts raw ArcGIS exports (up to 10,000 rows, 30+ columns) at `A1` with no column reordering. |
| **02 Schema Gate** | `Checks`, `Start_Here` | Validates all 9 required GIS headers (`PASS`/`STOP`) and pulls matching route segments from `Start_Here!B5`. |
| **03 Normalize** | `_Normalized` | Header-driven `INDEX/MATCH` mapping, `SHAPE.STLength() / 1000` centreline km, and `SUMIFS` lane-km cross-checks. |
| **04 Topology QA** | `_Route_Original`, `Review` | Counts degree-1 `Start Node` / `End Node` endpoints via `COUNTIFS` + `AGGREGATE` and flags any street where `endpoint_count != 2` (`SEE REVIEW`). |
| **05 Flags** | `Endpoint_Overrides`, `Combination_Overide`, `Endpoint_Combiner` | Applies audited overrides (~9% of pairs) and merges split road names (7 active rules) while asserting `ABS(Original_KM - Combined_KM) < 0.00001`. |
| **06 Output** | `Route` | Builds a print-ready operator route sheet with sign-off header and reconciled totals for PDF export. |

---

## Node-Degree Endpoint QA

<img src="assets/diagram-node-degree.png" alt="Node-degree endpoint flagging diagram showing 91 percent automatic sync and 9 percent controlled overrides" width="100%">

Municipal winter route sheets were historically built by hand because real road networks contain irregular geometries—ramps, loops, crescents, split street names—and occasional GIS attribute quirks. Across **853 Route + Street pairs**, ~91% (9 out of 10) resolve cleanly from the node data, so staff only review the ~9% that actually break. Once an edge case is identified and overridden the first time, it stays saved in the master workbook and resolves automatically in future annual updates.

- **Topology Flag:** `Blackburn Dr Ramp` triggers `Endpoint count is not exactly 2` on `Review`, holding `SEE REVIEW` until confirmed in `Endpoint_Overrides`.
- **Split-Road Merge (7 active rules):** `Combination_Overide` merges `Clarence St` + `Clarence St S` into `Clarence St` (`West St` to `Veterans Memorial Pky`) while enforcing `ABS(Original_KM - Combined_KM) < 0.00001`.
- **Workflow Automation:** Lightweight macro support streamlines repetitive formatting and print-layout steps across 45+ routes while keeping all validation and mileage math transparent in worksheet formulas.

---

## Before & After (Blue 1)

**Before — Legacy Manual Route Sheet**

<img src="assets/legacy-before-route-sheet.png" alt="Legacy manual winter route Excel sheet for Blue Route 1 with outline subtotals, clipped Wingdings checkboxes, and repeated unmerged rows" width="520">

**After — New Route Sheet (Blue 1)**

<img src="assets/blue_1_cleaned.png" alt="Standardized print-ready Blue 1 operator route sheet with 21 streets and reconciled centreline and lane-km totals" width="520">

---

## Downloads

- **Workbook:** [11-Route Sample Workbook (`workbook/winter-route-gis-validator.xlsx`)](workbook/winter-route-gis-validator.xlsx)
- **Sample Output:** [Sample Route (`samples/sample-route-green-2.pdf`)](samples/sample-route-green-2.pdf)
