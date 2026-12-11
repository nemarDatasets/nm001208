[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001208-blue)](https://doi.org/10.82901/nemar.nm001208)

# EEG datasets of stroke patients

## What this dataset is

BIDS (raw) EEG dataset: EEG datasets of stroke patients. This deposit contains 50 participant(s); 50 EEG recording(s); task(s): motor. Source record: https://doi.org/10.6084/m9.figshare.21679035.
This data set consists of electroencephalography (EEG) data from 50 (Subject1 – Subject50) participants with acute ischemic stroke aged between 30 and 77 years. The participants included 39 male and 11 female. The time after stroke ranged from 1 days to 30 days. 22 participants had right hemisphere hemiplegia and 28 participants had left hemisphere hemiplegia. All participants were originally right-handed. Each of the participants sat in front of a computer screen with an arm resting on a pillow on their lap or on a table and they carried out the instructions given on the computer screen. At the trial start, a picture with text description which was circulated with left right hand, were presented for 2s. We asked the participants to focus their mind on the hand motor imagery which was instructed, at the same time, the video of ipsilateral hand movement is displayed on the computer screen and lasts for 4s. Next, take a 2s break.

This BIDS dataset contains 50 recordings (50 EDF) from 50 subject labels, 4.4 h of data in total (measured from the file headers).


## Citation and contact

Haijie Liu, Xiaodong Lv. "EEG datasets of stroke patients". https://doi.org/10.6084/m9.figshare.21679035. This deposit packages that release into BIDS format.

## Source
Upstream record: EEG datasets of stroke patients, https://doi.org/10.6084/m9.figshare.21679035.v5 (version 5, CC-BY-4.0), retrieved 2026-12-05.
Associated publication: https://doi.org/10.1038/s41597-023-02787-8

## What was converted
- Every EEG/physiological recording in EDF format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- EDF/BDF files are copied unmodified (no filtering, resampling or channel removal); only the header date, patient and recording fields were anonymised.

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: 5 .json file(s); 4 .tsv file(s); 1 .md file(s); everything in the 4 upstream archive(s) other than the recording files. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars with original recordings packaged into BIDS. Sidecar sampling frequency: 500.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: All experiments were approved by the Ethics Committee of Xuanwu Hospital of Capital Medical University (No. 2021-236).

## At a glance

- 50 participant(s); 50 EEG recording(s); task(s): motor; device (sidecar): n/a; sampling 500.0 Hz (raw recordings packaged into BIDS; details in Conversion above).

## Licence basis

The Figshare API record states no licence; the licence of this deposit (CC-BY-4.0) is taken from the DataCite rights of the record's DOI 10.6084/m9.figshare.21679035.v5.
