VERDICT: FIX

# QA review: osf_rmafj (osf:rmafj), converter 4efc8a880f, SNIRF near-native copy, no dataset config

## Summary
61 SNIRF files (CW intensity, 24 pairs x 760.5/841 nm, 10 Hz) are copied exactly: samples, time, channels, probe,
stim (no duplicates) and 13 aux groups round-trip; dates are reduced to month; privacy is clean. One P0: all 61
recordings were put into ONE subject (`sub-p001`, run-1..run-61) because the auto subject rule picked the folder
name `Snirf-data` (census participant count unknown, so the rule defaulted to `folder`). The files are one per
participant (`AEX-01..31`, `TWT-01..30`), confirmed by the release's per-participant questionnaire table with exactly
these 61 IDs. P2s: task label, a wrong candidate paper in the README, and the not-converted inventory.

## Findings

### P0-1 61 participants merged into one BIDS subject
- Evidence:
  - conversion_report `subject_rules {'auto:folder': 61}`; subject_map.tsv has one row: folder `Snirf-data` -> `p001`;
    participants.tsv has one row; gate `subjects: 1`.
  - Source files `Snirf-data/AEX-NN.snirf` (31) and `Snirf-data/TWT-NN.snirf` (30): each file is a full ~30-40 min
    session (17,600-30,100 samples), measurement dates spread over 2023 (AEX) and 2024 (TWT), not repeat runs of one
    person.
  - `Data for analyses/questionnaires.csv` has 61 rows, column `Sub`, values exactly the 61 file stems (set equality
    checked); the behaviour tables have a `Batch` column AEX/TWT, i.e. two participant batches.
  - The gate could not catch it: census participants is `unknown`, so there was no subject-count reference
    (`convert.py:437-452`, target 0 -> `folder`), and README "subjects: 1" / "lists the 1 converted subjects" is false.
- Code: `convert.py:139-144` (folder candidate), `convert.py:446-449` (target=0 -> folder wins); no config.
- Fix: config `subject_regex` `/((?:AEX|TWT)-\d+)\.snirf$` (tested on all 61 census paths: 61 distinct codes, 1 file
  each; labels become `AEX01..AEX31`, `TWT01..TWT30`, safe codes, no names), `group_regex` for the batch,
  `subjects_expected` 61 with evidence. Re-run convert + gate; expect 61 subjects, no run entity.

### P2-1 Task label `unknown`
- Evidence: gate warning; title "touching-touched interactions in self-touch"; every run has Touch_self /
  Touch_other / Touch_active blocks (+ Touch_object in AEX, Touch_twt and Video_start in TWT).
- Fix: config `"task": "selftouch"` (one task; the two batches are told apart by the `group` column).

### P2-2 README names an unrelated "candidate paper"
- Evidence: README Source: "Candidate paper (census link probable, not confirmed): doi:10.1093/oxfordhb/
  9780198827474.013.41 (Functional near infrared spectroscopy (fNIRS))" — a generic handbook chapter on the method,
  not this study (`dataset_text.py:273-275`). There is no config key to suppress a rejected candidate.
- Fix: NEEDS_CODE 2 (`paper_candidate: null` / reject list); until then the known_gaps line "no associated paper
  identified" is the truthful statement and the candidate line should be removed.

### P2-3 Not-converted inventory is incomplete and unexplained
- Evidence: README lists `{'csv': 11, 'mp4': 1}` only. The csv files are `Data for analyses/` mixed-model tables
  (HbO/HbR per contrast, behaviour, pleasantness) and `questionnaires.csv` (per-participant AQ, MAIA, PDI scores);
  the mp4 is the stimulus video `Aquarium Video/Sequenza 01.mp4` (~557 MB).
- Fix: config `not_converted_note` (below). The questionnaire scores are not copied to participants.tsv (clinical
  scale scores; leave to the depositor), stated in `participants_note`.

### P3-1 Layout unit stated by the source is dropped
- Evidence: metaDataTags `LengthUnit = cm` (source and output); coordsystem/README say "no unit is given"
  (`dataset_text.py:146-149`). Same converter-wide item as in other reviews.

### P3-2 Event durations are a constant 5 s for every marker type
- Evidence: stim1 (Instructions_active) and stim10 (Touch_self) of AEX-01 both have duration 5.0; copied as stored.
  Fine as a copy; `events_note` states it.

## Checks performed
- Read BRIEF, packet, convert.py (entities, auto subject choice, planning), gate.py subject gate, dataset_text.py
  (paper, inventory, coordsystem); census row and measure3 record (61 paths, meta, conditions).
- Listed the download; read headers of questionnaires.csv and behaviour tables; set-compared questionnaire `Sub`
  with file stems (61 = 61).
- h5py on output run-1 and source `AEX-01.snirf`: identical group lists, stim names/data, time (regular 0.1 s),
  wavelengths, probe (2-D only); metaDataTags: SubjectID rewritten, MeasurementDate reduced to month.
- Gate report: validator 0 errors, round trip 61/61 exact (independent source read vs re-read output), events
  8459 = 8459 (0 duplicates), privacy 0 findings.
- dataset_description: License CC-BY-SA-4.0 (SPDX, matches source URL), Authors (3), ReferencesAndLinks,
  SourceDatasets (URL only; no DOI in census), GeneratedBy present.

## Not covered
- Per-file check of all 61 metaDataTags; the paper (none identified).

## PROPOSED_CONFIG
```json
{
  "subject_regex": "/((?:AEX|TWT)-\\d+)\\.snirf$",
  "group_regex": "/(AEX|TWT)-\\d+\\.snirf$",
  "subjects_expected": 61,
  "subjects_evidence": "One SNIRF file per participant (Snirf-data/AEX-01..31, TWT-01..30); the release table 'Data for analyses/questionnaires.csv' has 61 rows whose Sub column equals the 61 file stems; behaviour tables give Batch AEX/TWT.",
  "task": "selftouch",
  "events_note": "Every marker in the source files has duration 5 s. Touch_object occurs only in the AEX batch; Touch_twt, Instructions_twt and Video_start only in the TWT batch.",
  "not_converted_note": "Also in the release and not converted: 'Data for analyses/' tables used for the mixed models (HbO/HbR per contrast, behaviour and pleasantness ratings) and questionnaires.csv (per-participant AQ, MAIA and PDI scores), and the stimulus video 'Aquarium Video/Sequenza 01.mp4'.",
  "participants_note": [
    "Participants come in two batches, AEX (31) and TWT (30), given in the group column; the release does not state whether any person took part in both, and its tables treat each code as a separate participant.",
    "Questionnaire scores (AQ, MAIA, PDI) are in the release's questionnaires.csv and are not copied into participants.tsv."
  ]
}
```

## NEEDS_CODE
1. `convert.py:437-452`: when the census participant count is unknown and the `folder` candidate yields a single
   subject for many recordings while `stem` yields one per file, do not silently choose `folder`; fail the gate
   ("subject grouping unverified") unless the config sets `subject_from`/`subject_regex`.
2. `dataset_text.py:273-275`: config key to reject a census candidate paper (e.g. `"paper_doi": null` or
   `"paper_candidate_rejected": true`), so unrelated method chapters are not printed.
3. `dataset_text.py:146-149`: keep a stated LengthUnit for 2-D layouts.
