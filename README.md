<div align="center">

# 💧 California Water Supply and Demand Analysis

### Data Analytics Final Project Using Python

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Platform-Jupyter%20Notebook-orange?logo=jupyter)
![Project](https://img.shields.io/badge/Project-Data%20Analytics-purple)

**An exploratory analysis of water supply, demand, and usage patterns in California.**

</div>

---

## 1. Project Overview

This project analyzes California water supply and demand data using Python. It explores water supplier records, potable water supply, water demand by usage category, reporting-period trends, and the relationship between population and water supply. The analysis is performed in a Jupyter Notebook using data cleaning, exploratory data analysis (EDA), statistical techniques, and visualizations.

## 2. Project Objective

The main objectives of this project are to:

- Understand the available California water supply and demand data.
- Examine water supply and demand patterns across reporting periods.
- Explore differences in water use across residential, agricultural, commercial, industrial, institutional (CII), and other categories where the dataset provides them.
- Identify suppliers with comparatively high reported supply values.
- Study relationships between population, potable water supply, and demand.
- Present findings through clear charts and statistical summaries.

## 3. Dataset Information

| Item | Details |
|---|---|
| Dataset file | `clearinghouse_report (1).csv` |
| Format | CSV |
| Subject | California water supplier supply and demand reporting |
| Records and fields | The notebook reports 23,191 rows and 49 columns |
| Dataset source | California Water Data Clearinghouse (as identified for this project; verify the original download page/metadata and add its exact URL here) |

**Note:** Dataset source attribution should point to the exact page from which the CSV was downloaded. Replace the source description above with that page's official title and URL if available.

## 4. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Development and analysis platform |
| Pandas | Data loading, manipulation, and tabular analysis |
| NumPy | Numerical operations |
| Matplotlib | Static charts |
| Seaborn | Statistical data visualizations |
| Plotly | Interactive visualizations |
| Statsmodels | Statistical modelling support used by Plotly trendline analysis |
| CSV | Dataset file format |

## 5. Data Cleaning and Preprocessing

The preprocessing workflow in the notebook includes:

- Loading the CSV dataset into a Pandas DataFrame.
- Inspecting dataset dimensions, column names, and data types.
- Checking missing values.
- Checking for duplicate records where applicable.
- Reviewing and preparing fields used in the analysis.
- Converting or preparing reporting-period fields for time-based analysis where required.
- Selecting relevant numerical and categorical columns for analysis.

The notebook's actual cleaning steps should be reviewed before claiming that every missing value or duplicate was removed. This README describes the workflow without assuming that all data-quality issues were eliminated.

## 6. Exploratory Data Analysis (EDA)

The project explores the dataset using:

- **Univariate analysis:** distributions and summary statistics of individual variables.
- **Bivariate analysis:** relationships between selected pairs of variables, such as population and potable water supply.
- **Multivariate analysis:** patterns across multiple water supply and demand variables.
- **Correlation analysis:** relationships among numerical variables.
- **Supplier analysis:** comparison of reported water supply across suppliers.
- **Time-based analysis:** monthly and yearly patterns in reported supply and demand.

## 7. Data Visualization

The project uses Matplotlib, Seaborn, and Plotly to communicate the analysis through charts such as:

- Missing-values heatmap.
- Correlation heatmap.
- Monthly average potable water supply trend.
- Yearly water supply trend.
- Water supply and demand comparisons.
- Water demand by usage category.
- Population versus potable water supply.
- Supplier-level comparisons.

Interactive Plotly charts are used where included in the notebook.

## 8. Key Business Insights

The analysis is intended to support understanding of:

- Differences in reported water supply among suppliers.
- Changes in potable water supply across reporting periods.
- The balance between reported water supply and demand.
- The contribution of different usage categories to total demand.
- Whether population size is associated with potable water supply.
- Data-quality issues that may affect interpretation and decision-making.

**Important:** Add specific numerical findings here after confirming them from the notebook outputs. Avoid stating that a supplier, month, or usage category is the highest unless the result is verified in the executed notebook.

## 9. Project Screenshots

The charts exported from the notebook should be stored in the `Screenshots/` folder. Add or retain the PNG files there, then embed them below using their exact filenames.

### Missing Values Heatmap
![Missing Values Heatmap](Screenshots/Missing_Values_Heatmap.png)

### Correlation Heatmap
![Correlation Heatmap](Screenshots/Correlation_Heatmap_of_Water_Supply_and_Demand.png)

### Monthly Average Potable Water Supply
![Monthly Average Potable Water Supply](Screenshots/Monthly_Average_Potable_Water_Supply.png)

> To display the remaining charts, add more image entries using the exact PNG filenames in the `Screenshots/` folder. GitHub paths and filenames are case-sensitive.

## 10. Project Structure

```text
California-Water-Supply-and-Demand-Analysis/
│
├── clearinghouse_report (1).csv
├── Water_Supply_and_Demand_Management_English_Only_Insights.ipynb
├── System_Architecture_Diagram.pdf
├── Screenshots/
│   ├── Missing_Values_Heatmap.png
│   ├── Correlation_Heatmap_of_Water_Supply_and_Demand.png
│   ├── Monthly_Average_Potable_Water_Supply.png
│   └── ... other exported chart PNG files
└── README.md
```

If your uploaded notebook or PDF has a different filename, update the tree to match the exact filename in your repository.

## 11. How to Run the Project

1. Clone or download this GitHub repository.
2. Make sure Python 3 is installed.
3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn plotly statsmodels jupyter
   ```

4. Keep `clearinghouse_report (1).csv` in the same folder as the notebook, or update the dataset path in the notebook.
5. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open `Water_Supply_and_Demand_Management_English_Only_Insights.ipynb`.
7. Run the notebook cells from top to bottom.

## 12. Conclusion

This project demonstrates how Python-based data analytics can be used to examine water supply and demand reporting data. Through data preparation, exploratory analysis, statistical examination, and visualization, the notebook provides an organized view of supplier-level, usage-category, and time-based patterns. The findings can help readers better understand the dataset and identify areas that may deserve further investigation for water resource planning and management.

---

<div align="center">

**California Water Supply and Demand Analysis using Python**

*Data Analytics Final Project*

</div>
