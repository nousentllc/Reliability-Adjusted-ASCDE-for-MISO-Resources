# Reliability-Adjusted ASCDE (MISO): LOLE/EUE → VOLL Substitution

## Research guide

Reviewed 23 December 2026 · [Source revision 798f000c1](https://github.com/nousentllc/Reliability-Adjusted-ASCDE-for-MISO-Resources/tree/798f000c1d723229ebec750b34617727b42d3b8a)

### Manuscript and publication

[Reliability-adjusted ASCDE for MISO resources](main.tex) is available as manuscript source. The [catalog](docs/ARTIFACT_CATALOG.md) records the gap in compiled coverage.

### Findings and implications

One formulation spreads expected outage cost over delivered energy. The other assigns an exposure proxy. They answer different allocation questions.

### Verification and Lean coverage

The manuscript specifies two calculations using expected unserved energy and the value of lost load. This repository contains no Lean proof files.

### Negative results and counterexamples

Loss-of-load frequency alone does not determine how many megawatt-hours go unserved.

### Open questions

Which resource rankings survive both allocation rules and alternative outage valuations?

### Versions and reproduction

Reconcile annual dollars and delivered MWh for both formulations using identical scarcity inputs. [Recorded file identities](docs/artifact-manifest-2026-12-13.json)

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

## Project files

[Manuscript](main.tex) · [Bibliography](references.bib)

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
