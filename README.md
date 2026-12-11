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

- Understand the available California water supply and demand data.
- Examine water supply and demand patterns across reporting periods.
- Explore water use across residential, agricultural, CII, and other categories where provided.
- Compare reported supply across water suppliers.
- Study relationships between population, potable water supply, and demand.
- Present findings through charts and statistical summaries.

## 3. Dataset Information

| Item | Details |
|---|---|
| Dataset file | `clearinghouse_report (1).csv` |
| Format | CSV |
| Subject | California water supplier supply and demand reporting |
| Records and fields | The project notebook reports 23,191 rows and 49 columns |
| Dataset source | California Water Data Clearinghouse — add the exact original download-page URL here |

**Source note:** Please link the exact official page from which the CSV was downloaded. Do not use a general homepage if the dataset has a dedicated download page.

## 4. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Development and analysis platform |
| Pandas | Data loading, manipulation, and tabular analysis |
| NumPy | Numerical operations |
| Matplotlib | Static charts |
| Seaborn | Statistical visualizations |
| Plotly | Interactive visualizations |
| Statsmodels | Statistical modelling support |
| CSV | Dataset file format |

## 5. Data Cleaning and Preprocessing

The notebook workflow includes loading the CSV into Pandas, inspecting dimensions and data types, checking missing values, reviewing duplicate records, preparing fields used in the analysis, and selecting relevant numerical and categorical columns.

The notebook's actual cleaning steps should be followed when describing any removal or replacement of missing values or duplicates. This README does not assume that every data-quality issue was eliminated.

## 6. Exploratory Data Analysis (EDA)

The project explores the data through:

- **Univariate analysis:** distributions and summary statistics of individual variables.
- **Bivariate analysis:** relationships between selected pairs of variables.
- **Multivariate analysis:** patterns across multiple supply and demand variables.
- **Correlation analysis:** relationships among numerical variables.
- **Supplier analysis:** comparison of reported water supply across suppliers.
- **Time-based analysis:** monthly and yearly patterns in reported supply and demand.

## 7. Data Visualization

Matplotlib, Seaborn, and Plotly are used to create static and interactive visualizations, including distribution plots, supplier comparisons, monthly and yearly trends, supply-versus-demand comparisons, usage-category charts, population comparisons, and correlation analysis.

## 8. Key Business Insights

The analysis helps explore:

- Differences in reported water supply among suppliers.
- Changes in potable water supply across reporting periods.
- The relationship between reported water supply and demand.
- The contribution of different usage categories to demand.
- The relationship between population and potable water supply.
- Data-quality issues that may affect interpretation.

Add specific numerical findings from the executed notebook here. Do not state a highest supplier, month, or category unless that result is confirmed by the notebook output.

## 9. Project Screenshots

The following 19 figures are exported from the project analysis. They are stored in the `Screenshots/` folder. GitHub displays them directly below.

### Missing Values Heatmap
![Missing Values Heatmap](Screenshots/Missing_Values_Heatmap.png)

### Distribution of Potable Water Supply
![Distribution of Potable Water Supply](Screenshots/Distribution_of_Potable_Water_Supply.png)

### Distribution of Total Potable Water Demand
![Distribution of Total Potable Water Demand](Screenshots/Distribution_of_Total_Potable_Water_Demand.png)

### Distribution of Residential Gallons Per Capita Per Day
![Distribution of Residential Gallons Per Capita Per Day](Screenshots/Distribution_of_Residential_Gallons_Per_Capita_Per_Day.png)

### Distribution of DWR Standard Levels
![Distribution of DWR Standard Levels](Screenshots/Distribution_of_DWR_Standard_Levels.png)

### Top 10 Water Suppliers by Total Potable Supply
![Top 10 Water Suppliers by Total Potable Supply](Screenshots/Top_10_Water_Suppliers_by_Total_Potable_Supply.png)

### Monthly Average Potable Water Supply
![Monthly Average Potable Water Supply](Screenshots/Monthly_Average_Potable_Water_Supply.png)

### Yearly Total Potable Water Supply Trend
![Yearly Total Potable Water Supply Trend](Screenshots/Yearly_Total_Potable_Water_Supply_Trend.png)

### Relationship Between Water Supply and Demand
![Relationship Between Water Supply and Demand](Screenshots/Relationship_Between_Water_Supply_and_Demand.png)

### Water Supply Distribution by DWR Standard Level
![Water Supply Distribution by DWR Standard Level](Screenshots/Water_Supply_Distribution_by_DWR_Standard_Level.png)

### Population vs Potable Water Supply
![Population vs Potable Water Supply](Screenshots/Population_vs_Potable_Water_Supply.png)

### Correlation Heatmap of Water Supply and Demand
![Correlation Heatmap of Water Supply and Demand](Screenshots/Correlation_Heatmap_of_Water_Supply_and_Demand.png)

### Yearly Total Potable Water Supply Trend 2
![Yearly Total Potable Water Supply Trend 2](Screenshots/Yearly_Total_Potable_Water_Supply_Trend_2.png)

### Total Potable Water Demand by Usage Category
![Total Potable Water Demand by Usage Category](Screenshots/Total_Potable_Water_Demand_by_Usage_Category.png)

### Top 10 Water Suppliers Interactive
![Top 10 Water Suppliers Interactive](Screenshots/Top_10_Water_Suppliers_Interactive.png)

### Year wise Potable Water Supply Trend Interactive
![Year wise Potable Water Supply Trend Interactive](Screenshots/Year_wise_Potable_Water_Supply_Trend_Interactive.png)

### Water Supply vs Total Potable Water Demand Interactive
![Water Supply vs Total Potable Water Demand Interactive](Screenshots/Water_Supply_vs_Total_Potable_Water_Demand_Interactive.png)

### Potable Water Demand by Usage Category Interactive
![Potable Water Demand by Usage Category Interactive](Screenshots/Potable_Water_Demand_by_Usage_Category_Interactive.png)

### Population vs Potable Water Supply Interactive
![Population vs Potable Water Supply Interactive](Screenshots/Population_vs_Potable_Water_Supply_Interactive.png)

## 10. Project Structure

```text
Water-Supply-And-Demand-Management-Project/
│
├── clearinghouse_report (1).csv
├── Water Supply And Demand Management.ipynb
├── SRS DOCUMENT.pdf
├── README.md
└── Screenshots/
    ├── Missing_Values_Heatmap.png
    ├── Distribution_of_Potable_Water_Supply.png
    ├── ...
    └── (19 PNG graph files in total)
```

The notebook, dataset, and SRS filenames above should match the exact names in your repository. The `Screenshots/` folder contains all 19 exported graph images.

## 11. How to Run the Project

1. Clone or download this GitHub repository.
2. Install Python 3.
3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn plotly statsmodels jupyter
   ```

4. Keep the CSV dataset in the same folder as the notebook, or update the dataset path in the notebook.
5. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open the project notebook and run the cells from top to bottom.

## 12. Conclusion

This project demonstrates how Python-based data analytics can be used to examine water supply and demand reporting data. Through data preparation, exploratory analysis, statistical examination, and visualization, the notebook provides an organized view of supplier-level, usage-category, and time-based patterns. The results can help readers understand the dataset and identify areas for further investigation in water resource planning and management.

---

<div align="center">

**California Water Supply and Demand Analysis using Python**

*Data Analytics Final Project*

</div>
