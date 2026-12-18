<h1 align="center">🍕 Pizza Sales Analysis: Excel and Power BI Dashboards</h1>

<p align="center">
  <b>Revenue KPIs, busiest days and hours, category and size analysis, and best and worst sellers for a full year of pizza orders.</b><br>
  A data analytics project built with SQL, Python, Microsoft Excel and Power BI.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SQL-Queries-4479A1?logo=mysql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/Python-Jupyter%20Notebook-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Excel-Dashboard-217346?logo=microsoft-excel&logoColor=white" alt="Excel">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/Data-2015-5B3A92" alt="Data 2015">
  <img src="https://img.shields.io/badge/Domain-Retail%20%2F%20Food-EB6E4B" alt="Domain">
</p>

<hr>

<h2>📑 Table of Contents</h2>

<ol>
  <li><a href="#overview">Overview</a><br></li>
  <li><a href="#problem">Problem Statement</a><br></li>
  <li><a href="#features">Features</a><br></li>
  <li><a href="#tools">Tools I Used</a><br></li>
  <li><a href="#results">Results and Discussion</a><br></li>
  <li><a href="#limits">Limitations</a><br></li>
  <li><a href="#future">Future Scope</a><br></li>
  <li><a href="#run">How to Run This Project</a><br></li>
  <li><a href="#acknowledgements">Acknowledgements</a><br></li>
  <li><a href="#conclusion">Conclusion</a></li>
</ol>

<hr>

<h1 id="overview">🔎 Overview</h1>

<h3>Welcome to Pizza Sales Analysis.</h3>

<p>
Every restaurant collects thousands of orders, but the real value is in the patterns behind them.
This project analyses a full year of pizza sales (<b>01-Jan-2015 to 31-Dec-2015</b>) using four tools:
<b>SQL</b> for querying the data, <b>Python (Jupyter Notebook)</b> for data cleaning and analysis,
<b>Microsoft Excel</b> for a pivot-based dashboard and <b>Power BI</b> for an interactive report.
</p>

<p>
The results show <b>total revenue</b>, <b>order trends by day, month and hour</b>, <b>sales by category and size</b>, and the <b>top and bottom selling pizzas</b>.
The repository contains the raw CSV data, the notebook, the SQL queries and both dashboards.
</p>

<br>

<h1 id="problem">📌 Problem Statement</h1>

<p>
A restaurant owner often does not know which days and hours are busiest, which pizzas bring in the most revenue, or which items are not selling.
Without this knowledge, staffing, stock and marketing decisions are based on guesswork.
This project turns raw order data into clear KPIs and visuals so that the business can plan peak hours, promote the right products and improve the menu.
</p>

<br>

<h1 id="features">✨ Features</h1>

<table align="center">
  <thead>
    <tr><th align="left">Module</th><th align="left">What it does</th></tr>
  </thead>
  <tbody>
    <tr><td><b>💰 KPI Cards</b></td><td>Shows total revenue, average order value, total pizzas sold, total orders and average pizzas per order.</td></tr>
    <tr><td><b>📅 Daily, Monthly &amp; Hourly Trends</b></td><td>Shows orders by day of the week, by month and by hour of the day to find peak periods.</td></tr>
    <tr><td><b>🍽️ Sales by Category</b></td><td>Compares Classic, Supreme, Chicken and Veggie pizzas by share of sales and pizzas sold.</td></tr>
    <tr><td><b>📏 Sales by Size</b></td><td>Shows the share of sales for Regular, Medium, Large, X-Large and XX-Large pizzas.</td></tr>
    <tr><td><b>🏆 Best &amp; Worst Sellers</b></td><td>Lists the top 5 and bottom 5 pizzas by total pizzas sold.</td></tr>
    <tr><td><b>🗄️ SQL Analysis</b></td><td>SQL queries that answer the main business questions: KPIs, daily and monthly trends, category and size share, and best and worst sellers.</td></tr>
    <tr><td><b>🐍 Python Analysis</b></td><td>Jupyter Notebook that loads the CSV, cleans the data and performs the analysis step by step.</td></tr>
    <tr><td><b>🎛️ Interactive Filters</b></td><td>Timeline slicer in Excel and date range and page navigation in Power BI.</td></tr>
  </tbody>
</table>

<br>

<h1 id="tools">🛠️ Tools I Used</h1>

