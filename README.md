[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001651-blue)](https://doi.org/10.82901/nemar.nm001651)

# Video-Guided Hand Gesture Dataset with Simultaneous sEMG and EEG from Consumer-Grade Dry-Electrode Wearables (61 Participants, Two Sites)

This is a raw BIDS conversion of the simultaneous EEG and surface electromyography recordings for all 61 participants and both acquisition sites in the pinned Zenodo release.

## Scope and provenance

The source archive contains one EEG CSV and one sEMG/accelerometry/gyroscope CSV for each participant: 31 participants at UDIT in Madrid and 30 participants at Tecnológico de Monterrey in Puebla. All 122 signal files are converted. Site-prefixed labels (`sub-mad001` through `sub-mad031` and `sub-pue001` through `sub-pue030`) keep the two independently numbered site cohorts distinct. The sole source session and repetition labels are preserved as `ses-001` and `run-001`.

The source `participants_info.csv` is used for age, sex, acquisition site, and device metadata. Per-participant muscle-placement fields, paper-subset flags, and paper subject numbers are omitted so this release contains no participant crosswalk beyond the source participant identity already represented by each BIDS subject. The source ZIP and CSV files are not included; their signal content and documented samplewise labels are represented in BDF and `events.tsv` files. No documents, images, audio, or other unscreenable files are included.

The pinned source is Zenodo record `24046852`, DOI `10.5281/zenodo.24046852`, under CC-BY-4.0. The exact registered title and all four record creators in registry order are used here.

## Acquisition and signals

The two source modality files remain separate BIDS recordings for the same participant because they have different native sampling rates; no signal was resampled or merged onto an invented time base.

- Madrid EEG: eight Ultracortex Mark IV channels (`Fz`, `FC1`, `FC2`, `Cz`, `C3`, `C4`, `CP1`, `CP2`) at 250 Hz.
- Puebla EEG: four Muse 2 channels (`TP9`, `AF7`, `AF8`, `TP10`) at 256 Hz.
- Both sites: eight Mindrove ARB.210901 surface EMG channels plus three-axis accelerometry and three-axis gyroscope at 500 Hz. The Mindrove application's built-in notch filter was enabled upstream; its frequency is not stated, so no frequency is inferred.
- Units documented by the source are microvolts for EEG and EMG, `g` for accelerometry, and degrees per second for gyroscope. Microvolt values were scaled to volts for BDF storage; channel tables retain the source physical units.

The source does not state EEG reference, mains frequency, or numerical filter cutoffs, so those values are `n/a`. The EEG and EMG files contain raw signals according to the source record.

## Tasks and events

Task `handgestures` is the upstream video-guided protocol. Each source sample has label `1` (Neutral), `2` (Ask), or `3` (Take). Contiguous label regions are preserved as events named `neutral`, `ask`, and `take`. The source states that the black-screen return period is also labeled Neutral, so it cannot be separated from the Neutral posture without inventing a distinction.

## Ethics

The source record states verbatim: "The study was approved by the Research Ethics Committee (CIEI) of Tecnológico de Monterrey, protocol P-EIC-202410-003, and the the UDIT Research Ethics Committee, protocol DC-EMG-EEG-86535. All participants gave informed consent."

The related article linked by the pinned record is `10.3390/bioengineering13091019`; it analyzes a 10-participant subset, while this conversion includes all 61 participants deposited in the dataset record.
