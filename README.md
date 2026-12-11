# 🌎 United States Emissions Dashboard

![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-1565C0?style=for-the-badge)
![Data Visualization](https://img.shields.io/badge/Data_Visualization-2E7D32?style=for-the-badge)
![Environmental Analytics](https://img.shields.io/badge/Environmental_Analytics-00897B?style=for-the-badge)

## 📖 Overview

This project analyzes greenhouse gas (GHG) emissions across the United States using county-level data.

Developed with SQL and Databricks, the project explores geographic emissions distribution, compares emissions across states and counties, and investigates the relationship between emissions and population.

The analysis transforms raw environmental and demographic data into meaningful insights through SQL queries and an interactive Databricks dashboard.

The main objective is to identify geographic emissions patterns, highlight the regions with the highest environmental impact, and support data-driven environmental analysis.

---

# 🎯 Business Objectives

- Analyze greenhouse gas emissions across U.S. states and counties.
- Identify the states with the highest total emissions.
- Identify counties with the highest total and per-capita emissions.
- Compare emissions distribution with population data.
- Measure the contribution of the top 10 states to total emissions.
- Develop analytical queries to support environmental insights.
- Build an interactive dashboard for data visualization.

---

# 🏗️ Data Analysis Approach

The project follows a SQL-based analytical workflow developed in Databricks.

### 1. Data Exploration

- Explore county-level environmental and demographic data.
- Analyze geographic attributes, including state and county identifiers.
- Examine population, energy consumption, and GHG emissions metrics.
- Identify relevant fields for analytical queries.

### 2. SQL Analysis

Five SQL queries were developed to answer the main analytical questions:

- Geographic distribution of emissions.
- Top 10 counties by emissions per capita.
- Top 10 states by total emissions.
- Percentage of total emissions represented by the top 10 states.
- Top 10 counties by total emissions.

### 3. Dashboard Development

The query results were used to create an interactive dashboard in Databricks, combining geographic visualization, comparisons, rankings, and key findings.

---

# 🚀 Technologies Used

- Databricks
- SQL
- Databricks SQL Editor
- Databricks AI/BI Dashboards
- Git & GitHub

---

# 📁 Project Structure

```bash
us-emissions-dashboard/
│
├── sql/
│   ├── 01_emissions_geographic_distribution
│   ├── 02_top_10_emissions_per_capita
│   ├── 03_top_10_states_by_emissions
│   ├── 04_top_10_states_emissions_share
│   └── 05_top_10_counties_by_emissions
│
├── screenshots/
│   └── emissions_dashboard.png
│
└── README.md
```

---

# 📊 Dataset

The project uses county-level data covering environmental, energy, geographic, and demographic indicators across the United States.

The dataset includes information such as:

| Feature | Description |
|---|---|
| State ID | Unique state identifier |
| State Abbreviation | State abbreviation |
| County Name | County name |
| County ID | County identifier |
| Latitude | Geographic latitude |
| Longitude | Geographic longitude |
| Population | County population |
| Employment | Employment information |
| GHG Emissions | Greenhouse gas emissions in metric tons of CO₂ equivalent |
| Electricity Consumption | Electricity consumption in MWh |
| Energy Expenditures | Energy-related expenditures |
| Natural Gas Consumption | Natural gas consumption |
| Water Consumption | Water consumption |
| Vehicle Miles Traveled | Transportation activity indicator |
| Housing Data | Housing and building-related indicators |

The dataset enables geographic comparisons and analysis of the relationship between emissions, population, and other regional characteristics.

---

# 🔍 SQL Analysis & Business Insights

## 1. Geographic Distribution of Emissions

A geographic query was developed using county latitude and longitude coordinates, combined with GHG emissions data.

**Objective:**
- Visualize emissions across U.S. counties.
- Identify geographic concentrations of emissions.
- Support spatial analysis through an interactive map.

---

## 2. Top 10 Counties by Emissions per Capita

This analysis calculates emissions per person by combining county-level GHG emissions and population.

**Objective:**
- Compare environmental impact relative to population size.
- Identify counties with the highest per-capita emissions.
- Provide a different perspective from total emissions rankings.

---

## 3. Top 10 States by Total Emissions

This query aggregates county-level emissions by state to identify the largest contributors.

**Objective:**
- Rank states according to total GHG emissions.
- Compare emissions across geographic regions.
- Identify the largest contributors to the overall total.

---

## 4. Top 10 States – Share of Total Emissions

This analysis calculates the percentage of total emissions represented by the ten states with the highest emissions.

<badge color="success">Key Finding</badge>

The top 10 states account for approximately **51% of total emissions** in the dataset.

This highlights the concentration of emissions among a relatively small group of states.

---

## 5. Top 10 Counties by Total Emissions

This query identifies the counties with the highest total GHG emissions.

**Objective:**
- Rank counties by total emissions.
- Identify major geographic contributors.
- Compare county-level environmental impact.

---

# 📊 Databricks Dashboard

An interactive dashboard was developed using Databricks AI/BI Dashboards to present the results of the SQL analysis.

The dashboard includes:

- Geographic map of GHG emissions across the United States.
- Emissions vs. population analysis.
- Top 10 states by total emissions.
- Top 10 states' contribution to total emissions.
- Top 10 counties by total emissions.

### Dashboard Preview

![United States Emissions Dashboard](screenshots/emissions_dashboard.png)

---

# 💼 Business Value

This project demonstrates how SQL and data visualization can support environmental analysis by:

- Identifying geographic emissions concentrations.
- Highlighting states and counties with higher emissions.
- Comparing total emissions with population size.
- Measuring the contribution of major emitting regions.
- Transforming complex datasets into accessible visual insights.
- Supporting data-driven environmental decision-making.

---

# 🎯 Project Goals

This project demonstrates practical skills in:

- SQL Analytics
- Data Exploration
- Data Aggregation
- Common Table Expressions (CTEs)
- Data Analysis
- Geographic Data Analysis
- KPI & Metric Development
- Databricks SQL
- Dashboard Development
- Business Intelligence
- Data Visualization

---

# 📌 Future Improvements

Potential future enhancements:

- Add historical emissions comparisons, if time-series data becomes available.
- Include additional demographic and economic indicators.
- Expand the analysis to emissions by energy source.
- Develop more detailed geographic comparisons.
- Add interactive filters for state and county analysis.
- Automate data refresh and dashboard updates.

---

*Created by Brenda Espinosa*
