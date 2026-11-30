# Weekly weather demand signals
_Generated automatically on 30 Nov 2026, 17:20 IST by GitHub Actions. Data: [Open-Meteo](https://open-meteo.com/)._

## Summary: next 14 days
| City | Heat days | Heavy rain days | Cold snap days | First flag | Watch-list |
|---|---|---|---|---|---|
| Mumbai | 1 | 0 | 0 | 08 Dec | Summer cottons, linen, sunglasses, sunscreen |
| Delhi | 0 | 0 | 0 | — | No unusual weather |
| Bengaluru | 8 | 0 | 5 | 01 Dec | Summer cottons, linen, sunglasses, sunscreen; Jackets, sweatshirts, thermals |
| Hyderabad | 10 | 0 | 1 | 01 Dec | Summer cottons, linen, sunglasses, sunscreen; Jackets, sweatshirts, thermals |
| Chennai | 1 | 0 | 7 | 07 Dec | Summer cottons, linen, sunglasses, sunscreen; Jackets, sweatshirts, thermals |
| Kolkata | 0 | 0 | 0 | — | No unusual weather |

Watch-list categories are an illustrative mapping for demand planners. Validate against sales data before acting.

![Forecast vs normal](forecast_vs_normal.png)

## Flagged days
| Date | City | Signal | Forecast | Normal | z-score | Unit |
|---|---|---|---|---|---|---|
| Tue 01 Dec | Bengaluru | Cold snap | 16.2 | 18.3 | -1.8 | °C min |
| Tue 01 Dec | Hyderabad | Cold snap | 16.5 | 19.0 | -1.5 | °C min |
| Sat 05 Dec | Hyderabad | Heat | 30.4 | 28.5 | 1.7 | °C max |
| Sun 06 Dec | Bengaluru | Heat | 29.1 | 26.0 | 1.6 | °C max |
| Sun 06 Dec | Hyderabad | Heat | 31.0 | 28.4 | 2.3 | °C max |
| Mon 07 Dec | Bengaluru | Heat | 30.9 | 26.0 | 2.6 | °C max |
| Mon 07 Dec | Chennai | Cold snap | 21.9 | 23.6 | -1.8 | °C min |
| Mon 07 Dec | Hyderabad | Heat | 31.2 | 28.4 | 2.6 | °C max |
| Tue 08 Dec | Bengaluru | Cold snap | 15.4 | 17.8 | -1.6 | °C min |
| Tue 08 Dec | Bengaluru | Heat | 29.2 | 26.0 | 1.7 | °C max |
| Tue 08 Dec | Chennai | Cold snap | 21.6 | 23.6 | -2.1 | °C min |
| Tue 08 Dec | Hyderabad | Heat | 31.0 | 28.4 | 2.4 | °C max |
| Tue 08 Dec | Mumbai | Heat | 35.2 | 31.6 | 1.8 | °C max |
| Wed 09 Dec | Bengaluru | Cold snap | 15.2 | 17.7 | -1.6 | °C min |
| Wed 09 Dec | Bengaluru | Heat | 29.7 | 26.1 | 2.0 | °C max |
| Wed 09 Dec | Chennai | Cold snap | 21.5 | 23.6 | -2.1 | °C min |
| Wed 09 Dec | Hyderabad | Heat | 31.4 | 28.3 | 2.7 | °C max |
| Thu 10 Dec | Bengaluru | Cold snap | 14.6 | 17.5 | -1.8 | °C min |
| Thu 10 Dec | Bengaluru | Heat | 30.0 | 26.1 | 2.2 | °C max |
| Thu 10 Dec | Chennai | Cold snap | 20.8 | 23.6 | -2.7 | °C min |
| Thu 10 Dec | Hyderabad | Heat | 31.9 | 28.2 | 3.1 | °C max |
| Fri 11 Dec | Bengaluru | Cold snap | 14.3 | 17.3 | -1.9 | °C min |
| Fri 11 Dec | Bengaluru | Heat | 29.8 | 26.1 | 2.1 | °C max |
| Fri 11 Dec | Chennai | Cold snap | 20.6 | 23.5 | -2.8 | °C min |
| Fri 11 Dec | Hyderabad | Heat | 31.7 | 28.2 | 3.1 | °C max |
| Sat 12 Dec | Bengaluru | Heat | 28.9 | 26.1 | 1.6 | °C max |
| Sat 12 Dec | Chennai | Cold snap | 20.2 | 23.5 | -3.1 | °C min |
| Sat 12 Dec | Hyderabad | Heat | 31.1 | 28.1 | 2.8 | °C max |
| Sun 13 Dec | Bengaluru | Heat | 28.7 | 26.1 | 1.5 | °C max |
| Sun 13 Dec | Chennai | Cold snap | 21.1 | 23.4 | -2.1 | °C min |
| Sun 13 Dec | Hyderabad | Heat | 30.8 | 28.0 | 2.7 | °C max |
| Mon 14 Dec | Chennai | Heat | 29.4 | 28.0 | 1.5 | °C max |
| Mon 14 Dec | Hyderabad | Heat | 29.5 | 28.0 | 1.5 | °C max |

## Forecast accuracy check
Past forecasts stored by this pipeline, compared with the actual weather (MAE = mean absolute error).

| lead_time | n_forecasts | mae_tmax_c | bias_tmax_c | mae_precip_mm |
|---|---|---|---|---|
| 1-3 days | 84 | 0.79 | -0.10 | 1.97 |
| 4-7 days | 96 | 1.07 | -0.15 | 2.35 |
| 8-14 days | 138 | 1.53 | -0.24 | 4.02 |

## Data coverage
| city | days_stored | first_date | last_date |
|---|---|---|---|
| Bengaluru | 1854 | 2021-10-29 | 2026-11-25 |
| Chennai | 1854 | 2021-10-29 | 2026-11-25 |
| Delhi | 1854 | 2021-10-29 | 2026-11-25 |
| Hyderabad | 1854 | 2021-10-29 | 2026-11-25 |
| Kolkata | 1854 | 2021-10-29 | 2026-11-25 |
| Mumbai | 1854 | 2021-10-29 | 2026-11-25 |
