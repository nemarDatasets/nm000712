# Review packet: osf_rmafj

- cid: osf:rmafj | family: snirf | census format: snirf | device: unknown | licence: CC-BY-SA-4.0 | census hours 37.54 | census participants unknown
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/osf_rmafj/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/f39c2bb7ec/scripts/fnirs_bids (commit f39c2bb7ec)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/f39c2bb7ec/scripts/fnirs_bids/configs/osf_rmafj.json

## Gate report
```json
{
 "id": "osf_rmafj",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 1831,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 1281,
   "warning:JSON_KEY_RECOMMENDED": 550
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 61,
  "ok": 61,
  "data_exact": 61,
  "n_times_ok": 61,
  "time_equal": 61,
  "mne_ok": 61
 },
 "events": {
  "expected": 8459,
  "tsv": 8459,
  "src_stim_rows": 8459,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 372,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 372,
 "bytes": 879193900,
 "subjects": 61,
 "hours": 37.54,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 61, 'duplicates_by_fingerprint': 0, 'added_from_listing': 0, 'listing_copies': 0}; selected 61; ok 61; fail 0; subjects 61 (census measured unknown); hours 37.54; subject rules {'bids': 61}
- errors: 0
- first and last recordings (of 61):
  - {"bids": "sub-AEX01/nirs/sub-AEX01_task-selftouch_nirs.snirf", "n_times_src": 25410, "n_times_out": 25410, "n_ch_src": 48, "data_exact": true, "time_equal": true, "events_src": 178, "events_tsv": 178, "events_from": "snirf_stim", "fs": 10.0, "duration_s": 2541.0, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 48}}
  - {"bids": "sub-AEX02/nirs/sub-AEX02_task-selftouch_nirs.snirf", "n_times_src": 26115, "n_times_out": 26115, "n_ch_src": 48, "data_exact": true, "time_equal": true, "events_src": 178, "events_tsv": 178, "events_from": "snirf_stim", "fs": 10.0, "duration_s": 2611.5, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 48}}
  - {"bids": "sub-AEX03/nirs/sub-AEX03_task-selftouch_nirs.snirf", "n_times_src": 23664, "n_times_out": 23664, "n_ch_src": 48, "data_exact": true, "time_equal": true, "events_src": 178, "events_tsv": 178, "events_from": "snirf_stim", "fs": 10.0, "duration_s": 2366.4, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 48}}
  - {"bids": "sub-TWT29/nirs/sub-TWT29_task-selftouch_nirs.snirf", "n_times_src": 18629, "n_times_out": 18629, "n_ch_src": 48, "data_exact": true, "time_equal": true, "events_src": 98, "events_tsv": 98, "events_from": "snirf_stim", "fs": 10.0, "duration_s": 1862.9, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 48}}
  - {"bids": "sub-TWT30/nirs/sub-TWT30_task-selftouch_nirs.snirf", "n_times_src": 18687, "n_times_out": 18687, "n_ch_src": 48, "data_exact": true, "time_equal": true, "events_src": 98, "events_tsv": 98, "events_from": "snirf_stim", "fs": 10.0, "duration_s": 1868.7, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 48}}
- aggregates over recordings: {'data_exact': 61, 'time_equal': 61, 'mne_ok': 61, 'optodes_differ_from_first_run': 0, 'pos_dim_2': 61, 'events_from_snirf_stim': 61}

## Tree (top level + first subject; tree total 372 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-AEX01
- sub-AEX02
- sub-AEX03
- sub-AEX04
- sub-AEX05
- sub-AEX06
- sub-AEX07
- sub-AEX08
- sub-AEX09
- sub-AEX10
- sub-AEX11
- sub-AEX12
- sub-AEX13
- sub-AEX14
- sub-AEX15
- sub-AEX16
- sub-AEX17
- sub-AEX18
- sub-AEX19
- sub-AEX20

## dataset_description.json
```
{
  "Name": "Understanding touching-touched interactions in self-touch using functional near-infrared spectroscopy (fNIRS)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-SA-4.0",
  "Authors": [
    "Adam Enmalm",
    "Trinh Nguyen",
    "Rebecca Boehme"
  ],
  "ReferencesAndLinks": [
    "https://osf.io/rmafj"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "f39c2bb7ec",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "URL": "https://osf.io/rmafj"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release (see SourceDatasets)."
}

```
## participants.tsv
```
participant_id	group
sub-AEX01	AEX
sub-AEX02	AEX
sub-AEX03	AEX
sub-AEX04	AEX
sub-AEX05	AEX
sub-AEX06	AEX
sub-AEX07	AEX
sub-AEX08	AEX
sub-AEX09	AEX
sub-AEX10	AEX
sub-AEX11	AEX
sub-AEX12	AEX
sub-AEX13	AEX
sub-AEX14	AEX
sub-AEX15	AEX
sub-AEX16	AEX
sub-AEX17	AEX
sub-AEX18	AEX
sub-AEX19	AEX
sub-AEX20	AEX
sub-AEX21	AEX
sub-AEX22	AEX
sub-AEX23	AEX
sub-AEX24	AEX
sub-AEX25	AEX
sub-AEX26	AEX
sub-AEX27	AEX
sub-AEX28	AEX
sub-AEX29	AEX
sub-AEX30	AEX
sub-AEX31	AEX
sub-TWT01	TWT
sub-TWT02	TWT
sub-TWT03	TWT
sub-TWT04	TWT
sub-TWT05	TWT
sub-TWT06	TWT
sub-TWT07	TWT
sub-TWT08	TWT
sub-TWT09	TWT
sub-TWT10	TWT
sub-TWT11	TWT
sub-TWT12	TWT
sub-TWT13	TWT
sub-TWT14	TWT
sub-TWT15	TWT
sub-TWT16	TWT
sub-TWT17	TWT
sub-TWT18	TWT
sub-TWT19	TWT
sub-TWT20	TWT
sub-TWT21	TWT
sub-TWT22	TWT
sub-TWT23	TWT
sub-TWT24	TWT
sub-TWT25	TWT
sub-TWT26	TWT
sub-TWT27	TWT
sub-TWT28	TWT
sub-TWT29	TWT
sub-TWT30	TWT

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  },
  "group": {
    "Description": "Group as given in the source"
  }
}

