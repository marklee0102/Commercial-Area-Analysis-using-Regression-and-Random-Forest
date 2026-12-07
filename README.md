[README.md](https://github.com/user-attachments/files/35975748/README.md)
# Commercial District Footfall Analysis

**Big Data Analytics | Team Project | Multiple Linear Regression & Random Forest**

## Project Overview

This team project investigates commercial-district activity in Gangnam-gu and Chuncheon, South Korea. The initial analysis explored sales and weather conditions. The project then shifted to a 500 m grid-based analysis to examine how local business composition relates to the distribution of foot traffic across four time bands.

The modeling work (Pivot B) compares interpretable statistical models and nonlinear machine learning models using the same input features and repeated cross-validation.

## Key Results

| Metric | OLS | Random Forest | Change |
|---|---:|---:|---:|
| Mean cross-validated R² | 0.248 | 0.361 | +0.113 |
| Afternoon CV RMSE (percentage points) | 2.8622 | 2.4764 | −13.5% |

Random Forest improved validation R² in three of four time bands. OLS performed better in the morning and was retained for coefficient interpretation.

## My Contribution

- Conducted exploratory analyses of sales, rainfall intensity, heat sensitivity and regional differences.
- Carried out Pivot B analysis of time-of-day and monthly foot traffic patterns using the team's preprocessed data.
- Constructed grid-level model inputs and compared OLS, hierarchical regression, interaction models, spline regression and Random Forest.
- Evaluated model performance under a common cross-validation procedure and checked the reproducibility of the reported results.

## Dataset & Feature Engineering

| Item | Description |
|---|---|
| Study period | July–December 2025 |
| Spatial unit | 500 m grids |
| Study areas | Gangnam-gu (133 grids), Chuncheon (164 grids) |
| Grid-month input | 1,782 rows × 45 columns |
| Group-level summary | 192 rows × 74 columns |
| Modeling dataset | 297 grid-level observations, 10 predictors, 4 targets |

The target variables are six-month mean foot traffic shares for 00:00–05:59, 06:00–11:59, 12:00–17:59 and 18:00–23:59. Monthly shares are averaged with equal weights for each grid, rather than treating repeated observations of the same grid as independent samples.

The predictors are region, log(1 + mean store count), and eight binary business-characteristic indicators: education, legal/accounting, consulting/advertising, clinics, fashion retail, food/beverage, lodging and beauty services. Business indicators may overlap. Weather data were examined descriptively but were not used in the predictive models.

Input checks included file integrity, duplicate grid-month keys, six monthly observations per grid and time-band shares summing to 100%.

## Analysis Workflow

```mermaid
flowchart TD
    A[Team-preprocessed grid-month data] --> B[Data validation and exploratory analysis]
    B --> C[Grid-level aggregation and feature engineering]
    C --> D[OLS baseline and model diagnostics]
    D --> E[Hierarchical and interaction regression]
    C --> F[Spline regression and Random Forest]
    D --> G[Repeated cross-validation]
    F --> G
    G --> H[Model comparison and interpretation]
```

## Statistical Modeling

Four OLS models were fitted using the same 10 predictors, one model per time band. The design matrix had rank 11 including the intercept, and the maximum variance inflation factor (VIF) was 1.739. HC3 robust standard errors were used for coefficient inference.

Hierarchical regression evaluated the incremental explanatory value of business characteristics after controlling for region and store count. Joint HC3 F-tests with Holm correction supported additional explanatory value in all four time bands. Region-by-business interactions increased adjusted R² slightly but also increased AIC and BIC in every band; the simpler OLS specification was retained for interpretation.

Recorded OLS implementation excerpt:

```python
model = sm.OLS(y, X, missing="raise").fit(
    cov_type="HC3", use_t=True
)
```

## Nonlinear Modeling & Evaluation

The nonlinear comparison included spline regression (five quantile knots, degree 3, applied to log store count) and multi-output Random Forest. Basic models used region and log store count; full models added the eight business indicators.

Recorded Random Forest configuration (where `k` indexes the cross-validation splits):

```python
RandomForestRegressor(
    n_estimators=300,
    min_samples_leaf=5,
    max_features=1.0,
    criterion="squared_error",
    bootstrap=True,
    random_state=42 + k,
    n_jobs=2,
)
```

All full models were compared using the same region-stratified 5-fold splits, repeated five times (25 splits; split seeds 42–46). Metrics were R² and RMSE on held-out grids. The following are the recorded cross-validation results, not training-set scores.

| Time band | OLS R² | Spline R² | RF R² | OLS RMSE (pp) | RF RMSE (pp) |
|---|---:|---:|---:|---:|---:|
| Early morning | 0.1235 | 0.2010 | 0.2776 | 1.0871 | 0.9869 |
| Morning | 0.3631 | 0.3472 | 0.3445 | 1.9634 | 1.9920 |
| Afternoon | 0.1351 | 0.2924 | 0.3526 | 2.8622 | 2.4764 |
| Evening | 0.3694 | 0.4196 | 0.4681 | 2.6833 | 2.4645 |

See [cross-validation results](results/model_comparison.csv) for the numeric comparison.

## Findings & Limitations

- Random Forest provided the largest improvement in afternoon R² (+0.2175) and reduced afternoon RMSE by 13.5% relative to OLS.
- Adding the business indicators improved Random Forest CV R² across all four time bands.
- OLS and spline regression both identified positive conditional associations between education/beauty services and evening activity shares.
- All reported CV R² values remain below 0.5. The analysis describes grid-level mean shares, not future population counts or causal effects.
- Spatial block cross-validation and independent future-period validation were not performed. Transport, land use and weather features could be evaluated in future work.

## Tools

Python · pandas · NumPy · statsmodels · scikit-learn · Jupyter Notebook · VS Code

## Repository Contents & Reproducibility

```text
README.md
results/
    model_comparison.csv
```

This initial repository package documents the methods and recorded experiment results. The original analysis notebook (`Pivot_B.ipynb`, Cells 0–11) and exploratory notebooks are not included in this package. The code fragments above are excerpts, not a standalone runnable pipeline. Original team datasets are not included; data and code publication are subject to permission from the team and data providers. No independent re-run has been conducted in preparing this package.
