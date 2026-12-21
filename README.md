[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001456-blue)](https://doi.org/10.82901/nemar.nm001456)

# Attention and Cognitive Workload

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1016%2Fj.cmpb.2025.108863-blue)](https://doi.org/10.1016/j.cmpb.2025.108863)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10.0, SNIRF 1.1). Please cite the original release and associated paper.

## Original description (repository metadata, shortened)

While executing the proposed tasks, the participants' physiological signals were monitored using two biosignalsplux devices from PLUX Wireless Biosignals, Lisbon, Portugal, with a sampling frequency of 1000 Hz and a resolution of 16 bits (24 bits in the case of fNIRS).

## At a glance

- **Participants**: 8 (`sub-01` to `sub-08`), no sessions (`ses-*` folders are not used). `participants.tsv` records age (20–27 years, mean 22.9, SD 2.3) and sex (5 F, 3 M) for all 8 participants.
- **Modality & format**: fNIRS (`nirs/`), 14 SNIRF recordings (`*.snirf`), total duration 8.103 h (486.2 min): 2 runs each for `sub-01`, `sub-04`, `sub-05`, `sub-06`, `sub-07`, `sub-08`, and 1 run each for `sub-02` and `sub-03`.
- **Sampling rate**: 1000.0 Hz across all 14 recordings.
- **Channels**: 4 `NIRSCWAMPLITUDE` channels per recording (`S1_D1 660`, `S1_D1 860`, `S2_D2 660`, `S2_D2 860` — 2 source-detector pairs × 2 wavelengths = 4 channels per recording; 56 channel entries across all 14 recordings).
- **Tasks**: `task-unknown` across all 14 recordings.
- **Device (sidecar)**: PLUX biosignalsplux (fNIRS sensor).

## Contents of this copy

- Recordings converted: 14 of 14 selected fNIRS table files from the source release; 8 participants; total duration 8.103 h (486.2 min).
- Per recording (`nirs/`): `*_nirs.snirf`, `*_nirs.json`, `*_channels.tsv`. Per participant (`nirs/`): `*_coordsystem.json`, `*_optodes.tsv`.
- Other files in the upstream release (32 CSV files, 1 Numbers file, and other non-fNIRS modalities such as EEG, ECG, EDA, RIP, ACC, keyboard/mouse) were not converted and remain available from the source repository.
- This release contains 14 raw continuous-wave fNIRS SNIRF recordings (4 amplitude channels at 1000 Hz from 8 participants) along with BIDS sidecars and automated quality-control summaries under `derivatives/neuralreport/`; original upstream files are available at https://doi.org/10.6084/m9.figshare.28184417.v3.

## Directory layout

Files present at the root of this dataset:

- `README`, `CHANGES`, `LICENSE`, `dataset_description.json`, `participants.tsv`, `participants.json`
- Hidden repository files: `.bidsignore`, `.gitattributes`, `.gitignore`, `.github/`, `.nemar/`

Subject folders `sub-01` to `sub-08`, each with only a `nirs/` folder (no `ses-*` folders):

- `sub-XX_coordsystem.json` and `sub-XX_optodes.tsv` (one each per participant)
- `sub-XX_task-unknown_run-N_nirs.snirf` (raw SNIRF recording), `sub-XX_task-unknown_run-N_nirs.json` (sidecar), and `sub-XX_task-unknown_run-N_channels.tsv` (channel table), one set per run
- Runs: `run-1` for all 8 participants; `run-2` additionally for `sub-01`, `sub-04`, `sub-05`, `sub-06`, `sub-07`, `sub-08` (14 SNIRF files in total)
- No `scans.tsv` and no `events.tsv` files are present.

Derivatives:

- `derivatives/neuralreport/`: `README.md`, `dataset_description.json`, `report.html`, `summary.json` (automated quality-control report).

## Participants

From `participants.tsv` (8 participants):
- Age range: 20–27 years (`sub-01`: 27, `sub-02`: 24, `sub-03`: 20, `sub-04`: 24, `sub-05`: 24, `sub-06`: 21, `sub-07`: 22, `sub-08`: 21).
- Sex: 5 F (`sub-03`, `sub-04`, `sub-05`, `sub-07`, `sub-08`), 3 M (`sub-01`, `sub-02`, `sub-06`).

## Conversion

- Signal tables were written to SNIRF 1.1. Raw light-intensity columns became CW amplitude channels (SNIRF dataType 1, `NIRSCWAMPLITUDE`, one channel per source-detector pair and wavelength; 4 channels per recording); values are unchanged. Source/detector indices of each column follow the transmitter/receiver pairs stated by the release; no optode positions are stored (`optodes.tsv` coordinates are `n/a`).
- PLUX biosignalsplux fNIRS export: space-separated text, header `Timestamp fNIRS_red_AF7 fNIRS_infrared_AF7 fNIRS_red_AF8 fNIRS_infrared_AF8`, one row per sample at 1000 Hz; raw red (660 nm) and infrared (860 nm) light intensity of two sensors (AF7, AF8).
- No signal was filtered, resampled, cropped, or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector (`time = sample index / 1000 Hz`), and channel list with the source file (all equal).
- `channels.tsv` units are `n/a` because the source files do not state a physical intensity unit.

## Data provenance

Acquisition facts that the recording files do not state, with where each value comes from. Confidence: `stated` (the release), `paper` (associated paper), `device-spec` (manufacturer specification of the named model).

| Fact | Value | Source | Quote | Confidence |
|---|---|---|---|---|
| Wavelengths (nm) | 660, 860 | https://support.pluxbiosignals.com/wp-content/uploads/2021/10/biosignalsplux-FNIRS-Datasheet.pdf | Peak emission: 860 nm (infrared), 660 nm (red) | device-spec |
| Sampling frequency (Hz) | 1000 | https://api.figshare.com/v2/articles/28184417 | two biosignalsplux devices ... with a sampling frequency of 1000 Hz a resolution of 16 bits (24 bits in the case of fNIRS) | stated |
| Device | PLUX biosignalsplux fNIRS sensor (2 sensors) | figshare 28184417 | two biosignalsplux devices from PLUX Wireless Biosignals | stated |
| Channel kinds | raw intensity: red (660 nm), infrared (860 nm) per sensor | file header | Timestamp fNIRS_red_AF7 fNIRS_infrared_AF7 fNIRS_red_AF8 fNIRS_infrared_AF8 | stated |
| Channel layout | 4 CW amplitude channels per recording (2 source-detector pairs × 2 wavelengths) | file header | Timestamp fNIRS_red_AF7 fNIRS_infrared_AF7 fNIRS_red_AF8 fNIRS_infrared_AF8 | stated |

## Optode positions

- The converted recording files carry no optode positions; `optodes.tsv` lists the optodes with `n/a` coordinates, and optode positions are stored as `NaN` in the SNIRF probe.

## Events

- No `events.tsv` files are present (0 events over all runs); the upstream fNIRS files carry no event markers.

## Known gaps

- The upstream `Timestamp` column is host Unix epoch time with repeated values; it was not used as the time vector (`time = sample index / 1000 Hz`) and was not converted (it encodes recording dates).
- Signal unit is not stated in the source release (`n/a`).
- The source description places the sensors "around F7 and F8" while the file column headers say `AF7`/`AF8`; column labels were kept.
- Task timing (N-back, mental subtraction, and Python tutorial) is not mapped into `events.tsv`; other modalities (EEG, ECG, EDA, RIP, ACC, keyboard/mouse) were not converted.
- Wavelengths 660/860 nm are taken from the PLUX biosignalsplux fNIRS datasheet of the recording period (`device-spec`), not explicitly stated in the figshare release text.

## SNIRF container notes

- All 14 SNIRF files open with `mne.io.read_raw_snirf` and pass the `pysnirf2` validator.

## Source

- Repository: figshare (`figshare:28184417`, version 3)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.28184417.v3
- URL: https://figshare.com/articles/dataset/Attention_and_Cognitive_Workload_Dataset/28184417
- Creators (repository metadata): Varandas, Rui; Silveira, Inês; Gamboa, Hugo
- Publication year: 2025
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: https://doi.org/10.1016/j.cmpb.2025.108863 (*Cognitive Lab: A dataset of biosignals and HCI features for cognitive process investigation*, Computer Methods and Programs in Biomedicine, 2025)

## Citation and contact

Varandas, Rui, Silveira, Inês, Gamboa, Hugo. "Attention and Cognitive Workload". https://doi.org/10.6084/m9.figshare.28184417.v3 (https://figshare.com/articles/dataset/Attention_and_Cognitive_Workload_Dataset/28184417). This deposit is a BIDS conversion of that release.

## Licence and ethics status

- Licence recorded for this deposit: CC-BY-4.0, matching the open licence stated by the source repository.
- Ethics approvals recorded in `dataset_description.json`: Written informed consent was obtained before participation according to the approved protocol by the Ethics Committee of the NOVA University of Lisbon.
