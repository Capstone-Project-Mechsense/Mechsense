# MechSense IMS remaining useful life experiments

These notebooks explore two ways to estimate the remaining useful life (RUL) of bearings from IMS vibration recordings. The team retained both approaches as research experiments and did not integrate either into the final MechSense application because other models and methods performed better in the team's evaluation. The final application uses a separate snapshot random forest. Its own late-life results also show where a simple baseline performed better.

## Repository guide

| File or folder | Role |
| --- | --- |
| [Features_RUL.ipynb](Features_RUL.ipynb) | Supervised RUL regression with recording-level vibration features and grouped validation |
| [Paper_Method_Implementation_Fixed.ipynb](IMS/Paper_Method_Implementation_Fixed.ipynb) | Paper-inspired Chen–Lee health indicator, prediction trigger, and iterative RUL forecast |
| `ims_set1_features.csv`, `ims_set2_features.csv`, `ims_set3_features.csv` | Precomputed inputs for the supervised notebook |
| `IMS/*_CEFV.csv` | Saved per-recording Euclidean feature sequences for the paper notebook |
| [rul_outputs/](rul_outputs/) | Supervised experiment tables, held-out predictions, configuration, and research model export |
| `CWRU/`, `CWRU_EDA.ipynb`, `NASA/` | Additional project data and exploration |

## Data and target

The IMS tests follow bearings through repeated vibration recordings. The feature notebook starts with 46,480 sensor-channel rows and 15 candidate predictors. It filters to bearings with documented failures and averages channels belonging to the same bearing and recording, yielding 11,620 bearing-recording rows. Predictors cover signal amplitude and shape, frequency-band energy, spectral centroid, and envelope-spectrum features. The target comes from `hours_to_end` in the supplied tables.

| Test | Failed bearings in the feature study | Recordings per bearing | Paper study bearing |
| --- | --- | ---: | --- |
| Set 1 | Bearings 3 and 4 | 2,156 | Bearing 4 |
| Set 2 | Bearing 1 | 984 | Bearing 1 |
| Set 3 | Bearing 3 | 6,324 | Bearing 3 |

The two Set 1 bearings share the test timeline and endpoint. Holding out the entire test prevents one bearing's timeline from informing predictions for the other through the training set.

## Paper-inspired health indicator

The notebook applies a fourth-order 3 kHz Butterworth low-pass filter to 20 kHz vibration data, embeds consecutive samples in three dimensions, and subtracts the embedded signal from a simulated Chen–Lee trajectory. The mean Euclidean distance to the center of that error cloud provides one feature value per recording. Two trailing seven-recording moving averages smooth the feature sequence into a health indicator. A 60-recording rolling norm triggers the time to start prediction (TSP) when it exceeds 1.125 times its previous mean. The forecast rectifies the recent health-indicator window, chooses linear or quadratic regression by the sign of the quadratic coefficient, and extrapolates until the norm reaches 1.64 times the trigger's reference mean. The 60-recording regression window is a local implementation choice. [Li et al., *Sensors* (2023)](https://doi.org/10.3390/s23031267)

### Results from the saved CEFV sequences

TSP indices are zero-based. Observed RUL is the elapsed time to the last recording. Forecast steps represent a nominal 10 minutes. The cleaned evaluation uses up to 20 distinct origins per bearing and calculates errors only where the forecast reaches the threshold.

| Bearing | TSP index | Observed RUL at TSP (min) | Forecast at TSP (min) | Forecasts scored | MAE (min) | RMSE (min) | Within ±30% |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Test 1 Bearing 4 | — | — | — | 0 | — | — | — |
| Test 2 Bearing 1 | 972 | 110 | 1,410 | 11 of 11 | 841.8 | 883.6 | 0% |
| Test 3 Bearing 3 | 6,280 | 430 | 2,250 | 20 of 20 | 1,434.0 | 1,496.5 | 0% |

The trigger missed Test 1 Bearing 4. The two triggered forecasts at TSP overestimated RUL by 21 h 40 min and 30 h 20 min, respectively. The original Test 2 summary reported 873.0 minutes MAE across 20 rows because several forecast origins were repeated. Using each of the 11 available origins once gives the result above.

## Supervised vibration features

The notebook evaluates an uncapped baseline, compares correlation-based feature selection and an RMS-only strategy, searches trailing smoothing, target caps and baseline correction, then compares model families and tunes the two shortlisted models. Primary validation holds out one entire experiment at a time. The secondary leave-one-bearing-out split can be optimistic when testing either Set 1 bearing.

For the overall MAE, the notebook clips predictions and reference RUL to the 0–200 h yardstick and averages each bearing's MAE equally. Last-100-hour MAE evaluates observations within 100 h of the recorded endpoint. The training target can use a different cap. For example, the selected model trains with a 300 h cap, and the best exploratory late-life configuration trains with a 100 h cap.

### What the runs showed

The figures below use the archived CSVs in `rul_outputs/`. The full rerun reproduced the preprocessing grid, experiment-holdout feature comparison, and default Ridge scores. Some scores in the secondary bearing-holdout feature comparison shifted slightly. The raw-feature XGBoost baseline moved from 68.24 h in the archive to 68.04 h in the rerun, and it still trailed the constant baseline. With the selected preprocessing, default XGBoost scored 81.54 h in the rerun and 81.59 h in the archive.

