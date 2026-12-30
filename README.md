# EEG seizure project

## Data source
The raw recordings are from the Siena Scalp EEG Database, version 1.0.0, on PhysioNet:
https://physionet.org/content/siena-scalp-eeg/1.0.0/

The notebook references s3://physionet-open/siena-scalp-eeg/1.0.0/ and places the dataset under data/siena/, with patient PN folders containing EDF recordings and seizure-list text files.

## How the data was used
eeg_exploration.ipynb reads the EDFs and seizure lists, filters and visualizes EEG, extracts bandpower and temporal features in 5-second windows, and labels windows by overlap with seizure intervals. It writes derived feature CSVs and experiments with Random Forest and XGBoost.

The CSVs are derived features, not replacements for the raw recordings. The EDFs and seizure lists are needed to rerun extraction.

## Restoring the data
Download version 1.0.0 from the PhysioNet page and restore its patient folders and files to data/siena/. The source provides SHA256SUMS for checking downloaded files.

## Attribution
Dataset: Detti, P. (2020). Siena Scalp EEG Database (version 1.0.0). PhysioNet. https://doi.org/10.13026/5d4a-j060

Original publication: Detti, P., Vatti, G., and Zabalo Manrique de Lara, G. (2020). EEG Synchronization Analysis for Seizure Prediction: A Study on Data of Noninvasive Recordings. Processes, 8(7), 846. https://doi.org/10.3390/pr8070846

PhysioNet: Pollard et al. (2026). PhysioNet as a global platform for biomedical research. Nature Health. https://doi.org/10.1038/s44360-026-00096-z

The dataset is licensed under Creative Commons Attribution 4.0 International: https://creativecommons.org/licenses/by/4.0/. The feature CSVs in this project are derived from the recordings as described above.