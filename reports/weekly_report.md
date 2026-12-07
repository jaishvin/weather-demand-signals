# Weekly weather demand signals
_Generated automatically on 07 Dec 2026, 17:14 IST by GitHub Actions. Data: [Open-Meteo](https://open-meteo.com/)._

## Summary: next 14 days
| City | Heat days | Heavy rain days | Cold snap days | First flag | Watch-list |
|---|---|---|---|---|---|
| Mumbai | 1 | 0 | 0 | 19 Dec | Summer cottons, linen, sunglasses, sunscreen |
| Delhi | 0 | 0 | 0 | — | No unusual weather |
| Bengaluru | 12 | 0 | 1 | 08 Dec | Summer cottons, linen, sunglasses, sunscreen; Jackets, sweatshirts, thermals |
| Hyderabad | 10 | 0 | 0 | 08 Dec | Summer cottons, linen, sunglasses, sunscreen |
| Chennai | 6 | 0 | 6 | 08 Dec | Summer cottons, linen, sunglasses, sunscreen; Jackets, sweatshirts, thermals |
| Kolkata | 2 | 0 | 0 | 12 Dec | Summer cottons, linen, sunglasses, sunscreen |

Watch-list categories are an illustrative mapping for demand planners. Validate against sales data before acting.

![Forecast vs normal](forecast_vs_normal.png)

## Flagged days
| Date | City | Signal | Forecast | Normal | z-score | Unit |
|---|---|---|---|---|---|---|
| Tue 08 Dec | Bengaluru | Heat | 29.8 | 26.0 | 2.1 | °C max |
| Tue 08 Dec | Chennai | Cold snap | 22.0 | 23.6 | -1.7 | °C min |
| Tue 08 Dec | Hyderabad | Heat | 30.4 | 28.4 | 1.8 | °C max |
| Wed 09 Dec | Bengaluru | Heat | 29.0 | 26.1 | 1.6 | °C max |
| Wed 09 Dec | Hyderabad | Heat | 30.6 | 28.3 | 2.0 | °C max |
| Thu 10 Dec | Bengaluru | Cold snap | 14.5 | 17.5 | -1.9 | °C min |
| Thu 10 Dec | Bengaluru | Heat | 29.6 | 26.1 | 2.0 | °C max |
| Thu 10 Dec | Hyderabad | Heat | 30.5 | 28.2 | 1.9 | °C max |
| Fri 11 Dec | Bengaluru | Heat | 29.4 | 26.1 | 1.9 | °C max |
| Fri 11 Dec | Chennai | Cold snap | 21.6 | 23.5 | -1.9 | °C min |
| Fri 11 Dec | Hyderabad | Heat | 31.1 | 28.2 | 2.6 | °C max |
| Sat 12 Dec | Bengaluru | Heat | 30.4 | 26.1 | 2.5 | °C max |
| Sat 12 Dec | Chennai | Cold snap | 21.1 | 23.5 | -2.3 | °C min |
| Sat 12 Dec | Hyderabad | Heat | 31.6 | 28.1 | 3.2 | °C max |
| Sat 12 Dec | Kolkata | Heat | 28.2 | 25.8 | 1.6 | °C max |
| Sun 13 Dec | Bengaluru | Heat | 30.9 | 26.1 | 2.8 | °C max |
| Sun 13 Dec | Chennai | Cold snap | 21.6 | 23.4 | -1.6 | °C min |
| Sun 13 Dec | Hyderabad | Heat | 32.2 | 28.0 | 4.0 | °C max |
| Sun 13 Dec | Kolkata | Heat | 28.6 | 25.8 | 1.9 | °C max |
| Mon 14 Dec | Bengaluru | Heat | 32.6 | 26.1 | 3.7 | °C max |
| Mon 14 Dec | Chennai | Cold snap | 21.0 | 23.3 | -2.1 | °C min |
| Mon 14 Dec | Chennai | Heat | 30.6 | 28.0 | 2.8 | °C max |
| Mon 14 Dec | Hyderabad | Heat | 31.7 | 28.0 | 3.7 | °C max |
| Tue 15 Dec | Bengaluru | Heat | 31.8 | 26.0 | 3.2 | °C max |
| Tue 15 Dec | Chennai | Cold snap | 21.0 | 23.2 | -1.9 | °C min |
| Tue 15 Dec | Chennai | Heat | 29.6 | 28.0 | 1.8 | °C max |
| Tue 15 Dec | Hyderabad | Heat | 31.5 | 27.9 | 3.6 | °C max |
| Wed 16 Dec | Bengaluru | Heat | 30.6 | 26.0 | 2.6 | °C max |
| Wed 16 Dec | Chennai | Heat | 29.4 | 28.0 | 1.7 | °C max |
| Wed 16 Dec | Hyderabad | Heat | 30.9 | 27.9 | 3.0 | °C max |
| Thu 17 Dec | Bengaluru | Heat | 29.9 | 26.1 | 2.2 | °C max |
| Thu 17 Dec | Chennai | Heat | 30.0 | 28.0 | 2.7 | °C max |
| Thu 17 Dec | Hyderabad | Heat | 31.0 | 27.9 | 3.1 | °C max |
| Fri 18 Dec | Bengaluru | Heat | 29.5 | 26.2 | 2.3 | °C max |
| Fri 18 Dec | Chennai | Heat | 29.6 | 27.9 | 2.4 | °C max |
| Sat 19 Dec | Chennai | Heat | 29.5 | 27.9 | 2.4 | °C max |
| Sat 19 Dec | Mumbai | Heat | 34.3 | 31.0 | 1.6 | °C max |
| Mon 21 Dec | Bengaluru | Heat | 29.0 | 26.5 | 2.1 | °C max |

## Forecast accuracy check
Past forecasts stored by this pipeline, compared with the actual weather (MAE = mean absolute error).

| lead_time | n_forecasts | mae_tmax_c | bias_tmax_c | mae_precip_mm |
|---|---|---|---|---|
| 1-3 days | 102 | 0.79 | -0.11 | 1.76 |
| 4-7 days | 120 | 1.07 | -0.20 | 2.01 |
| 8-14 days | 180 | 1.43 | -0.19 | 3.23 |

## Data coverage
| city | days_stored | first_date | last_date |
|---|---|---|---|
| Bengaluru | 1861 | 2021-10-29 | 2026-12-02 |
| Chennai | 1861 | 2021-10-29 | 2026-12-02 |
| Delhi | 1861 | 2021-10-29 | 2026-12-02 |
| Hyderabad | 1861 | 2021-10-29 | 2026-12-02 |
| Kolkata | 1861 | 2021-10-29 | 2026-12-02 |
| Mumbai | 1861 | 2021-10-29 | 2026-12-02 |