```
## README
```
# Understanding touching-touched interactions in self-touch using functional near-infrared spectroscopy (fNIRS)

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

When we touch ourselves, the intuitive expectation based on our daily experiences would be that we perceive a combination of the sensations from both the actively touching body part, and the passive, i.e. touched body part. Yet, previous studies show that self-touch feels less intense than touch by [...]

## Source

- Repository: osf (osf:rmafj)
- URL: https://osf.io/rmafj
- Creators (repository metadata): Adam Enmalm; Trinh Nguyen; Rebecca Boehme
- Publication year: 2023
- Licence stated by the source: CC-BY-SA-4.0 (https://creativecommons.org/licenses/by-sa/4.0/legalcode)
- Candidate paper (census link probable, not confirmed): doi:10.1093/oxfordhb/9780198827474.013.41 (Functional near infrared spectroscopy (fNIRS))

## Contents of this copy

- Recordings converted: 61 of 61 selected (snirf files in the release); subjects: 61; total duration: 37.54 h.
- fNIRS recording files found by the census, by format: {'snirf': 61}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'csv': 11, 'mp4': 1}. They stay available from the source repository.
- Also in the release and not converted: 'Data for analyses/' tables used for the mixed models (HbO/HbR per contrast, behaviour and pleasantness ratings) and questionnaires.csv (per-participant AQ, MAIA and PDI scores), and the stimulus video 'Aquarium Video/Sequenza 01.mp4'.
- Tasks (BIDS task labels): selftouch.
- Wavelengths (census, nm): 760; 841.
- Signal type (census): raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 2928}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 61 converted subjects. Columns group come from the source participants.tsv or the recording file headers (61 subjects).
- Participants come in two batches, AEX (31) and TWT (30), given in the group column; the release does not state whether any person took part in both, and its tables treat each code as a separate participant.
- Questionnaire scores (AQ, MAIA, PDI) are in the release's questionnaires.csv and are not copied into participants.tsv.

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 61 of 61 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- The source files store a flat 2-D probe layout (z = 0 or 2-D arrays only). optodes.tsv gives x, y of that layout with z n/a; these are layout coordinates, not anatomical positions.
- Census position class: (c) 2D layout only.

