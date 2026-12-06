# Predicting Dutch Residential Energy Labels

This repository contains the code and input data used to predict Dutch residential energy labels (NTA 8800) from five structural dwelling characteristics.

## How to run the analysis

1. Clone this repository with Git LFS installed. From the repository directory, run `git lfs pull` to download the postcode lookup file.
2. Use Python 3.13.9. The Python package versions used in the analysis are listed in Appendix E, Table E1 of the thesis.
3. Start Jupyter in the repository directory. Run notebooks 1 through 9 in numerical order, running all cells in each notebook from top to bottom. Keep the generated files in place because later notebooks use them.

## Input data

Notebooks 1 and 2 use the EP-Online energy label records in `eponline_2024plus.parquet` for exploratory analysis and data preparation.

For the provincial analysis, Notebook 9 uses `pc6hnr20250801_gwb.csv` to match each postcode and house number to a municipality. It then uses `gemeenten_2025.xlsx` to identify the corresponding province. The postcode file is stored with Git LFS.

Running the notebooks in order generates the analytical sample, training selections, fitted models, predictions and results tables.
