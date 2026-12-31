# COPD-Cough-Preliminary-Analysis

A preliminary analysis for the Virufy COPD-Cough Research Challenge.

**Question:** can the public Cough-COPD dataset support a defensible
machine-learning study of COPD from cough audio, or could recording
artefacts explain model performance?

## Key findings

| ROC-AUC (logistic regression / random forest) | Cross-validation | Held-out test |
|---|---|---|
| Recording metadata | 0.55 / 0.68 | 0.56 / 0.80 |
| Quietest frames | 0.58 / 0.65 | 0.55 / 0.72 |
| Cough acoustics | 0.75 / 0.78 | 0.63 / 0.80 |

Recording properties alone predicted the class. This analysis does not
support a defensible diagnostic claim for COPD.

## Data

- Source: Cough-COPD (CC) Dataset, https://zenodo.org/records/10209837
- Version used: v1
- Contents used: 221 COPD and 632 healthy recordings (WAV)
- The audio is not included in this repository.

The notebook expects this layout:

```
COPD-Cough/
├── COPD/
└── Healthy/
```

## How to run

**Google Colab**

1. Download the dataset, unzip it and upload the `COPD-Cough` folder to
   the top level of Google Drive, so the data is at
   `MyDrive/COPD-Cough/COPD-Cough/`.
2. Open `copd_cough_analysis.ipynb` in Colab.
3. Select **Runtime → Restart session and run all** and allow Drive access.

If your folder is elsewhere, edit the Drive path in section 2.

**Local**

1. Install the dependencies:
   `pip install numpy pandas librosa soundfile scikit-learn matplotlib jupyter`
2. Set the `DATA_DIR` environment variable to the folder containing
   `COPD/` and `Healthy/`.
3. Run all cells in `copd_cough_analysis.ipynb`.

## Environment

Versions used for the reported results (printed by the first cell):

| Package | Version |
|---|---|
| Python | 3.13.18 |
| numpy | 2.4.6 |
| pandas | 2.2.3 |
| librosa | 0.11.0 |
| soundfile | 0.14.0 |
| scikit-learn | 1.6.1 |

## Method

- **Grouping:** no participant IDs were found, so same-class recordings no
  more than 30 seconds apart (from filename timestamps) form a session.
- **Split:** one of five grouped, stratified folds is held out.
- **Features:** recording metadata, spectrum of the quietest frames, and
  cough acoustics (MFCC and spectral statistics).
- **Models:** class-weighted logistic regression (primary) and random
  forest (secondary), with a dummy baseline and no hyperparameter search.
- **Random seed:** 42.

## Outputs

| File | Contents |
|---|---|
| `cv_results.csv` | cross-validation by feature set and model |
| `grouping_sensitivity.csv` | effect of the grouping rule |
| `added_value.csv` | shortcuts with and without cough features |
| `test_results.csv` | held-out test metrics |
| `roc_test.png` | held-out ROC curves |

## Limitations

Sessions only approximate participants. Demographics, smoking history,
site and device information were not available, and there is no external
validation. This code is for research only, not for diagnosis.
