# Bike Demand Forecasting

Forecasting **hourly bike rental demand** for Capital Bikeshare (Washington, D.C., 2011-2012) from calendar and weather data. The project covers the full ML workflow in one notebook: exploratory analysis, data cleaning, a leakage-free time-based validation scheme, comparison of four model families, hyperparameter tuning and a final evaluation on a held-out period.

**Final model:** HistGradientBoosting with demand-level features. Test $R^2$ = **0.891**, MAE = **42.1** rentals/hour (about 19% of mean demand).

![Predicted vs actual demand on the validation period](images/validation_predictions.png)

## Results

Test period: October-December 2012, never seen during model selection.

| Model | Test $R^2$ | RMSE | MAE |
|---|---|---|---|
| Naive baseline (mean by hour x working day) | 0.648 | 119.6 | 80.0 |
| HistGradientBoosting | 0.844 | 79.6 | 55.0 |
| **HistGradientBoosting + demand-level features** | **0.891** | **66.4** | **42.1** |

Model comparison with cross-validation on the training period:

| Model | CV $R^2$ | Validation $R^2$ | Train - val gap |
|---|---|---|---|
| Ridge | 0.373 | 0.387 | 0.117 (underfits) |
| Random Forest | 0.765 | 0.913 | 0.079 (overfits) |
| MLP (log target) | 0.798 | 0.809 | 0.118 (overfits) |
| HistGradientBoosting | 0.804 | 0.934 | 0.025 |
| HistGradientBoosting + level features | 0.886 | 0.932 | 0.035 |

## Key findings

- **Demand depends on the type of day.** Working days have two commute peaks (8:00 and 17:00-18:00), while weekends have one midday plateau. The effect of the hour depends on the day type, so linear models underfit and tree ensembles win.

  ![Hourly demand on working vs non-working days](images/daily_pattern.png)

- **The system grew by 63% in a year.** Calendar and weather features cannot describe that growth, so cross-validation was unstable ($R^2$ from 0.42 to 0.95 between months). Two features with the mean demand of the previous 7 and 28 days fixed it: CV std fell from 0.181 to 0.050 and test $R^2$ rose from 0.844 to 0.891.
- **Data quality issues were found and handled.** A day of zero humidity readings (sensor failure), an impossible "feels like" temperature, 165 missing hours, and target leakage in the `casual`/`registered` columns.
- **Hurricane Sandy** (2012-10-29/30) is the largest error in the test set: no calendar or weather feature can describe a city shutdown.

## Approach

1. **EDA:** target distribution, daily and seasonal patterns, weather effects, correlations, anomaly detection.
2. **Preprocessing:** cleaning, removing leaking and redundant features, cyclical (sin/cos) encoding of hour, month and weekday, scaling fitted on the training data only.
3. **Validation:** chronological split into train (2011-01 to 2012-06), validation (2012-07 to 2012-09) and test (2012-10 to 2012-12), plus month-ahead cross-validation within the training period. A random split would leak neighbouring, almost identical hours into the test set.
4. **Modeling:** a naive baseline, Ridge, Random Forest, HistGradientBoosting and an MLP, then a grid search over 48 HistGradientBoosting settings, with an explicit rule against overfitting (train - validation $R^2 \le 0.05$).
5. **Evaluation:** learning curve, residual analysis, final test score and permutation feature importance.

## How to run

Requires Python 3.14 (3.12+ should work) and an internet connection: the dataset ([UCI Bike Sharing](https://doi.org/10.24432/C5W894), Fanaee-T, 2013, CC BY 4.0) is downloaded by `ucimlrepo` on the first run.

### macOS / Linux

```bash
git clone https://github.com/Arsenicum333/BikeDemandForecasting.git
cd BikeDemandForecasting
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
jupyter lab bike_demand_forecasting.ipynb
```

### Windows (PowerShell)

```powershell
git clone https://github.com/Arsenicum333/BikeDemandForecasting.git
cd BikeDemandForecasting
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install -r requirements.txt
jupyter lab bike_demand_forecasting.ipynb
```

> If PowerShell blocks the activation script, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, or use `.venv\Scripts\activate.bat` in `cmd`.

Then run all cells. A full run takes about 9 minutes, mostly for the grid search. All random seeds are fixed, so the results are reproducible. The notebook is saved with its outputs, so you can also just read it on GitHub.
