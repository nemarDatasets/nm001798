[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001798-blue)](https://doi.org/10.82901/nemar.nm001798)

# Validity Of Two Automatic Artifact Reduction Software Methods In Ictal Eeg Interpretation. Dataset 1

BIDS conversion of 15 seizure EEG recordings (7.7708 h) from the Zenodo release 10.5281/zenodo.221095. The set mixes unprocessed EDF recordings with recordings processed by AR2 artifact reduction (`*_out.edf` upstream).

- Source: https://doi.org/10.5281/zenodo.221095 (record version 1)
- License: CC-BY-4.0
- Ethics: "This study was approved under UCLA IRB#15-001481. The EEG and clinical records were deidentified and research informed consent was not required." (Weiss et al., F1000Research 2017, https://doi.org/10.12688/f1000research.10569.2)

## Counts

- 15 subject labels (`sub-01` to `sub-15`), 0 sessions, 1 task (`task`), 15 BrainVision recordings (`.vhdr`, `.vmrk`, `.eeg`).
- Sampling rate: 200.0 Hz for all 15 recordings.
- Total duration: 27,974.925 s (7.7708 h), from `RecordingDuration` in the `_eeg.json` sidecars.
- Channels per recording: 14, 16, 17, 18, 19, or 40 (range 14 to 40). Nine recordings have 19 channels, one has 40, and the rest have 14, 16 (two), 17, or 18.
- Each subject label is one recording, not one person. The source study (Weiss et al., 2017) reports 8 adult patients with suspected focal-onset seizures; the 15 labels do not map one-to-one to those patients, and the metadata does not record which labels share a patient. See "Layers and duplicates" below.
- `participants.tsv` gives an age only for `sub-02` (30); all other values are `n/a`.

## Recording details

- Across `sub-01` and `sub-03` through `sub-15`, channel names in `channels.tsv` use 10-20 labels in the form `EEG <label>-Ref` (e.g., `EEG Fp1-Ref`, `EEG CZ-Ref`) and all channels (14, 16, 17, 18, or 19 per recording) are typed `EEG` at 200.0 Hz with units µV. Sidecars report `EEGReference: n/a`.
- `sub-02` has 40 channels at 200.0 Hz (µV): 32 `EEG` channels (`19` `EEG <label>-Ref` plus `13` `POL` scalp/referential channels: `POL A13`–`POL A16`, `POL E`, `POL T1`, `POL A26`, `POL T2`, `POL S1`, `POL S2`, `POL $PZ`, `POL $T1`, `POL A47`), 2 `EOG` (`POL ROC`, `POL LLC`), 1 `ECG` (`POL EKG`), 1 `EMG` (`POL EMG`), and 4 `MISC` DC auxiliary channels (`POL DC01`–`POL DC04`), matching `sub-02_task-task_channels.tsv` and `sub-02_task-task_eeg.json` (`EEGChannelCount: 32`, `EOGChannelCount: 2`, `ECGChannelCount: 1`, `EMGChannelCount: 1`, `MiscChannelCount: 4`).
- `sub-02` has `events.tsv` (28 events) and `events.json`. No other recording has an events file.
- Recording start (`acq_time` in `sub-*_scans.tsv`): `n/a` (scrubbed for de-identification).

## Per-recording table

Matching uses the upstream EDF header (record count times record duration), the signal count and signal order, read from the Zenodo files. Upstream file names are the Zenodo names.

| BIDS label | Upstream EDF | Layer | Duration (s) | Channels |
|---|---|---|---|---|
| sub-01 | s2clp_s10547_out.edf | AR2 (`_out`) | 16799.995 | 19 |
| sub-02 | s2clp_spects2.edf | raw | 614.995 | 40 |
| sub-03 | s3clp_sz_0044_out.edf | AR2 (`_out`) | 719.995 | 19 |
| sub-04 | s3clp_sz_0118.edf | raw | 719.995 | 19 |
| sub-05 | s3clp_sz_0240.edf | raw | 359.995 | 19 |
| sub-06 | s3clp_sz_0240_out.edf | AR2 (`_out`) | 359.995 | 19 |
| sub-07 | s3clp_sz_1253.edf | raw | 479.995 | 14 |
| sub-08 | s3clp_sz_1253_out.edf | AR2 (`_out`) | 479.995 | 19 |
| sub-09 | s3clp_sz_1627.edf | raw | 359.995 | 18 |
| sub-10 | s3clp_sz_1627_out.edf | AR2 (`_out`) | 359.995 | 19 |
| sub-11 | s3clp_sz_sz_0436.edf | raw | 839.995 | 16 |
| sub-12 | s3clp_sz_sz_0436_out.edf | AR2 (`_out`) | 839.995 | 19 |
| sub-13 | s4clp_s4_s5.edf | raw | 2519.995 | 17 |
| sub-14 | s4clp_s7_out.edf | AR2 (`_out`) | 1559.995 | 19 |
| sub-15 | s4clp_s9.edf | raw | 959.995 | 16 |

Verified: all 15 converted BIDS subject labels match a unique upstream Zenodo EDF by direct signal correlation as well as header duration and channel order: `sub-04` matches `s3clp_sz_0118.edf` (raw, `r = 1.0000`, max sample diff `1.28e-5` V vs `s3clp_sz_0118_out.edf`), `sub-05` matches `s3clp_sz_0240.edf` (raw, `r = 1.0000`, max diff `0.0`), and `sub-06` matches `s3clp_sz_0240_out.edf` (AR2 `_out`, `r = 1.0000`, max diff `0.0`).

## Layers, duplicates, and deduplication rule

The upstream release has 24 EDF files: 10 unprocessed (`*.edf`) and 14 AR2 artifact-reduced (`*_out.edf`). A raw file and its `_out` file are the same recording in two forms, with the same duration.

- **Layer counts**: 8 BIDS labels are raw (`sub-02`, `sub-04`, `sub-05`, `sub-07`, `sub-09`, `sub-11`, `sub-13`, `sub-15`) and 7 BIDS labels are AR2 `_out` (`sub-01`, `sub-03`, `sub-06`, `sub-08`, `sub-10`, `sub-12`, `sub-14`). The 15 labels represent 11 distinct underlying recordings.
- **Four duplicate raw/AR2 pairs**: `s3clp_sz_0240` (`sub-05` raw and `sub-06` AR2 `_out`), `s3clp_sz_1253` (`sub-07` raw and `sub-08` AR2 `_out`), `s3clp_sz_1627` (`sub-09` raw and `sub-10` AR2 `_out`), and `s3clp_sz_sz_0436` (`sub-11` raw and `sub-12` AR2 `_out`).
- **Deduplication / analysis selection rule**: All 15 converted BIDS folders are preserved intact to maintain provenance parity with the original BIDS conversion. To avoid double-counting a recording in statistical or ML analyses, downstream users **must select at most one form per duplicate pair** — either choose the single-layer raw subset (`sub-02`, `sub-04`, `sub-05`, `sub-07`, `sub-09`, `sub-11`, `sub-13`, `sub-15`, 8 recordings) or the AR2-processed subset (`sub-01`, `sub-03`, `sub-06`, `sub-08`, `sub-10`, `sub-12`, `sub-14`, 7 recordings), or drop one member of each duplicate pair (`sub-05`/`sub-06`, `sub-07`/`sub-08`, `sub-09`/`sub-10`, `sub-11`/`sub-12`) rather than pooling both.

## Omitted upstream files

Of the 24 upstream EDF files, 9 are not in this dataset:

- AR2 (`_out`) files not included (7): `s3clp_sz_0118_out.edf`, `s4_clp_s4_s5_out.edf`, `s4_clp_s9_out.edf`, `s4clp_s1_s2_s3_out.edf`, `s2clp_spects2_out.edf`, `S1clp_42SZ_out.edf`, `s31clp_sz_0347_out.edf`.
- Raw files not included (2): `s4clp_s7.edf`, `s4clp_s1_s2_s3.edf`.

No selection rule was recorded in the upstream record explaining why these 9 EDF files were omitted during conversion. The table above shows the verified upstream file for each included BIDS label.

## Directory layout

```
CHANGES
LICENSE
README
dataset_description.json
participants.json
participants.tsv
sub-01/ ... sub-15/
    sub-XX_scans.tsv
    eeg/
        sub-XX_task-task_eeg.vhdr
        sub-XX_task-task_eeg.vmrk
        sub-XX_task-task_eeg.eeg
        sub-XX_task-task_eeg.json
        sub-XX_task-task_channels.tsv
        (sub-02 only: sub-02_task-task_events.tsv, sub-02_task-task_events.json)
derivatives/neuralreport/
    README.md
    dataset_description.json
    summary.json
    report.html
```

Repository metadata directories (`.github/`, `.nemar/`) and dotfiles (`.bidsignore`, `.gitignore`) are also present at the repository root. The `.eeg` and `.vhdr` files are git-annex pointers in the repository; their content is retrieved with git-annex.
