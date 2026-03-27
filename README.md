# Scanner Game Analysis

This repository contains data-processing and analysis notebooks for a Scanner Game study comparing at least two audio/noise conditions:

- `ScannerGamePercussionSample/`: sample raw CSV log files for the percussion condition
- `ScannerGameWhiteNoiseSample/`: sample raw CSV log files for the white-noise condition
- `Create_data_table_ScannerGame.ipynb`: parses raw log files and assembles participant-level tables
- `ScannerGamePercussion.p`: processed percussion dataset used by the analysis notebook
- `ScannerGameWhiteNoise.p`: processed white-noise dataset used by the analysis notebook
- `ScannerGame_Analysis.ipynb`: main local notebook for interpolation, trajectory-derived measures, complexity analyses, statistical tests, and plotting
- `Scanner_CM2_to_Eng_SEM.csv`: supplementary analysis/export data used in parts of the workflow

## Rough Workflow

1. Raw Scanner Game log files are stored as CSVs in the sample folders.
2. `Create_data_table_ScannerGame.ipynb` parses those logs into structured pandas data tables.
3. The structured datasets are saved as `.p` pickle files.
4. `ScannerGame_Analysis.ipynb` loads those processed tables and runs the downstream analysis and graphing steps.

## Notes

- The notebooks were written as exploratory research code and may require small updates for newer pandas / Jupyter environments.
- Some notebook outputs are intentionally checked in, so rerunning cells may change displayed execution counts or error/output blocks.

## Separate Colab

There is also a separate Google Colab with analysis and graphs for the exploratory study:

<https://colab.research.google.com/drive/14mGRH29FWYU1GvpVW04zZSuOKeKDsYp7>
