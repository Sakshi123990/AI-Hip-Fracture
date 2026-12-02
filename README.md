# Day-1 care planning after hip fracture surgery — research dashboard

A static, public version of the project dashboard. It runs on GitHub Pages or any web host: one `index.html`, a local copy of d3 (`d3.v7.min.js`) and 18 small CSV files, all at the repository root next to `index.html`.

**Research only. Not for clinical use.**

## What is (and is not) in this repository
- **Included:** aggregate results only, such as AUROC, calibration groups, decision curves, subgroup results, cohort counts and literature comparisons. Counts under 11, and values that would reveal them, are masked.
- **Invented patients:** the 24 ward beds. They were made up from hand-written clinical rules and scored privately; they are not real records.
- **Not included:** MIMIC-IV, MOVER or All of Us patient-level data, derived patient tables, trained models, model weights or any code that scores patients. These stay with credentialed users under each dataset's terms.

## Data sources
| Dataset | Role | Patients |
|---|---|---|
| MIMIC-IV v3.1 (Boston, PhysioNet) | Builds every model; one locked temporal test | 1,962 development (2008–2016), 676 test (2017–2022) |
| MOVER (UC Irvine, 2015–2022) | External test of the frozen long-stay model | 242 |
| All of Us (NIH, multi-site) | Design replication with a separate model | 336 test |

## Files
`index.html`, `d3.v7.min.js` and these CSVs at the root: `headline`, `thresholds`, `comparators`, `roc`, `calibration`, `dca`, `subgroups`, `timecourse`, `rolling`, `workload`, `robustness`, `flow`, `drivers`, `compare`, `external`, `optimism`, `papers`, `ward`.

Each CSV loads on its own. If one is missing, only the charts that use it show "Failed to load", and a notice at the top names the file.

## Preview locally
Run `python3 -m http.server` in this folder, then open http://localhost:8000. The page loads its data with `fetch`, so opening the file directly from disk will not work.

## Updating
Replace a CSV at the root with one that has the same columns, then push. The page reads the files each time it loads.

## Licence
Page code: MIT (see `LICENSE`). Aggregate figures and text: CC BY 4.0. d3 is ISC-licensed (© Mike Bostock). The underlying datasets keep their own licences: the PhysioNet Credentialed Health Data License for MIMIC-IV and the MOVER and All of Us terms.

## Citation
See `CITATION.cff`. Please also cite MIMIC-IV: Johnson AEW, Bulgarelli L, Shen L, et al. MIMIC-IV, a freely accessible electronic health record dataset. *Sci Data*. 2023;10:1.
