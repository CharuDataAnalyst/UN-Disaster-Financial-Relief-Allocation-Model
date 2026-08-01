

# Disaster Relief Allocation Dashboard

A business intelligence solution that integrates global disaster events, humanitarian funding, and socioeconomic indicators to evaluate relief allocation efficiency, identify funding gaps, and support faster disaster response.

---

## Business Problem

Every year, thousands of disasters affect millions of people worldwide. Although governments and humanitarian agencies allocate billions in relief funding, delays and unequal resource distribution often reduce the effectiveness of emergency response. Data is fragmented across multiple sources, making it difficult to identify high-risk regions, monitor funding utilization, and prioritize relief efforts.

---

## Solution

This project consolidates disaster, funding, and country-level datasets into a single analytics platform using SQL, Python, and Power BI.

Key outcomes include:

- Integrated **4 public datasets** into a unified analytical model.
- Processed **127,000+ records** using SQL joins, aggregations, and data validation.
- Analyzed **190+ countries** across multiple disaster categories.
- Built **20+ business KPIs** to monitor disaster impact, funding distribution, and response efficiency.
- Developed an interactive dashboard with geographic, temporal, and funding analysis for decision-makers.

---

## Key Features

- Disaster impact analysis
- Relief funding allocation tracking
- Funding gap identification
- Country and regional comparison
- Disaster type trends
- SQL-powered KPI reporting
- Geographic visualization
- Interactive filters and drill-through
- Executive dashboard
- Automated business insights

---

## Technology Stack

| Category | Technology |
|----------|------------|
| Programming Language | Python |
| Database | SQL |
| Data Processing | Pandas, NumPy |
| Data Preparation | Excel, Power Query |
| Visualization | Power BI |
| Version Control | Git, GitHub |
| Development Environment | Jupyter Notebook, VS Code |

---

## Datasets

| Dataset | Source | Records |
|---------|--------|---------:|
| EM-DAT International Disaster Database | CRED | ~4500 |
| UN OCHA Financial Tracking Service (FTS) | United Nations OCHA | ~227,474 |
| GDP | World Bank | ~300 |
| Country Metadata | Kaggle | ~250|
| Population| World Bank Population Data | ~270 |

**Total Records Analyzed:** **127,000+**

---

## Architecture

```text
Raw Datasets
      │
      ▼
Excel Data Cleaning
      │
      ▼
SQL Data Integration
      │
      ▼
Python Data Analysis
      │
      ▼
Power BI Dashboard
      │
      ▼
Business Insights & Recommendations
```

---

## Project Workflow

1. Collect disaster, funding, and country datasets.
2. Clean and standardize data in Excel.
3. Merge datasets using SQL joins and aggregations.
4. Perform exploratory analysis and feature engineering in Python.
5. Design a Power BI data model and calculate KPIs.
6. Build interactive dashboards for disaster response analysis.
7. Deliver actionable insights for governments and humanitarian organizations.


```
