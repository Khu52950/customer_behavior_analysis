Customer Shopping Behavior Analysis
An end-to-end data analytics project exploring customer purchasing patterns, product performance, subscription trends, and spending behavior. The project converts raw retail data into actionable business insights using Python, PostgreSQL, and Power BI.
Overview
The objective is to identify customer preferences, compare spending across customer segments, evaluate product categories, and uncover opportunities to improve customer engagement and revenue.
Dataset
- Source: Customer Shopping Behavior dataset (CSV)
- Records: 3,900 customer records
- Categories: Clothing, Accessories, Footwear, and Outerwear
- Key attributes: Customer ID, age, gender, product category, purchase amount, review rating, discount status, subscription status, shipping type, and previous purchases.
Tools & Technologies
Tool	Purpose
Python & Pandas	Data loading, EDA, cleaning, and feature engineering
Jupyter Notebook	Documenting and executing Python analysis
PostgreSQL & pgAdmin	Data storage, SQL queries, and business analysis
SQLAlchemy & psycopg2	Connecting Python to PostgreSQL
Power BI & DAX	Interactive dashboard and KPI calculations
Microsoft Word	Analytical report and business recommendations
Gamma	Project presentation
Project Workflow
1. Data loading: Import the CSV dataset into Python using Pandas.
2. Exploratory Data Analysis (EDA): Inspect dataset dimensions, data types, missing values, and distributions.
3. Data cleaning: Standardize column names, handle missing ratings using category-wise median imputation, and check for redundant columns.
4. Feature engineering: Convert purchase frequency labels into approximate numeric day intervals.
5. SQL analysis: Load the cleaned dataset into PostgreSQL and analyze customer spending, discounts, subscriptions, shipping preferences, customer segments, and top products using aggregate functions, subqueries, CTEs, and window functions.
6. Dashboard: Build an interactive Power BI dashboard with DAX measures, charts, and slicers.
7. Reporting: Summarize findings and recommendations in a written report and prepare a presentation using Gamma.
Power BI Dashboard
The dashboard includes:
- Total customer count, average purchase amount, and average review rating.
- Customer subscription distribution.
- Revenue and purchase volume by product category.
- Interactive filters for subscription status, gender, product category, and shipping type.
<!-- Upload your dashboard screenshot as dashboard.png in the repository root, then uncomment the next line:
![Customer Shopping Behavior Dashboard](dashboard.png)
-->Results & Key Insights
Metric	Result
Customer records	3,900
Average purchase amount	$59.76
Average review rating	3.75 / 5
Subscribers	27%
Non-subscribers	73%
- Clothing leads in both revenue and purchase volume, followed by Accessories, Footwear, and Outerwear.
- The large non-subscriber segment presents an opportunity to test targeted subscription offers.
- The average review rating provides a baseline for identifying product-level improvement opportunities.
Note: Subscription percentages are rounded. Findings are based on the dashboard and do not establish causal relationships. Imputed ratings are estimates, not original customer feedback.
Project Files
Suggested repository structure (adjust filenames to match your uploaded files):
customer-shopping-behavior-analysis/
├── customer_shopping_behavior.csv
├── customer_shopping_behavior_analysis.ipynb
├── customer_analysis.sql
├── customer_dashboard.pbix
├── dashboard.png
├── project_report.pdf
├── presentation.pptx
└── README.md
How to Run
1. Clone or download this repository and open the project folder.
2. Install the required Python libraries:
   pip install pandas sqlalchemy psycopg2-binary notebook
3. Start Jupyter Notebook:
   jupyter notebook
4. Open the analysis notebook and run the data-loading, EDA, and cleaning cells.
5. Create a PostgreSQL database, update the notebook with your local connection details, and transfer the cleaned DataFrame to the database. Enter your password securely; never commit database credentials to GitHub.
6. Open pgAdmin and execute the SQL queries against the imported customer table. Verify that the row count is 3,900.
7. Open the Power BI file in Power BI Desktop. Update the PostgreSQL connection if required, then refresh the dataset.
8. Review the project report and Gamma presentation once added to the repository.
Database note: This project was implemented using PostgreSQL. MySQL or SQL Server can be used with an appropriate driver and SQL syntax adjustments.
Conclusion
This guided portfolio project demonstrates practical skills in Python, exploratory analysis, data cleaning, SQL, data visualization, and communicating business insights through reports and presentations.
Author
Khushi — MCA Graduate | Aspiring Data Analyst
