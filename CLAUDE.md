# CLAUDE.md

## Project goal

Entry for the **Brainclinics Foundation Prize for Predictive Biomarkers: The TDBRAIN Prediction Challenge**: build EEG-only biomarkers for Major Depressive Disorder (MDD) on the public TDBRAIN data, then submit predictions for a blinded test set that the organisers score.

| | Diagnostic track | Prognostic track |
|---|---|---|
| Question | MDD vs. non-MDD (controls are healthy) | Will an MDD patient respond to / remit with prefrontal rTMS? |
| Training data | TDBRAIN participants with diagnosis labels | MDD-rTMS cohort, ~175 cases |
| Blinded test set | N = 60 | N = 104 |
| Metric | Balanced accuracy | nPPV (PPV / base rate) plus sensitivity |
| Prize threshold | Balanced accuracy > 70% | Response nPPV > 130%, Remission nPPV > 140%, both with sensitivity > 40% |

- Response = 50% improvement on the outcome measure (probably BDI-II). Remission = post-treatment BDI-II ≤ 12 (the rules say "< 12", the FAQ says "≤ 12").
- Benchmark: Brainmarker-I (Voetterl et al. 2023), a single age- and sex-normalised alpha peak frequency at F3/Fz in eyes-closed data. It reached about +29% nPPV (PPV / base rate ≈ 1.29) for 10 Hz rTMS.
- The full research brief is the Claude Doc "Brainclinics Prize: what the task is": https://claude.ai/artifact/8HTJqoGAbEn4UmU52uE9V7

## Hard rules from the challenge

- **Predict from the 26 EEG channels only.** The EOG (`VPVA VNVB HPHL HNHR`), ECG (`Erbs`) and EMG (`Mass`) channels may be used **only for artifact cleaning**, never as features. A result driven by eye, muscle or heart signal is not eligible, and the organisers may test for this.
- The rTMS protocol column may be used as context (separate models per protocol, interactions), but not as a feature on its own.
- A brain-age gap feature is allowed only if it is corrected for age bias.
- Pre-training on other datasets is allowed.
- Drop the last second (500 samples) of each recording, as the FAQ instructs.
- **At most two submissions per track.** Never tune on the test set. All model selection happens on the discovery data.
- Every test case needs a prediction. Up to 3% may be missing, and only when the data are unusable.
- Submissions need a methods PDF that someone could replicate from, generated with the standard prompt in rules §5.5, together with the code. Winners hand over the full pipeline, so keep everything reproducible: fixed seeds, scripted steps, no manual notebook-only steps in the final pipeline.

## Methodology guardrails

- **Split by participant**, never by segment or session. Some people have several sessions (local data: 1285 ses-1, 88 ses-2, 16 ses-3, 2 ses-4), and 5 s segments from one recording are highly correlated. Use grouped (nested) cross-validation.
- **Confounds to check:** age, sex, cap type (Quickcap vs. Waveguard), two NuAmps amplifiers, two sites, a 20-year collection span, unrecorded medication, and rTMS protocol. Always compare against an age + sex-only baseline.
- **Threshold is part of the model.** For nPPV with sensitivity > 40%, pick the decision threshold inside cross-validation. For balanced accuracy, handle class imbalance.
- Small N means high variance. Report confidence intervals, prefer simple models with few tuned parameters, and expect blinded performance to be lower than CV performance.
- Check which channels and frequencies drive predictions, to rule out frontal eye or temporal muscle artifacts.
- Write down the analysis plan before looking at results.

## Data

- Location: `TDBRAIN_Dataset_V3_1/` (about 18 GB, gitignored, never commit it). BIDS 1.9.0, `dataset_description.json` at the root.
- Layout: `sub-<id>/ses-<n>/eeg/sub-<id>_ses-<n>_task-<task>_{eeg.bdf,eeg.json,channels.tsv[,events.tsv]}`
- Tasks present locally: `restEC` (~1391 recordings), `restEO` (~1387), `oddball` (~162, with `events.tsv`: standard 500 Hz / target 1000 Hz tones, with response, RT and error type).
- Recording: 500 Hz, 50 Hz mains, linked-mastoid reference (A1A2), Neuroscan NuAmps, 33 channels:
  - EEG (26): `Fp1 Fp2 F7 F3 Fz F4 F8 FC3 FCz FC4 T7 C3 Cz C4 T8 CP3 CPz CP4 P7 P3 Pz P4 P8 O1 Oz O2`
  - EOG: `VPVA VNVB HPHL HNHR`, ECG: `Erbs`, EMG: `Mass`
- **Not yet in the repo:** `participants.tsv` (labels: diagnosis, age, sex, education, rTMS outcomes and protocol), the JSON data dictionary, and the prize-specific "Diagnostic / Treatment Prediction dataset V3.1 & template" files. Download them from https://brainclinics.com/resources/tdbrain-dataset (ORCID login + Data Use Agreement). Use the participants sheet from after 20 Sept 2026.
- The data are under a Data Use Agreement. Do not upload raw data or participant info to external services.
- Brainclinics provides a Python preprocessing pipeline: Gratton EOG correction, 0.5–100 Hz bandpass, 50 Hz notch, artifact detection, 5 s segments.

## Repo and environment

- Python project. Exploration lives in `explore.ipynb`. VS Code loads `.env` into the terminal (`python.terminal.useEnvFile`). `.env` is gitignored, so never commit secrets.
- Gitignored: `TDBRAIN_Dataset_V3_1/`, `.env`, `.vscode/`, `.DS_Store`.
- Acknowledgement for any output: link to www.brainclinics.com/resources and cite van Dijk et al. (2022, Scientific Data, https://www.nature.com/articles/s41597-022-01409-z). Dataset DOI: 10.7303/syn25671079.

## Key dates

- The challenge opened on 1 Sept 2026 and runs for 1.5 years, so it ends around 1 March 2028.
- There is a single €10,000 prize. It goes to whoever first beats a threshold and holds the top spot for more than two months.
