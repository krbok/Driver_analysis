<div align="center">

# 🚗 Driver Analytics Dashboard

**A Streamlit and Plotly dashboard for ride-hailing supply and demand: trips, requests, active drivers and unmet demand, hour by hour.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)

</div>

## What it shows

- **Completed trips over time**
- **Supply against demand**: unique drivers online compared with ride requests
- **Requests by hour of day**, to find the peak hours
- **Eyeballs against zeroes**: how often people opened the app and saw no cars available

## The data

`dataset_1.csv` holds hourly records with these columns: date, hour, eyeballs (app opens), zeroes (opens with no car available), completed trips, requests and unique drivers.

## Getting started

```bash
git clone https://github.com/krbok/Driver_analysis.git
cd Driver_analysis
pip install -r requirements.txt
streamlit run dashboard.py
```

## Project structure

```
dashboard.py           the Streamlit app and charts
data_prep.py           loading and cleaning
dataset_1.csv          hourly supply and demand data
Final_IIT_BHU.ipynb    the analysis notebook behind the dashboard
```

## Author

**Kritik** · [GitHub](https://github.com/krbok) · [Portfolio](https://krbok.github.io)
