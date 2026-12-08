<div align="center">

# Winter Route GIS Validator & Sheet Generator

**Automated Excel/VBA GIS ETL, topology validation, and route-sheet standardization for 45+ municipal winter operations routes.**

![Microsoft Excel](https://img.shields.io/badge/Microsoft%20Excel-VBA%20%26%20Formulas-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![GIS ETL](https://img.shields.io/badge/GIS%20Data-Automated%20ETL-1f6feb?style=for-the-badge)
![Topology QA](https://img.shields.io/badge/Validation-Node--Degree%20Endpoints-8957e5?style=for-the-badge)
![Time Saved](https://img.shields.io/badge/Speed-1--2%20hrs%20%E2%86%92%20%3C5%20min-059669?style=for-the-badge)

</div>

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

<!-- FOR INLINE PLAYBACK ON GITHUB: Open README.md in GitHub's web editor, drag and drop assets/demo-walkthrough.mp4 onto this line, and delete the link below. -->
[Watch the 50-second end-to-end walkthrough (`assets/demo-walkthrough.mp4`)](assets/demo-walkthrough.mp4)

> Raw GIS paste -> Dynamic header normalization -> Automated schema & node-degree endpoint validation -> Exception overrides -> Standardized print-ready operator route sheet.

---

## Before & After

| Raw Municipal GIS Export (`Raw_GIS_Paste`) | Print-Ready Operator Route Sheet (`Route` -> PDF) |
| :---: | :---: |
| ![Raw GIS Input](assets/01-raw-gis-input.png) | ![Final Route Sheet](assets/04-final-route-sheet.png) |
| *Unformatted attribute table (up to 10,000 rows, 30+ columns, split road segments, nulls).* | *Standardized operator checklist with verified `FROM`/`TO` limits and exact centreline/lane-km totals.* |

---

## System Architecture

The workbook runs as a self-contained **11-tab ETL and QA engine** inside Excel with zero external software dependencies:

```mermaid
flowchart LR
    A["Raw_GIS_Paste\n(Raw GIS Export\nup to 10,000 rows)"] --> B["_Normalized\n(Dynamic INDEX/MATCH\nHeader Mapping &\nLength/Lane Math)"]
    B --> C["Checks\n(9-Header Schema &\nIntegrity Gate)"]
    B --> D["_Route_Original\n(Node-Degree\nEndpoint Extraction)"]
    D --> E["Review\n(Flags Streets Where\nEndpoint Count != 2)"]
    D --> F["Endpoint_Combiner &\nCombination_Overide\n(Split-Street Merges +\nKM Reconciliation)"]
    E --> G["Endpoint_Overrides\n(Verified Manual\nException Table)"]
    F --> H["Route\n(Print-Ready Operator\nRoute Sheet PDF)"]
    G --> H

    style A fill:#f3f4f6,stroke:#6b7280,color:#111827
    style B fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style C fill:#dcfce7,stroke:#16a34a,color:#14532d
    style E fill:#fef3c7,stroke:#d97706,color:#78350f
    style H fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
```

---

## Validation & QA Walkthrough

### 1. Control Panel & Live Quality Gate (`Start_Here` & `Checks`)
Typing a route name (e.g., `Red 7`) into `Start_Here!B5` dynamically extracts all matching GIS segments, verifies all 9 required GIS headers (`PASS`/`STOP`), and surfaces live counts for selected segments, unique roads, calculation warnings, and unresolved endpoint conflicts.

![Dashboard and Checks](assets/02-dashboard-checks.png)

### 2. Node-Degree Endpoint Detection (`Review`, `Endpoint_Overrides`, `Combination_Overide`)
Real-world municipal road networks contain topology anomalies—ramps, loops, branches, and split road names. The engine counts degree-1 endpoints per street and flags any road where `endpoint_count <> 2` (`SEE REVIEW`) on the `Review` tab. Operators resolve genuine exceptions via structured override tables backed by an automated mileage reconciliation check (`Original KM == Combined KM`).

![Endpoint Review](assets/03-endpoint-review.png)

---

<details>
<summary><strong>Technical Deep-Dive (Formulas, VBA & Repository Structure)</strong></summary>

### Core Technical Mechanisms
- **Schema-Resilient Ingestion (`_Normalized`):** Uses header-driven `INDEX/MATCH` lookups across `Raw_GIS_Paste!$A$1:$AZ$10000` so exports work even if GIS column order changes.
- **Automated Mileage Verification:** Converts raw geometry length (`SHAPE.STLength() / 1000`) to centreline km, multiplies by `Number of Lanes` for calculated lane km, and cross-checks against GIS-reported `Lane KM`.
- **Node-Degree Endpoint Logic:** Aggregates `Start Node` / `End Node` occurrences with `COUNTIFS` and array extraction to isolate true start/end intersections and flag non-linear topologies (`Endpoint count is not exactly 2`).
- **Split-Road Merging & Guardrails:** `Combination_Overide` merges split street names (e.g., `Clarence St` + `Clarence St S`) while validating `ABS(Original_KM - Combined_KM) < 0.00001`.
- **VBA / Macro Automation:** Standardizes formatting, filtering, and print-ready layout across 45+ routes.

### Repository Contents
- `workbook/winter-route-gis-validator.xlsx` — Complete 11-tab Excel GIS validation workbook.
- `samples/sample-route-green-2.pdf` — Sample print-ready operator route sheet (`GREEN 2`).
- `assets/` — Walkthrough video (`demo-walkthrough.mp4`) and annotated screenshots.

</details>

---

## Quick Start

1. Paste the full raw GIS export (including headers) into **`Raw_GIS_Paste`** starting at `A1`.
2. Open **`Start_Here`** and type the target route name in **`B5`** (matching `Winter Routes`).
3. Confirm **`Checks`** shows `PASS` and inspect **`Review`** for any flagged endpoint conflicts.
4. Activate or add verified fixes in **`Endpoint_Overrides`** or **`Combination_Overide`** until **`UNRESOLVED REVIEW ITEMS`** equals **`0`**.
5. Open **`Route`** and export to PDF (`File -> Export -> Create PDF/XPS`).