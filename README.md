# Forecasting Daily Skier Demand at Alta Ski Area

IS 4487 Final Project – University of Utah, Fall 2026

**Team:** Ilia Titov, Matthew Gutierrez, Andrew Buck, Isaac Marrs

🎥 **Video presentation:** https://www.youtube.com/watch?v=A83cR10yPvs

We forecast how many vehicles drive up Little Cottonwood Canyon (SR-210) each ski day. That number is a public stand-in for daily demand at Alta Ski Area. The forecast uses snow, weather and calendar features. We compare Linear Regression (with Lasso), Random Forest and Gradient Boosting, trained on the 2010-11 to 2022-23 seasons and tested on 2023-24 to 2025-26.

## Repository contents

| File / folder | What it is |
|---|---|
| `Alta_Ski_Area_Demand_Forecast.ipynb` | Main notebook. It contains every CRISP-DM step, from business problem to recommendations |
| `data/noaa_alta_daily_weather_2010_2026.csv` | NOAA GHCN-Daily weather, station USC00420072 (Alta, UT) |
| `data/udot_sr210_station317_hourly_2010_2026.csv` | UDOT continuous count station 317 (SR-210, MP 4.1), hourly volumes by lane |
| `charts/` | The 6 final charts used in the presentation |

## How to run
1. **Colab:** open the notebook from GitHub in Colab. It loads the data straight from this repository.
2. **Locally:** run the notebook from the repository folder. It reads from `data/` automatically.

Libraries: pandas, numpy, matplotlib, seaborn, scikit-learn. All of them come preinstalled in Colab.

## Data sources
- NOAA National Centers for Environmental Information, GHCN-Daily, station USC00420072 – https://www.ncei.noaa.gov/cdo-web/datasets/GHCND/stations/GHCND:USC00420072/detail
- Utah Department of Transportation, Traffic Statistics, CCS Hourly Volumes – https://connect.udot.utah.gov/business/traffic-data/traffic-statistics/
