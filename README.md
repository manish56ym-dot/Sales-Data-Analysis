# Sales-Data-Analysis
Exploratory Data Analysis of a sales dataset using Python, Pandas, NumPy, and Matplotlib.

📊 Sales Data Analysis — Exploratory Data Analysis
📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on a sales dataset using Python. The purpose of the analysis is to understand sales patterns across different products, categories, regions, and dates, while also identifying missing values, distributions, and relationships between numerical variables.

# 📂 About the Dataset

The dataset contains 50 records and includes the following columns:

# Column	Description
Date	Date associated with the sales record
Category	Category assigned to the record
Value	Numerical value associated with the record
Product	Product associated with the sales record
Sales	Sales amount for the record
Region	Region where the sale occurred
Dataset Characteristics
Rows: 50
Numerical columns: Value, Sales
Categorical columns: Category, Product, Region
Date column: Date
Missing values were identified in Value and Sales.
Duplicate records were also checked during the analysis.

# 🛠️ Tools & Technologies
Python
Pandas
NumPy
Matplotlib
Jupyter Notebook

# 🔍 EDA Performed
The following analyses were performed:

# Data Cleaning & Inspection
Dataset structure and data types
Missing-value analysis
Duplicate detection
Date conversion
Missing-value percentage

# Statistical Analysis
Mean
Median
Minimum
Maximum
Standard deviation
Correlation analysis

# Grouped Analysis
Sales by Category
Sales by Product
Sales by Region
Product + Region analysis
Category + Product analysis

# Date Analysis
Year, Month and Day extraction
Sales by Date
Highest and lowest sales dates

# Data Visualization
Histogram
Boxplot
Bar charts
Scatter plot

# 📊 Key Insights
# Sales by Category
| Category | Total Sales | Average Sales |
| -------- | ----------: | ------------: |
| A        |       8,527 |        609.07 |
| B        |       7,425 |        571.15 |
| C        |        9,676|        509.26 |

Category C generated the highest total Sales.

Category A had the highest average Sales.

This shows that total Sales and average Sales can tell different stories.
Sales by Product

Product3 generated the highest total Sales: 9,631.

Product3 also had the highest number of observations (19).

However, Product3 had the lowest average Sales among the three products.

# Sales by Region
West generated the highest total Sales: 7,445.

South had the highest average Sales: 644.75.

West had the lowest average Sales: 465.31.

# Value vs Sales

The correlation between Value and Sales was approximately:

-0.307

This indicates a weak negative linear relationship between the two variables.

# 📈 Visualizations

The project includes visualizations for:

Sales distribution
Sales outliers
Total Sales by Product
Total Sales by Region
Average Sales by Category
Relationship between Value and Sales

# 🧹 Missing Value Handling

The dataset contained:

Value → 3 missing values (6%)
Sales → 4 missing values (8%)

Mean-based filling was demonstrated while keeping the original columns unchanged.

# # 💡 Conclusion

The EDA provides an overview of sales performance across products, categories, and regions. The analysis demonstrates how different metrics such as total Sales, average Sales, frequency, and correlation can reveal different aspects of the dataset.
