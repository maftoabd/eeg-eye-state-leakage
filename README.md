# Your EEG Classifier Is Reading the Clock, Not the Brain

Final project for **Selected Topics on Data Science**, Department of Mathematics, Institut Teknologi Sepuluh Nopember.
Lecturer: Mohammad Iqbal, S.Si., M.Si., Ph.D.

**Team:** Nabila Putri Yusnita (5002231054) · Abdullah Maftuch (5002231110) · Prisfa Oktantino Wahyu Pratama (5002231136)

## Key findings
- A model given **only the timestamp** (no EEG data) reaches **99.8%** balanced accuracy under shuffled cross-validation.
- KNN on 14 raw channels drops from **95.9% to 52.2%** under time-blocked cross-validation (≈ coin flip).
- The expected occipital alpha increase with eyes closed is **absent** (O1/O2 ratio ≈ 1).
- Eye-state information comes from **frontal ocular (EOG) artifacts**, which appear ~0.2 s before the manual label.
- A training-free frontal event detector catches **78%** of eye-state transitions with no false alarms.

## Dataset
EEG Eye State: one participant, 117 s, 14-channel Emotiv headset, ~128 Hz, 14,980 samples.
Source: O. Roesler, *EEG Eye State*, UCI Machine Learning Repository, 2013, https://doi.org/10.24432/C57G7J (CC BY 4.0).
Kaggle mirror: https://www.kaggle.com/datasets/ppb00x/eeg-neuroheadset

## How to reproduce
```bash
git clone https://github.com/<username>/eeg-eye-state-leakage.git
cd eeg-eye-state-leakage
pip install -r requirements.txt
jupyter notebook EEG_Eye_State_Analysis.ipynb   # then Run All (~1 minute)
```
Or open the notebook in Google Colab, upload `data/eeg-headset.csv`, and Run All.
All figures are saved to `figures/`. Random seeds are fixed, so results match the paper.

## Notebook structure
| Section | Content | Paper / Slide |
|---|---|---|
| 1 | Data understanding | Data Description / Slide 5 |
| 2 | Robust artifact cleaning | Slide 6 |
| 3.1–3.2 | Time series and episodes | Slide 7 |
| 3.3 | Sample- vs episode-level tests | Slide 13 |
| 3.5 | Spectral analysis (alpha) | Slide 8 |
| 3.6 | Transition-locked averages | Slides 9–10 |
| 3.7 | Autocorrelation and nearest neighbours | Slide 11 |
| 4.1 | Leakage experiment (shuffled vs time-blocked CV) | Slides 2, 12 |
| 4.2 | Training-free eye-event detector | Slide 14 |

## Repository contents
- `EEG_Eye_State_Analysis.ipynb`: full analysis with outputs
- `data/`: dataset
- `figures/`: all generated figures
- `docs/`: final paper and slides