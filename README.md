[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000994-blue)](https://doi.org/10.82901/nemar.nm000994)

# BUNPC/2025-SCOS (zenodo:15881287)

## What this dataset is

High-density multi-channel speckle contrast optical spectroscopy (SCOS) functional near-infrared spectroscopy (fNIRS) recordings from 3 participants (4 SNIRF files, 0.133 h) from the Zenodo release `BUNPC/2025-SCOS`. BIDS-NIRS conversion of the public `BUNPC/2025-SCOS` release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

Communications Biology 2025 - Mapping human cerebral blood flow with high-density, multi-channel speckle contrast optical spectroscopy


## Citation and contact

Howard, Alexander. "BUNPC/2025-SCOS". https://doi.org/10.5281/ZENODO.15881287.

## Source

- Repository: zenodo (zenodo:15881287)
- URL: https://doi.org/10.5281/ZENODO.15881287
- Creators (repository metadata): Howard, Alexander
- Publication year: 2025
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1038/s42003-025-08915-x (Mapping human cerebral blood flow with high-density, multi-channel speckle contrast optical spectroscopy)


## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0, matching the CC-BY-4.0 license declared on Zenodo record 10.5281/zenodo.15881287.
- Ethics approvals recorded in dataset_description.json: The experimental procedure and protocols were approved and carried out in accordance with the regulations of the Institutional Review Board of Boston University. (doi:10.1038/s42003-025-08915-x).


## At a glance

- 3 participant(s); 4 SNIRF recording(s); task(s): unknown; sampling 14.2857 Hz (14.29 Hz rounded); per-recording channel counts: 306 channels in each of the 2 runs of `sub-p001`, and 100 channels in each single run of `sub-p002` and `sub-p003`.

## Contents of this copy

- Recordings converted: 4 of 4 selected (snirf files in the release); subjects: 3; total duration: 0.133 h.
- fNIRS recording files found by the census, by format: {'snirf': 4}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'py': 119, 'm': 58, 'pyc': 46, 'ipynb': 37, 'mat': 23, 'png': 19, 'rst': 11, 'csv': 4, 'sh': 4, 'yml': 4, 'gif': 4, 'asv': 3, 'h5': 3, 'gitattributes': 2, '': 2, 'npy': 2, 'cpp': 1, 'exe': 1, 'html': 1, 'gitignore': 1, 'yaml': 1, 'def': 1, 'cff': 1, 'jpg': 1, 'bat': 1, 'bib': 1, 'css': 1, 'log': 1, 'toml': 1, 'ino': 1}. They stay available from the source repository.
- Tasks (BIDS task labels): unknown.
- Wavelengths (census, nm): 690; 830.
- Signal type (census): processed (SNIRF 99999); raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'MISC': 612, 'NIRSCWAMPLITUDE': 200}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- `participants.tsv` lists the 3 converted subjects (`sub-p001`, `sub-p002`, `sub-p003`) included in Zenodo record `10.5281/zenodo.15881287`. The release has no per-subject demographic table, so only `participant_id` is given.

## Accompanying paper context

- The accompanying paper (`doi:10.1038/s42003-025-08915-x`) describes a larger full study cohort (adults aged 20 to 60 years with no prior neurological diagnosis) than the 3-subject sample deposited in this Zenodo code-and-data release.

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 2 of 4 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [2, 3]). The coordinate frame is not stated in the files, so coordsystem.json says Other.
- Position class per subject (from `*_optodes.tsv` and `*_coordsystem.json`): `sub-p001` has 3-D positions (x, y and z given for all 7 sources and 17 detectors; units mm). `sub-p002` and `sub-p003` have a flat 2-D layout (x and y only, z n/a, for 7 sources and 16 detectors; no unit), which gives layout coordinates, not anatomical positions.

## Events

- 20 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- 11 stimulus rows repeat another row exactly (the source files carry duplicate stim groups, as Homer3 exports do); each event is listed once in events.tsv. The SNIRF files keep the source stim groups.
- 4 placeholder stimulus entries (a condition with no trials stored as a single 0) are not events and are not listed.
- Condition labels found by the census: 1; 2.


## File organization

- `dataset_description.json`, `CHANGES`, `LICENSE`, `README`, `participants.tsv`, `participants.json`, `task-unknown_events.json`: BIDS root metadata, official CC-BY-4.0 license text, participant table (`sub-p001` through `sub-p003`), and shared event definitions.
- `sub-pXXX/nirs/`: Per-subject SNIRF fNIRS recordings (4 `.snirf` files total: 2 runs of 306 channels for `sub-p001`, 1 run of 100 channels each for `sub-p002` and `sub-p003`, all at 14.2857 Hz / 14.29 Hz) with accompanying `*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_optodes.tsv`, and `*_coordsystem.json`.
- `code/summary.json`: Machine-readable conversion summary produced during BIDS conversion.
- `derivatives/neuralreport/`: Automated NeuralReport quality-control summary (`README.md`, `dataset_description.json`, `report.html`, `summary.json`) generated during curation, not part of the upstream Zenodo release.

Note on `DatasetType: derivative`: the converted SNIRF files include processed SCOS/fNIRS signals (SNIRF dataType 99999) alongside raw CW intensity (dataType 1). Channel types (from `*_channels.tsv` and `*_nirs.json`): `sub-p001` has 306 `MISC` channels in each of its 2 runs (612 in total; `NIRSChannelCount` 0, `MiscChannelCount` 306), and `sub-p002` and `sub-p003` have 100 `NIRSCWAMPLITUDE` channels each (200 in total; `NIRSChannelCount` 100).
