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