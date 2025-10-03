<img width="2135" height="1200" alt="image" src="https://github.com/user-attachments/assets/319eebc4-a4c2-4a62-9b48-c20001e16745" />OLAP Assignment 
Whitney Gituara - 528
📌 Project Title and Description
This project is a comprehensive demonstration of Online Analytical Processing (OLAP) concepts using Python (Pandas, Matplotlib, Seaborn) and SQLite as a lightweight database engine.
The assignment simulates how a data warehouse is structured and how OLAP architectures (ROLAP, MOLAP, HOLAP) can be applied to analyze business data.
By the end of this project, you will:
•	Understand what a data warehouse schema looks like.
•	See how ROLAP, MOLAP, and HOLAP work in practice.
•	Learn OLAP operations (Slice, Dice, Roll-up, Drill-down) through SQL queries and Python analysis.
•	Visualize real business insights using Python charts.
This README is written with detailed explanations for beginners, so anyone can pick it up and understand how OLAP works from scratch.
________________________________________
🗂 Schema Design (Star Schema)
In OLAP, a star schema is one of the most popular data warehouse designs.
It consists of:
•	Fact Table: Stores measurable events (e.g., sales, revenue).
•	Dimension Tables: Store descriptive details (e.g., product information, dates).
In this project, we use three tables:
________________________________________
1. products (Dimension Table)
Stores product information.
Column	Type	Description
product_id	INTEGER	Primary key, unique product ID
category	TEXT	Product category (e.g., Clothing, Electronics)
name	TEXT	Name of the product
price	REAL	Price per unit
📌 Example Rows:
product_id	category	name	price
1	Electronics	Laptop	900
2	Clothing	Shirt	30
3	Footwear	Nike	80
________________________________________
2. dates (Dimension Table)
Stores calendar-related details for analysis.
Column	Type	Description
date	TEXT	Unique date (YYYY-MM-DD)
year	INTEGER	Year (e.g., 2025)
quarter	INTEGER	Quarter of the year (1–4)
month	INTEGER	Month (1–12)
📌 Example Rows:
date	year	quarter	month
2025-01-15	2025	1	1
2025-02-10	2025	1	2
2025-03-05	2025	1	3
________________________________________
3. sales (Fact Table)
Records actual sales transactions.
Column	Type	                      Description
sale_id	        INTEGER	                 Unique sale ID
date	       TEXT	                 Foreign key referencing dates.date
product_id	       INTEGER	                 Foreign key referencing products.product_id
quantity	       INTEGER	                 Units sold
revenue	       REAL	                 Quantity × Price
📌 Example Rows:
sale_id			date				product_id				quantity			revenue
1			2025-01-15				1				2			1800
2			2025-01-15				2				5			150
3			2025-02-10				3				3			240
________________________________________
🧩 OLAP Architectures
There are three major OLAP architectures, each with its strengths:
________________________________________
🔹 1. ROLAP (Relational OLAP)
•	Data remains in the relational database (SQLite).
•	Queries are performed using SQL statements.
•	Flexible, but can be slower for very large datasets.
Example: Average Revenue by Category
SELECT p.category, AVG(s.revenue) as avg_revenue
FROM sales s
JOIN products p ON s.product_id = p.product_id
GROUP BY p.category;
✅ Output:
category	avg_revenue
Electronics	1250
Clothing	200
Footwear	300

 	
________________________________________
🔹 2. MOLAP (Multidimensional OLAP)
•	Data is pre-aggregated and stored in a multidimensional cube.
•	Implemented in Python using Pandas pivot tables.
•	Very fast for slicing, dicing, and summarizing data.
Example: Quantity Sold by Category × Quarter
molap_cube = pd.pivot_table(
    sales.merge(products, on="product_id").merge(dates, on="date"),
    values="quantity",
    index="category",
    columns="quarter",
    aggfunc="sum",
    fill_value=0
)
✅ Output (MOLAP Cube):
Category	Q1	Q2	Q3	Q4
Electronics	50	30	20	40
Clothing	70	60	45	25
Footwear	20	35	40	50
________________________________________
🔹 3. HOLAP (Hybrid OLAP)
•	Combines ROLAP’s flexibility with MOLAP’s speed.
•	Detailed records are stored in SQL (ROLAP).
•	Aggregated summaries are stored in Python dataframes (MOLAP).
Example: Revenue by Category and Year
holap_summary = detail_df.groupby(['category', 'year'])['revenue'].sum().reset_index()
✅ Output:
category	year	total_revenue
Electronics	2025	25,000
Clothing	2025	10,000
Footwear	2025	15,500
________________________________________
🔄 OLAP Operations
OLAP supports 4 main operations to explore data from different perspectives:
Operation	Meaning	Example
Slice	Fix one dimension to focus on a single value	Sales in January only
Dice	Filter on multiple dimensions	Electronics sales in Q1 of 2025
Roll-Up	Aggregate to a higher level	Monthly revenue → Quarterly revenue
Drill-Down	Break into finer detail	Revenue by Year → by Quarter → by Month


		
________________________________________
📊 Visualizations
Visualization makes OLAP results more interpretable.
This project includes at least 2 plots, but you can add more.
Example 1: Bar Plot (Average Revenue by Category)
sns.barplot(data=revenue_by_cat, x="category", y="revenue", palette="Blues_d")

 
Example 2: Heatmap (MOLAP Cube)
sns.heatmap(molap_cube, annot=True, cmap="Blues", fmt="d")
________________________________________
⚙️ How to Run the Project
1.	Clone the repository:
git clone https://github.com/your-username/OLAP_Assignment.git
cd OLAP_Assignment
2.	Install dependencies:
pip install pandas numpy matplotlib seaborn
3.	Run the script:
python OLAP_Assignment_m.py
4.	Outputs:
•	Database schema is created.
•	Sample data is inserted.
•	OLAP operations are executed.
•	Visualizations are generated and displayed.
________________________________________
🧑‍🏫 Key Takeaways 
•	Data Warehouse: A system for reporting and analyzing data.
•	Star Schema: A schema with a central fact table and surrounding dimension tables.
•	ROLAP: SQL-based, flexible but slower.
•	MOLAP: Cube-based and very fast summaries.
•	HOLAP: Combines both approaches.
•	Slice/Dice/Roll-Up/Drill-Down: Core OLAP operations for exploring data.
 
________________________________________
📌 Author
Whitney Gituara 
School ID: 528
Course: Data Warehousing and Mining
________________________________________


