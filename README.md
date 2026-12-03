# Python Data Visualization & API Analytics Suite

A collection of Python data pipelines and interactive visualizations built with **Matplotlib**, **Plotly**, and **REST APIs**. This repository demonstrates automated data ingestion from live web APIs and public geospatial/climate datasets (USGS, NOAA), paired with unit testing via **Pytest**.

## Sample Visualizations

![Global Earthquake Activity Map](images/eq_map.png)
![Most-Starred Python Projects on GitHub](images/github_api_chart.png)

## Tech Stack
* **Languages & Libraries:** Python, Matplotlib, Plotly, Requests
* **Data Formats:** CSV, GeoJSON, JSON (REST APIs)
* **Testing:** Pytest

## Project Structure

### Live Web APIs
* **`api/`** — Automated data ingestion and visualization from the GitHub and Hacker News REST APIs, including error handling and Pytest test coverage.

### Geospatial & Climate Data
* **`eq_data/`** — Global earthquake activity mapped from USGS GeoJSON datasets using Plotly.
* **`world_fires/`** — Global wildfire activity and brightness mapped via Plotly scatter geo charts.
* **`weather_data_alaska/`** — High/low temperature trend analysis from Sitka, AK NOAA CSV datasets.
* **`weather_data_california/`** — Precipitation and climate pattern visualization from Death Valley, CA NOAA datasets.

### Statistical Plots & Simulations
* **`dice_plotly/`** — Probability distribution simulations for multi-sided dice (D6, D10) rendered in Plotly.
* **`random_walk_pyplot/`** — 2D stochastic random walk visualizations built with Matplotlib.
* **`prcp_pyplot/`** — Precipitation data plotting with Matplotlib.
* **`squares_pyplot/`** — Mathematical progression plotting fundamentals.

## Installation and Setup
To run this project locally, install the required packages:

```bash
pip install -r requirements.txt
```