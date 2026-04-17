📊 Retail & Financial Data Analysis Project

📌 Project Overview
This project focuses on analyzing two messy real-world datasets (Retail and Financial data) to uncover meaningful insights that can support business decision-making.
The datasets contained multiple issues such as missing values, inconsistent formats, incorrect data types, and invalid entries, which were cleaned and transformed using Python.

🧹 Data Cleaning Process
Handled missing values in key columns (Age, Customer Name, Location, Rating)
Converted incorrect data types using pd.to_numeric() and pd.to_datetime()
Standardized text data (e.g., gender, product, category)
Removed or corrected invalid entries such as:
"not_available" in Price
"abc" and "?" in Discount
Extracted date components (Year, Month, Day, Day of Week)

⚙️ Feature Engineering
New features were created to enhance analysis:
Total Sales = Price × Quantity
Discount Amount = Price × Discount (%)
Final Price = Price − Discount Amount
Final Revenue = Final Price × Quantity
Time-based features:
Month
Day of Week

📈 Exploratory Data Analysis (EDA)
Key questions explored:
Which location generates the highest revenue?
Which product category performs best?
How do sales change over time?
Does discount influence customer ratings?
What are the spending patterns in financial transactions?

📊 Key Insights

🛍 Retail Dataset
Lagos generates the highest revenue, making it the most valuable market.
Electronics contribute the largest share of revenue due to high-priced items.
Discounts do not significantly improve customer ratings.
Some locations underperform, indicating potential growth opportunities.

💳 Financial Dataset
Debit transactions dominate, indicating higher spending than inflow.
Transaction activity peaks mid-year, suggesting seasonal patterns.
Data inconsistencies highlight the importance of proper financial data validation.

📌 Business Recommendations
Focus marketing and inventory efforts on high-performing locations like Lagos.
Introduce mid-range products to increase sales volume in Electronics.
Re-evaluate discount strategies as they do not strongly impact customer satisfaction.
Improve data collection and validation processes in financial systems.

🛠 Tools & Technologies
Python
Pandas
NumPy
Matplotlib
Seaborn

📷 Visualizations
The analysis includes:
Revenue by Location
Revenue by Category
Monthly Sales Trend
Payment Method Distribution (Pie Chart)

🚀 Conclusion
This project demonstrates the importance of data cleaning, transformation, and analysis in extracting actionable insights from messy datasets. It also highlights how data-driven decisions can improve business performance.

🔗 Author
Tosin Eniola Durojaiye
Aspiring Data Analyst | Open to Data analyst, Entry Analyst and Junior Analyst opportunity 
