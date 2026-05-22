# Saans Neonatal CPAP — In Vitro Bench Study

**In Vitro Evaluation of Imposed Work of Breathing and Pressure Stability of the Saans Neonatal CPAP System Designed for Low-Resource Settings**

> B.M.S. College of Engineering, Bangalore, India
> Test Report No. BMSCE/R&D/2022-23/02

---

## Authors

| Name | Affiliation | Role |
|---|---|---|
| Abhishek Appaji | BMSCE | Conceptualization, Methodology, Investigation, Data curation, Writing |
| Rajeev H Venkatesh | BMSCE | Software, Formal analysis, Visualization, Writing |
| Ashwini Appaji | BMSCE | Supervision, Resources, Project administration |

**Device provided by:** InnAccel Technologies Pvt Ltd, Bangalore, India (no role in study design, analysis, or manuscript preparation).

---

## Study Overview

This repository contains the complete analysis pipeline, raw data, and manuscript files for a bench-top evaluation of the **Saans NBM** — a portable, battery-capable, quad-powered bubble CPAP device designed for neonatal respiratory support in low-resource settings and during transport.

The study measures **imposed work of breathing (iWOB)**, **airway pressure stability**, and **circuit resistance** using an ASL 5000 breathing simulator, and compares Saans against five commercially available CPAP systems using published data from Heenan et al. (2020).

### Key Findings

