# Commercial-Area-Analysis-using-Regression-and-Random-Forest

**Big Data Analytics Team Project | July–December 2025**  
기후 위기에 따른 취약 상권 영향 분석 — 기상·매출 EDA 및 Pivot B

This project examines how commercial district characteristics relate to foot-traffic patterns in Gangnam-gu, Seoul, and Chuncheon-si. The team initially compared weather-related changes in card sales by region and industry, then moved to a 500 m grid-based analysis to capture differences within each region and the coexistence of multiple business types.

My work focused on exploratory analysis of weather and sales, validation of the shared grid-level dataset, feature engineering, regression modeling, and comparative model evaluation. Spatial data integration and commercial-feature definitions were shared team tasks.

## Results

Using the same ten predictors and cross-validation splits, Random Forest improved mean cross-validated R² from **0.248 to 0.361 (+0.113)** compared with OLS. Afternoon RMSE decreased from **2.862 to 2.476 percentage points (13.5%)**. OLS performed slightly better in the morning; Random Forest performed better in the other three time bands.

| Time band | OLS R² | RF R² | Spline R² | OLS RMSE | RF RMSE | Spline RMSE |
|---|---:|---:|---:|---:|---:|---:|
| Dawn (00–05) | 0.1235 | 0.2776 | 0.2010 | 1.0871 | 0.9869 | 1.0379 |
| Morning (06–11) | 0.3631 | 0.3445 | 0.3472 | 1.9634 | 1.9920 | 1.9878 |
| Afternoon (12–17) | 0.1351 | 0.3526 | 0.2924 | 2.8622 | 2.4764 | 2.5890 |
| Evening (18–23) | 0.3694 | 0.4681 | 0.4196 | 2.6833 | 2.4645 | 2.5743 |
| Mean | 0.2478 | 0.3607 | 0.3150 | 2.1490 | 1.9800 | 2.0473 |

R² and RMSE are calculated from out-of-fold predictions. RMSE is measured in percentage points; the mean is an unweighted average across the four time bands. Values are from the final notebook's stored execution results.

## Data and feature engineering

The team used SKT foot-traffic indicators and Shinhan Card transaction data provided through BIGCONTEST, Korea Meteorological Administration weather observations, SGIS geographic information, and commercial store information.

| Input | Size | Purpose |
|---|---:|---|
| `Pivot_B_ready.csv` | 1,782 × 45 | Monthly grid-level features and activity indicators |
| `Pivot_B_summary.csv` | 192 × 74 | Region, month, feature and criterion-status summaries |
| `weather_monthly.csv` | 12 × 17 | Monthly weather indicators and coverage |
| Grid-level model dataset | 297 × 17 | Identifiers, store count, predictors and targets |

- 297 grids: 133 in Gangnam-gu and 164 in Chuncheon-si; six monthly observations per grid.
- Eight binary commercial-feature flags: education, legal/accounting, consulting/advertising, clinics, fashion retail, food/beverage, lodging and beauty services. A grid may satisfy multiple criteria or none.
- Two additional predictors: region (`is_chuncheon`) and `log_store_count = log1p(store_count)`.
- Four continuous targets: monthly activity shares for dawn, morning, afternoon and evening, averaged equally across six months.

Monthly activity share = 100 × sum of hourly foot-traffic indicators in the band / sum of all 24 hourly indicators.

Validated file hashes, schemas, unique grid-month keys, observation coverage, nonnegative hourly indicators, positive denominators and shares summing to 100%. No missing or non-finite values were present in the final model inputs. Incomplete weather observations were retained as missing rather than imputed; weather variables were not included in the Pivot B models.

## Modeling and validation

| Method | Implementation |
|---|---|
| Multiple Linear Regression | Four OLS models with intercept and HC3 robust standard errors for coefficient inference |
| Hierarchical Regression | Region → log store count → eight commercial-feature flags; HC3 joint F-tests with Holm correction |
| Interaction Regression | Region × commercial-feature interactions; compared adjusted R², AIC, BIC and joint tests |
| Random Forest | Multi-output regression; 300 trees, minimum leaf size 5, all features considered at each split, bootstrap sampling, squared-error criterion |
| Spline Regression | Cubic B-spline transformation of log store count; five quantile knots, fitted within each training fold; other predictors passed through unchanged |

The final evaluation used region-stratified 5-fold cross-validation repeated with seeds 42–46. All three predictive models used identical splits. Each repetition generated out-of-fold predictions for all 297 grids, calculated metrics by time band and averaged the results across five repetitions. Random Forest seeds were set to `42 + k` for split index `k` (0–24).

## Findings

- All 32 region–feature–criterion groups had their largest six-month average share in the afternoon (39.6–43.2%).
- Education and beauty-service flags were associated with evening shares higher by 1.97 and 2.73 percentage points, respectively, conditional on the other predictors. Maximum VIF was 1.739.
- Adding the eight commercial-feature flags to region and store count increased in-sample evening R² by 0.1956. The RF Basic vs Full comparison also showed additional predictive information in every time band.
- The regional interaction model increased complexity and worsened AIC/BIC across all four bands; the simpler OLS specification was retained for interpretation.

## Notebook and reproduction

The main analysis is `notebooks/JW/pivot/Pivot_B.ipynb`. Earlier weather and sales EDA notebooks are located under `notebooks/JW/EDA/` in the original team project.

| Cells | Analysis |
|---|---|
| 0–1 | Environment setup, data integrity and input validation |
| 2–6 | Group comparisons, monthly changes, weather context, hourly profiles and paired changes |
| 7 | OLS, predictor correlations, VIF and coefficient inference |
| 8–9 | Hierarchical and regional interaction models |
| 10–11 | Random Forest, Spline Regression, cross-validation and reference-metric checks |

### Environment

Python, Jupyter, pandas, NumPy, Matplotlib, statsmodels and scikit-learn.

Recorded final execution versions: scikit-learn `1.9.0`, NumPy `2.4.4`, pandas `3.0.3`. Exact versions of the remaining dependencies were not recorded in the final model output.

```bash
python -m pip install jupyter pandas numpy matplotlib statsmodels scikit-learn
```

### Run

1. Obtain authorized access to the original team input files. Cell 0 expects the following input layout:

   ```text
   data/master/pivot/
     Pivot_B_ready.csv
     Pivot_B_summary.csv
     data_dictionary.csv
   reports/spatial_pivot/shared/analysis_ready_v1_slim/
     weather_monthly.csv
     manifest.csv
     README.md
   ```

2. Set `ROOT` in Cell 0 to the local project directory. Keep the data dictionary and manifest consistent with the input files.
3. Open `Pivot_B.ipynb` in Jupyter or VS Code, select the Python environment, and run Cells 0–11 in order.
4. Review the cross-validation results in Cells 10–11. The final server run matched all 20 reference values (12 R² and 8 RMSE values) to four decimal places after restoring the additional modeling cells and cross-validation configuration.

The notebook depends on the original team data and support files. It is not a self-contained public-data pipeline. Access and redistribution rights must be confirmed before publishing data or shared team code.

## Limitations

The models estimate six-month average activity shares for held-out grids within the two study regions. They do not forecast future foot-traffic levels or climate-related economic losses. The targets sum to 100%, nearby grids may be dependent, and several commercial-feature groups are small. No independent test set, spatial block validation or systematic hyperparameter search was performed. The cross-validation configuration was reconstructed against earlier results, so numerical reproduction does not constitute independent model validation.

Future work should incorporate longer daily time series, weather, sales and accessibility features, with temporal and spatial validation before making risk predictions.
