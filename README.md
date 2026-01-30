# World Air Quality Index — Data Analysis Project

A data analysis project that explores global air quality patterns, merges air pollution data with country-level socioeconomic indicators, and uses clustering to investigate relationships between air quality and economic factors such as GDP.

---

## Overview

This project combines two datasets—**air quality measurements** from cities worldwide and **country-level statistics** (e.g., population, GDP, literacy) - to provide insights into air pollution across regions. The analysis supports researchers and policymakers in understanding how air quality varies by location and how it may relate to economic development.

---

## Background & Motivation

Air pollution affects human health and the environment. This project aims to:

- Make air quality data easy to access and interpret
- Compare air quality indices across cities and countries
- Explore links between air quality and country-level indicators (e.g., GDP)
- Support efforts to improve air quality and public health

---

## Key AQI Concepts

- **AQI (Air Quality Index)** — A standardized scale for communicating air pollution levels (often based on PM2.5, ozone, CO, SO2, NO2).
- **PM2.5** — Fine particles (≤2.5 µm) that can harm health when inhaled.
- **Ozone** — A gas formed by sunlight and other pollutants; high levels can affect the respiratory system.
- **CO (Carbon Monoxide)** — Colorless, odorless gas from incomplete combustion of fuels.
- **NO2 (Nitrogen Dioxide)** — Gas from vehicles and power plants; can irritate the respiratory system.
- **Categories** — Good → Moderate → Unhealthy for Sensitive Groups → Unhealthy → Very Unhealthy → Hazardous.

---

## Project Structure

| File / Folder | Description |
|---------------|-------------|
| `Air Quality.ipynb` | Main Jupyter notebook with full analysis (EDA, merging, clustering). |
| `AQI.csv` | Air quality data: country, city, AQI value/category, pollutant indices (CO, Ozone, NO2, PM2.5), and coordinates (lat/lng). |
| `countries of the world.csv` | Country-level data: region, population, area, GDP, literacy, climate, birthrate, etc. |
| `Merged_AQI_Countries.csv` | Merged dataset: country-level average AQI plus country statistics for clustering and comparison. |
| `Air Quality (final) - Jupyter Notebook.pdf` | PDF export of the final notebook. |

---

## Analysis Workflow

### Part 1 — Data Introduction
- Load and inspect the AQI dataset.
- Describe background, AQI terms, and data structure.

### Part 2 — Exploratory Data Analysis (EDA)
- **Frequency & distributions:** Top countries and cities by number of measurements; distributions of AQI value and categories.
- **Spatial view:** Scatter plots of AQI (and pollutant categories) by latitude/longitude.
- **Pollutant focus:** Distributions and geographic patterns for CO, Ozone, NO2, and PM2.5.
- **Relationships:** Scatter plots (e.g., AQI vs PM2.5, Ozone vs PM2.5).

### Part 3 — Merging & Clustering
- **Country-level AQI:** Average AQI per country (cities without a country label are excluded).
- **Merge:** Join with `countries of the world.csv` on country name to get GDP and other indicators.
- **Clustering:** K-Means on scaled features (e.g., AQI and GDP) to group countries.
- **Elbow method:** Choose number of clusters (e.g., 7) using SSE.
- **Interpretation:** Relate clusters to GDP and AQI (e.g., high-GDP countries often with lower pollution; some low-GDP countries also show lower pollution, suggesting varied drivers of air quality).

---

## Main Findings (from the notebook)

- **GDP and air quality:** Clustering suggests a negative correlation between GDP and air pollution in many cases - higher-GDP countries often have lower AQI (better air quality), while some lower-GDP countries also show relatively low pollution, possibly due to less industrialization.
- **Data quality note:** Country name mismatches between the two datasets can produce nulls after merging; a portion of the merged data was completed manually for consistency.

---

## Dependencies

- **Python 3**
- **pandas** — Data loading and manipulation
- **matplotlib** — Plotting
- **seaborn** — Statistical visualizations
- **numpy** — Numerical operations
- **scikit-learn** — K-Means clustering and scaling

Install with:

```bash
pip install pandas matplotlib seaborn numpy scikit-learn
```

---

## How to Run

1. Clone or download this repository.
2. Ensure all CSV files are in the same directory as the notebook (or adjust paths in the notebook).
3. Install the dependencies above.
4. Open `Air Quality.ipynb` in Jupyter Notebook or JupyterLab and run all cells.

---

## Source

- AQI-related inspiration and context: [healthpolicy-watch.news](https://healthpolicy-watch.news/)
