# Inventory Management Analysis

A practical, end‑to‑end inventory analysis project where I used SQL and Power BI to understand stock behavior, product performance, and overall inventory health for a fictional company called **FitCapacity**. The goal was simple: figure out what’s selling, what’s not, where stockouts happen, and how inventory decisions can be improved.

Built with SQL, Power BI, and a genuine interest in making messy data make sense.

---

## 🚀 What This Project Covers

- SQL queries to extract and clean inventory, production, and sales data  
- Power BI dashboards to visualize stock levels, product performance, and trends  
- KPI calculations like stock turn, on‑time production, COGS, and ABC/XYZ classification  
- A clean data model (star schema) for better reporting  
- Insights that help reduce stockouts and optimize inventory levels  

This is the kind of analysis every operations or supply chain team wishes they had on hand.

---

## 🧰 Tech Stack

- **SQL** (views, joins, aggregations)
- **Power BI** (DAX, data modeling, visuals)
- **Power Query**
- **AdventureWorks 2019 dataset**

---

## 📊 Dataset

The data comes from the AdventureWorks 2019 database.  
I pulled the relevant tables, created SQL views, and imported them into Power BI for modeling and analysis.

A few of the key tables/views used:

- Product  
- SalesOrderDetail  
- WorkOrder  
- WorkOrderRouting  
- Inventory views  
- Calendar table (created in Power BI)

---

## 🛠️ How I Built It

### **1. SQL Data Extraction**
I wrote SQL queries to pull the right fields, clean the data, and create reusable views.

Example views and scripts are included in the repo:

```
inventory_queries.sql
```

### **2. Power BI Data Modeling**
I built a star schema with:

- **7 dimension tables**
- **2 fact tables**

This made the DAX calculations cleaner and the visuals more accurate.

```
Datamodel1.png
Datamodel2.png
```

### **3. DAX + KPIs**
Some of the KPIs I calculated:

- **COGS**
- **Cycle Time**
- **On‑Time Production %**
- **Stock Turn**
- **ABC / XYZ Classification**

These helped identify high‑value items, slow movers, and risky inventory categories.

---

## 📈 Dashboards

The report includes four pages:

- **Inventory Overview**
- **Product Performance**
- **Sales Trends**
- **Insights Page**

Each page is interactive, with navigation buttons, tooltips, and slicers.

Screenshots:

```
InventoryPage.png
ProductPage.png
SalesPage.png
InsightPage.png
```

---

## 🔍 Key Insights

- Stock turn ratio is **42%**, indicating slow‑moving inventory  
- Only **0.73%** of products are actually in stock — major stockout issues  
- **93%** of products need replenishment  
- Bikes drive the highest revenue and inventory value  
- On‑time production is **48%**, showing room for operational improvement  
- ABC/XYZ analysis highlights high‑value items with unpredictable demand  

---

## 💡 Recommendations

- Increase production efficiency to improve on‑time delivery  
- Adjust reorder points and safety stock levels to reduce stockouts  
- Focus on high‑value, uncertain‑demand items (AZ category)  
- Bundle complementary products during peak seasons  
- Conduct regular inventory audits to avoid overstocking or shortages  

---

## 📁 Project Structure

```bash
inventory-management-analysis/
│
├── inventory_queries.sql            # SQL scripts and views
├── README.md                        # Project overview
├── Datamodel1.png                   # Auto-generated model
├── Datamodel2.png                   # Custom star schema
├── InventoryPage.png                # Dashboard screenshots
├── ProductPage.png
├── SalesPage.png
├── InsightPage.png
├── SQL_view.png
├── SQL_PWBI.png
├── SQL_Tables.png
└── Warehousepic.jpg                 # Cover image
```

---

## 🤝 Contributing

If you have ideas to improve the visuals or KPIs, feel free to open a PR.  
Keep it clean, simple, and helpful.

---

## 💬 Acknowledgments

Shoutout to the data community and everyone who enjoys turning raw data into real insights.

Made with ❤️ by Arnav Gholap
