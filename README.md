# DARCS-FL: Training-Set Selection for Chest X-ray Classifiers Under Domain Shift

Code for the paper *"Training-Set Selection for Chest X-ray Classifiers Under Domain Shift: A Critical Evaluation of Facility-Location Coresets"*.

This repository contains one resumable Google Colab notebook that reproduces the experiments: 24 data-selection methods, frozen ImageNet-pretrained DenseNet-121 features with a linear classifier, seven training-set sizes (100-2,000), and five random seeds, with patient-grouped source-pool resampling.

## What the notebook reproduces
- Tables 4-7 of the paper (method comparisons across domains and budgets)
- Statistical analysis: Friedman tests, leave-one-domain-out (LODO) validation, and the Holm-corrected claims audit over all 7 budgets
- Duplicate and leakage audits, and the paper's tables, figures and consistency checks

## Files
- `notebooks/DARCS_FL_IJPRAI_journal_notebook.ipynb` - the full pipeline, from the first cell to the last

## Datasets (not included, download them yourself)
| Role | Dataset | Link |
|------|---------|------|
| Source | Pediatric pneumonia (Kermany) | ADD LINK |
| Target (covid19) | COVID-19 Radiography Database | ADD LINK |
| Target (montgomery) | Montgomery TB set | ADD LINK |
| Target (shenzhen) | Shenzhen TB set | ADD LINK |
| Controls (tb_mixed) | Combined pneumonia/tuberculosis set | ADD LINK |

## How to run
1. Open the notebook in Google Colab (GPU runtime, T4 is enough).
2. Mount Google Drive when asked; results are saved there and the run resumes after a disconnect.
3. Set the dataset paths in the first configuration cell.
4. Run all cells in order.

## Requirements
See `requirements.txt`. Tested on Google Colab (T4 GPU).

## Reproducibility notes
- Five fixed random seeds, as listed in the paper.
- Selection indices per run are saved so every number can be traced.
- Section 4.6 (xrv-all backbone) uses a separate add-on cell: ADD NOTE HERE.

## License
MIT
