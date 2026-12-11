# Amazon-Sales-Data-Analysis
Amazon Sales Data Analysis using Python

An exploratory data analysis (EDA) of Amazon sales transactions from 2019 to 2022, built with Python. The project cleans the raw data, engineers new features, and uses visualizations to uncover sales trends, profitability patterns, regional performance and shipping efficiency.

Project Overview

This analysis covers 3,200 transaction records across 1,609 orders, 686 customers, 17 product categories, 11 US states and 169 cities. The goal is to understand what drives sales and profit, and to find where the business can improve its margins.

Dataset
Column	Description	Data Type
Order ID	Unique order identifier	object (text)
Order Date	Date the order was placed	datetime64
Ship Date	Date the order was shipped	datetime64
EmailID	Customer email	object (text)
Category	Product category	object (text)
Product Name	Name of the product	object (text)
Sales	Sales amount ($)	float64
Quantity	Units sold	int64
Profit	Profit amount ($)	float64
Country	Extracted from Geography	object (text)
City	Extracted from Geography	object (text)
State	Extracted from Geography	object (text)
Month	Month name from Order Date	object (text)
Ship Time	Days between order and shipment	int64
Objectives
Clean and prepare the raw sales data, handling missing values and creating derived features (Country, City, State, Month, Ship Time).
Evaluate overall performance through total sales, profit, quantity sold and profit margin.
Analyse yearly and monthly trends to identify growth patterns and seasonality.
Identify the top and bottom performing product categories and individual products.
Compare performance across states and cities to find high-value and loss-making markets.
Assess shipping efficiency using order-to-shipment time.
Identify top customers and give data-driven recommendations to improve profitability.
Tools & Libraries
Python 3
pandas and NumPy for data cleaning and analysis
Matplotlib and Seaborn for visualization
Jupyter Notebook
Data Preparation
Removed rows with missing values (Order Date, EmailID and Product Name)
Split the Geography column into Country, City and State using str.split(",", expand=True)
Created Month from Order Date
Created Ship Time as Ship Date - Order Date (in days)
Key Findings
Overall performance: $725.3K in sales and $108.4K in profit across 12,255 units, a 14.9% profit margin.
Growth: Sales grew about 69% from 2019 ($147.9K) to 2022 ($250.6K), while profit more than doubled ($20.1K to $43.9K).
Seasonality: November and December together contribute about 29% of annual sales. January and February are the weakest months.
Products: Chairs and Tables have high sales but very low margins (about 4% and 1.7%). Machines and Bookcases are loss-making. Copiers, Paper, Labels and Accessories are the most profitable.
Losses: 318 unprofitable transactions total roughly $22.7K in losses.
Geography: California (63%) and Washington (19%) generate about 82% of sales. Colorado, Arizona and Oregon operate at a combined loss of about $11.2K.
Shipping: Orders ship in about 3.9 days on average (maximum 7 days).
Conclusion & Recommendations

The business is growing and profitable, but the biggest gains are likely to come from fixing low-margin products and underperforming regions rather than from increasing sales volume alone.

Review pricing and discount strategy for Tables, Chairs, Machines and Bookcases.
Prioritise and promote high-margin categories such as Copiers, Paper and Accessories.
Investigate the cost and discount structure in loss-making states and products.
Run targeted campaigns in January and February to reduce seasonal dips.
Strengthen retention of top-spending customers through loyalty programmes.
Repository Structure
├── Amazon_Sales_Analysis.ipynb   # Main analysis notebook
├── data/
│   └── Amazon_Sales_Data.xlsx    # Dataset
└── README.md
How to Run
Clone the repository:
bash
git clone https://github.com/YOUR-USERNAME/Amazon-Sales-Data-Analysis.git
cd Amazon-Sales-Data-Analysis
Install the required libraries:
bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
Launch Jupyter Notebook and open the analysis file:
bash
jupyter notebook Amazon_Sales_Analysis.ipynb
Run all cells (Kernel, then Restart & Run All).
Author

Your Name LinkedIn | GitHub
