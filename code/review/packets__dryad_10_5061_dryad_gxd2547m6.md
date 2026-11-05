# Review packet: dryad_10_5061_dryad_gxd2547m6

- cid: dryad:10.5061/dryad.gxd2547m6 | family: table | census format: generic:mat | device: unknown | licence: CC0-1.0 | census hours 10.16 | census participants unknown
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/dryad_10_5061_dryad_gxd2547m6/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/fc1fc6c232/scripts/fnirs_bids (commit fc1fc6c232)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/fc1fc6c232/scripts/fnirs_bids/configs/dryad_10_5061_dryad_gxd2547m6.json

## Gate report
```json
{
 "id": "dryad_10_5061_dryad_gxd2547m6",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 832,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 588,
   "warning:JSON_KEY_RECOMMENDED": 244
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 28,
  "ok": 28,
  "data_exact": 28,
  "n_times_ok": 28,
  "time_equal": 28,
  "mne_ok": 28
 },
 "events": {
  "expected": 644,
  "tsv": 644,
  "src_stim_rows": 644,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 173,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 27
 },
 "files": 173,
 "bytes": 603189131,
 "subjects": 27,
 "hours": 10.159,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format table; formats seen {'table': 28, 'duplicates_by_fingerprint': 0}; selected 28; ok 28; fail 0; subjects 27 (census measured unknown); hours 10.159; subject rules {'regex': 28}
- errors: 0
- first and last recordings (of 28):
  - {"bids": "sub-p001/nirs/sub-p001_task-exp1_nirs.snirf", "n_times_src": 57500, "n_times_out": 57500, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 23, "events_tsv": 23, "events_from": "reader_stim", "fs": 50.0, "duration_s": 1150.0, "pos_dim": 2, "mne_ok": true, "notes": ["events from rising edges of analog aux trigger rows (s is empty in the source): onset = first sample above 1.5 (source aux units); trial_type aux<k> = aux row k", "Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-p002/nirs/sub-p002_task-exp1_nirs.snirf", "n_times_src": 66000, "n_times_out": 66000, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 23, "events_tsv": 23, "events_from": "reader_stim", "fs": 50.0, "duration_s": 1320.0, "pos_dim": 2, "mne_ok": true, "notes": ["events from rising edges of analog aux trigger rows (s is empty in the source): onset = first sample above 1.5 (source aux units); trial_type aux<k> = aux row k", "Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-p003/nirs/sub-p003_task-exp1_nirs.snirf", "n_times_src": 62650, "n_times_out": 62650, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 23, "events_tsv": 23, "events_from": "reader_stim", "fs": 50.0, "duration_s": 1253.0, "pos_dim": 2, "mne_ok": true, "notes": ["events from rising edges of analog aux trigger rows (s is empty in the source): onset = first sample above 1.5 (source aux units); trial_type aux<k> = aux row k", "Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-p026/nirs/sub-p026_task-exp2_nirs.snirf", "n_times_src": 70650, "n_times_out": 70650, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 23, "events_tsv": 23, "events_from": "reader_stim", "fs": 50.0, "duration_s": 1413.0, "pos_dim": 2, "mne_ok": true, "notes": ["events from rising edges of analog aux trigger rows (s is empty in the source): onset = first sample above 1.5 (source aux units); trial_type aux<k> = aux row k", "Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-p027/nirs/sub-p027_task-exp2_nirs.snirf", "n_times_src": 67900, "n_times_out": 67900, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 23, "events_tsv": 23, "events_from": "reader_stim", "fs": 50.0, "duration_s": 1358.0, "pos_dim": 2, "mne_ok": true, "notes": ["events from rising edges of analog aux trigger rows (s is empty in the source): onset = first sample above 1.5 (source aux units); trial_type aux<k> = aux row k", "Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 40}}
- aggregates over recordings: {'data_exact': 28, 'time_equal': 28, 'mne_ok': 28, 'optodes_differ_from_first_run': 0, 'pos_dim_2': 28, 'events_from_reader_stim': 28}

## Tree (top level + first subject; tree total 173 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-p001
- sub-p002
- sub-p003
- sub-p004
- sub-p005
- sub-p006
- sub-p007
- sub-p008
- sub-p009
- sub-p010
- sub-p011
- sub-p012
- sub-p013
- sub-p014
- sub-p015
- sub-p016
- sub-p017
- sub-p018
- sub-p019
- sub-p020

## dataset_description.json
```
{
  "Name": "Hemodynamic responses link individual differences in informational masking to the vicinity of superior temporal gyrus (fNIRS)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC0-1.0",
  "Authors": [
    "Zhang, Min",
    "Alamatsaz, Nima",
    "Ihlefeld, Antje"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.5061/dryad.gxd2547m6",
    "https://datadryad.org/dataset/doi:10.5061/dryad.gxd2547m6",
    "https://doi.org/10.3389/fnins.2021.675326"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "fc1fc6c232",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.5061/dryad.gxd2547m6",
      "URL": "https://datadryad.org/dataset/doi:10.5061/dryad.gxd2547m6"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.3389/fnins.2021.675326)."
}

