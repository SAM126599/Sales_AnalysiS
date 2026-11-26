# Sales_AnalysiS
Sales Performance Analysis and Business Insights
Sales Performance Analysis and Business Insights – Tech

Exploratory data analysis (EDA) and sales performance analysis of the Superstore order dataset (Jan 2015 – Dec 2018), built with Python. The project covers data cleaning, KPI calculation, 20+ visualizations, business insights, five data-driven recommendations, and an interactive Plotly dashboard.

Data note: The dataset contains order, customer, location, product and Sales columns only. It has no Profit, Quantity, Discount or website-traffic columns, so Profit, Profit Margin and Quantity KPIs are reported as not available and no conversion rate is calculated. Nothing is simulated or estimated. If you add those columns to the CSV, the notebook detects them automatically and switches the related KPIs on.

Project objective

Analyse sales by region, product category, product and time period to identify trends, top and low performers and seasonal patterns, and to suggest practical ways to grow sales.

Repository contents
File	Description
Sales_Analysis.ipynb	Full notebook: cleaning, EDA, KPIs, charts, insights, recommendations
Sales_Dashboard.html	Interactive Plotly dashboard with filters (date, region, category, segment, product search)
Sales_Dashboard_A4.pdf	One-page A4 landscape version of the dashboard, ready to print or share
superstore_final_dataset__1_.csv	Source data (9,800 rows, 18 columns)
What the analysis covers
Data cleaning: day-first date parsing, duplicate removal, standardised product names per Product ID, validation of sales values and dates, postal-code formatting, derived Year / Quarter / Month / Revenue columns. Every step is explained in the notebook.
KPIs: Total Revenue, Total Orders, Average Order Value, Monthly Revenue Growth, Sales Growth Rate (YoY and CAGR), Top and Lowest Product. Profit, Margin and Quantity are computed only if those columns exist.
EDA: regions, categories and sub-categories, top and bottom 10 products, monthly / quarterly / yearly trends, seasonality, states, customer segments, shipping modes, customer concentration.
Visualizations: KPI cards, bar charts, horizontal bar charts, line charts, donut chart, region × month heatmap, scatter plot, distribution plots.
Key findings
Metric	Result
Total revenue	$2,261,255
Total orders / customers	4,922 / 793
Average order value	$459
Revenue growth	2016: −4.2%, 2017: +30.6%, 2018: +20.3% (CAGR 14.6%)
Top region	West – $710,220 (31.4%)
Lowest region	South – $389,151 (17.2%)
Top category by revenue	Technology – $827,456 (36.6%)
Top product	Canon imageCLASS 2200 Advanced Copier – $61,600
Strongest months (avg.)	November, December, September
Seasonality	Q4 = 38.5% of revenue; Q1 = 15.5%

Other observations: average order value fell from $506 (2015) to $435 (2018) while order count grew from 947 to 1,661; the top 20% of products generate 77.5% of revenue; California and New York together contribute about one third of revenue.

Recommendations
Grow customer reach in South and the weakest Central states through acquisition campaigns (South's order value is already higher than West's; it has fewer customers).
Rationalise the long tail of low-selling products by using them as bundle add-ons and retiring near-zero items after checking holding costs.
Plan inventory and staffing around seasonality (build up before September and November; use January–February for clearance and B2B outreach).
Capture Profit, Discount and Quantity data first, then optimise pricing and discounts on real margins.
Bundle, cross-sell and retain top customers to lift average order value.

Full explanation (problem, action, expected benefit) is in the notebook and the dashboard. No numeric improvement targets are given because the data does not support them.

Tech stack

Python · Pandas · NumPy · Matplotlib · Seaborn · Plotly · Jupyter Notebook / Google Colab

How to run
bash
# 1. Clone the repository
git clone <your-repo-url>
cd <your-repo-folder>

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn plotly jupyter

# 3. Launch the notebook (keep the CSV in the same folder)
jupyter notebook Sales_Analysis.ipynb

Google Colab: upload the notebook and the CSV, then run all cells. The notebook looks for the file in the working folder and in /content/.
link:- https://colab.research.google.com/drive/1sSDfFdKcpJ7X6GgTezHTA9qafIdgRAO7?usp=sharing

Notes and limitations
Revenue is the Sales column; there is no price × quantity data.
An "order" is a unique Order_ID; one order can contain several product lines.
Profitability views (profit trend, revenue vs profit, high-revenue / low-margin products) cannot be produced from this file. The notebook uses clearly labelled substitutes (order counts, revenue vs orders) instead.
Insights describe patterns in the data; they are observations, not proven causes.

Author
Samarth S. Modi.

License

Add a license of your choice (for example MIT).
