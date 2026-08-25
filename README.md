**TechMart Sales & Business Intelligence Dashboard**

An interactive Power BI dashboard built to transform raw retail sales data into actionable business insights developed as part of the **AtomCamp Data Analytics Bootcamp**.

The project covers the full analytics workflow: data cleaning, star-schema data modeling, DAX measures, and interactive dashboard design across four business-focused report pages.

---

## 📌 Project Overview

TechMart is a fictional retail business. This dashboard analyzes its sales data to help management understand:

- Sales and profit performance
- Product and category performance
- Store and regional performance
- Customer behavior
- Operational efficiency
- Employee performance
- Sales channels and order types
- Payment methods and order status
- Year-over-year business growth

Rather than just presenting numbers, the dashboard is designed to turn data into a **business story** that supports decision-making.

---

## 🛠️ Tools & Technologies

| Category | Tools |
|---|---|
| BI Platform | Power BI Desktop |
| Data Prep | Power Query |
| Calculations | DAX |
| Data Modeling | Star Schema |
| Supporting Tools | Microsoft Excel |

---

## 🔄 Project Workflow

### 1. Data Cleaning
Prepared using Power Query:
- Handled missing and blank values
- Removed duplicate records
- Corrected data types
- Cleaned text fields and standardized inconsistent values
- Validated date fields
- Checked for invalid or negative values

### 2. Data Modeling
Built a **Star Schema** for efficient filtering and analysis:

**Fact Table**
- `FactSales`

**Dimension Tables**
- `DimDate`
- `DimCustomer`
- `DimEmployee`
- `DimProduct`
- `DimPromotion`
- `DimStore`
- `DimSupplier`

The fact table connects to each dimension table to support cross-filtering and multi-angle analysis.

### 3. DAX Measures
Key business KPIs calculated with DAX, including:

`Total Gross Sales` · `Total Net Sales` · `Total Profit` · `Profit Margin %` · `Total Orders` · `Total Customers` · `Average Order Value` · `Average Customer Rating` · `Total Discount` · `Total Quantity Sold` · `Average Processing Time` · `Average Delivery Time` · `YTD Sales` · `MTD Sales` · `QTD Sales` · `Previous Year Sales` · `YoY Growth %`

---

## 📑 Dashboard Pages

### 1️⃣ Executive Sales Overview
High-level view of overall business performance.

<img width="1288" height="718" alt="Image" src="https://github.com/user-attachments/assets/b44eece6-4301-4148-93de-98da5add80d5" />

**KPIs:** Total Net Sales · Total Profit · Total Orders · Total Tax

**Visuals:** Yearly sales & profit trend, monthly sales trend, sales by payment method, sales by product category, sales by order type, YoY growth

**Answers:** Is the business growing? Which year performed best? Are there seasonal patterns? Are customers shifting to digital payments? Which categories drive the most revenue?

### 2️⃣ Store & Product Performance
Focus on products, brands, stores, and geography.

<img width="1295" height="725" alt="Image" src="https://github.com/user-attachments/assets/565e1626-1c8c-473f-a8ce-1540ea977feb" />

**KPIs:** Total Net Sales · Total Profit · Total Quantity Sold · Average Customer Rating · Total Orders

**Visuals:** Top 10 products by net sales, sales by category, sales by brand, store performance, regional/province sales

**Answers:** Which products/categories/brands perform best? Which stores and regions contribute the most revenue?

### 3️⃣ Customer & Operational Insights
Focus on customer behavior and operations.

<img width="1290" height="718" alt="Image" src="https://github.com/user-attachments/assets/d7576e8d-c48b-4111-aa28-e0bffdf4bb81" />

**KPIs:** Total Customers · Average Customer Rating · Average Processing Time · Average Delivery Time · Total Discount

**Visuals:** Membership analysis, rating by category, delivery time vs. rating, promotion performance, supplier performance

**Answers:** Which membership tiers are most valuable? Does delivery time affect satisfaction? Which promotions and suppliers perform best?

### 4️⃣ Regional Growth, Workforce & Channel Performance
Focus on regions, employees, channels, and order status.

<img width="1291" height="722" alt="Image" src="https://github.com/user-attachments/assets/222c8da8-c385-4b37-ac2d-8aac1783d3d6" />

**KPIs:** Total Net Sales · Total Profit · YoY Growth % · Total Orders · Total Customers

**Visuals:** Regional sales performance, sales by order type, top employees, order status distribution, warranty/brand analysis, regional growth trend

**Answers:** Which regions and channels drive growth? Who are the top-performing employees? How are brands performing across warranty categories?

---

## 📈 Dashboard Features

Interactive KPI cards · Slicers · Bar/column/line charts · Donut charts · Treemaps · Maps · Scatter plots · Top-N filters · Cross-filtering · Page navigation

---

## 🎯 Key Learning Outcomes

- Data cleaning with Power Query
- Building a Star Schema and fact-dimension relationships
- Writing DAX measures and time-intelligence calculations
- Designing interactive, slicer-driven Power BI dashboards
- Top-N analysis and data storytelling
- Translating business questions into visualizations

---

## 🧠 What I Learned

The biggest lesson: data analysis isn't just about making charts. The real work is understanding the business question first, preparing the data correctly, building a reliable model, and then choosing visualizations that actually answer the question. Working through date relationships, DAX logic, and data inconsistencies made this a genuinely hands-on learning experience.

---

## 📂 Project Structure

```
TechMart-PowerBI-Dashboard/
│
├── README.md
│
├── Data/
│   └── TechMart Dataset
│
├── PowerBI/
│   └── TechMart_Sales_Dashboard.pbix
│
├── Documentation/
│   └── Project Documentation.pdf
│
└── Screenshots/
    ├── Executive Sales Overview.png
    ├── Store Product Performance.png
    ├── Customer Operational Insights.png
    └── Regional Growth Workforce Channel.png
```

---

## 👩‍💻 Project Context

| | |
|---|---|
| **Project Type** | Data Analytics / Business Intelligence |
| **Learning Platform** | AtomCamp |
| **Tool** | Microsoft Power BI |
| **Focus** | Sales Analytics & Business Intelligence |

Completed as a hands-on AtomCamp class activity to strengthen practical skills in Power BI, data modeling, DAX, and business-oriented data visualization.

---

## Conclusion

The TechMart dashboard shows how raw transactional data can be transformed into an interactive analytical solution — helping stakeholders understand sales, customers, products, operations, employees, and regional performance.

**Raw data → Clean data → Data model → DAX → Insights → Business decisions**
