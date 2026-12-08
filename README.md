# Winter Route GIS Validator & Sheet Generator

**Automated Excel/VBA GIS ETL, topology validation, and route-sheet standardization for 45+ municipal winter operations routes.**

[https://img.shields.io/badge/Microsoft%20Excel-VBA%20%26%20Formulas-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white]
[https://img.shields.io/badge/GIS%20Data-Automated%20ETL-1f6feb?style=for-the-badge]
[https://img.shields.io/badge/Validation-Node--Degree%20Endpoints-8957e5?style=for-the-badge]
[https://img.shields.io/badge/Speed-1--2%20hrs%20%E2%86%92%20%3C5%20min-059669?style=for-the-badge]

---

## Key Impact

| Metric | Legacy Manual Workflow | Automated GIS Pipeline |
| :--- | :--- | :--- |
| **Route Production Time** | 1–2 hours per route | **Under 5 minutes per route** |
| **Operational Scale** | Ad-hoc manual formatting | **45+ winter routes standardized** |
| **Mileage Reconciliation** | Manual summing & spot-checks | **Automated centreline & lane-km verification** |
| **Endpoint QA** | Error-prone visual map review | **Automated node-degree endpoint detection (`!= 2`)** |
| **Output Format** | Inconsistent sheets | **Print-ready standardized operator PDFs** |

---

## 50-Second Walkthrough

<video controls playsinline width="100%">
  <source src="assets/demo-walkthrough.mp4" type="video/mp4">
  <source src="https://github.com/user-attachments/assets/5bf34ae9-48f0-421b-abfb-411c23a1e83e" type="video/mp4">
  Your browser does not support embedded video. <a href="assets/demo-walkthrough.mp4">Download the walkthrough MP4</a>.
</video>

> Raw GIS paste → Dynamic header normalization → Automated schema & node-degree endpoint validation → Exception overrides → Standardized print-ready operator route sheet.

---

## Before & After

| Raw Municipal GIS Export (`Raw_GIS_Paste`) | Print-Ready Operator Route Sheet (`Route` → PDF) |
| :---: | :---: |
| [assets/01-raw-gis-input.png] | [assets/04-final-route-sheet.png] |
| *Unformatted attribute table (up to 10,000 rows, 30+ columns, split road segments, nulls).* | *Standardized operator checklist with verified `FROM`/`TO` limits and exact centreline/lane-km totals.* |

---

## System Architecture (11-Tab Excel Pipeline)

| Stage | Workbook Tab(s) | Automated Function |
| :---: | :--- | :--- |
| **1. Ingest** | `Raw_GIS_Paste` | Accepts raw municipal GIS exports (up to 10,000 rows) with no column reordering required. |
| **2. Normalize** | `_Normalized` | Header-driven `INDEX/MATCH` mapping, centreline/lane-km math, and variance checks against GIS `Lane KM`. |
| **3. Schema Gate** | `Checks`, `Start_Here` | Verifies all 9 required GIS headers (`PASS`/`STOP`) and surfaces live segment, road, and warning counts. |
| **4. Topology QA** | `_Route_Original`, `Review` | Evaluates node-degree endpoints per street and flags any road where `endpoint_count != 2` (`SEE REVIEW`). |
| **5. Exceptions** | `Endpoint_Overrides`, `Combination_Overide`, `Endpoint_Combiner` | Applies verified overrides and merges split street names while reconciling `Original KM == Combined KM`. |
| **6. Output** | `Route` | Generates a standardized, print-ready operator route sheet ready for PDF export. |

---

## Validation & QA Walkthrough

### 1. Control Panel & Live Quality Gate (`Start_Here` & `Checks`)
Typing a route name (e.g., `Red 7`) into `Start_Here!B5` dynamically extracts all matching GIS segments, verifies all 9 required GIS headers (`PASS`/`STOP`), and surfaces live counts for selected segments, unique roads, calculation warnings, and unresolved endpoint conflicts.

[assets/02-dashboard-checks.png]

### 2. Node-Degree Endpoint Detection (`Review`, `Endpoint_Overrides`, `Combination_Overide`)
Real-world municipal road networks contain topology anomalies—ramps, loops, branches, and split road names. The engine counts degree-1 endpoints per street and flags any road where `endpoint_count <> 2` (`SEE REVIEW`) on the `Review` tab. Operators resolve genuine exceptions via structured override tables backed by an automated mileage reconciliation check (`Original KM == Combined KM`).

[assets/03-endpoint-review.png]

---

## Technical Deep-Dive

- **Schema-Resilient Ingestion (`_Normalized`):** Uses header-driven `INDEX/MATCH` lookups across `Raw_GIS_Paste!$A$1:$AZ$10000` so exports work even if GIS column order changes.
- **Automated Mileage Verification:** Converts raw geometry length (`SHAPE.STLength() / 1000`) to centreline km, multiplies by `Number of Lanes` for calculated lane km, and cross-checks against GIS-reported `Lane KM`.
- **Node-Degree Endpoint Logic:** Aggregates `Start Node` / `End Node` occurrences with `COUNTIFS` and array extraction to isolate true start/end intersections and flag non-linear topologies (`Endpoint count is not exactly 2`).
- **Split-Road Merging & Guardrails:** `Combination_Overide` merges split street names (e.g., `Clarence St` + `Clarence St S`) while validating `ABS(Original_KM - Combined_KM) < 0.00001`.
- **VBA / Macro Automation:** Standardizes formatting, filtering, and print-ready layout across 45+ routes.

### Repository Downloads
- [Download Excel Validation Workbook (`workbook/winter-route-gis-validator.xlsx`)](workbook/winter-route-gis-validator.xlsx)
- [Download Sample Route Sheet PDF (`samples/sample-route-green-2.pdf`)](samples/sample-route-green-2.pdf)

---

## Quick Start

1. Paste the full raw GIS export (including headers) into **`Raw_GIS_Paste`** starting at `A1`.
2. Open **`Start_Here`** and type the target route name in **`B5`** (matching `Winter Routes`).
3. Confirm **`Checks`** shows `PASS` and inspect **`Review`** for any flagged endpoint conflicts.
4. Activate or add verified fixes in **`Endpoint_Overrides`** or **`Combination_Overide`** until **`UNRESOLVED REVIEW ITEMS`** equals **`0`**.
5. Open **`Route`** and export to PDF (`File -> Export -> Create PDF/XPS`).
