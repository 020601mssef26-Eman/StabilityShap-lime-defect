# Stability of SHAP and LIME explanations in software defect prediction

Code and results for the paper "Evaluating the Stability of SHAP and LIME Explanations in Software Defect Prediction Across Model Seeds and Data Splits" (Computers, MDPI).

## What this repository contains
- `UpdatedFinalSDP_stability_and_datasplit_SHAP_andLime_R8.ipynb`: the full analysis notebook (all experiments in the paper).
- `Finalresults/`: result tables (CSV), figures and saved explanations used for every table and figure in the paper.
- `requirements.txt`: Python libraries and versions.

## Data
CM1, JM1 and PC1 are cleaned NASA defect datasets (Shepperd et al.; Zenodo records 268434, 268514 and 268456). They are redistributed unchanged with credit to the original creators. The notebook can also download them from Zenodo.
Number of modules: CM1 327, JM1 7,782, PC1 705. Features: 37, 21 and 37.

## How to run
1. Open the notebook in Google Colab (CPU is enough) or locally.
2. Install the libraries: `pip install -r requirements.txt`
3. Run the cells from top to bottom. Set `QUICK = True` in cell R0 for a 2-minute test run.

## Run order and run time
| Part | Content | Time (free Colab CPU) |
| Main run | Training, tuning, SHAP and LIME explanations for 10 seeds | about 14 minutes |
| R1 to R8 | Chance correction, two-way bootstrap, LIME samples, seeds, metric groups, defective modules , Agreement in sign ,Training data resampled, fixed explained modules  | about 3 hours |

## Which file gives which result in the paper
| Paper | File |
|---|---|
| Table 5 | results/stability_table.csv |
| Table 6 | results/chance_corrected_stability.csv |
| Table 7 | results/sign_agreement.csv |
| Table 8 | results/bootstrap_modules_and_seeds.csv, results/shap_vs_lime.csv |
| Table 9 | results/split_variation.csv |
| Table 10 | results/split_resample.csv, results/split_resample_diff.csv, results/split_resample_retune.csv |
| Table 11 | results/topN_sensitivity.csv |
| Table 12 | results/lime_sample_size.csv |
| Table 13 | results/crossed_seeds.csv |
| Table 14 | results/metric_group_agreement.csv |
| Figure 5 | results/fig_stability.png |

## Reproducibility notes
- Seeds: model seeds 0 to 9, main split seed 0, LIME seed equals the model seed unless stated.
- Re-running gives the same top-10 lists as in the paper (the notebook checks this in R7).
## License
Code: MIT (see LICENSE). Data: see the original Zenodo records.