## Events

- 8459 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Every marker in the source files has duration 5 s. Touch_object occurs only in the AEX batch; Touch_twt, Instructions_twt and Video_start only in the TWT batch.
- Condition labels found by the census: Instructions_active; rest; Instructions_other; Instructions_self; Run_over; Task_commencing; Touch_active; Touch_other; Touch_self; Instructions_object; Touch_object; Touch_twt.

## Known gaps

- no associated paper identified.


```
## sample sub-AEX01/nirs/sub-AEX01_task-selftouch_nirs.json
```
{
  "TaskName": "selftouch",
  "SamplingFrequency": 10.0,
  "NIRSChannelCount": 48,
  "NIRSSourceOptodeCount": 10,
  "NIRSDetectorOptodeCount": 8,
  "RecordingDuration": 2541.0,
  "RecordingType": "continuous"
}

```
## sample sub-AEX01/nirs/sub-AEX01_task-selftouch_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.5	n/a	good
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.5	n/a	good
S3_D1 760	NIRSCWAMPLITUDE	S3	D1	760.5	n/a	good
S1_D2 760	NIRSCWAMPLITUDE	S1	D2	760.5	n/a	good
S3_D2 760	NIRSCWAMPLITUDE	S3	D2	760.5	n/a	good
S4_D2 760	NIRSCWAMPLITUDE	S4	D2	760.5	n/a	good
S2_D3 760	NIRSCWAMPLITUDE	S2	D3	760.5	n/a	good
S3_D3 760	NIRSCWAMPLITUDE	S3	D3	760.5	n/a	good
S5_D3 760	NIRSCWAMPLITUDE	S5	D3	760.5	n/a	good
S3_D4 760	NIRSCWAMPLITUDE	S3	D4	760.5	n/a	good
S4_D4 760	NIRSCWAMPLITUDE	S4	D4	760.5	n/a	good
S5_D4 760	NIRSCWAMPLITUDE	S5	D4	760.5	n/a	good
S7_D5 760	NIRSCWAMPLITUDE	S7	D5	760.5	n/a	good
S6_D5 760	NIRSCWAMPLITUDE	S6	D5	760.5	n/a	good
S8_D5 760	NIRSCWAMPLITUDE	S8	D5	760.5	n/a	good
S6_D6 760	NIRSCWAMPLITUDE	S6	D6	760.5	n/a	good
S8_D6 760	NIRSCWAMPLITUDE	S8	D6	760.5	n/a	good
S9_D6 760	NIRSCWAMPLITUDE	S9	D6	760.5	n/a	good
S7_D7 760	NIRSCWAMPLITUDE	S7	D7	760.5	n/a	good
S8_D7 760	NIRSCWAMPLITUDE	S8	D7	760.5	n/a	good
S10_D7 760	NIRSCWAMPLITUDE	S10	D7	760.5	n/a	good
S8_D8 760	NIRSCWAMPLITUDE	S8	D8	760.5	n/a	good
S10_D8 760	NIRSCWAMPLITUDE	S10	D8	760.5	n/a	good
S9_D8 760	NIRSCWAMPLITUDE	S9	D8	760.5	n/a	good
S1_D1 841	NIRSCWAMPLITUDE	S1	D1	841.0	n/a	good
S2_D1 841	NIRSCWAMPLITUDE	S2	D1	841.0	n/a	good
S3_D1 841	NIRSCWAMPLITUDE	S3	D1	841.0	n/a	good
S1_D2 841	NIRSCWAMPLITUDE	S1	D2	841.0	n/a	good
S3_D2 841	NIRSCWAMPLITUDE	S3	D2	841.0	n/a	good
S4_D2 841	NIRSCWAMPLITUDE	S4	D2	841.0	n/a	good
S2_D3 841	NIRSCWAMPLITUDE	S2
```
## sample sub-AEX01/nirs/sub-AEX01_task-selftouch_events.tsv
```
onset	duration	trial_type	value
25.0	5.0	Instructions_other	1.0
25.0	5.0	Task_commencing	1.0
30.0	5.0	Touch_other	1.0
39.0	5.0	rest	1.0
54.0	5.0	Touch_other	1.0
63.0	5.0	rest	1.0
78.0	5.0	Touch_other	1.0
87.0	5.0	rest	1.0
102.1	5.0	Touch_other	1.0
111.1	5.0	rest	1.0
126.1	5.0	Touch_other	1.0
135.1	5.0	rest	1.0
232.4	5.0	Instructions_object	1.0
237.4	5.0	Touch_object	1.0
246.4	5.0	rest	1.0
261.4	5.0	Touch_object	1.0
270.4	5.0	rest	1.0
285.4	5.0	Touch_object	1.0
294.5	5.0	rest	1.0
309.5	5.0	Touch_object	1.0
318.5	5.0	rest	1.0
333.5	5.0	Touch_object	1.0
342.5	5.0	rest	1.0
406.8	5.0	Instructions_active	1.0
411.8	5.0	Touch_active	1.0
420.8	5.0	rest	1.0
435.8	5.0	Touch_active	1.0
444.8	5.0	rest	1.0
459.8	5.0	Touch_active	1.0
468.8	5.0	rest	1.0
483.9	5.0	Touch_active	1.0
492.9	5.0	rest	1.0
507.9	5.0	Touch_active	1.0
516.9	5.0	rest	1.0
594.0	5.0	Instructions_object	1.0
599.0	5.0	Touch_object	1.0
608.0	5.0	rest	1.0
623.0	5.0	Touch_object	1.0
632.0	5.0	rest	1.0
647.0	5.0	Touch_object	1.0
656.1	5.0	rest	1.0
671.1	5.0	Touch_object	1.0
680.1	5.0	rest	1.0
695.1	5.0	Touch_object	1.0
704.1	5.0	rest	1.0
742.5	5.0	Instructions_object	1.0
747.5	5.0	Touch_object	1.0
756.5	5.0	rest	1.0
771.5	5.0	Touch_object	1.0
780.5	5.0	rest	1.0
795.5	5.0	Touch_object	1.0
804.6	5.0	rest	1.0
819.6	5.0	Touch_object	1.0
828.6	5.0	rest	1.0
843.6	5.0	Touch_object	1.0
852.6	5.0	rest	1.0
881.2	5.0	Instructions_other	1.0
886.2	5.0	Touch_other	1.0
895.2	5.0	rest	1.0
910.2	5.0	Touch_other	1.0
919.2	5.0	rest	1.0
934.2	5.0
```
## sample sub-AEX01/nirs/sub-AEX01_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	0.0	6.0	n/a	n/a	n/a	n/a
S2	source	6.0	6.0	n/a	n/a	n/a	n/a
S3	source	3.0	3.0	n/a	n/a	n/a	n/a
S4	source	0.0	0.0	n/a	n/a	n/a	n/a
S5	source	6.0	0.0	n/a	n/a	n/a	n/a
S6	source	0.0	-3.0	n/a	n/a	n/a	n/a
S7	source	6.0	-3.0	n/a	n/a	n/a	n/a
S8	source	3.0	-6.0	n/a	n/a	n/a	n/a
S9	source	0.0	-9.0	n/a	n/a	n/a	n/a
S10	source	6.0	-9.0	n/a	n/a	n/a	n/a
D1	detector	3.0	6.0	n/a	n/a	n/a	n/a
D2	detector	0.0	3.0	n/a	n/a	n/a	n/a
D3	detector	6.0	3.0	n/a	n/a	n/a	n/a
D4	detector	3.0	0.0	n/a	n/a	n/a	n/a
D5	detector	3.0	-3.0	n/a	n/a	n/a	n/a
D6	detector	0.0	-6.0	n/a	n/a	n/a	n/a
D7	detector	6.0	-6.0	n/a	n/a	n/a	n/a
D8	detector	3.0	-9.0	n/a	n/a	n/a	n/a

```
## sample sub-AEX01/nirs/sub-AEX01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "Only a flat 2-D probe layout (x, y; z absent or 0) is stored in the source file; z is n/a. These are layout coordinates, not anatomical positions, so no unit is given."
}

```