- With all 15 raw features and an uncapped training target, XGBoost led the learned baselines at 68.24 h overall MAE. The constant 200 h baseline scored 53.86 h.
- RMS alone won the feature comparison both before and after preprocessing. RMS and 2–5 kHz band energy passed the full-data consistency filter, while the feature lists selected inside folds varied.
- The overall MAE winner used a 30-recording trailing average, baseline centering on the first 100 smoothed recordings of each bearing, a 300 h training cap, and standardized Ridge with alpha 1. With the other selected settings fixed, turning off smoothing, removing the cap, or turning off baseline correction raised the best overall MAE to 44.3 h, 44.9 h, and 75.3 h, respectively.
- Default Ridge beat the 200 h baseline by 13.11 h overall, but its error on Set 2 Bearing 1 was 94.10 h. Its other bearing-level errors were 35.02 h on Set 1 Bearing 3, 19.30 h on Set 1 Bearing 4, and 14.56 h on Set 3 Bearing 3.
- At the selected preprocessing settings, default XGBoost had lower late-life MAE than Ridge, alongside substantially higher overall error. The best exploratory late-life row was Gradient Boosting with a 10-recording average, 100 h cap, and baseline correction. It scored 27.03 h late-life MAE and 89.11 h overall MAE.
- Nested hyperparameter tuning yielded essentially the same Ridge scores and increased XGBoost's errors.

| Model at the selected preprocessing settings | Overall MAE (h) | Last 100 h MAE (h) |
| --- | ---: | ---: |
| Ridge, default | 40.75 | 95.24 |
| Ridge, tuned | 40.75 | 95.30 |
| Constant 200 h | 53.86 | 146.23 |
| XGBoost, default | 81.59 | 53.29 |
| XGBoost, tuned | 82.68 | 55.68 |

The preprocessing, feature strategy, and model shortlist were selected using the same three experiments whose held-out scores are reported. The nested step isolates hyperparameter fitting within each outer training fold, so its scores are conditional on the earlier selections. Baseline correction also uses all of the first 100 readings from the held-out bearing, including when scoring predictions within that startup period. The dataset size, selection process, and baseline warm-up limit what these results establish about live performance.

### Reading the exports

| Export | Contents |
| --- | --- |
| `A_baseline_results.csv` | Baseline metrics under both split schemes |
| `B_preprocessing_grid.csv`, `B_one_factor_effects.csv` | Grid results and one-factor comparisons |
| `C_feature_sets_final_config.csv`, `D_model_families.csv` | Feature and model comparisons at the selected preprocessing |
| `E_tuning_nested_results.csv`, `E_nested_predictions.csv` | Default and tuned scores and held-out predictions |
| `final_config.json`, `final_model.joblib` | Research settings and the estimator refitted on all four bearings |

The serialized research estimator expects the feature columns after the notebook's trailing smoothing and per-bearing baseline correction. Prediction clipping is a separate step.

## Why the application uses a different approach

The paper adaptation had limited trigger coverage and consistently overestimated RUL at the scored origins. The feature study's Ridge configuration improved overall clipped MAE, but its 95.24 h late-life MAE and the uneven results across experiments limited its value for maintenance decisions.

The final project, in the companion `MechSense Final` folder, evaluated rolling RMS and kurtosis features and exported a snapshot random forest (`snap_RF`) for the application. Its metadata reports **28.73 h post-alarm MAE** and **24.07 h final-40-hour MAE** under leave-one-bearing-out validation. The alarm-based countdown scored **21.92 h** post-alarm MAE, and the alarm-based constant median scored **13.91 h** final-40-hour MAE. The app therefore presents its RUL estimate as indicative. These figures come from the companion notebook's Part C and `artifacts/model_metadata.json`. Its 100 h cap, operating-time clock, validation split, and evaluation windows differ from those used here. The paper experiment also scores a different set of forecast origins, so the three studies do not establish a head-to-head ranking.

## Reproduce the experiments

Use Python 3.11 and a Jupyter kernel with the notebook dependencies installed.

```bash
python -m pip install jupyter numpy pandas scipy matplotlib seaborn scikit-learn xgboost joblib tqdm
```

1. Start Jupyter from the repository root and select **Restart Kernel and Run All Cells** in each notebook.
2. For **Features_RUL**, put the three `ims_set*_features.csv` files in the repository root or set `MECHSENSE_DATA_DIR` to their directory. The full run writes to `rul_outputs/`. Use `MECHSENSE_RUL_OUTPUT_DIR` to write a separate run. Setting `QUICK = True` uses smaller search grids and defaults to `rul_outputs_quick/`.
3. For the **paper notebook**, keep the three `*_CEFV.csv` sequences in `IMS/`. The default reads those sequences and reruns scoring from the saved features. To rebuild CEFV, place the timestamp-named raw recordings under `IMS/1st_test/`, `IMS/2nd_test/`, and `IMS/3rd_test/`, then set `REBUILD_CEFV = True`. That mode rewrites the three CEFV CSVs and the Test 2 health-indicator CSV. Nested raw-data directories are discovered automatically. Verification used all three saved sequences and checked that the first raw recording from each test regenerated its saved EFV. If a checkout lacks the input files, copy them from the project's data source before running.

Both notebooks use test endpoints as RUL references. The paper adaptation's nominal forecasting interval and the different scoring clocks matter when IMS recordings contain gaps. Retain the evaluation split, target cap, time basis, and scoring window when comparing values from the exported tables.
