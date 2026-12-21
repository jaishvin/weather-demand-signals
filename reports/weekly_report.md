# Weekly weather demand signals
_Generated automatically on 21 Dec 2026, 14:38 IST by GitHub Actions. Data: [Open-Meteo](https://open-meteo.com/)._

## Summary: next 14 days
| City | Heat days | Heavy rain days | Cold snap days | First flag | Watch-list |
|---|---|---|---|---|---|
| Mumbai | 3 | 0 | 0 | 29 Dec | Summer cottons, linen, sunglasses, sunscreen |
| Delhi | 4 | 0 | 0 | 25 Dec | Summer cottons, linen, sunglasses, sunscreen |
| Bengaluru | 5 | 0 | 0 | 22 Dec | Summer cottons, linen, sunglasses, sunscreen |
| Hyderabad | 0 | 0 | 0 | — | No unusual weather |
| Chennai | 7 | 0 | 0 | 23 Dec | Summer cottons, linen, sunglasses, sunscreen |
| Kolkata | 0 | 0 | 0 | — | No unusual weather |

Watch-list categories are an illustrative mapping for demand planners. Validate against sales data before acting.

![Forecast vs normal](forecast_vs_normal.png)

## Flagged days
| Date | City | Signal | Forecast | Normal | z-score | Unit |
|---|---|---|---|---|---|---|
| Tue 22 Dec | Bengaluru | Heat | 29.3 | 26.6 | 2.3 | °C max |
| Wed 23 Dec | Chennai | Heat | 29.0 | 28.1 | 1.6 | °C max |
| Thu 24 Dec | Chennai | Heat | 29.3 | 28.1 | 1.9 | °C max |
| Fri 25 Dec | Chennai | Heat | 30.1 | 28.1 | 3.1 | °C max |
| Fri 25 Dec | Delhi | Heat | 24.6 | 20.0 | 2.6 | °C max |
| Sat 26 Dec | Bengaluru | Heat | 29.4 | 26.8 | 2.3 | °C max |
| Sat 26 Dec | Chennai | Heat | 30.2 | 28.1 | 3.3 | °C max |
| Sat 26 Dec | Delhi | Heat | 24.3 | 19.8 | 2.4 | °C max |
| Sun 27 Dec | Chennai | Heat | 29.2 | 28.1 | 1.8 | °C max |
| Sun 27 Dec | Delhi | Heat | 22.5 | 19.6 | 1.5 | °C max |
| Mon 28 Dec | Chennai | Heat | 30.2 | 28.1 | 3.5 | °C max |
| Tue 29 Dec | Mumbai | Heat | 33.8 | 30.3 | 1.9 | °C max |
| Wed 30 Dec | Mumbai | Heat | 34.7 | 30.3 | 2.3 | °C max |
| Thu 31 Dec | Bengaluru | Heat | 28.4 | 26.9 | 1.8 | °C max |
| Fri 01 Jan | Mumbai | Heat | 33.2 | 30.4 | 1.5 | °C max |
| Sat 02 Jan | Bengaluru | Heat | 28.7 | 26.7 | 2.2 | °C max |
| Sun 03 Jan | Chennai | Heat | 30.2 | 28.0 | 3.2 | °C max |
| Mon 04 Jan | Bengaluru | Heat | 28.5 | 26.6 | 1.7 | °C max |
| Mon 04 Jan | Delhi | Heat | 20.6 | 17.9 | 1.6 | °C max |

## Forecast accuracy check
Past forecasts stored by this pipeline, compared with the actual weather (MAE = mean absolute error).

| lead_time | n_forecasts | mae_tmax_c | bias_tmax_c | mae_precip_mm |
|---|---|---|---|---|
| 1-3 days | 138 | 0.69 | -0.09 | 1.36 |
| 4-7 days | 168 | 0.97 | -0.11 | 1.51 |
| 8-14 days | 264 | 1.30 | -0.18 | 2.27 |

## Data coverage
| city | days_stored | first_date | last_date |
|---|---|---|---|
| Bengaluru | 1875 | 2021-10-29 | 2026-12-16 |
| Chennai | 1875 | 2021-10-29 | 2026-12-16 |
| Delhi | 1875 | 2021-10-29 | 2026-12-16 |
| Hyderabad | 1875 | 2021-10-29 | 2026-12-16 |
| Kolkata | 1875 | 2021-10-29 | 2026-12-16 |
| Mumbai | 1875 | 2021-10-29 | 2026-12-16 |
