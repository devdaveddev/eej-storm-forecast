# EEJ Storm Forecast: Indian-sector equatorial electrojet with a storm correction

A machine-learning model of the equatorial electrojet (EEJ) over India. It predicts the observed EEJ strength from forecast-type inputs only (date, time, F10.7, solar wind and SYM-H), and it is scored on whole held-out weeks so the numbers are not inflated by neighbouring minutes in the training set.

## What is in this repo

- `eej_forecast_inputs_xgb_rf_17.ipynb`: the full pipeline, from loading and QC to the final model, the storm benchmark, comparison with published models and physics checks.

## Method

- **Target:** observed EEJ, the difference between the Tirunelveli and Alibag magnetometer signals, at one-minute resolution for 2001 to 2021.
- **Two stages:** a quiet-time ML baseline (day of year and UT as sin/cos, daily and 27-day F10.7, and the lunar phase) plus a delta model that learns the correction from solar-wind and geomagnetic drivers: interplanetary electric field (IEF), SYM-H and dynamic pressure (Pdyn), with their recent history.
- **Models:** XGBoost and Random Forest, with separate day and night models and a shrink factor chosen on validation. An LSTM is tried for storm specialists.
- **Split:** blocks of whole weeks with a time buffer, the same test rows for every run, and block-bootstrap confidence intervals.
- **Checks:** null runs for the sudden stratospheric warming (SSW) by lunar input, forecast skill against lead time, a 27-day recurrence test, three published test protocols, and a physics view (prompt penetration, disturbance dynamo, lunar tide, SSW 2009).
- **Fixes found along the way:** the IEEJM physics model runs one hour early, and a random-minute split had inflated R2 to 0.85. Held-out weeks give 0.62.

## Results (held-out weeks, 2001 to 2021)

| Model | R2 |
| --- | --- |
| IEEJM (physics model) | 0.574 |
| ML baseline | 0.605 |
| ML baseline + driver correction (final) | 0.619 |

The drivers matter in storms: they remove 3.6% of the squared error overall, 13.4% in storms and 24% when SYM-H is below -100 nT. Known limits: day-to-day strength (R2 0.30) and the storm rebound are not captured well.

## Stack

Python, XGBoost, scikit-learn (Random Forest), PyTorch (LSTM storm specialists), NumPy, PyArrow, joblib, Matplotlib.

## How to run

1. Install: `pip install numpy pyarrow joblib matplotlib scikit-learn xgboost torch`.
2. Get the data (not included): yearly EEJ files with the Tirunelveli and Alibag magnetometer columns, and OMNI solar-wind files, 2001 to 2021.
3. Edit the paths in the first cells, then run the notebook top to bottom. Cells 25 and 26 need the IEEJM time fix from cell 24b first.

## Notes

- Data and saved models are not in this repo.
- The notebook stores its outputs, so you can read the results without re-running it.
- Author: Devansh Misra, summer research at the Indian Institute of Geomagnetism.
