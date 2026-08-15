# Maryland COVID-19 Health Disparities Dashboard

An interactive healthcare analytics project that explores how social predictors of health influenced COVID-19 outcomes across Maryland counties.

---

## Project Overview

This project examines county-level COVID-19 health disparities across Maryland by integrating multiple public datasets into an interactive Power BI dashboard.

The goal was to investigate how socioeconomic conditions, demographic characteristics, chronic health conditions, and vaccination rates were associated with COVID-19 case rates and mortality between 2020 and 2023.

---

## Research Question

> To what extent are county-level social predictors of health associated with COVID-19 incidence, mortality, and vaccination rates across Maryland counties?

---

## Dashboard Preview

![Maryland COVID-19 Health Disparities Dashboard](images/Dashboard_overview_1.png)

*Interactive Power BI dashboard examining county-level social determinants of health and COVID-19 outcomes across Maryland.*

---

## Objectives

- Build an interactive Power BI dashboard
- Integrate multiple public healthcare datasets
- Analyze county-level COVID-19 disparities
- Identify social predictors associated with COVID-19 outcomes
- Present findings through graphs interactive visualizations

---

## Data Sources

This project combines data from multiple publicly available sources.

| Source | Data Used |
|---------|-----------|
| U.S. Census Bureau | Income, Poverty, Race |
| County Health Rankings | Health Indicators |
| Maryland Department of Health | Vaccination Data |
| CDC PLACES | Chronic Disease Estimates |

---

## Variables Included

### Socioeconomic

- Median Household Income
- Poverty Rate
- Unemployment Rate
- Uninsured Population

### Health Indicators

- Diabetes Prevalence
- High Blood Pressure Prevalence

### Demographics

- Race & Ethnicity
- County Population

### COVID-19 Metrics

- Cases per 100,000
- Deaths per 100,000
- Vaccination Rates

---

## Methodology

The analysis followed the following workflow:

1. Collect multi-year county-level datasets
2. Clean and standardize county identifiers
3. Merge datasets by county and year
4. Handle missing and inconsistent values
5. Perform exploratory data analysis
6. Conduct correlation analysis
7. Reduce multicollinearity using Variance Inflation Factor (VIF)
8. Build regression models
9. Develop an interactive Power BI dashboard

---

## Dashboard Features

- Interactive Maryland county map
- County comparison
- Predictor selection
- Year filtering
- Dynamic tooltips
- Correlation visualizations
- Regression analysis
- Vaccination analysis

---

## Key Findings

- Diabetes prevalence showed one of the strongest positive relationships with COVID-19 mortality.
- Counties with lower median household income generally experienced higher COVID-19 death rates.
- Higher poverty levels were associated with worse COVID-19 outcomes.
- Higher vaccination rates were associated with lower COVID-19 mortality.
- Significant geographic disparities existed across Maryland counties.

---

## Libraries and Tools Used

- Python
- pandas
- NumPy
- scikit-learn
- Power BI
- DAX
- Matplotlib
- Jupyter Notebook

---

## Repository Structure

maryland-covid-health-disparities/

├── dashboard
├── data
├── images
├── notebooks
├── reports
└── README.md

---

## Future Improvements

- Add additional years of COVID-19 data
- Expand dashboard functionality
- Incorporate additional public health indicators
- Deploy an interactive web version

---

## Author

**Tarik Lott**

Clinical Informatics Graduate Student

LinkedIn:
https://www.linkedin.com/in/tariklott/