- Saans iWOB: **9.73 ± 1.17 to 14.71 ± 1.41 mJ/breath** across neonatal and infant profiles
- Saans ranks **3rd** among six devices for all neonate conditions; **2nd or 3rd** for infant conditions depending on flow rate
- Saans is **significantly lower** than Pumani 2nd generation across all six conditions (all p < 0.001; Cohen's d = −2.85 to −5.33)
- Saans vs Fisher & Paykel: **lower at infant 7 and 8 L/min** (d = −0.47 to −2.50); **higher at all neonate flows and infant 6 L/min** (d = +1.40 to +3.91)
- Mean airway pressure **within 0.3 cmH₂O** of set PEEP (8 cmH₂O) across all conditions

---

## Repository Structure

```
SaanS_CPAP_Study/
│
├── data/
│   ├── Imposed_work_of_breathing_and_PEEP_2.xlsx   # Primary iWOB dataset (v2 — corrected)
│   ├── Resistance_And_Oxygen_consumption.xlsx       # Circuit resistance: 14 interfaces
│   ├── infant_breath_samples_infant_6LPM8CM.csv    # ASL 5000 breath export — Infant 6 L/min
│   ├── infant_breath_samples_infant_7LPM.csv       # ASL 5000 breath export — Infant 7 L/min
│   ├── infant_breath_samples_infant_8LPM_8CM.csv   # ASL 5000 breath export — Infant 8 L/min
│   ├── Neonate_Breath_Samples_Neonate_6LPM8CM.csv  # ASL 5000 breath export — Neonate 6 L/min
│   ├── Neonate_Breath_Samples_Neonate_7lpm8cm.csv  # ASL 5000 breath export — Neonate 7 L/min
│   └── Neonate_Breath_Samples_Neonate_8lpm8cm.csv  # ASL 5000 breath export — Neonate 8 L/min
│
├── analysis/
│   └── Saans_CPAP_Analysis_v3.py                   # Main analysis pipeline (Colab-ready)
│
├── results/
│   ├── table1_saans_iwob.csv                       # Table 1: Saans mean iWOB ± SD
│   ├── table2_anova.csv                            # Table 2: ANOVA results
│   ├── table2_pairwise.csv                         # Table 2: Pairwise t-tests + Cohen's d
│   ├── fig1_iwob_neonate.png                       # Fig 1: iWOB bar chart — Neonate
│   ├── fig2_iwob_infant.png                        # Fig 2: iWOB bar chart — Infant
│   ├── fig3_boxplots_neonate.png                   # Fig 3: Box plots — Neonate
│   ├── fig4_boxplots_infant.png                    # Fig 4: Box plots — Infant
│   ├── fig5_pressure_stability.png                 # Fig 5: Pressure stability
│   ├── fig6_resistance.png                         # Fig 6: Circuit resistance
│   ├── fig7_heatmap.png                            # Fig 7: iWOB heatmap
│   ├── fig8_forest_vs_fp.png                       # Fig 8: Forest plot vs F&P
│   ├── fig9_forest_vs_pumani2g.png                 # Fig 9: Forest plot vs Pumani 2G
│   └── fig10_ranking.png                           # Fig 10: Device ranking grid
│
├── manuscript/
│   ├── Saans_CPAP_Manuscript_v8_RC.docx            # Respiratory Care format (v8)
│   ├── Saans_CPAP_Manuscript_v8_RiE.docx           # Results in Engineering format (v8)
│   └── Saans_Manuscript_v7_vs_v8_Changes.docx      # Version diff document
│
└── README.md
```

---

## Analysis Pipeline

The script `Saans_CPAP_Analysis_v3.py` is the single source of truth for all tables and figures. It runs in **Google Colab** or locally with Python 3.10+.

### Critical note on WOB column

The correct ASL 5000 column for imposed work of breathing is:

```
"Insp Work (mJ)"          ← CORRECT
"WOB Between Pmin and PEEP (mJ)"   ← WRONG (underestimates by 18–32%)
```

Earlier versions of the analysis used the wrong column. All outputs in this repository use the corrected column.

### Running in Google Colab

1. Upload the 8 data files to `MyDrive/SaansData/` on Google Drive (see [Data Files](#data-files) below)
2. Open `Saans_CPAP_Analysis_v3.py` in Colab
3. In **Cell 1**, uncomment the Drive mount lines and verify the paths:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   DATA_DIR   = "/content/drive/MyDrive/SaansData"
   OUTPUT_DIR = "/content/drive/MyDrive/SaansData/results"
   ```
4. Run all cells in order (Cell 0 → Cell 15)
5. All 10 figures and 3 CSV tables are saved to `OUTPUT_DIR`

### Running locally

```bash
pip install openpyxl scipy numpy pandas matplotlib seaborn
```

Edit the local paths in Cell 1:
```python
DATA_DIR   = "/path/to/your/data"
OUTPUT_DIR = "/path/to/your/output"
```

Then run:
```bash
python Saans_CPAP_Analysis_v3.py
```

### Expected outputs

| Output | Description |
|---|---|
| `table1_saans_iwob.csv` | Mean ± SD iWOB for Saans across all 6 conditions |
| `table2_anova.csv` | One-way ANOVA results (F-statistic, p-value, n per group) |
| `table2_pairwise.csv` | Pairwise t-tests and Cohen's d (Saans vs F&P; Saans vs Pumani 2G) |
| `fig1_iwob_neonate.png` | 6-device iWOB bar chart — Neonate (4.0 kg) profile |
| `fig2_iwob_infant.png` | 6-device iWOB bar chart — Infant (5.5 kg) profile |
| `fig3_boxplots_neonate.png` | Breath-by-breath box plots — Neonate |
| `fig4_boxplots_infant.png` | Breath-by-breath box plots — Infant |
| `fig5_pressure_stability.png` | Mean airway pressure + min–max range, both profiles |
| `fig6_resistance.png` | Circuit resistance across 14 nasal interfaces |
| `fig7_heatmap.png` | iWOB heatmap — 6 devices × 6 conditions |
| `fig8_forest_vs_fp.png` | Forest plot: Cohen's d, Saans vs Fisher & Paykel |
| `fig9_forest_vs_pumani2g.png` | Forest plot: Cohen's d, Saans vs Pumani 2nd Gen |
| `fig10_ranking.png` | Device ranking grid — both profiles |

---

## Data Files

All 8 files must be present in `DATA_DIR` before running the script.

| File | Source | Used for |
|---|---|---|
| `Imposed_work_of_breathing_and_PEEP_2.xlsx` | InnAccel Technologies (corrected v2) | Tables 1 & 2, Figs 1–4, 7–9 |
| `Resistance_And_Oxygen_consumption.xlsx` | BMSCE bench measurement | Fig 6 |
| `infant_breath_samples_infant_6LPM8CM.csv` | ASL 5000 export | Cell 3 cross-check |
| `infant_breath_samples_infant_7LPM.csv` | ASL 5000 export | Cell 3 cross-check |
| `infant_breath_samples_infant_8LPM_8CM.csv` | ASL 5000 export | Cell 3 cross-check |
| `Neonate_Breath_Samples_Neonate_6LPM8CM.csv` | ASL 5000 export | Cell 3 cross-check |
| `Neonate_Breath_Samples_Neonate_7lpm8cm.csv` | ASL 5000 export | Cell 3 cross-check |
| `Neonate_Breath_Samples_Neonate_8lpm8cm.csv` | ASL 5000 export | Cell 3 cross-check |

> **Note on the Excel file:** Use `Imposed_work_of_breathing_and_PEEP_2.xlsx` (the InnAccel-corrected version), not the original `Imposed_work_of_breathing_and_PEEP.xlsx`. Both files have the same numerical data; v2 has previously hidden Saans columns made visible.

> **Note on CSV files:** The 6 CSV files are ASL 5000 raw breath exports. They are only used in Cell 3 to verify that the correct WOB column is being read. The actual iWOB values for all tables and figures are sourced from the Excel file.

---

## Methods Summary

| Parameter | Value |
|---|---|
| Simulator | ASL 5000, IngMar Medical (3 L cylinder) |
| Resistance analyzer | Fluke VT650 Gas Flow Analyzer |
| Set PEEP | 8 cmH₂O |
| Fresh gas flows tested | 6, 7, 8 L/min |
| Patient profiles | Neonate (4.0 kg, 24 mL VT, 67 BPM); Infant (5.5 kg, 32 mL VT, 60 BPM) |
| Breaths analyzed | 47 per condition (Neonate); ~40 per condition (Infant) |
| Trimming | First 10 + last 10 breaths discarded per run |
| WOB column used | `Insp Work (mJ)` from ASL 5000 output |
| Statistics | One-way ANOVA + pairwise t-tests + Cohen's d (pooled SD) |
| Python version | 3.12 (SciPy 1.13, NumPy 1.26) |
| Interfaces tested | 14 configurations across 4 brands (Besmed Hudson, Respicare, Besmed, Neotech) |
| Comparator data | Heenan et al. (2020) — Diamedica, Fisher & Paykel, Pumani 1G & 2G, Medijet |

> **Excluded:** Preterm profile (2.5 kg) — a separate dataset is in preparation and will be published as a follow-up study.

---

## Manuscript Status

| Version | Journal format | Status |
|---|---|---|
| v7 | Respiratory Care | Superseded — contained analysis errors |
| v7 | Results in Engineering | Superseded — contained analysis errors |
| **v8** | **Respiratory Care** | **Current — corrected analysis** |
| **v8** | **Results in Engineering** | **Current — corrected analysis** |

### Key corrections v7 → v8

- **Wrong WOB column fixed:** `Insp Work (mJ)` now used instead of `WOB Between Pmin and PEEP (mJ)`
- **Table 1 SDs corrected:** were inflated ~2× (e.g. Infant 6 L/min: ±3.2 → ±1.36)
- **Table 2 Saans means corrected:** were 18–32% too low
- **Table 2 F&P values corrected:** wrong values for several neonate and preterm conditions
- **Sample sizes corrected:** from pooled n=91–98 to per-condition trimmed n=47/40
- **Comparison direction corrected:** Saans is *higher* than F&P for neonate (all flows) and infant 6 L/min — this was reported as *lower* in v7

See `Saans_Manuscript_v7_vs_v8_Changes.docx` for a full cell-by-cell change log.

---

## Dependencies

```
openpyxl >= 3.1
scipy >= 1.13
numpy >= 1.26
pandas >= 2.2
matplotlib >= 3.8
seaborn >= 0.13
```

Install all at once:
```bash
pip install openpyxl scipy numpy pandas matplotlib seaborn
```

---

## Citation

If using the analysis pipeline or data from this repository, please cite the manuscript (citation to be updated upon journal acceptance):

> Appaji A, Venkatesh RH, Appaji A. In Vitro Evaluation of Imposed Work of Breathing and Pressure Stability of the Saans Neonatal CPAP System Designed for Low-Resource Settings. *[Journal name pending]*. 2026.

---

## License

Data and code in this repository are shared for academic reproducibility. The Saans device is a product of InnAccel Technologies Pvt Ltd. All device specifications and trademarks belong to their respective owners.

---

## Contact

Rajeev H Venkatesh — B.M.S. College of Engineering, Bangalore 560019, India
