# COVID-19 Data Analysis Project

## Project Overview

This project analyzes global COVID-19 trends using the **Our World in Data** COVID-19 dataset. It includes data cleaning, exploratory data analysis (EDA), visualizations of cases, deaths, and vaccination progress, and optional geographic insights with choropleth maps.

---

## Dataset

**Source:** [Our World in Data COVID-19 Dataset](https://github.com/owid/covid-19-data)  
**File:** `owid-covid-data.csv`  
The dataset contains daily COVID-19 statistics for countries worldwide, including:

- `date` – Reporting date
- `location` – Country/region
- `total_cases` – Cumulative confirmed cases
- `total_deaths` – Cumulative deaths
- `new_cases` – Daily new cases
- `new_deaths` – Daily new deaths
- `total_vaccinations` – Cumulative vaccinations
- Additional columns for testing, hospitalizations, and demographics

---

## Project Structure

covid19-analysis/
│
├── owid-covid-data.csv # Dataset file
├── covid_analysis.ipynb # Jupyter Notebook with code, visualizations, and insights
├── README.md # Project description
└── requirements.txt # Required Python packages

---

## Key Features

1. **Data Loading & Exploration**

   - Load CSV into pandas DataFrame
   - Preview dataset structure and identify missing values

2. **Data Cleaning**

   - Filter countries of interest
   - Convert date column to datetime
   - Handle missing values for numeric fields

3. **Exploratory Data Analysis (EDA)**

   - Analyze trends in total cases, deaths, and daily new cases
   - Calculate death rates
   - Compare COVID-19 statistics between countries

4. **Vaccination Analysis**

   - Visualize cumulative vaccinations
   - Compare percentage of vaccinated populations

5. **Optional Choropleth Maps**

   - World map visualization of cases or vaccination rates using Plotly Express

6. **Insights & Reporting**
   - Summarize key findings
   - Highlight anomalies or interesting trends

---

## Installation

Clone this repository and install the required packages:

```bash
git clone https://github.com/yourusername/covid19-analysis.git
cd covid19-analysis
pip install -r requirements.txt

Required Python Libraries:

pandas

matplotlib

seaborn

plotly (optional, for maps)
```
