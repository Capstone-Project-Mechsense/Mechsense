# Stage A: CWRU fault diagnosis (Person 2)

Four classifiers (Logistic Regression, Random Forest, SVM, gradient boosting) on the 10-class labeled feature file
`data/feature_time_48k_2048_load_1.csv` (2,300 windows, 230 per class).

## Run it
Open `notebooks/StageA_CWRU_models.ipynb` (Colab or Jupyter) and run all cells. It finds the CSV in `../data/` and writes to `../results/`.
Optional: `pip install xgboost` so the boosting model is real XGBoost (otherwise scikit-learn HistGradientBoosting stands in).

## Method
- Split by time block, not randomly: windows 1-156 train, 5-window gap, windows 162-230 test. Each class is one recording, so a random split lets the model recognise the recording and inflates scores (about 0.96).
- Tuning: 4-fold blocked cross-validation inside the training part, scored with macro-F1.
- The file has no `window` column; it is created from row order within each fault (assumed to be time order).
- Features `mean` and `form` are excluded in the recommended run. `mean` is a per-recording offset. In this CSV `form` equals rms / mean (signed), not rms / mean(|x|) as documented in `CWRU.ipynb`, so it behaves like the same offset.

## Results (test macro-F1, recommended run)
| Model | Macro-F1 |
|---|---|
| Logistic Regression | 0.852 |
| Random Forest | 0.862 |
| SVM (RBF) | 0.863 |
| Gradient boosting (XGBoost stand-in unless xgboost installed) | 0.865 |

Hard classes: `OR_014_6_1` and `Ball_007_1`. With all 9 features the scores are about 0.95-0.97, but that gain comes from `mean`/`form`.

## Folders
- `results/recommended_7_features/`: confusion matrices (PNG), per-class metrics (CSV), feature importance, model comparison
- `results/comparison_as_is_9_features/`, `results/comparison_minus_mean_only/`: same outputs for the other feature sets, for comparison

## Caveats
One rig, one load, one speed, one recording per class. Scores show the pipeline works on this benchmark, not that it generalises (holding out a whole defect size dropped type accuracy to about 40% in a separate check).
