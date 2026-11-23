# Weekly weather demand signals
_Generated automatically on 23 Nov 2026, 16:24 IST by GitHub Actions. Data: [Open-Meteo](https://open-meteo.com/)._

## Summary: next 14 days
| City | Heat days | Heavy rain days | Cold snap days | First flag | Watch-list |
|---|---|---|---|---|---|
| Mumbai | 0 | 0 | 0 | — | No unusual weather |
| Delhi | 0 | 0 | 0 | — | No unusual weather |
| Bengaluru | 2 | 0 | 4 | 30 Nov | Summer cottons, linen, sunglasses, sunscreen; Jackets, sweatshirts, thermals |
| Hyderabad | 3 | 0 | 0 | 24 Nov | Summer cottons, linen, sunglasses, sunscreen |
| Chennai | 0 | 0 | 5 | 30 Nov | Jackets, sweatshirts, thermals |
| Kolkata | 0 | 0 | 0 | — | No unusual weather |

Watch-list categories are an illustrative mapping for demand planners. Validate against sales data before acting.

![Forecast vs normal](forecast_vs_normal.png)

## Flagged days
| Date | City | Signal | Forecast | Normal | z-score | Unit |
|---|---|---|---|---|---|---|
| Tue 24 Nov | Hyderabad | Heat | 31.5 | 28.8 | 2.3 | °C max |
| Mon 30 Nov | Bengaluru | Cold snap | 15.1 | 18.3 | -3.0 | °C min |
| Mon 30 Nov | Chennai | Cold snap | 22.1 | 23.7 | -2.0 | °C min |
| Tue 01 Dec | Bengaluru | Cold snap | 14.9 | 18.3 | -3.0 | °C min |
| Tue 01 Dec | Chennai | Cold snap | 21.8 | 23.7 | -2.2 | °C min |
| Wed 02 Dec | Bengaluru | Cold snap | 15.8 | 18.2 | -2.0 | °C min |
| Fri 04 Dec | Chennai | Cold snap | 21.0 | 23.7 | -2.9 | °C min |
| Sat 05 Dec | Bengaluru | Cold snap | 16.0 | 18.1 | -1.5 | °C min |
| Sat 05 Dec | Chennai | Cold snap | 20.5 | 23.6 | -3.5 | °C min |
| Sun 06 Dec | Bengaluru | Heat | 29.0 | 26.0 | 1.5 | °C max |
| Sun 06 Dec | Chennai | Cold snap | 21.5 | 23.5 | -2.1 | °C min |
| Sun 06 Dec | Hyderabad | Heat | 30.6 | 28.4 | 2.0 | °C max |
| Mon 07 Dec | Bengaluru | Heat | 29.1 | 26.0 | 1.7 | °C max |
| Mon 07 Dec | Hyderabad | Heat | 31.1 | 28.4 | 2.5 | °C max |

## Forecast accuracy check
Past forecasts stored by this pipeline, compared with the actual weather (MAE = mean absolute error).

| lead_time | n_forecasts | mae_tmax_c | bias_tmax_c | mae_precip_mm |
|---|---|---|---|---|
| 1-3 days | 66 | 0.77 | -0.11 | 1.61 |
| 4-7 days | 72 | 1.07 | -0.05 | 2.04 |
| 8-14 days | 96 | 1.33 | -0.12 | 2.89 |

## Data coverage
| city | days_stored | first_date | last_date |
|---|---|---|---|
| Bengaluru | 1847 | 2021-10-29 | 2026-11-18 |
| Chennai | 1847 | 2021-10-29 | 2026-11-18 |
| Delhi | 1847 | 2021-10-29 | 2026-11-18 |
| Hyderabad | 1847 | 2021-10-29 | 2026-11-18 |
| Kolkata | 1847 | 2021-10-29 | 2026-11-18 |
| Mumbai | 1847 | 2021-10-29 | 2026-11-18 |
