# MechSense

MechSense is a predictive-maintenance prototype that uses vibration recordings to classify bearing faults, detect signs of degradation, and estimate remaining useful life (RUL). The Streamlit app shows the predicted fault class, model confidence, and an indicative estimate of hours remaining.

## Run the app

From the repository root, run these commands in a Python 3.11 environment:

```powershell
python -m pip install streamlit numpy pandas scipy scikit-learn joblib
python -m streamlit run "MechSense Final/app3.py"
```

In the sidebar, select **Upload Audio (.mp3/.wav) or Signal (.csv/.npy)**. For a quick test, upload `MechSense Final/CWRU/Time_Normal_1_098.csv` and use **48,000 Hz**. For your own CSV or NumPy signal, enter its actual sampling rate. The app reads the first numeric column of a CSV. MP3 uploads require FFmpeg on your PATH.

The app loads the exported estimators and metadata from `MechSense Final/artifacts/`. Its built-in demo mode expects additional `.npy` files under `artifacts/demo_samples/`. Those files are absent from this checkout, so use the upload mode with the supplied CWRU CSV.

## How it works

| Task | Data | Method |
| --- | --- | --- |
| Fault diagnosis | Case Western Reserve University (CWRU) bearing vibration recordings | Logistic regression classifies normal bearings and ball, inner-race, and outer-race faults using envelope-spectrum features. |
| Degradation detection | NASA IMS run-to-failure recordings | An averaged anomaly score tracks changes in defect-frequency features. A sustained threshold crossing raises an alarm. |
| Remaining useful life | NASA IMS run-to-failure recordings | A snapshot random forest uses RMS, kurtosis, and features derived from their recent history. The app caps its estimate at 100 hours. |

CWRU and IMS use different test rigs. The fault classifier and the RUL estimator were trained on their respective datasets.

## Results

| Evaluation | Result |
| --- | --- |
| Fault diagnosis on held-out CWRU defect sizes | **76.5% accuracy** and **0.767 macro-F1**. Outer race had the lowest recall at **66.7%**. The normal class used blocks from a single recording. |
| Degradation detection with one IMS test held out at a time | Detected **4 of 4** documented failures and raised alarms on **2 of 8** bearings without a documented failure. Median warning was **60.4 elapsed hours**, including gaps between recordings. |
| RUL with one failed bearing held out at a time | Random-forest MAE was **28.73 h after the alarm** and **24.07 h in the final 40 h**. The constant-median baseline achieved **13.91 h** in the final 40 h. |

MAE is mean absolute error. The app presents RUL as indicative because its model trailed the simple baseline in the final 40 hours and the evaluation covered only four failed bearings. See the saved notebook results and [app model metadata](MechSense%20Final/artifacts/model_metadata.json).

## Earlier experiments

Two earlier approaches remained research experiments because the team chose other methods for the final application:

- **Paper-inspired Chen–Lee health indicator.** The method smooths a vibration-derived health indicator, waits for a prediction trigger, and forecasts the time to a failure threshold. The trigger missed one of three bearings, and none of the 31 scored forecasts fell within 30% of observed remaining life.
- **RMS-only Ridge regression.** Under leave-one-experiment-out validation, Ridge achieved **40.75 h overall MAE** versus **53.86 h** for a constant 200 h baseline. Its MAE rose to **95.24 h** in the last 100 hours. The cap, time basis, and scoring windows differ from those in the final notebook.

These figures come from the earlier runs. The **Hawa** branch contains the exploratory notebooks and supervised result tables.

## Files and reproduction

| Location | Purpose |
| --- | --- |
| [Bearing_MechSense_Combined.ipynb](MechSense%20Final/Bearing_MechSense_Combined.ipynb) | Main analysis, evaluation, and model export. Saved outputs can be read directly. |
| [app3.py](MechSense%20Final/app3.py) | Streamlit interface for loading signals and running the exported models. |
| [bearing_features.py](MechSense%20Final/bearing_features.py) | Shared envelope-spectrum feature extraction. |
| [artifacts/](MechSense%20Final/artifacts/) | Exported estimators, preprocessing objects, and evaluation metadata. |
| [CWRU/](MechSense%20Final/CWRU/) | CWRU vibration samples and the time-domain feature table. |
| [Features/](MechSense%20Final/Features/) | Earlier IMS feature summaries. |
| [IMS/](IMS/) | Local raw IMS recordings and cached health-indicator CSVs from the paper experiment. |

To rerun the main notebook, start Jupyter from `MechSense Final` and use a kernel with Jupyter, NumPy, pandas, SciPy, scikit-learn, Matplotlib, Seaborn, joblib, Keras, and PyTorch installed. With `RUN_EXTRACTION = False`, the notebook expects the full channel-level `ims_set1_features.csv`, `ims_set2_features.csv`, and `ims_set3_features.csv` files. They are available on the **Hawa** branch. Set `MECHSENSE_IMS_DIR` to the folder containing them. The shorter `Features/set*_features.csv` summaries have a different schema.

For a raw-data rerun, set `MECHSENSE_IMS_DIR` to the repository root and enable `RUN_EXTRACTION` in the notebook. The raw recordings are only needed for feature extraction. Running the app with the exported models requires neither the raw IMS recordings nor the training feature tables.