<table align="center">
  <thead>
    <tr><th align="left">Tool</th><th align="left">Purpose</th></tr>
  </thead>
  <tbody>
    <tr><td><b>🗄️ SQL</b></td><td>Writing queries to calculate KPIs, order trends, sales by category and size, and best and worst sellers</td></tr>
    <tr><td><b>🐍 Python (Jupyter Notebook)</b></td><td>Data loading, cleaning, exploration and analysis</td></tr>
    <tr><td><b>📗 Microsoft Excel</b></td><td>Data cleaning, Pivot Tables, Pivot Charts, Slicers and Timeline filter</td></tr>
    <tr><td><b>📊 Power BI</b></td><td>Interactive dashboard with KPI cards, charts and page navigation</td></tr>
    <tr><td><b>🔀 Git &amp; GitHub</b></td><td>Version control and sharing the project</td></tr>
  </tbody>
</table>

<br>

<h1 id="results">📈 Results and Discussion</h1>

<h2>1️⃣ SQL and Python Analysis</h2>
<p>
The same business questions were answered in <b>SQL</b> (<code>PIZZA SALES SQL QUERIES.docx</code>) and in <b>Python</b> (<code>pizza sales Analysis Project.ipynb</code>).
The results match the dashboards below, which shows that the numbers are consistent across all four tools.
</p>

<hr>

<h2>2️⃣ Power BI Dashboard</h2>
<p>
The Power BI report has a <b>Home</b> page with KPI cards and charts, and a <b>Best / Worst Sellers</b> page.
It covers the full year, from <b>01-01-2015 to 31-12-2015</b>.
</p>
<p align="center">
  <img src="https://github.com/Sneha-AT12/Pizza-Sales-Analysis/blob/main/Images/Screenshot%202026-12-18%20231349.png?raw=true" width="850" alt="Power BI pizza sales dashboard">
</p>
<p align="center"><i>Power BI dashboard with KPIs, order trends, and sales by category and size.</i></p>

<hr>

<h2>3️⃣ Excel Dashboard</h2>
<p>
The Excel dashboard shows the same KPIs along with the hourly trend, the top 5 and bottom 5 sellers, and a <b>Timeline slicer</b> to filter by month.
</p>
<p align="center">
  <img src="https://github.com/Sneha-AT12/Pizza-Sales-Analysis/blob/main/Images/Screenshot%202026-12-18%20231123.png?raw=true" width="850" alt="Excel pizza sales dashboard">
</p>
<p align="center"><i>Excel dashboard with daily and hourly trends and best and worst sellers.</i></p>

<hr>

<h2>4️⃣ Key Performance Indicators</h2>

<table align="center">
  <thead>
    <tr><th align="left">KPI</th><th align="left">Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Total revenue</td><td>$817,860</td></tr>
    <tr><td>Average order value</td><td>$38.31</td></tr>
    <tr><td>Total pizzas sold</td><td>49,574</td></tr>
    <tr><td>Total orders</td><td>21,350</td></tr>
    <tr><td>Average pizzas per order</td><td>2.32</td></tr>
  </tbody>
</table>

<hr>

<h2>5️⃣ Busiest Days and Times</h2>
<ul>
  <li><b>Friday</b> is the busiest day with <b>3,538 orders</b>, followed by Thursday (3,239) and Saturday (3,158). Sunday is the slowest (2,624).</li>
  <li>Orders peak at <b>lunch (12:00 to 13:00)</b> and in the <b>evening (5 PM to 8 PM)</b>. The busiest hour is <b>12 PM with 2,520 orders</b>.</li>
  <li><b>July</b> is the best month (1,935 orders) and <b>October</b> is the slowest (1,646 orders).</li>
</ul>

<hr>

<h2>6️⃣ Sales by Category and Size</h2>

<table align="center">
  <thead>
    <tr><th align="left">Category</th><th align="left">Share of Sales</th><th align="left">Pizzas Sold</th></tr>
  </thead>
  <tbody>
    <tr><td>Classic</td><td>26.91%</td><td>14,888</td></tr>
    <tr><td>Supreme</td><td>25.46%</td><td>11,987</td></tr>
    <tr><td>Chicken</td><td>23.96%</td><td>11,050</td></tr>
    <tr><td>Veggie</td><td>23.68%</td><td>11,649</td></tr>
  </tbody>
</table>

<br>

<table align="center">
  <thead>
    <tr><th align="left">Size</th><th align="left">Share of Sales</th></tr>
  </thead>
  <tbody>
    <tr><td>Large</td><td>45.89%</td></tr>
    <tr><td>Medium</td><td>30.49%</td></tr>
    <tr><td>Regular</td><td>21.77%</td></tr>
    <tr><td>X-Large</td><td>1.72%</td></tr>
    <tr><td>XX-Large</td><td>0.12%</td></tr>
  </tbody>
</table>

<p>
The <b>Classic</b> category and <b>Large</b> size contribute the most to sales.
</p>

<hr>

<h2>7️⃣ Best and Worst Sellers</h2>

