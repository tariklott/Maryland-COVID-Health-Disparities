# Maryland COVID-19 Health Disparities Dashboard

An interactive healthcare analytics project that explores how social predictors of health influenced COVID-19 outcomes across Maryland counties.

---

## Project Overview

This project examines county-level COVID-19 health disparities across Maryland by integrating multiple public datasets into an interactive Power BI dashboard.

The goal was to investigate how socioeconomic conditions, demographic characteristics, chronic health conditions, and vaccination rates were associated with COVID-19 case rates and mortality between 2020 and 2023.

---

## Project Status

The core analysis and Power BI dashboard are complete. This repository is actively being developed to include additional statistical visualizations, Python notebooks, data documentation, and interactive dashboard accessibility.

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

## Key Findings

- **Diabetes Prevalence:** Adult diabetes prevalence demonstrated a strong positive correlation with COVID-19 mortality (r = 0.81), highlighting the relationship between chronic disease burden and adverse health outcomes.

- **Median Household Income:** Median household income demonstrated a strong negative correlation with COVID-19 mortality (r = -0.79), with lower-income counties generally experiencing higher death rates.

- **Poverty:** Counties with higher poverty rates experienced higher COVID-19 mortality (r = 0.64), highlighting socioeconomic disparities in pandemic outcomes.

- **Vaccination Rates:** Higher vaccination rates were strongly associated with lower COVID-19 mortality (r = -0.72), but demonstrated a considerably weaker relationship with COVID-19 case rates (r = -0.15).

- **Regression Analysis:** Diabetes prevalence and median household income were identified as statistically significant predictors of COVID-19 mortality, while unemployment was a significant predictor of COVID-19 case rates.

- **Geographic Disparities:** COVID-19 outcomes varied considerably across Maryland counties, with Allegany, Washington, and Dorchester experiencing above-average mortality rates, while Howard and Montgomery experienced some of the lowest mortality rates.

These findings highlight the importance of incorporating social determinants of health and chronic disease indicators into public health planning and healthcare decision-making.

### Correlation Analysis

A correlation matrix was developed to evaluate the relationships
between socioeconomic factors, chronic health conditions,
demographic characteristics, and COVID-19 outcomes across
Maryland counties.

![Correlation Heatmap](images/Correlation_heatmap.png)

**Key Observations:**

- Adult diabetes prevalence demonstrated the strongest positive
  correlation with COVID-19 mortality (r = 0.81).
- Median household income demonstrated a strong negative
  correlation with COVID-19 mortality (r = -0.79).
- Poverty and high blood pressure prevalence were positively
  correlated with COVID-19 mortality (r = 0.64 and 0.60).
- Unemployment demonstrated a strong positive correlation
  with COVID-19 case rates (r = 0.74).
- Median household income and poverty exhibited a strong
  negative correlation (r = -0.90), highlighting the need
  to address multicollinearity during feature selection.

These findings informed feature selection for subsequent
regression modeling.

*The statistical analysis focused on 2021–2022 due to data completeness. Observed county-level associations do not establish causation.*


---

## Libraries and Tools Used

- Python
- pandas
- NumPy
- scikit-learn
- Power BI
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
