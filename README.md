[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001111-blue)](https://doi.org/10.82901/nemar.nm001111)

# EEG Dataset for 'Cortical Tracking of Surprisal during Continuous Speech Comprehension'

## What this dataset is

BIDS (`raw`) EEG conversion of Zenodo v2.0.0 release **EEG Dataset for 'Cortical Tracking of Surprisal during Continuous Speech Comprehension'** (`https://doi.org/10.5281/zenodo.7775260`, Version `2.0.0`, `CC-BY-4.0`), created by **Hugo Weissbart**, **Katerina Kandylaki**, and **Tobias Reichenbach** and accompanying Weissbart, H., Kandylaki, K. D., & Reichenbach, T. (2020), *Journal of Cognitive Neuroscience*, 32(1):155–166 (`https://doi.org/10.1162/jocn_a_01467`). This deposit contains 13 participants (`sub-00` through `sub-12`) and 195 continuous EEG recordings (`task-audiobook`, 63 EEG channels at `1000.0 Hz`, Brain Products).

## Segmentation and Conversion (13 Source HDF5 Files -> 195 BIDS Runs)

- **Source HDF5 structure to BIDS runs:** Each of the 13 participants in Zenodo v2.0.0 (`10.5281/zenodo.7775260`) has one HDF5 archive containing EEG data aligned to 15 continuous audiobook stimulus story trials (`StimulusStoryCode`: `AUNP01`–`AUNP08`, `BROP01`–`BROP03`, `FLOP01`–`FLOP04`). During BIDS conversion with MNE-BIDS, each participant's HDF5 container was split along those stimulus-aligned boundaries into 15 separate runs (`run-01` through `run-15`), yielding `13 × 15 = 195` BIDS BrainVision recordings (`.vhdr`/`.eeg`/`.vmrk`) with stimulus codes recorded in each `*_eeg.json` sidecar (`StimulusStoryCode`).
- Signal arrays were converted to BrainVision via MNE-BIDS (`0.20.0`) without filtering or re-referencing; concept DOI `10.5281/zenodo.7086167` resolves to the Zenodo record series while this conversion is pinned specifically to Version `2.0.0` (`10.5281/zenodo.7775260`).

## Citation and contact

Weissbart, Hugo, Kandylaki, Katerina, & Reichenbach, Tobias. "EEG Dataset for 'Cortical Tracking of Surprisal during Continuous Speech Comprehension'" (Zenodo v2.0.0, `https://doi.org/10.5281/zenodo.7775260`). Associated article: Weissbart, H., Kandylaki, K. D., & Reichenbach, T. (2020), *Journal of Cognitive Neuroscience* 32(1):155–166 (`https://doi.org/10.1162/jocn_a_01467`).

References
----------
Appelhoff, S., Sanderson, M., Brooks, T., Vliet, M., Quentin, R., Holdgraf, C., Chaumon, M., Mikulan, E., Tavabi, K., Höchenberger, R., Welke, D., Brunner, C., Rockhill, A., Larson, E., Gramfort, A. and Jas, M. (2019). MNE-BIDS: Organizing electrophysiological data into the BIDS format and facilitating their analysis. Journal of Open Source Software 4: (1896). https://doi.org/10.21105/joss.01896

Pernet, C. R., Appelhoff, S., Gorgolewski, K. J., Flandin, G., Phillips, C., Delorme, A., Oostenveld, R. (2019). EEG-BIDS, an extension to the brain imaging data structure for electroencephalography. Scientific Data, 6, 103. https://doi.org/10.1038/s41597-019-0104-8

## Licence and ethics status (2026-12-11)

- **Licence:** `CC-BY-4.0` (matching Zenodo v2.0.0 `10.5281/zenodo.7775260`).
- **Ethics:** The experimental procedures were approved by the Imperial College Research Ethics Committee. All participating volunteers provided written informed consent prior to the experiment. (Weissbart et al., 2020, Journal of Cognitive Neuroscience, doi:10.1162/jocn_a_01467)

## At a glance

- `13` participant(s); `195` EEG recording(s) (`15` story trials per subject); `task-audiobook`; device (sidecar): `Brain Products`; sampling `1000.0 Hz`.
