# MechSense: Bearing Anomaly Detection & RUL Prediction

MechSense is a project focused on detecting bearing abnormalities using vibration data and estimating how much useful life a bearing has remaining. We use the NASA IMS Bearing Dataset, which contains vibration recordings from Rexnord ZA-2115 bearings operating at 2,000 RPM with a sampling rate of 20 kHz.

## How the pipeline works

1. **Feature Extraction (Sections 1–5)**

   We start with raw vibration signals where each snapshot contains 20,480 samples per channel. Instead of working with all the raw data directly we extract 15 features that help us understand the condition of the bearing.

   We also focus on specific bearing fault frequencies based on the physical geometry of the bearing:
   - BPFO: outer race fault (~236.4 Hz)
   - BPFI: inner race fault (~296.9 Hz)
   - BSF: rolling element fault (~139.9 Hz)

2. **Anomaly Detection (Sections 6–17)**

   Here we focus on identifying unusual bearing behaviour without relying on labelled fault data.

   Each bearing is first normalized using its initial 10% of recordings then the next 10% is used to establish the alarm threshold. We also require 5 consecutive readings above the threshold before raising an alarm to avoid reacting to temporary changes.

   During testing we noticed that general vibration features like RMS and spectral centroid were affected by changes in operating conditions. This caused false alarms even on healthy bearings.

   We therefore narrowed the detection to the three envelope fault frequencies (BPFO, BPFI and BSF) which gave us better separation between actual mechanical wear and normal operating changes.

   Our main detection model is **combo_avg**, which combines:
   - Autoencoder (MLPRegressor)
   - Mahalanobis Distance (LedoitWolf)

   The combined model detected all 4 bearing failures with a failed AUC of 0.92. It also produced 2 false alarms across the 8 healthy bearings and had a median warning lead time of 60.4 hours.

3. **Remaining Useful Life Prediction (Sections 18–20)**

   After detecting abnormal behaviour we move to estimating the remaining useful life of the bearing.

   We use the anomaly scores from combo_avg to create a Health Index that shows how the bearing condition changes over time. The timeline is also adjusted to remove recording gaps in Set 1, giving us a more realistic active operating time. We apply a 100-hour cap when estimating RUL.

   We tested 10 different approaches using Leave-One-Bearing-Out (LOBO) cross-validation across the 4 failed bearings:
   - set1_b3
   - set1_b4
   - set2_b1
   - set3_b3

   This allows us to test how well the models generalize when predicting the remaining life of a bearing they have not seen during training.

## Key Results

The following are the results from the final 40-hour evaluation window.

| Category | Model | MAE |
|---|---|---|
| Baseline | ConstMedian | ~13.9 hours |
| Baseline | LinearCountdown | ~14.7 hours |
| Learned | HistGB | ~28.1 hours |
| Sequence Models | CNN / GRU / LSTM | ~30.5–34.2 hours |
| Linear Models | Ridge / LogLinear / GPR | ~37.5–73.8 hours |

One interesting finding is that our simpler baseline models performed better than the learned models.

This is mainly because we only have 4 complete bearing failure recordings to work with. During each LOBO fold we only have 3 failed bearings for training, and the time taken for bearings to fail also varies significantly, ranging from 26 to 107 hours after the initial alarm.

Because of this we don't treat RUL as an exact countdown. Instead, combo_avg is our main fault detection system while RUL gives an indication of how urgently the bearing needs attention.

## Repository Structure

- `MechSenseNew_updated_v2.ipynb` - Main notebook containing the analysis, feature extraction, anomaly detection and RUL experiments.
- `ims_set1_features.csv` - Extracted features for Set 1.
- `ims_set2_features.csv` - Extracted features for Set 2.
- `ims_set3_features.csv` - Extracted features for Set 3.
- `rul_cache/` - Stores cached predictions from the LOBO experiments. Cache is enabled by default using `USE_CACHE = True`. Clear or disable it when making changes to the RUL models.

## Setup

Install the required libraries:

```bash
pip install numpy pandas scipy scikit-learn tensorflow matplotlib
```
