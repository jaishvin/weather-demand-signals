# Weekly weather demand signals
_Generated automatically on 14 Dec 2026, 23:10 IST by GitHub Actions. Data: [Open-Meteo](https://open-meteo.com/)._

## Summary: next 14 days
| City | Heat days | Heavy rain days | Cold snap days | First flag | Watch-list |
|---|---|---|---|---|---|
| Mumbai | 1 | 0 | 0 | 28 Dec | Summer cottons, linen, sunglasses, sunscreen |
| Delhi | 0 | 0 | 1 | 28 Dec | Jackets, sweatshirts, thermals |
| Bengaluru | 9 | 0 | 0 | 15 Dec | Summer cottons, linen, sunglasses, sunscreen |
| Hyderabad | 6 | 0 | 0 | 15 Dec | Summer cottons, linen, sunglasses, sunscreen |
| Chennai | 12 | 0 | 0 | 15 Dec | Summer cottons, linen, sunglasses, sunscreen |
| Kolkata | 0 | 0 | 0 | — | No unusual weather |

Watch-list categories are an illustrative mapping for demand planners. Validate against sales data before acting.

![Forecast vs normal](forecast_vs_normal.png)

## Flagged days
| Date | City | Signal | Forecast | Normal | z-score | Unit |
|---|---|---|---|---|---|---|
| Tue 15 Dec | Bengaluru | Heat | 30.3 | 26.0 | 2.4 | °C max |
| Tue 15 Dec | Chennai | Heat | 30.7 | 28.0 | 3.0 | °C max |
| Tue 15 Dec | Hyderabad | Heat | 29.9 | 27.9 | 2.0 | °C max |
| Wed 16 Dec | Bengaluru | Heat | 29.5 | 26.0 | 1.9 | °C max |
| Wed 16 Dec | Chennai | Heat | 29.6 | 28.0 | 2.0 | °C max |
| Wed 16 Dec | Hyderabad | Heat | 29.6 | 27.9 | 1.7 | °C max |
| Thu 17 Dec | Bengaluru | Heat | 29.5 | 26.1 | 2.0 | °C max |
| Thu 17 Dec | Chennai | Heat | 30.1 | 28.0 | 2.8 | °C max |
| Thu 17 Dec | Hyderabad | Heat | 31.4 | 27.9 | 3.5 | °C max |
| Fri 18 Dec | Bengaluru | Heat | 29.6 | 26.2 | 2.3 | °C max |
| Fri 18 Dec | Chennai | Heat | 29.6 | 27.9 | 2.4 | °C max |
| Fri 18 Dec | Hyderabad | Heat | 31.4 | 28.0 | 3.3 | °C max |
| Sat 19 Dec | Bengaluru | Heat | 29.1 | 26.3 | 2.0 | °C max |
| Sat 19 Dec | Chennai | Heat | 29.4 | 27.9 | 2.3 | °C max |
| Sat 19 Dec | Hyderabad | Heat | 29.7 | 28.0 | 1.6 | °C max |
| Sun 20 Dec | Chennai | Heat | 29.0 | 28.0 | 1.6 | °C max |
| Mon 21 Dec | Chennai | Heat | 29.0 | 28.0 | 1.6 | °C max |
| Tue 22 Dec | Chennai | Heat | 29.3 | 28.0 | 2.1 | °C max |
| Tue 22 Dec | Hyderabad | Heat | 29.9 | 28.1 | 1.5 | °C max |
| Wed 23 Dec | Chennai | Heat | 29.2 | 28.1 | 1.9 | °C max |
| Thu 24 Dec | Bengaluru | Heat | 28.7 | 26.7 | 1.7 | °C max |
| Fri 25 Dec | Bengaluru | Heat | 28.6 | 26.8 | 1.6 | °C max |
| Sat 26 Dec | Bengaluru | Heat | 28.9 | 26.8 | 1.9 | °C max |
| Sat 26 Dec | Chennai | Heat | 29.8 | 28.1 | 2.7 | °C max |
| Sun 27 Dec | Bengaluru | Heat | 29.1 | 26.9 | 2.1 | °C max |
| Sun 27 Dec | Chennai | Heat | 29.5 | 28.1 | 2.3 | °C max |
| Mon 28 Dec | Chennai | Heat | 29.4 | 28.1 | 2.2 | °C max |
| Mon 28 Dec | Delhi | Cold snap | 5.4 | 8.7 | -1.6 | °C min |
| Mon 28 Dec | Mumbai | Heat | 33.6 | 30.3 | 1.7 | °C max |

## Forecast accuracy check
Past forecasts stored by this pipeline, compared with the actual weather (MAE = mean absolute error).

| lead_time | n_forecasts | mae_tmax_c | bias_tmax_c | mae_precip_mm |
|---|---|---|---|---|
| 1-3 days | 120 | 0.73 | -0.13 | 1.54 |
| 4-7 days | 144 | 1.01 | -0.14 | 1.68 |
| 8-14 days | 222 | 1.33 | -0.17 | 2.63 |

## Data coverage
| city | days_stored | first_date | last_date |
|---|---|---|---|
| Bengaluru | 1868 | 2021-10-29 | 2026-12-09 |
| Chennai | 1868 | 2021-10-29 | 2026-12-09 |
| Delhi | 1868 | 2021-10-29 | 2026-12-09 |
| Hyderabad | 1868 | 2021-10-29 | 2026-12-09 |
| Kolkata | 1868 | 2021-10-29 | 2026-12-09 |
| Mumbai | 1868 | 2021-10-29 | 2026-12-09 |
