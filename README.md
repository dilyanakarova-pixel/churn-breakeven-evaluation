# Break-even evaluation of churn prediction for targeted retention offers

Code accompanying the paper *Break-Even Evaluation of Churn Prediction for Targeted Retention Offers: A Case Study on Business Customers of a Telecommunications Operator*.

## Contents
- `churn_breakeven_analysis.ipynb` – reproduces the tables and Figure 1 of the paper (cleaning, models, break-even evaluation, bootstrap intervals, sensitivity map).

## Data
The analysis uses a public dataset: Tokmakov, D. (2024). *Customer churn dataset containing real records from a leading Bulgarian telecom operator, specifically for business customers* [Data set]. Mendeley Data, V1. https://doi.org/10.17632/nrb55gr66h.1 (license CC BY 4.0).

The data are **not** redistributed in this repository. Download them from Mendeley Data and set `DATA_PATH` in the first code cell of the notebook. The raw file contains a column with the key account manager (`KA_name`); the notebook drops it immediately after loading.

## Running
Python 3 with `numpy`, `pandas`, `scikit-learn` and `matplotlib` (for example in Google Colab). Run all cells in order. Random seeds are fixed (42).

## Parameters
The retention share *s*, the margin *m* and the offer cost *d* are assumptions, not estimates from the data (see the paper).

## License
Code: MIT (add a LICENSE file). Data: see the Mendeley Data record.
