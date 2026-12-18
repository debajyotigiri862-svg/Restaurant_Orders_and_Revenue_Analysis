# Restaurant_Orders_and_Revenue_Analysis
# Restaurant Billing Data Analysis

This repository contains an exploratory data analysis (EDA) and visualization project built on a restaurant billing dataset (`Debajyoti_Giri.xlsx`) using **Python** in Google Colab.

## Dataset Summary

- **Source File:** `Debajyoti_Giri.xlsx`
- **Original Shape:** 2,000 rows × 10 columns
- **Cleaned Shape:** 1,125 rows × 10 columns
- **Columns:** `Bill_No`, `Month`, `Order_Mode`, `Meal_Type`, `Branch`, `Cuisine`, `Customer_Rating`, `Items_Ordered`, `Bill_Amount`, `Guests`

## Data Cleaning Workflow

1. **Inspection:** Viewed the first few rows with `df.head()` and checked column types and non-null counts using `df.info()`.
2. **Missing Values Identified:**
   - `Order_Mode`: 206 missing
   - `Branch`: 206 missing
   - `Guests`: 201 missing
   - `Bill_Amount`: 197 missing
   - `Customer_Rating`: 194 missing
3. **Deduplication & Null Removal:**
   - Found and dropped **100 duplicate rows** (`df.drop_duplicates()`).
   - Dropped rows with missing values (`df.dropna()`), resulting in **1,125 clean records**.

## Key Visualizations

1. **Items Ordered vs. Bill Amount (`seaborn.scatterplot`)** — Explores the relationship between the number of items ordered and the total bill amount.
2. **Total Items Ordered by Meal Type (`pandas`/`matplotlib` bar chart)** — Compares total item volume across meal types:
   - **Breakfast:** 5,713 items
   - **Snacks:** 3,343 items
3. **Bill Amount by Branch (`seaborn.stripplot`)** — Visualizes the distribution of bill amounts across restaurant branches (including Park Street, Garia, and Salt Lake).
4. **Customer Rating by Order Mode (`seaborn.boxplot`)** — Compares customer rating distributions between **Takeaway** and **Dine-in** orders.

## Tools & Libraries

- **Python 3**
- **Pandas** — Data ingestion, cleaning, and grouping
- **Matplotlib & Seaborn** — Statistical plotting and visualization
- **Google Colab** — Notebook environment

## How to Run

1. Open the `.ipynb` notebook in Google Colab or Jupyter.
2. Upload `Debajyoti_Giri.xlsx` to `/content/` (or update the file path in the first code cell).
3. Run all cells sequentially.
```[cite: 2]
