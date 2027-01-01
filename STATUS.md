# Data warehouse status

Generated 2027-01-01 14:34 UTC from `hf://buckets/groli/weather-warehouse`.

| Layer | Table | Files | Size (MB) | First day | Last day |
|---|---|---|---|---|---|
| bronze | source=aemet_observations | 825 | 427.6 | 2026-10-18 | 2026-12-31 |
| bronze | source=open_meteo_forecast | 835 | 44.2 | 2026-10-18 | 2027-01-01 |
| gold | daily_summary | 75 | 0.3 | 2026-10-18 | 2026-12-31 |
| gold | forecast_vs_observed | 75 | 17.5 | 2026-10-18 | 2026-12-31 |
| gold | latest_forecast | 1 | 0.1 | - | - |
| gold | location_station | 1 | 0.0 | - | - |
| gold | training_features | 75 | 2.8 | 2026-10-18 | 2026-12-31 |
| silver | forecasts_hourly | 76 | 25.2 | 2026-10-18 | 2027-01-01 |
| silver | observations_hourly | 76 | 8.7 | 2026-10-17 | 2026-12-31 |
| silver | stations | 1 | 0.0 | - | - |

