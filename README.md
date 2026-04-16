# 🔍 Analysis of Crime Data in Calgary

---

## 📌 Project Overview

This project performs a comprehensive analysis of **Crime and Disorder data** from the City of Calgary's Open Data Portal and builds a deep learning model to **forecast future crime levels**. The dataset spans **2018–2024**, containing monthly incident records across Calgary's communities.

The project combines **Exploratory Data Analysis (EDA)** with a **Long Short-Term Memory (LSTM) neural network** to uncover patterns and predict crime counts at a community and category level.

---

## 🎯 Objectives

- Explore and visualize crime trends across communities, categories, months, and years
- Identify the most and least crime-affected communities in Calgary
- Understand which crime types are most prevalent

---

## 📂 Dataset

| Column Name      | Description                                        |
|------------------|----------------------------------------------------|
| `Community Name` | Name of the Calgary community                     |
| `Category`       | Type of crime (e.g., Theft from Vehicle, Robbery) |
| `Crime Count`    | Number of incidents reported in that month        |
| `Year`           | Year the crime was recorded                       |
| `Month`          | Month the crime was recorded                      |

---

## 📊 Exploratory Data Analysis

### 🏘️ Community Analysis
- **Most crime-affected:** Beltline (11.4%), Forest Lawn (10.7%), Downtown Commercial Core (10.2%)
- **Safest communities:** 13M (22.7%), 02K (13.6%), 02B (13.6%)

### 🗂️ Crime Category Distribution
| Rank | Category                        | Share  |
|------|---------------------------------|--------|
| 1    | Theft from Vehicle              | 21.7%  |
| 2    | Theft of Vehicle                | 16.7%  |
| 3    | Break and Enter – Commercial    | 13.8%  |
| Last | Commercial or Street Robbery    | Lowest |

### 📅 Temporal Trends
- **Peak year:** 2019 (highest total incidents recorded)
- **2024 data** is partial (January–April only), resulting in lower counts
- Monthly patterns reveal seasonal fluctuations in crime activity
