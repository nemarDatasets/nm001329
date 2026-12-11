[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001329-blue)](https://doi.org/10.82901/nemar.nm001329)

# Raw EEG data for the experiment reported in "Understanding the effects of constraint and predictability in ERP"

## What this dataset is

BIDS (raw) EEG dataset: Raw EEG data for the experiment reported in "Understanding the effects of constraint and predictability in ERP". This deposit contains 74 participant(s); 75 EEG recording(s); task(s): sentencereading. Source record: https://zenodo.org/records/6992085.
This repository contains the raw EEG data for the above-named paper. Preprocessing scripts are stored at: https://osf.io/fndk5/ The raw EEG data are the files *.eeg, *.vmrk and *.vhdr (BrainVision format EEG data). The numeric prefix indicates the participant ID. All three files must be stored in the same directory to work with the preprocessing script. Individual participant log files from the experimental presentation paradigm are stored in the zipped subdirectory opensesame_logs.zip. To work with the preprocessing script, these must be unzipped into a folder called opensesame_logs, stored in the folder containing the raw EEG files. A repository of intermediate preprocessing files based on the raw data is at https://zenodo.org/record/7002697. Note that the following raw files are included in the dataset for transparency but were not preprocessed for the final analysis: subject 15 due to a recording software crash mid-experiment, and subjects 40:43 as their EEG data were corrupted.

This BIDS dataset contains 75 recordings (75 BrainVision) from 74 subject labels, 112.0 h of data in total (measured from the file headers).


## Citation and contact

Stone, Kate, Nicenboim, Bruno, Vasishth, Shravan, Rösler, Frank. "Raw EEG data for the experiment reported in "Understanding the effects of constraint and predictability in ERP"". https://zenodo.org/records/6992085. This deposit packages that release into BIDS format.

## Source
Upstream record: Raw EEG data for the experiment reported in "Understanding the effects of constraint and predictability in ERP", https://doi.org/10.5281/zenodo.6992085 (version 1, CC-BY-4.0)
Associated peer-reviewed publication: https://doi.org/10.1162/nol_a_00094 (Stone et al., Neurobiology of Language, 2023), retrieved 2026-12-06.
Associated publication: https://doi.org/10.5281/zenodo.6992084

## What was converted
- Every EEG/physiological recording in BrainVision format found in the upstream record, one BIDS recording per upstream file. Subject, session, task, run and acquisition labels come from a mapping of the upstream recording files written by reading the upstream record, its documentation files and its publication (the basis of each file's labels is quoted in the mapping, which is not part of this deposit).
- BrainVision files (header, marker and data file) are copied apart from file renaming and the references between the three files (anonymisation edits, if any were made, are listed below); the markers are also listed in `events.tsv`.
- The file names of this upstream record do not carry subject or task labels. Subject, session, task, run and acquisition labels were assigned file by file by reading the upstream record, its documentation files and its publication; 74 subject labels result.

- Anonymisation edit in BrainVision marker files: the acquisition date/time field of the `New Segment` marker is set to `19000101000000000000` in 75 of the 75 .vmrk files (the NEMAR identifier sanitiser replaces the recording date); marker positions, types and descriptions are unchanged.

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: everything in the 1 upstream archive(s) other than the recording files. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars with original recordings packaged into BIDS. Sidecar sampling frequency: 512.0 Hz.

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json (from Stone et al., Neurobiology of Language 2023, doi:10.1162/nol_a_00094): Approved by the Ethics Committee of the German Psychological Society (DGPs, protocol reference MR102018), conducted in accordance with the Declaration of Helsinki with written informed consent from all participants.

## At a glance

- 74 participant(s); 75 EEG recording(s); task(s): sentencereading; device (sidecar): Brain Products; sampling 512.0 Hz (raw recordings packaged into BIDS; details in Conversion above).

## Ethics

From Stone, Nicenboim, Vasishth, & Rosler (2023, Neurobiology of Language, 4(2), 221-256, doi:10.1162/nol_a_00094): The study protocol was approved by the Ethics Committee of the German Psychological Society (Deutsche Gesellschaft fuer Psychologie, DGPs, protocol reference MR102018) and conducted in accordance with the Declaration of Helsinki with written informed consent obtained from all participants.
