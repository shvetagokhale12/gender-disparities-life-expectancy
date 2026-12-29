# Gender Disparities in Life Expectancy: A Cross-Country Econometric Analysis

Group project (five students), Introductory Econometrics, Semester IV, Symbiosis School of Economics (B.Sc. Economics Honours with Research).

## Question
How do non-communicable disease (NCD) mortality, HIV prevalence and universal health coverage (UHC) relate to life expectancy at birth, and do the effects differ for women and men?

## Data
World Bank World Development Indicators, 2019, 143 countries. Source workbooks are included in `data/`.

| Role | Variable |
|---|---|
| Dependent | Life expectancy at birth (years), female and male |
| Regressor | Mortality from CVD, cancer, diabetes or chronic respiratory disease, ages 30-70 (%) |
| Regressor | Prevalence of HIV, ages 15-24 (%) |
| Regressor | UHC service coverage index |

## Method
Separate OLS models for female and male life expectancy, built in Excel and Stata. Checks: descriptive statistics, t- and F-tests, VIF (multicollinearity), White's test and Cameron-Trivedi IM decomposition (heteroskedasticity), with results at 90%, 95% and 99% confidence levels.

## Main findings
- The models explain 82.9% (female) and 78.3% (male) of the variation in life expectancy.
- A 1% rise in HIV prevalence lowers male life expectancy by 1.78 years and female by 0.70 years.

## Repository contents
- `data/female_analysis.xlsx`, `data/male_analysis.xlsx`: raw data, cleaned data, descriptive statistics, regressions, t-test, F-test, VIF and heteroskedasticity sheets.
- `data/*_whites_test.dta` and `data/*_whites_test.xlsx`: cleaned datasets used for White's test in Stata.
- `docs/report.pdf`: full written report (female and male models), submitted March 2026. The cover page listing student roll numbers has been removed.

## Limitations
Cross-section for one year (2019), so the results show associations, not causal effects. HIV prevalence is highly skewed, with a few high-prevalence countries driving the estimate.

## Authors
Amrata Meghani, Ayushi Gupta, Mahima Chotrani, Shveta Gokhale, Tanishka Ladkat.