```
## participants.tsv
```
participant_id
sub-p001
sub-p002
sub-p003
sub-p004
sub-p005
sub-p006
sub-p007
sub-p008
sub-p009
sub-p010
sub-p011
sub-p012
sub-p013
sub-p014
sub-p015
sub-p016
sub-p017
sub-p018
sub-p019
sub-p020
sub-p021
sub-p022
sub-p023
sub-p024
sub-p025
sub-p026
sub-p027

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# Hemodynamic responses link individual differences in informational masking to the vicinity of superior temporal gyrus (fNIRS)

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

Suppressing unwanted background sound is crucial for aural communication. A particularly disruptive type of background sound, informational masking (IM), often interferes in social settings. However, IM mechanisms are incompletely understood. At present, IM is identified operationally: when a [...]

## Source

- Repository: dryad (dryad:10.5061/dryad.gxd2547m6)
- Dataset DOI: https://doi.org/10.5061/dryad.gxd2547m6
- URL: https://datadryad.org/dataset/doi:10.5061/dryad.gxd2547m6
- Creators (repository metadata): Zhang, Min; Alamatsaz, Nima; Ihlefeld, Antje
- Publication year: 2021
- Licence stated by the source: CC0-1.0 (https://creativecommons.org/publicdomain/zero/1.0/legalcode)
- Associated paper: doi:10.3389/fnins.2021.675326 (Hemodynamic Responses Link Individual Differences in Informational Masking to the Vicinity of Superior Temporal Gyrus) [paper link (confirmed, repo;reverse;title)]

## Contents of this copy

- Recordings converted: 28 of 28 selected (table files in the release); subjects: 27; total duration: 10.159 h.
- fNIRS recording files found by the census, by format: {'table': 28}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 88, 'csv': 32, 'm': 2, 'rhistory': 1}. They stay available from the source repository.
- Not converted: processed fNIRS files (processed data/*_processed_data.mat), behavioural response files and scripts, and R model outputs (csv); they remain available from the source repository.
- Tasks (BIDS task labels): exp1, exp2.
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 1120}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 27 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.
- Paper text on participants (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "For each of the resulting 16 deep and 4 shallow source-detector pairs, we then used simulated photon paths to estimate a sensitivity map across the surface of b"
- Paper text on sex split (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "In total, we recruited 40 paid listeners, who were right-handed native speakers of English, and between 19 and 25 years old (17 females)."

## Conversion

- Homer-format MATLAB files (.mat with d, t, s, SD) were written to SNIRF 1.1: raw intensity `d` -> dataTimeSeries (dataType 1), `t` -> time, SD.MeasList -> measurementList, SD.Lambda -> wavelengths, SD.SrcPos/DetPos -> probe positions when non-zero, `s` onsets (or configured aux trigger rows, see Events) -> stim groups. Durations are not stored in Homer `s`, so events.tsv duration is n/a.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 28 of 28 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: Homer .nirs MATLAB v5; aux channels in the source (.nirs aux) are not converted; events from rising edges of analog aux trigger rows (s is empty in the source): onset = first sample above 1.5 (source aux units); trial_type aux<k> = aux row k.

## Optode positions

- The source files store a flat 2-D probe layout (z = 0 or 2-D arrays only). optodes.tsv gives x, y of that layout with z n/a; these are layout coordinates, not anatomical positions.
- Census position class: (e) none.

## Events

- 644 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Homer s is empty; events are the rising edges of the analog trigger rows aux 1 and aux 2 of the .mat aux matrix (SD.auxChannels 'Trig Stim 1'; pulses of about 2.9 V on a 0.04-0.06 V baseline, threshold 1.5 V; 17 and 6 pulses per file in the 5 files inspected; aux rows 3-8 stay below 0.1 V). The release does not label the two rows; trial_type aux1/aux2 is the row, not the condition.


```
## sample sub-p001/nirs/sub-p001_task-exp1_nirs.json
```
{
  "TaskName": "exp1",
  "SamplingFrequency": 50.0,
  "NIRSChannelCount": 40,
  "NIRSSourceOptodeCount": 6,
  "NIRSDetectorOptodeCount": 16,
  "RecordingDuration": 1150.0,
  "RecordingType": "continuous"
}

```
## sample sub-p001/nirs/sub-p001_task-exp1_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 690	NIRSCWAMPLITUDE	S1	D1	690.0	n/a	good
S1_D2 690	NIRSCWAMPLITUDE	S1	D2	690.0	n/a	good
S1_D3 690	NIRSCWAMPLITUDE	S1	D3	690.0	n/a	good
S1_D4 690	NIRSCWAMPLITUDE	S1	D4	690.0	n/a	good
S1_D5 690	NIRSCWAMPLITUDE	S1	D5	690.0	n/a	good
S2_D4 690	NIRSCWAMPLITUDE	S2	D4	690.0	n/a	good
S2_D5 690	NIRSCWAMPLITUDE	S2	D5	690.0	n/a	good
S2_D6 690	NIRSCWAMPLITUDE	S2	D6	690.0	n/a	good
S2_D7 690	NIRSCWAMPLITUDE	S2	D7	690.0	n/a	good
S2_D8 690	NIRSCWAMPLITUDE	S2	D8	690.0	n/a	good
S5_D9 690	NIRSCWAMPLITUDE	S5	D9	690.0	n/a	good
S5_D10 690	NIRSCWAMPLITUDE	S5	D10	690.0	n/a	good
S5_D12 690	NIRSCWAMPLITUDE	S5	D12	690.0	n/a	good
S5_D13 690	NIRSCWAMPLITUDE	S5	D13	690.0	n/a	good
S5_D14 690	NIRSCWAMPLITUDE	S5	D14	690.0	n/a	good
S6_D11 690	NIRSCWAMPLITUDE	S6	D11	690.0	n/a	good
S6_D12 690	NIRSCWAMPLITUDE	S6	D12	690.0	n/a	good
S6_D13 690	NIRSCWAMPLITUDE	S6	D13	690.0	n/a	good
S6_D15 690	NIRSCWAMPLITUDE	S6	D15	690.0	n/a	good
S6_D16 690	NIRSCWAMPLITUDE	S6	D16	690.0	n/a	good
S1_D1 830	NIRSCWAMPLITUDE	S1	D1	830.0	n/a	good
S1_D2 830	NIRSCWAMPLITUDE	S1	D2	830.0	n/a	good
S1_D3 830	NIRSCWAMPLITUDE	S1	D3	830.0	n/a	good
S1_D4 830	NIRSCWAMPLITUDE	S1	D4	830.0	n/a	good
S1_D5 830	NIRSCWAMPLITUDE	S1	D5	830.0	n/a	good
S2_D4 830	NIRSCWAMPLITUDE	S2	D4	830.0	n/a	good
S2_D5 830	NIRSCWAMPLITUDE	S2	D5	830.0	n/a	good
S2_D6 830	NIRSCWAMPLITUDE	S2	D6	830.0	n/a	good
S2_D7 830	NIRSCWAMPLITUDE	S2	D7	830.0	n/a	good
S2_D8 830	NIRSCWAMPLITUDE	S2	D8	830.0	n/a	good
S5_D9 830	NIRS
```
## sample sub-p001/nirs/sub-p001_task-exp1_events.tsv
```
onset	duration	trial_type	value
67.44	n/a	aux1	1.0
112.54	n/a	aux1	1.0
157.6	n/a	aux1	1.0
202.68	n/a	aux1	1.0
247.74	n/a	aux1	1.0
292.8	n/a	aux1	1.0
337.86	n/a	aux1	1.0
382.94	n/a	aux1	1.0
428.02	n/a	aux1	1.0
473.08	n/a	aux1	1.0
518.14	n/a	aux1	1.0
558.48	n/a	aux1	1.0
607.76	n/a	aux2	1.0
656.28	n/a	aux1	1.0
704.82	n/a	aux2	1.0
753.38	n/a	aux1	1.0
802.04	n/a	aux2	1.0
850.56	n/a	aux1	1.0
899.44	n/a	aux1	1.0
948.3	n/a	aux2	1.0
997.2	n/a	aux2	1.0
1046.14	n/a	aux1	1.0
1094.94	n/a	aux2	1.0

```
## sample sub-p001/nirs/sub-p001_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	-60.0	0.0	n/a	n/a	n/a	n/a
S2	source	-34.0	-15.0	n/a	n/a	n/a	n/a
S3	source	0.0	0.0	n/a	n/a	n/a	n/a
S4	source	0.0	0.0	n/a	n/a	n/a	n/a
S5	source	60.0	0.0	n/a	n/a	n/a	n/a
S6	source	34.0	-15.0	n/a	n/a	n/a	n/a
D1	detector	-86.0	15.0	n/a	n/a	n/a	n/a
D2	detector	-34.0	15.0	n/a	n/a	n/a	n/a
D3	detector	-86.0	-15.0	n/a	n/a	n/a	n/a
D4	detector	-60.0	-15.0	n/a	n/a	n/a	n/a
D5	detector	-34.0	0.0	n/a	n/a	n/a	n/a
D6	detector	-4.0	0.0	n/a	n/a	n/a	n/a
D7	detector	-60.0	-30.0	n/a	n/a	n/a	n/a
D8	detector	-4.0	-30.0	n/a	n/a	n/a	n/a
D9	detector	34.0	15.0	n/a	n/a	n/a	n/a
D10	detector	86.0	15.0	n/a	n/a	n/a	n/a
D11	detector	4.0	0.0	n/a	n/a	n/a	n/a
D12	detector	34.0	0.0	n/a	n/a	n/a	n/a
D13	detector	60.0	-15.0	n/a	n/a	n/a	n/a
D14	detector	86.0	-15.0	n/a	n/a	n/a	n/a
D15	detector	4.0	-30.0	n/a	n/a	n/a	n/a
D16	detector	60.0	-30.0	n/a	n/a	n/a	n/a

```
## sample sub-p001/nirs/sub-p001_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "Only a flat 2-D probe layout (x, y; z absent or 0) is stored in the source file; z is n/a. These are layout coordinates, not anatomical positions, so no unit is given."
}

```
