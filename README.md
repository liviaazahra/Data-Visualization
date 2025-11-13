# 📊 E-Commerce Sales Dashboard – Data Visualization Project

This project builds an interactive data visualization dashboard using **Google Looker Studio** to analyze 2023 e-commerce performance including sales, customers, product categories, and geographic patterns.
---
## 🔗 Link Access
https://lookerstudio.google.com/u/0/reporting/d3fc7506-937d-411a-91d4-5718ada0beda

## 🎯 Objective
- Visualize key e-commerce KPIs and trends for 2023.
- Analyze customer behavior, product performance, and country-level sales.
- Provide insights for marketing, product, and operational strategy.

---

## 📂 Dataset Description
**Order Information**
- **Order Id** — Unique identifier for each transaction.  
- **Order Date** — Date when the order was placed.  
- **Ship Date** — Date when the order was shipped.  
- **Aging** — Number of days between Order Date and Ship Date.  
- **Ship Mode** — Shipping method used (e.g., Standard Class, Second Class).

**Product Information**
- **Product Category** — High-level product category (e.g., Technology, Furniture).  
- **Product** — Name of the specific product purchased.

**Sales Metrics**
- **Sales** — Total revenue generated from the order.  
- **Quantity** — Number of units purchased.  
- **Discount** — Discount rate applied to the order.  
- **Profit** — Net profit earned after costs.  
- **Shipping Cost** — Cost associated with delivering the order.

**Customer Information**
- **Customer ID** — Unique identifier for the customer.  
- **Customer Name** — Name of the customer.  
- **Segment** — Market segment (e.g., Consumer, Corporate, Home Office).

**Geographic Information**
- **City** — Customer’s city.  
- **State** — Customer’s state.  
- **Country** — Customer’s country.  
- **Region** — Geographic region associated with the order.

**Time Feature**
- **Months** — Extracted month value from Order Date for time-series trend analysis.


---

## 📈 Visual Components
- **Score Cards:** Total Sales, Total Transactions, Unique Customers  
- **Line Chart:** Daily sales trend  
- **Table:** Top 10 products by total sales  
- **Pie Chart:** Sales by customer segment  
- **Bar Chart:** Sales by product category  
- **Geo Chart:** Sales distribution by country  

---

## ⭐ Key Insights
- Strong overall revenue with steady daily sales patterns.
- Top 10 products account for a significant portion of total sales.
- Certain customer segments contribute the most revenue.
- Some product categories outperform others.
- Sales are concentrated in specific countries.

---

## 📦 Tech Stack
Looker Studio • Google Sheets / BigQuery • Data Cleaning in Pandas

---

## 🚀 Output
A full interactive dashboard that supports real-time business decision-making.