<table align="center">
  <thead>
    <tr><th align="left">🥇 Top 5 Best Sellers</th><th align="left">Sold</th><th align="left">👎 Bottom 5 Worst Sellers</th><th align="left">Sold</th></tr>
  </thead>
  <tbody>
    <tr><td>The Classic Deluxe Pizza</td><td>2,453</td><td>The Soppressata Pizza</td><td>961</td></tr>
    <tr><td>The Barbecue Chicken Pizza</td><td>2,432</td><td>The Spinach Supreme Pizza</td><td>950</td></tr>
    <tr><td>The Hawaiian Pizza</td><td>2,422</td><td>The Calabrese Pizza</td><td>937</td></tr>
    <tr><td>The Pepperoni Pizza</td><td>2,418</td><td>The Mediterranean Pizza</td><td>934</td></tr>
    <tr><td>The Thai Chicken Pizza</td><td>2,371</td><td>The Brie Carre Pizza</td><td>490</td></tr>
  </tbody>
</table>

<p>
The <b>Brie Carre Pizza</b> sells far less than any other pizza.
</p>

<br>

<h1 id="limits">⚠️ Limitations</h1>

<ol>
  <li><b>Single year of data:</b> the analysis covers only 2015, so long-term trends cannot be seen.</li>
  <br>
  <li><b>Descriptive only:</b> the analysis and dashboards explain what happened, but do not predict future sales.</li>
  <br>
  <li><b>No cost data:</b> revenue is analysed, but profit and ingredient costs are not.</li>
  <br>
  <li><b>Single location:</b> the data does not compare different outlets or regions.</li>
</ol>

<br>

<h1 id="future">🚀 Future Scope</h1>

<ol>
  <li><b>Sales forecasting</b> with time series models.</li>
  <br>
  <li><b>Profit analysis</b> by adding ingredient and operating costs.</li>
  <br>
  <li><b>Customer insights</b> such as repeat orders and customer segments.</li>
  <br>
  <li><b>Live dashboard</b> connected to a database with automatic refresh.</li>
  <br>
  <li><b>Menu optimisation</b> using sales trends to improve or remove low performers.</li>
</ol>

<br>

<h1 id="run">▶️ How to Run This Project</h1>

<ol>
  <li>Clone the repository and open the folder:</li>
</ol>

```bash
git clone https://github.com/Sneha-AT12/Pizza-Sales-Analysis.git
cd Pizza-Sales-Analysis
```

<ol start="2">
  <li>Open <code>pizza_sales.csv</code> to see the raw data (one row per pizza ordered).</li>
  <br>
  <li>Open <code>pizza sales Analysis Project.ipynb</code> in <b>Jupyter Notebook</b> or <b>VS Code</b> and run the cells to clean and analyse the data. Install the libraries first:</li>
</ol>

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

<ol start="4">
  <li>Open <code>PIZZA SALES SQL QUERIES.docx</code>, copy the queries into your SQL tool (for example MySQL Workbench or SQL Server) and run them one by one on the imported data.</li>
  <br>
  <li>Open <code>Pizza Dashboard.xlsx</code> in <b>Excel</b> to explore the Pivot Tables and use the <b>Timeline slicer</b> to filter by month.</li>
  <br>
  <li>Open <code>Pizza Sales Dashboard.pbix</code> in <b>Power BI Desktop</b> (free to download) to explore the interactive report and switch between pages.</li>
</ol>

<h3>📁 Project Structure</h3>

```text
📦 Pizza-Sales-Analysis
 ┣ 📂 images/                                   # Screenshots used in this README
 ┃ ┣ 📄 powerbi-dashboard.png
 ┃ ┗ 📄 excel-dashboard.png
 ┣ 📄 pizza_sales.csv                           # Raw dataset
 ┣ 📄 pizza sales Analysis Project.ipynb        # Python notebook (data cleaning and analysis)
 ┣ 📄 PIZZA SALES SQL QUERIES.docx              # SQL queries
 ┣ 📄 Pizza Dashboard.xlsx                      # Excel dashboard
 ┣ 📄 Pizza Sales Dashboard.pbix                # Power BI dashboard
 ┗ 📄 README.md
```

<br>

<h1 id="acknowledgements">🙏 Acknowledgements</h1>

<p>
This project was developed by <b>Sneha</b> as a data analytics project using SQL, Python, Microsoft Excel and Power BI.
Thanks to the open-source and data analytics communities for the learning resources.
</p>

<br>

<h1 id="conclusion">✅ Conclusion</h1>

<p>
Pizza Sales Analysis turns a year of order data into clear, easy-to-read dashboards.
It shows when customers order, what they prefer and which products need attention,
so the business can plan staffing, promotions and menu changes with confidence.
</p>

<hr>

<p align="center">⭐ If you found this project useful, please consider giving it a star!</p>
