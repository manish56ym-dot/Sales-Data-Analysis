# 📊 Sales Data Analysis

Exploratory Data Analysis (EDA) of a small sales dataset using Python, Pandas, NumPy and Matplotlib. The goal is to understand sales across categories, products and regions, and to practise handling missing values.

## 📂 Dataset

`data.csv` has 50 rows and 6 columns.

| Column | Description |
| --- | --- |
| Date | Date of the record |
| Category | Category assigned to the record |
| Value | Numerical value for the record |
| Product | Product sold |
| Sales | Sales amount |
| Region | Region of the sale |

Missing values: `Value` has 3 (6%) and `Sales` has 4 (8%). Mean-based filling is shown in the notebook, with the original columns kept unchanged.

## 🔍 Analysis

- **Cleaning:** data types, missing values, duplicates, date conversion
- **Statistics:** mean, median, minimum, maximum, standard deviation, correlation
- **Grouping:** sales by category, product and region, plus combinations
- **Dates:** year, month and day, highest and lowest sales dates
- **Charts:** histogram, box plot, bar charts, scatter plot

## 📈 Key Insights

| Category | Total Sales | Average Sales |
| --- | ---: | ---: |
| A | 8,527 | 609.07 |
| B | 7,425 | 571.15 |
| C | 9,676 | 509.26 |

- Category C has the highest total sales, but Category A has the highest average.
- Product3 has the highest total (9,631) and the most records (19), but the lowest average of the three products.
- West has the highest total (7,445) and the lowest average (465.31). South has the highest average (644.75).
- `Value` and `Sales` have a weak negative correlation (about -0.307).

The main lesson: totals and averages can tell different stories. With only 50 rows, these results are practice findings, not firm conclusions.

## 🚀 How to Run

```bash
git clone https://github.com/manish56ym-dot/Sales-Data-Analysis.git
cd Sales-Data-Analysis
pip install pandas numpy matplotlib jupyter
jupyter notebook 01_projects.ipynb
```

## 👨‍💻 Author

**Manish Kumar** | [GitHub](https://github.com/manish56ym-dot)
