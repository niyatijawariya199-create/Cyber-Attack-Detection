# CP219 Project 2: Unsupervised IDS on IEC 61850 GOOSE

This repository contains code and notebooks for building and evaluating an unsupervised Intrusion Detection System (IDS) on IEC 61850 GOOSE traffic for smart grid substations. Asper the official project spec, use labels only for understanding/validation/evaluation — not for training. 

Files in this workspace
- project.txt — Official project specification and requirements.
- FINAL_ALL.ipynb — Consolidated visualization and comparison across attack types.
- INJECTION_FINAL.ipynb — Injection attack feature engineering and models.
- masquerade_FINAL.ipynb — Masquerade attack analysis with custom time-gap features.
- poisoning-FINAL.ipynb — Poisoning attack dataset exploration and clustering.
- replay_Final.ipynb — Replay attack evaluation and comparison.

Note: Data files (CSV) are not included per spec. Place them locally and point notebooks to the correct paths.

## Project objective 
Design and evaluate an unsupervised IDS to analyze GOOSE traffic in (near) real time and raise alerts for suspicious activity. Use labels only for understanding, validation, and evaluation — not for training.

Attack types covered
- Normal (legitimate traffic)
- Injection
- Masquerade
- Poisoning
- Replay



## Data setup
-Place the provided train/test CSVs in this folder (or a subfolder like data/).
-In each notebook’s first cell, update the file path variables to your CSV locations.

## How to run (interactive in jupyter)
1. Activate your environment:
```powershell
.venv\Scripts\activate
```
2. Launch Jupyter:

```powershell
jupyter
```
3. In the browser, open and run each notebook top-to-bottom:
-INJECTION_FINAL.ipynb
-masquerade_FINAL.ipynb
-poisoning-FINAL.ipynb
-replay_Final.ipynb
-FINAL_ALL.ipynb 

4. Figures/metrics render inline. Some notebooks also save PNGs to the repo root.
If your filenames include suffixes like (1), open the matching file names you actually have (e.g., INJECTION_FINAL (1).ipynb). Execution order stays the same.



## Features and models (high level)
Common features
- Timing: Epoch Time, t (UTC event time), derived gaps (e.g., capture_vs_event_time_diff, abs_time_diff, time_gap_adjusted)
- Sequence/state: stNum, sqNum, their deltas and resets
- Rate-based stats (e.g., message rates, bursts)

Models used across notebooks
- Isolation Forest
- K-Means (k=2)
- One-Class SVM (grid over kernels/nu/gamma)
- DBSCAN (with custom neighbor mapping for test)
- Gaussian Mixture (n=2)
- PCA for visualization and separability checks

Per spec, labels (attack) are used only for evaluation (accuracy, precision, recall, F1, confusion matrix), not for model fitting.

## Mapping to project tasks
- Task 1 — EDA: Distribution plots, scatter/box plots, correlation, PCA (in each attack notebook).
- Task 2 — Feature & Attack Characterization: Time-gap engineering, stNum/sqNum dynamics, rate/burst features; per-attack signatures highlighted in notebooks.
- Task 3 — Unsupervised Binary Detection: Train binary anomaly detectors (normal vs attack) with metrics on test.
- Task 4 — Unsupervised Multi-Class: Use clustering + labeling heuristics and PCA groupings; compare macro-precision/recall/F1 (see per-notebook dashboards and FINAL_ALL).
- Task 5 (optional): Extend with temporal windows, LSTM autoencoders, graph-based propagation, or hybrid thresholds.

## Reproducing figures and tables for the report
- Execute each notebook; metrics tables and confusion matrices are printed inline.
- PCA and model comparison plots are saved as PNG where implemented. If not saved, use:
  - Right-click the output cell → Save Image As, or
  - Add `plt.savefig("artifacts\<figure_name>.png", dpi=300, bbox_inches="tight")` before `plt.show()`.
- Keep font sizes legible (>=10 pt) per spec.



## Submission guidance (per spec)
- Submit a single ZIP containing:
  - All source code and notebooks.
  - This README with exact instructions to reproduce figures/tables.
  - Do not include original datasets. Include only restructured/derived data needed to run (if applicable).
- Report: up to 8 pages (first 4 text, remaining for tables/figures/references). Ensure figures are referenced and readable.

## Troubleshooting
-Kernel not showing: After activating .venv, run python -m ipykernel install --user --name proj2_venv and restart Jupyter; then pick proj2_venv.
-Long OCSVM grid: Shrink parameter grid or sample a subset for quick iteration.
-Plots not appearing in headless runs: rely on nbconvert HTML outputs produced above.
-Timezone inconsistencies: parse timestamps with utc=True; avoid casting epoch seconds to int.


