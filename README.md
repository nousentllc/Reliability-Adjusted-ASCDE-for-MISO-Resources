# Reliability-Adjusted ASCDE (MISO): LOLE/EUE → VOLL Substitution

## Manuscripts and preservation · December 13, 2026

[Manuscript and PDF catalog](docs/ARTIFACT_CATALOG.md) · [File identities and compilation gaps](docs/artifact-manifest-2026-12-13.json).

The committed manuscript sources are indexed with their exact identities. A fresh compiled PDF was not established in this reconciliation; the catalog records the observed dependency or build gap.


A LaTeX-first research module that integrates **MISO LOLE-study adequacy outputs**—especially **Expected Unserved Energy (EUE)**—into an **Adjusted System Cost of Delivered Electricity (ASCDE)** framework via **Value of Lost Load (VOLL)** monetization.

This repo formalizes two reliability adders (Rel_A / Rel_B), provides unit discipline and normalization rules (including **energy-limited resources**), and derives queue-triage and RA-procurement scoring modules that bind to scarcity exposure.

---

## What this repo contains

### Core concept
We replace (or complement) accreditation/CONE-style reliability adders with a scarcity-cost term based on:
- **EUE** from MISO LOLE studies (system-level unserved energy), and
- **VOLL** as a monetization lever ($/MWh unserved).

Two variants:
- **Rel_A (system scarcity intensity):** allocates system EUE×VOLL per delivered MWh
- **Rel_B (exposure-scaled):** applies an exposure proxy using **(1 − ELCC)** (with optional nonlinear extension $`\phi(\mathrm{ELCC};\gamma)`$)

### Implemented sections (in `main.tex`)
- Definitions + unit/normalization discipline (MW-yr → kW-yr; delivered-MWh denominators)
- **Energy-limited normalization** for storage and DR/EE (throughput-based, not CF-based)
- Baseline vs stress illustrative table (verbatim values + defensibility notes)
- Sensitivity analysis: VOLL, EUE magnitude, exposure nonlinearity $`\gamma`$
- Policy modules:
  - **Queue triage** (max / hybrid reliability signal)
  - **Procurement scoring** (smooth blend via $`\lambda`$; scarcity-indexed adders)
- Appendix: **Empirical instantiation + lineage template** (drop-in audit scaffold)
- **Exhibit B**: worked example for Solar PV with arithmetic reconciliation

---

## Repository structure

├── main.tex                 # Primary LaTeX manuscript
├── references.bib           # BibTeX references (plain style)
└── README.md

## Citation Block

Candler, Justin. Reliability-Adjusted ASCDE (MISO): LOLE/EUE → VOLL Substitution. GitHub repository / LaTeX manuscript, version 0.1, January 26, 2026.

or

@misc{Candler_ASCDE_MISO_2026,
  author       = {Candler, Justin},
  title        = {Reliability-Adjusted ASCDE for MISO Resources: LOLE/EUE to VOLL Substitution},
  howpublished = {GitHub repository (LaTeX manuscript)},
  year         = {2026},
  month        = jan,
  note         = {Version 0.1. Accessed 2026-01-26},
  url          = {https://github.com/nousentllc/Reliability-Adjusted-ASCDE-for-MISO-Resources}
}
