# Data warehouse status

Generated 2026-12-02 01:20 UTC from `hf://buckets/groli/weather-warehouse`.

| Layer | Table | Files | Size (MB) | First day | Last day |
|---|---|---|---|---|---|
| bronze | source=aemet_observations | 743 | 383.6 | 2026-10-18 | 2026-12-01 |
| bronze | source=open_meteo_forecast | 747 | 39.6 | 2026-10-18 | 2026-12-01 |
| gold | daily_summary | 45 | 0.2 | 2026-10-18 | 2026-12-01 |
| gold | forecast_vs_observed | 45 | 14.4 | 2026-10-18 | 2026-12-01 |
| gold | latest_forecast | 1 | 0.0 | - | - |
| gold | location_station | 1 | 0.0 | - | - |
| gold | training_features | 45 | 1.8 | 2026-10-18 | 2026-12-01 |
| silver | forecasts_hourly | 45 | 21.9 | 2026-10-18 | 2026-12-01 |
| silver | observations_hourly | 46 | 5.4 | 2026-10-17 | 2026-12-01 |
| silver | stations | 1 | 0.0 | - | - |

