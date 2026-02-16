# Blinkit Data Analysis 📊

## 🧾 Project Overview
This project performs end-to-end analysis of Blinkit sales data using Python to extract insights and visualize Key Performance Indicators (KPIs).

## 🚀 Workflow
1. Data Loading
2. Data Cleaning & Preprocessing
3. KPI Calculation
4. Visualizations
5. Business Insights

## 📌 Key Performance Indicators (KPIs)

1. **Total Sales**  
   - Total revenue generated from all transactions.

2. **Average Sales**  
   - Average revenue per transaction.

3. **Number of Items Sold**  
   - Total number of sales transactions recorded.

4. **Average Rating**  
   - Average customer satisfaction rating.

📊 KPI Explanation (Blinkit Analysis)
1️⃣ Total Sales
  total_sales = df["Sales"].sum()
2️⃣ Average Sales
avg_sales = df["Sales"].mean()
3️⃣ Number of Items Sold
no_of_items_sold = df["Sales"].count()
4️⃣ Average Ratings
avg_ratings = df["Rating"].mean()


📊 **Professional Business Insights**
1️. **Revenue Performance Insight**
Insight:
The business generated strong overall revenue, indicating steady demand across product categories. The average sales value suggests consistent customer spending per transaction, reflecting stable purchasing behavior.

Revenue flow is stable
No extreme drop in order value
Customer purchasing power is consistent

**If average sale is high:**
Customers tend to purchase multiple items per transaction, increasing basket size.
**If it is low:**
There may be opportunities to improve upselling and cross-selling strategies.

2️. **Sales Volume Insight**
Insight:
A high number of transactions indicates strong customer engagement and consistent platform usage.

High traffic to platform
Good product-market fit
Strong repeat customer behavior

**If volume is high but revenue is moderate:**
This may indicate low-priced items dominating sales.

3️ **Customer Satisfaction Insight**
Insight:
The average customer rating suggests that customers are generally satisfied with their purchases and service quality.

**If rating is:**
⭐ 4.0+ → Strong customer satisfaction
⭐ 3.0–4.0 → Moderate satisfaction, improvement opportunity
⭐ Below 3.0 → Service/product quality needs attention

The analysis indicates that Blinkit maintains a stable revenue stream supported by consistent transaction volume. Customer satisfaction levels suggest positive service perception, though further segmentation analysis could help identify improvement opportunities. Increasing average order value through bundling and targeted promotions could further enhance profitability.

## 📊 Tools Used
- Python
- pandas
- matplotlib / seaborn
- Jupyter Notebook

## 📁 Files
- `Blinkit Analysis.ipynb`
- `README.md`
        
