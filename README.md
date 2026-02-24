# FAERS Cardio-Oncology (2015–2025) — PS-only disproportionality + AI emerging signal detection

This repository is prepared for **one-shot push** to GitHub as the reproducibility package for a BMC Cancer submission.

## Scientific contribution (what this adds)
- Oncology-focused **active comparator** cohort restricted to **Primary Suspect (PS)** reports for 10 pre-specified antineoplastic agents.
- Signal discovery via **ROR + Fisher’s exact test**, sparse-cell stability via **Haldane–Anscombe correction**, and multiple-testing control via **Benjamini–Hochberg FDR** across 90 pre-specified tests.
- AI-based **time-series anomaly detection (Isolation Forest)** to flag abrupt changes in reporting volume (emergence dynamics).

> FAERS is a spontaneous reporting system. Results reflect *reporting disproportionality* and do not estimate incidence or prove causality.

## Included processed transparency tables
- `data_processed/Table_S1_All_90_Signals.csv` (Table S1; full 90-screening results)
- `data_processed/Table_S2_Female_Subgroup.csv` (Table S2; female subgroup)
- `data_processed/Table_S3_Male_Subgroup.csv` (Table S3; male subgroup)

## Raw FAERS data
Raw FAERS quarterly releases (2015Q1–2025Q4, or latest 2025 quarter) must be downloaded from the FDA website and placed under `data_raw/`. This repository **does not** redistribute raw FAERS.

## Quickstart (re-generate main outputs from processed tables)
```bash
pip install -r requirements.txt
python scripts/30_make_main_tables.py
python scripts/40_make_fig2_volcano.py
python scripts/50_make_fig3_timeseries_iforest.py
```

## Code availability (manuscript text)
See `docs/Code_Availability.txt` [(replace xxxxxxx with your GitHub URL)](https://github.com/drman44/FAERS-CardioOncology-2015-2025).

## License
MIT.
