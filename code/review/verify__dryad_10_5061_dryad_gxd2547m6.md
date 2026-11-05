VERIFY: RESOLVED
Verifier: lane 7 code A, 2026-11-05T07:01Z. STATE gated_ok (fb-l7a-a1-0638), snapshot fc1fc6c232 (commit fc1fc6c). Tree R6/work/dryad_10_5061_dryad_gxd2547m6/bids; config stim_from_aux + aux_columns [1,2] + aux_threshold 1.5 (readers.py read_homer_nirs analog aux rule).
P1-1 RESOLVED unchanged: 27 subjects (gate subjects 27, subjects_expected 27).
P1-2 RESOLVED 28 events.tsv files (one per recording), 644 events; gate events expected 644 = tsv 644 (counted from the reader's aux pulses); sub-p004 task-exp2: aux1 17, aux2 6 rows (as the review counted: 17 and 6 pulses > 1 V); trial_type aux1/aux2 = aux row, stated in README Events note.
P1-3 RESOLVED README conversion paragraph is now the Homer .mat text (raw d -> dataType 1, SD positions), no Hb/HbO/HbR or "tables carry no probe layout" sentence; README Events has no "carry no event markers" sentence.

--- previous ---
VERIFY: UNRESOLVED
P1-1 RESOLVED bids/ has 27 subjects (sub-p001..sub-p027); config subject_regex "/([A-Z]{3})_\\d_\\d{8}_", subjects_expected 27 with evidence; 3-letter codes pseudonymised to p###.
P1-2 UNRESOLVED 0 events.tsv files in bids/ (README line 50 "0 events over all runs"); the analog 'Trig Stim' aux rows are still not converted (only an events_note says so). Fix: converter change in readers.py stim_from_aux: accept analog trigger rows (threshold e.g. at half of the row maximum, > ~1 V, rising edges -> onsets, one trial_type per aux row) for homer_mat files whose aux channels are labelled 'Trig Stim', and make the events gate count the same source pulses; then re-convert.
P1-3 UNRESOLVED bids/README still states false facts: line 51 "The fNIRS files of this release carry no event markers." (contradicted by the next sentence and P1-2); line 36 is the table-family text "Hemoglobin columns became processed channels (... HbO/HbR/HbT ...)" and "The tables carry no probe layout", while the output is raw CW amplitude with a 2-D layout (README line 45 itself says so). Fix: dataset_text.py: choose the conversion paragraph by reader (homer_mat), not by census family `table`; suppress the "carry no event markers" sentence when an events_note is set or aux trigger rows exist.

Gate: last STATE gated_ok (2026-11-05T04:09:27Z), snapshot 73d18a11e3.
Subject labels: sub-p001..sub-p027 (pseudonyms), not name-like.
