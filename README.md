# Florida Health Indicators

How chronic disease and risk factors differ across Florida's 67 counties, using CDC data.

**Status:** in progress · Level 1 · pandas and charts · Project 1 of 10 in my [data analysis portfolio](https://github.com/ElpidioG/DataAnalysis)

## Business questions

1. Which Florida counties have the highest rates of diabetes, obesity and high blood pressure?
2. How does Miami-Dade compare with the state and the rest of the US?
3. Which risk factors (smoking, inactivity, no insurance) move together across counties?
4. Do counties with more routine checkups have less chronic disease?

## Features

- [ ] Download the PLACES county file and filter to Florida
- [ ] Reshape from one row per measure to one column per measure (`pivot`)
- [ ] Top and bottom 10 counties for diabetes, obesity and high blood pressure
- [ ] Miami-Dade vs Florida vs US comparison chart
- [ ] Correlation heatmap between risk factors and outcomes
- [ ] County map of Florida colored by diabetes rate (Plotly choropleth)
- [ ] Summary of findings for a local health department

## Dataset

- **Name:** [CDC PLACES: Local Data for Better Health (county data)](https://www.cdc.gov/places/)
- **Source:** Centers for Disease Control and Prevention
- **What's in it:** 36 chronic disease measures for every US county, public domain
- The raw data is not committed to this repo. See [`data/README.md`](data/README.md) for how to download it.

## Tech stack

- Python 3
- pandas
- Plotly
- seaborn
- Jupyter

**Concepts:** Filtering, `pivot`, correlation, comparison charts, choropleth maps

## Run locally

```bash
git clone https://github.com/ElpidioG/florida-health-indicators.git
cd florida-health-indicators
pip install -r requirements.txt
# download the dataset into data/ (see data/README.md)
jupyter notebook notebooks/analysis.ipynb
```

## Project structure

```
florida-health-indicators/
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
