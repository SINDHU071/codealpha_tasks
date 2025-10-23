🧠 Data Analytics Mini Project

Author: Sindhu M.
Course: BSc Data Science
Tools: Python | Pandas | BeautifulSoup | yFinance | Matplotlib | Seaborn | Plotly | Streamlit

📘 Project Overview
This repository contains three core data analysis tasks that demonstrate the end-to-end data workflow — from web scraping, to exploratory data analysis (EDA), and finally data visualization.

🧾 Task 1  ---  	Web Scraping  ---	Scrape product data (laptops) from a demo e-commerce site using BeautifulSoup.
📊 Task 2  ---  	Exploratory Data Analysis (EDA)  --- 	Analyze and visualize stock market data (AAPL) using yfinance.
🌍 Task 3	 ---  Data Visualization	--- Visualize COVID-19 global data using Seaborn, Matplotlib, and Plotly.

🧩 Technologies & Libraries
Install the required libraries before running the scripts:
pip install requests beautifulsoup4 pandas yfinance matplotlib seaborn plotly streamlit

🧾 Task 1 – Web Scraping (Laptop Data)
Objective: Extract laptop product details (name, price, and description) from an e-commerce test website.

🔍 Steps Performed:
Accessed a static demo website using the requests library.
Parsed the HTML structure with BeautifulSoup.
Extracted product names, prices, and descriptions.
Stored the data into a pandas DataFrame.
Exported the results into a CSV file named webscraped_laptops.csv.

📂 Output:
✅ Data scraped successfully and saved to: /content/webscraped_laptops.csv

📊 Preview:
 Product Name       Price       Description
 Packard 255 G2     $416.99     15.6", AMD E2-3800 1.3GHz, 4GB, 500GB, Windows...
 Aspire E1-510      $306.99     15.6", Pentium N3520 2.16GHz, 4GB, 500GB, Linux

📈 Task 2 – Exploratory Data Analysis (Stock Market)
Objective: Perform EDA on Apple Inc. (AAPL) stock prices from 2022–2025 using the yfinance API.

🧠 Steps:
Downloaded stock data using yfinance.
Calculated 20-day and 50-day moving averages.
Computed daily returns.

Visualized:
Closing prices and moving averages
Daily returns distribution
Trend line
Candlestick chart (interactive Plotly visualization)

📊 Key Charts:
📉 Closing Price vs Moving Averages
🟣 Daily Returns Histogram
🔴 Closing Price Trend
🟢 Candlestick Chart (Plotly)

🌍 Task 3 – Data Visualization (COVID-19 Global Data)
Objective: Visualize COVID-19 statistics (cases, deaths, recoveries) by country and continent.

🧮 Dataset:
A CSV file containing:
Country, Continent,Total Cases, Deaths, Recovered, and Active Cases

📊 Visualizations:
Top 10 countries by total cases
Total cases vs total deaths by continent
Recovered vs active cases
Correlation heatmap
Pie chart of global case distribution

💡 Insights:
Countries with high total cases also show higher deaths.
Active cases correlate strongly with total cases.
Recovery rates vary across continents.
Top 10 countries account for a major share of global cases.

📂 Project Structure
📦 data-analytics-mini-project
 ┣ 📁 datasets
 ┃ ┗ covid19_data.csv
 ┣ 📜 task1_web_scraping.py
 ┣ 📜 task2_stock_eda.py
 ┣ 📜 task3_data_visualization.py
 ┗ 📜 README.me


Install dependencies:
pip install requests beautifulsoup4 pandas yfinance matplotlib seaborn plotly streamlit

Run the tasks:
python task1_web_scraping.py
python task2_stock_eda.py
python task3_data_visualization.py

🧠 Skills Demonstrated
✅ Data Collection (Web Scraping)
✅ Data Cleaning & Preparation
✅ Exploratory Data Analysis (EDA)
✅ Statistical Visualization
✅ Real-world Dataset Handling

🏁 Conclusion
This project demonstrates a complete data analytics workflow, from data extraction to visualization, showcasing technical and analytical proficiency using Python-based tools.
