# Superstore Sales Analysis

Find which regions, categories and products drive a retailer's revenue and which ones lose money.

**Status:** in progress · Level 1 · pandas basics · Project 1 of 10 in my [data analysis portfolio](https://github.com/ElpidioG/DataAnalysis)

## Business questions

1. Which regions and categories bring in the most revenue and profit?
2. Which products sell a lot but lose money?
3. How do discounts affect profit?
4. How do sales change by month and season?

## Features

- [ ] Load the CSV and inspect columns, types and missing values
- [ ] Clean dates and add order year, month and quarter columns
- [ ] Revenue and profit by region, category and sub-category with `groupby`
- [ ] Top 10 and bottom 10 products by profit
- [ ] Monthly sales trend line chart
- [ ] Discount vs profit scatter plot
- [ ] Short summary of findings at the end of the notebook

## Dataset

- **Name:** [Superstore Sales](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- **Source:** Kaggle
- **What's in it:** About 10,000 orders from a US retail chain (2014–2017)
- The raw data is not committed to this repo. See [`data/README.md`](data/README.md) for how to download it.

## Tech stack

- Python 3
- pandas
- matplotlib
- Jupyter

**Concepts:** DataFrames, filtering, `groupby` and aggregation, date handling, bar and line charts

## Run locally

```bash
git clone https://github.com/ElpidioG/superstore-sales-analysis.git
cd superstore-sales-analysis
pip install -r requirements.txt
# download the dataset into data/ (see data/README.md)
jupyter notebook notebooks/analysis.ipynb
```

## Project structure

```
superstore-sales-analysis/
├── data/               # raw data (downloaded, not committed)
├── notebooks/
│   └── analysis.ipynb  # the full analysis, step by step
├── images/             # charts used in this README
├── requirements.txt
└── README.md
```

## Key findings

_To be written when the analysis is finished: the 3–5 most important insights, each with a chart._

## What I learned

_To be written when the project is finished._

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
