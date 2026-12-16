# Beating the Draft Slot: Predicting NFL Player Value

DATA 3301, Fall 2026 · Team Happy Ty (Tyler Kinney, Brady O'Shea, Drew Collopy)

## Files

| File | Description |
|---|---|
| `Team_Happy_Ty_Final_Project_Report.html` | The final report, including the project narrative, code, tables, and figures. |
| `Code/Team_Happy_Ty_Final_Project_Report.ipynb` | The final project notebook, containing the data preparation and analyses used in the report. |
| `Code/Q1_SecondContracts_Collopy.ipynb` | Drew's working notebook for Question 1: second-contract models and additional checks. |
| `Code/Q2_Bust_Models_O_Shea.ipynb` | Brady's working notebook for Question 2: bust definitions, model comparisons, and additional analysis. |
| `Code/Question_3_Kinney.ipynb` | Tyler's working notebook for Question 3: draft pick and big-board rank as predictors of weighted career AV and weighted AV per game. |
| `Code/Question_4_Kinney.ipynb` | Tyler's working notebook for Question 4: position and combine measurements as predictors of the two player-value targets. |

## Running the project

Open the HTML report in a browser. Each notebook can run separately: open it in Google Colab or Jupyter and run its cells in order. An internet connection is needed to load the data.

## Data

The notebooks use public football data from:

- [nflverse data releases](https://github.com/nflverse/nflverse-data/releases): draft picks, combine measurements, snap counts, and contracts.
- [NFL Draft Dashboard](https://github.com/pwendel3/NFL_Draft_Dashboard): consensus big-board rankings.

The report's data section links to the specific files and data dictionaries. Source data can change, so results may differ when the notebooks are rerun.

## Libraries

The notebooks use Python libraries including pandas, NumPy, scikit-learn, Matplotlib, Altair, and PyArrow. Google Colab normally provides these; another Jupyter environment may require installation.
