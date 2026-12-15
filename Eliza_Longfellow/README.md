# NBA Player and Team Statistical Analysis
**Author:** Eliza Longfellow  
**Course:** MATH 215 – Object-Oriented Programming with Mathematics  

## Project Overview

## Project Files

- `LongfellowNBAProject.ipynb` – Main Jupyter Notebook containing the program and statistical analyses.
- `Python NBA; Write-Up.pdf` – Final written project report.
- `PlayerStatistics.csv` – Original NBA player game statistics dataset.
- `TeamStatistics.csv` – Original NBA team game statistics dataset.

## Downloading the Datasets

The original CSV datasets exceed GitHub's 100 MB file upload limit and are therefore hosted externally.

**Google Drive dataset folder:** https://drive.google.com/drive/folders/1vnzNdAn3h7Dc9Yf18erOi6U2da5S-wJk?usp=drive_link

Download both `PlayerStatistics.csv` and `TeamStatistics.csv` from the linked folder.

After downloading, place both files inside a local folder named `data/raw_data`.

## Running the Program

The project was developed using Python and Jupyter Notebook.

Required Python libraries:

- pandas
- numpy
- matplotlib
- scipy
- statsmodels

Install the required libraries using:

```bash
pip install pandas numpy matplotlib scipy statsmodels
```

Open `LongfellowNBAProject.ipynb` in Jupyter Notebook and run the cells sequentially from top to bottom.

**Important file path instruction:** In Cell 3, the variable `raw_data_folder` currently points to the original computer's local directory:

`C:\Users\elong\Math_215\data\raw_data`

Before running the notebook on another computer, update this variable to the local directory containing the downloaded CSV files. Both original datasets must be present in that directory.

The notebook generates additional intermediate CSV files during execution. These files do not need to be downloaded separately.
