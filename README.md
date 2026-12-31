[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000712-blue)](https://doi.org/10.82901/nemar.nm000712)

# Understanding touching-touched interactions in self-touch using functional near-infrared spectroscopy (fNIRS)

This BIDS-NIRS derivative contains 60 continuous fNIRS intensity recordings from 60 participants, one SNIRF file per participant. The study acquired signals at 50 Hz. The OSF files already contain downsampled data at 10 Hz, totaling 36.843 hours. The study's later optical-density and hemoglobin analyses are outside this deposit.

## Source

Adam Enmalm, Trinh Nguyen and Rebecca Boehme released the data at https://osf.io/rmafj under CC-BY-SA-4.0 (see LICENSE). Source version 1 refers to the individual files in the OSF Snirf-data folder. The associated paper is available at https://doi.org/10.1109/TAFFC.2025.3642367.

OSF lists 61 recordings, 31 from experiment 1 and 30 from experiment 2. This copy includes 30 from each. One experiment 1 recording was unavailable in the archive used for this revision. The paper separately reports excluding one participant for low signal quality. The matching totals do not establish that the same participant was omitted.

The current tree excludes duplicate native recordings, the video stimulus and the original analysis tables. The participant table retains group and questionnaire scores from the study. Both MeasurementDate and MeasurementTime are set to `unknown` in each included SNIRF. The BIDS conversion uses participant labels in the recording headers.

## File organization and BIDS directory layout

Each `sub-*/nirs/` directory contains one `*_task-selftouch_nirs.snirf` recording and its `*_nirs.json` acquisition sidecar. The corresponding `*_channels.tsv` and `*_events.tsv` tables describe the wavelength channels and event timing. The `*_optodes.tsv` and `*_coordsystem.json` files describe the optode layout. At the dataset root, `participants.json` defines the columns of `participants.tsv` and `task-selftouch_events.json` defines the event codes.

## Task and events

`task-selftouch` covers the touch protocol in both experiments. The group labels AEX and TWT denote experiments 1 and 2 respectively. In both, participants stroked their own forearm (Touch_self), stroked the experimenter's forearm (Touch_active) or received touch (Touch_other). Experiment 1 added touching a pillow (Touch_object). Experiment 2 added giving and receiving touch simultaneously (Touch_twt).

The 60 events tables contain 8,281 markers including instructions, rest, video and block boundaries. The source gives end markers (Run_over) a duration that sometimes extends beyond the final sample. Treat them as boundaries when extracting epochs.

## Instrument and channel quality

The paper describes an Artinis Dual Brite system with a Brite-24 cap, 10 sources, 8 detectors and 22 channels. Each file stores 48 wavelength-specific amplitude channels from 24 source-detector pairs. Both wavelengths of S1–D1 and S6–D5 are marked bad throughout the dataset, leaving 22 other pairs. Eight additional wavelength channels are flagged across two recordings. The channel tables retain all signals and mark 266 of 2,880 entries bad: 40 flat, 208 flat or partially flat and 18 saturated entries. The stored wavelength pairs are 759 and 840 nm or 760.5 and 841 nm.

The current quality report is in `derivatives/neuralreport/report.html`. The aggregate conversion and quality summaries under `code/` describe the original 61-file conversion.

Eighteen of these entries, in three recordings, are saturated: the signal stands at its upper limit for at least half of the time. They are S3-D3 at both wavelengths in sub-AEX02, S3-D3 at 759 nm in sub-AEX06, and in sub-TWT08 S1-D2, S4-D2, S4-D4, S5-D4, S6-D6, S8-D7 and S9-D8 at both wavelengths and S8-D6 at 760 nm. S3-D3 at 840 nm in sub-AEX06 and S10-D7 in sub-TWT08 reach the limit for a part of the time and stay good. Check them before use.

## Ethics

Enmalm and colleagues report in the Methods section of the [study paper](https://doi.org/10.1109/TAFFC.2025.3642367) (p. 993).

> This study was conducted in accordance with the principles of the Declaration of Helsinki and approved by the Swedish Ethical Review Authority (Approval number 2022-04267-01). All participants provided written consent prior to the start of the experiment.
