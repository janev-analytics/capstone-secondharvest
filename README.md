# FoodBridge Analytics — Second Harvest Capstone Project

A data analytics decision-support solution that helps Second Harvest, Canada's largest food rescue organization, identify where unmet food demand is concentrated and prioritize partnerships accordingly — combining public data integration, machine learning demand estimation, and an interactive Power BI dashboard.

![Dashboard home page](docs/dashboard_home.png)

## The Business Problem

Second Harvest can't meet the full national demand for food assistance, so it needs to know where its available rescued food and new partnerships would do the most good. Food insecurity rates, food bank activity, population figures, and Second Harvest's own coverage are reported separately, and service records are incomplete for many partner organizations. As a result, planning staff lack a consistent, population-adjusted view of where food received is low compared with need — making underserved regions and partners hard to identify and allocation decisions hard to support with evidence.

**FoodBridge Analytics** addresses this by combining public data with a demand-estimation model and an interactive dashboard, giving planning teams one consistent view of food received versus estimated need across Canada's provinces and territories.

## Data & Methodology

Second Harvest's internal operational data isn't public, so this project builds a realistic, well-documented stand-in dataset from public sources, and is transparent about every part that had to be estimated rather than measured:

- **Organization directory**: merged NGOBase and the Canada Revenue Agency's official charity registry (~11,300 real, legally registered Canadian charities), filtered down to **912 organizations** whose type is food-relevant.
- **Regional context**: Statistics Canada population and food-insecurity data, and Food Banks Canada's HungerCount survey.
- **Donation and service records**: Second Harvest doesn't publish these, so synthetic donation, allocation, and service records were built and clearly labeled as such in the data dictionary — informed by published food bank statistics rather than invented arbitrarily.

**Demand estimation model**: an XGBoost model estimates how many people each partner organization served in 2025, compared against a Neural Network, a Random Forest, and a median baseline. XGBoost was selected after testing on *provinces held out entirely from training* — the hardest, most realistic validation available — where it explained roughly 66% of the variance in people served (R² ≈ 0.665) with a typical error about 40% lower than the baseline.

![Model comparison across four approaches](docs/model_comparison_chart.png)

**Explainability**: SHAP (SHapley Additive exPlanations) breaks down each individual estimate to show which organizational characteristics — type, number of food types accepted, province population and food-insecurity rate — pushed that specific number up or down, making the model's reasoning visible rather than a black box.

![Feature correlation heatmap](docs/feature_correlation_heatmap.png)

## The Dashboard

Built in Power BI, the dashboard brings together a map of estimated people served and unmet demand, a province/territory comparison, and an organization priority ranking — plus a proposed **Automation Workflow** page outlining how monthly data refreshes could run in production (data collection → Python cleaning/validation → priority-score recalculation → dashboard refresh).

![Priority ranking dashboard page](docs/priority_ranking_dashboard.png)

## Repository Structure

```
├── data/
│   ├── raw/          # Original public source files (StatsCan, HungerCount, NGO/CRA directories, SH mock datasets)
│   └── processed/    # Cleaned, merged analytical datasets and data dictionary
├── notebooks/        # Data cleaning, transformation, and ML modeling notebooks
├── docs/             # Diagrams and dashboard screenshots used in this README
├── report/           # Final IEEE-format report, presentation, and Power BI file
└── README.md
```

## Tech Stack

Python (pandas, scikit-learn, XGBoost, SHAP) for data preparation and modeling · Jupyter notebooks for the analytical workflow · Power BI for the interactive dashboard · public datasets from Statistics Canada, Food Banks Canada, NGOBase, and the Canada Revenue Agency.

## Key Findings

- Only about 11% of organizations had an individually reasoned service estimate; the model fills in reliable estimates for the rest, so planning isn't limited to the minority of partners with available figures.
- Unmet demand is concentrated — Alberta and Ontario account for roughly half of estimated unmet demand, and the ten highest-ranked organizations account for about a quarter.
- Organization type (particularly food banks and food recovery organizations) is the strongest driver of estimated demand.

## Limitations & Future Work

This project is a proof of concept built entirely on public and synthetic data. Before any real deployment, estimates would need to be validated against Second Harvest's own verified records. Planned extensions include regional clustering to group areas with similar needs, demand forecasting over time with multiple years of data, and a true automated data-refresh pipeline (the dashboard's Automation Workflow page outlines the proposed design).

## Team & Roles

This was a team capstone project for the Data Analytics postgraduate program at Humber College.

- **Vanessa Villanueva Vera** — Data Lead
- **Marko Janev** — Business Intelligence Lead *(repository maintainer)*
- **Milena Benitez Londono** — Project Manager

My own contributions: sourcing and integrating public data (Statistics Canada, HungerCount, Second Harvest's annual report), the dashboard's geographical analysis and priority-ranking logic, the report's Operational/Business Impact and Storage/Security sections, and maintaining this repository.

## Full Report & Presentation

The complete IEEE-format report, final presentation, and Power BI file are available in [`/report`](./report).

## License

Released under the MIT License — see [LICENSE](./LICENSE).
