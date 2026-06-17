---
status: active
created: 2026-06-17
tags: [forecasting, time-series, ml]
---

# ARIMA price-forecasting model

## Goal (definition of done)
A reproducible notebook that fits an ARIMA model to the price series, validates it
on a held-out window, and reports error vs. a naive baseline — with a written
takeaway on whether ARIMA is good enough or I should try something else.

## Why now
The notebook already exists in this repo; it needs validation and a clear verdict
rather than just a fitted curve.

## Next action
Add a train/test split and compute MAPE against a last-value naive baseline.

## Milestones
- [x] Initial ARIMA fit (existing notebook)
- [ ] Hold-out validation + baseline comparison
- [ ] Residual diagnostics (stationarity, autocorrelation)
- [ ] Written takeaway: ship, iterate, or switch models

## Open questions / risks
- Is the series stationary enough for ARIMA, or is differencing hiding structure?
- Would a seasonal model (SARIMA) or a simple ML model beat it?

## Links
- Related idea(s): —
- Related hypothesis(es): —
- Code / docs: `../../Price_Forecasting_using_Time_Series_Model(ARIMA) (1).ipynb`

## Log
- 2026-06-17 — created as an example linking project-lab to the repo's existing work.
