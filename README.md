# Inflation and Budget Intelligence

**Author:** Isha Kapoor

An MBA Finance project using Python to compare urban and rural inflation from January to November 2026. The analysis explores monthly trends, category-level differences, and changes in the Consumer Price Index (CPI) to support budgeting and procurement planning.

## Project Objectives

- Compare monthly average inflation in urban and rural areas.
- Identify categories and items with the largest and smallest inflation gaps in November.
- Compare average CPI index values between January and November.
- Check data quality and verify the supplied inflation-gap calculations.

## Project Files

- `Inflation_Insights_Urban–Rural_Dynamics_&_Consumer_Price_Trends (1).ipynb` — analysis and visualizations.
- `cpi_1230_urban_vs_rural (1)(1).csv` — item-level dataset.

## Data Source

The analysis uses a CSV containing 259 rows and 50 columns.

- **Original publisher:** [Add publisher name]
- **Dataset source:** [Add original dataset URL]

The dataset does not include expenditure weights. The averages reported here are unweighted item averages, not official aggregate CPI inflation rates.

## NotebookLM

[Open Inflation and Budget Intelligence in NotebookLM](https://notebook.google.com/notebook/e390a410-29e4-40d9-abd1-2d0ee227043f)

## Tools Used

- Python
- Jupyter Notebook / Google Colab
- pandas and NumPy
- Matplotlib and Seaborn

## Key Findings

- Average item-level inflation increased from 2.48% to 5.76% in urban areas and from 2.62% to 6.61% in rural areas between January and November.
- Rural average inflation exceeded urban average inflation each month. The November gap was 0.85 percentage points.
- Communication and clothing had the largest November rural-minus-urban category gaps. Food and beverages also showed relatively high inflation.
- The average CPI index rose by 6.01 points in urban areas and 6.87 points in rural areas.
- No exact duplicate rows were found. The recalculated November gap closely matched the supplied values.

## Recommendations

- Use separate urban and rural inflation assumptions when preparing regional budgets.
- Monitor food and beverage prices and investigate items with large inflation gaps.
- Check actual spending weights and supplier quotes before revising procurement budgets. CPI data alone cannot establish the effect on company costs or margins.

## Individual Contribution — Isha Kapoor

- Data loading and validation
- Monthly and category-level inflation analysis
- Visualization and interpretation of findings
- Verification of inflation-gap calculations

## Skills Acquired

- Data cleaning and exploratory analysis with pandas
- Monthly and category-level comparisons
- Visualization with Matplotlib and Seaborn
- Data validation and percentage-point comparisons
- CPI interpretation for budgeting
