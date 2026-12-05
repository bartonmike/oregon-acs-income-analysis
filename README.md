# Predicting Personal Income in Oregon with ACS Census Data

How well can personal income be predicted from demographic and socioeconomic characteristics, and does the income gap between men and women change with age and education?

This project analyzes individual-level data for Oregon residents from the 2020–2024 American Community Survey (ACS) 5-year Public Use Microdata Sample (PUMS). It compares an interpretable linear regression model with a LASSO model, and evaluates both on held-out test data.

**Authors:** Paul Anderson, Michael Barton, Kevin Kincaid

## Key findings

- **Demographics explain only part of income.** The final regression model (age, age², education, gender, race, and gender interactions) explains 19.8% of the variation in log income among 151,765 Oregon residents with positive income.
- **The gender gap grows with age.** For high school graduates, women's estimated income is 24% lower than men's at age 25 and 42% lower at age 55. The gap is slightly smaller at higher education levels.
- **LASSO predicts better.** On a held-out test set, the LASSO model reached a test R² of 0.526 (RMSE 0.734 on log income), compared with 0.266 (RMSE 0.914) for the regression model. It does this mainly by using labor-market and location variables such as class of worker, place of work, and area of residence.

## Methods

- **Response:** log personal income (PINCP), adjusted to constant dollars. Residents with zero or negative income (about 10% of those with a recorded income) are excluded, because the log is undefined for them.
- **Regression models:** nested OLS models compared with partial F-tests and changes in adjusted R², including gender × education and gender × age interactions.
- **Prediction comparison:** 80/20 train/test split with a fixed seed. The LASSO penalty is chosen by 10-fold cross-validation on the training set only. All models are scored on test-set RMSE and R².
- **Limitations:** the models are unweighted, cover only positive incomes, and show associations rather than causal effects.

The full write-up is in [`Group4_Final_Report_Project1.pdf`](Group4_Final_Report_Project1.pdf).

## Repository contents

| File / folder | Description |
|---|---|
| `Group4_Final_Report_Project1.qmd` | Quarto source for the report (R and Python code plus text) |
| `Group4_Final_Report_Project1.pdf` | Rendered final report |
| `figures/` | Saved figures used in the report |
| `data/` | Census data and variable metadata (downloaded on first run, not tracked in git) |

## Reproducing the analysis

### Requirements

- [Quarto](https://quarto.org/) with a LaTeX installation for PDF output (e.g. `quarto install tinytex`)
- R packages:

  ```r
  install.packages(c("tidyverse", "patchwork", "ggfortify", "glmnet", "faraway",
                     "car", "gt", "scales", "survey", "kableExtra", "reticulate"))
  ```

- Python packages (used through `reticulate` to download the data):

  ```bash
  pip install requests pandas
  ```

- A free [Census API key](https://api.census.gov/data/key_signup.html)

### Steps

1. Set your Census API key as an environment variable, for example in `~/.Renviron`:

   ```
   CENSUS_API_KEY=your_key_here
   ```

2. Render the report:

   ```bash
   quarto render Group4_Final_Report_Project1.qmd
   ```

   The first run downloads the Oregon PUMS data from the Census API and caches it in `data/`. Later runs read from the cache.

## Data source

U.S. Census Bureau. (2026). *2020–2024 American Community Survey 5-year Public Use Microdata Sample (PUMS)*. U.S. Department of Commerce. https://www.census.gov/programs-surveys/acs/microdata.html
