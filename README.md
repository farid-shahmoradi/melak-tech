# MELAK (v13.0)

**A local-first decision-support platform for technology governance in state-owned holding companies**

[![Version](https://img.shields.io/badge/version-v13.0-0E5A5F.svg)](https://is.gd/melak_v13)
[![License: MIT](https://img.shields.io/badge/License-MIT-1E293B.svg)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-zero%20(local--first)-2E7D32.svg)](#quick-start)

- **Live interactive prototype:** https://is.gd/melak_v13
- **Author:** Farid Shahmoradi (Department of Public Administration, University of Sistan and Baluchestan, Zahedan, Iran)
- **Licence:** MIT License (see [`LICENSE`](LICENSE))

---

## Overview

**MELAK** (*Meyar-e Elzam-e Amalkard va Karamad-i*, or Benchmark for Technology Governance) is a self-contained, browser-native HTML5/CSS3/ES6 decision-support application designed for state-owned holding companies (SOHCs), technology vice-presidencies, subsidiary managers, and public-sector policy advisers.

MELAK operationalises a three-layer technology governance framework grounded in three triangulated evidence streams:
1. A qualitative meta-synthesis of **242** international studies (`992` inductive codes; inter-coder reliability `Cohen's κ = 0.90` on a stratified 25-study subset; `92%` agreement across `AT1–AT5`).
2. A comparative institutional audit of **86** documents across **8** benchmark jurisdictions (Singapore, Norway, China, France, India, Malaysia, Indonesia, and the United Arab Emirates) aligned with the 2024 OECD SOE Guidelines, `ISO/IEC 38500:2024`, `ISO 56001:2024`, and `ISO 56003:2019`.
3. A legal-documentary audit of **33** core Iranian statutes and regulations, encoding public-law boundaries between budget-attached state enterprises and Commercial-Code public holdings, Article 598 of the Islamic Penal Code (1996) versus Article 5 of the 1988 Anti-Embezzlement Act, and the constitutional hierarchy of norms (Articles 36, 51, 71, and 170).

> **Epistemic transparency notice:** Release `v13.0` is an equal-weight (`1/11` per axis) pre-fieldwork prototype. Empirical construct weights will replace equal weights in `v14+` upon completion of the companion national Delphi (`CREDES`) and `PLS-SEM` fieldwork.

## Repository Structure

```text
melak-v13/
├── index.html                              # Complete single-file local-first web application (v13.0)
├── LICENSE                                 # MIT License (Copyright 2026 Farid Shahmoradi)
├── CITATION.cff                            # Machine-readable citation metadata for GitHub/Zenodo
├── .zenodo.json                            # Zenodo archive metadata
├── README.md                               # Project overview, usage, and reproducibility guide
├── examples/
│   └── sample_holding_state_v13.json       # Illustrative holding snapshot reproducing Section 3 of the paper
└── docs/
    ├── User_Guide_v13.0_FA.docx            # Bundled Persian User Guide (v13.0)
    └── Presentation_Guide_v13.0_FA.docx    # Bundled Persian Presentation Guide (v13.0)
```

## Quick Start (Offline or Online)

MELAK requires **no server, build step, or internet connection**:

1. Download or clone this repository.
2. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, or Safari) on Windows, macOS, or Linux.
3. All case records and governance scores remain strictly on your device via browser `localStorage` (`melak_exec_v12` and `melak_v12_4_eco_state`) with zero external telemetry.

## Reproducing the Illustrative Example (Section 3)

To reproduce the end-to-end industrial holding walkthrough described in Section 3 of the accompanying *SoftwareX* manuscript:

1. Open `index.html` in your browser (or visit https://is.gd/melak_v13).
2. In the left navigation sidebar, click **بازیابی فایل کار (JSON)** (*Restore JSON Workspace*).
3. Select [`examples/sample_holding_state_v13.json`](examples/sample_holding_state_v13.json).
4. Once reloaded, inspect:
   - **Executive Workspace:** The 4-KPI Boardroom Strip displaying 3 operating subsidiaries and the `65`-billion-toman TRL-5 predictive-maintenance pilot automatically routed above the `50`-billion-toman parent board ceiling to General Assembly approval.
   - **Governance Assessment:** The 11-axis radar chart and `#layerGapBox` flagging the active *Rule-to-Allocation Gap* between Layer 1 and Layer 3.
   - **Policy & Legal Centre:** One-click offline RTL Word (`.doc`) exports for the Board Decision Pack, Assessment Report, Policy Brief, and 10 categorised governance templates.

## Automated Verification Summary (v13.0)

- **ECMAScript syntax:** `node --check` passes on `4/4` embedded `<script>` blocks (`0` syntax errors).
- **Institutional neutrality & UTF-8 integrity:** `0` commercial-entity references and `0` encoding defects.
- **Persistence & compatibility:** Unified dual-namespace JSON export/restore verified with backward compatibility for `v12.x` snapshots.
- **Live deployment:** `https://is.gd/melak_v13` resolves via HTTP `301` to HTTP `200` with all `v13.0` structural markers verified.

## Citation

If you use MELAK in academic research or institutional pilots, please cite this repository via [`CITATION.cff`](CITATION.cff):

```bibtex
@software{shahmoradi_2026_melak_v13,
  author       = {Shahmoradi, Farid},
  title        = {{MELAK (v13.0): A local-first decision-support platform for technology governance in state-owned holding companies}},
  year         = 2026,
  version      = {13.0},
  publisher    = {Zenodo},
  url          = {https://is.gd/melak_v13}
}
```
