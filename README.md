# CodeAlpha_ExploratoryDataAnalysis

# Exploratory Data Analysis

## Objective
Explore the Titanic passenger dataset to understand its structure, find patterns and anomalies, test hypotheses, and identify data quality issues.

## Dataset
- **Source:** Titanic passenger data, loaded with `seaborn.load_dataset("titanic")` (no download needed)
- **Size:** 891 rows, 15 columns
- **Target variable:** `survived` (0 = no, 1 = yes)

## Questions
1. Which factors affected survival most (sex, class, age, fare)?
2. Did ticket class change survival chances?
3. Are there outliers or data quality issues?

## Hypotheses
- **H1:** Women survived at a higher rate than men.
- **H2:** Fares paid by survivors were higher than fares paid by non-survivors.

## Methodology
1. Loaded the data and inspected its structure and data types.
2. Checked missing values and duplicates.
3. Cleaned the data:
   - Dropped `deck` (about 77% missing).
   - Filled missing `age` with the median age of each sex.
   - Filled missing `embarked` and `embark_town` with the most common value.
   - Kept all 891 rows. The 107 apparent duplicates are likely different passengers, since the data has no ID column.
4. Detected outliers using the IQR method and boxplots.
5. Analysed survival by sex, class and travelling alone, and checked correlations.
6. Tested both hypotheses statistically.

## Key Findings

| Finding | Result |
|---|---|
| Overall survival rate | 38.4% |
| Survival by sex | Women 74.2%, men 18.9% |
| Survival by class | 1st 63.0%, 2nd 47.3%, 3rd 24.2% |
| Travelling alone | Alone 30.4%, with family 50.6% |
| Average fare | Survivors 48.40, non-survivors 22.12 |
| Outliers | 66 in `age`, 116 in `fare` |
| Strongest correlations with survival | `adult_male` (-0.56), `pclass` (-0.34), `fare` (+0.26) |

## Hypothesis Test Results

| Hypothesis | Test | p-value | Result |
|---|---|---|---|
| H1: Sex affects survival | Chi-square | 1.2e-58 | Supported |
| H2: Fare differs by survival | Welch t-test | 2.7e-11 | Supported |

A p-value below 0.05 means the result is statistically significant.

## Data Issues
- `deck` is mostly missing, so it was dropped.
- `age` had 177 missing values, filled using the median by sex.
- `fare` is heavily right-skewed because of a few very expensive first-class tickets. These are real values, so they were kept.

## Limitations
- Imputed ages add some uncertainty.
- The dataset is small, and results describe this group of passengers only.
- Correlation does not prove causation.

## Next Steps
- Build a predictive model (e.g. logistic regression) for survival.
- Create dashboards and charts for the findings (Task 3).

## Files
- `eda.ipynb`: the full analysis notebook with outputs
- `README.md`: this summary

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, Jupyter / Google Colab
