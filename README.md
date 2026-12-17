# 🚚 Supply Chain Control Tower & Logistics Intelligence System

An end-to-end Business Intelligence solution built using **Microsoft Power BI, Power Query and DAX** to monitor supply chain operations, analyze logistics performance, evaluate inventory risks and identify revenue leakage.

---

## 📌 Project Overview

Modern supply chains generate large volumes of operational data across customer orders, warehouse fulfillment, shipments, delivery events, inventory and product returns.

When this information is maintained across disconnected data sources, businesses struggle to monitor delivery performance, identify operational bottlenecks, control logistics costs and manage inventory efficiently.

The **Supply Chain Control Tower & Logistics Intelligence System** provides a centralized analytical solution that transforms raw operational data into actionable business insights through interactive Power BI dashboards.

## 🎯 Business Objectives

- Monitor order fulfillment and revenue performance.
- Measure On-Time Delivery (OTD) and identify delivery delays.
- Evaluate carrier performance, freight expenses and shipment damage.
- Monitor inventory levels and identify stock-related risks.
- Analyze product returns, refund amounts and return reasons.
- Support data-driven supply chain and logistics decisions.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Interactive dashboards and reporting |
| Power Query (M) | Data cleaning, transformation and ETL |
| DAX | Business calculations and analytical measures |
| Microsoft Excel | Source data management |
| Star Schema | Dimensional data modeling |

## 📊 Project Highlights

- **135,662** operational records processed.
- **11** source data tables.
- **6** fact tables.
- **5** primary business dimensions.
- **44** DAX measures.
- **17** model relationships.
- **5** interactive dashboard pages.

## 📁 Dashboard Structure

The project consists of five interconnected dashboard pages.

### 1. Home Dashboard
Centralized project overview with key performance indicators and navigation to different analytical sections.

### 2. Supply Chain Control Tower
Provides an overall view of orders, revenue, delivery performance, fulfillment status and operational trends.

### 3. Warehouse Overview
Analyzes warehouse-level operations, inventory distribution and warehouse performance.

### 4. Logistics Overview
Evaluates carrier performance, freight expenditure, delivery delays, shipment distance and damage rates.

### 5. Inventory & Returns Overview
Monitors inventory availability, stock risk, product returns, refund amounts and return reasons.

## 🔍 Data Preparation & Transformation

Power Query was used to prepare and standardize the source data before analytical modeling.

Key activities included:

- Handling missing values and legitimate null records.
- Removing duplicate records.
- Standardizing column names and data types.
- Validating primary and foreign keys.
- Creating calculated columns such as `Line_Revenue`, `Delivery_Delay_Days`, `Delivery_Performance`, `Shipment_Risk` and `Inventory_Risk`.
- Validating relationships and checking for orphan keys.

## 🧩 Data Modeling

Implemented a Star Schema architecture with dimension and fact tables.

**Dimension Tables:**
- DimCustomers
- DimProducts
- DimWarehouses
- DimCarriers
- DimRoutes
- Date dimension tables

**Fact Tables:**
- FactOrders
- FactOrderItems
- FactShipments
- FactDeliveryEvents
- FactInventory
- FactReturns

Role-playing date dimensions were implemented to support different date-based analyses.

## 📐 DAX & Analytical Measures

Created 44 DAX measures to support business reporting and performance analysis.

Key analytical calculations include:

- Total Orders and Order Value
- Average Order Value (AOV)
- Delivered Orders and Cancelled Orders
- On-Time Delivery Percentage
- Average Delivery Delay
- Freight Cost and Average Freight per Shipment
- Carrier Performance Rankings
- Inventory Value and Stock Risk
- Return Rate and Refund Amount
- Month-over-Month (MoM) Growth
- Year-over-Year (YoY) Growth
- Year-to-Date (YTD) Analysis
- Rolling 3-Month Trends

## 📈 Key Business Insights

| Business Metric | Analytical Finding |
|---|---:|
| Total Orders | 10,000 |
| Total Order Value | ₹124,773,303 |
| Average Order Value | ₹12,477.33 |
| Delivered Orders | 9,197 |
| Cancelled Orders | 803 |
| Cancellation Rate | 8.03% |
| On-Time Delivery | 64.74% |
| Average Delivery Delay | 1.15 days |
| Total Freight Spend | ₹11,303,502.94 |
| Shipment Damage Rate | 2.69% |
| Current Inventory Units | 1,862,149 |
| Current Inventory Value | ₹4,659,617,048 |
| Total Returns | 1,000 |
| Total Refund Amount | ₹5,998,170 |

*Inventory metrics are based on the latest available snapshot dated 31 October 2025.*

## 💼 Business Impact

The solution provides a centralized view of supply chain operations and helps management:

- Identify delivery SLA gaps and operational delays.
- Compare carrier cost efficiency and service quality.
- Detect high-risk inventory and potential stockouts.
- Monitor cancellations, returns and refund-related revenue leakage.
- Evaluate warehouse and regional performance.
- Make informed decisions using consolidated operational KPIs.

## 📂 Repository Structure

```text
Supply-Chain-Control-Tower/
│
├── README.md
├── .gitignore
├── SC_Project.pbip
│
├── SC_Project.Report/
│
├── SC_Project.SemanticModel/
│
├── screenshots/
│
├── docs/
│
└── dataset/
```

## 🚀 How to Use

1. Clone or download this repository.
2. Extract the downloaded project files if necessary.
3. Open `SC_Project.pbip` using Power BI Desktop.
4. Configure the source data paths if required.
5. Refresh the data model.
6. Explore the five interactive dashboard pages.



## 👨‍💻 Author

**[Kalpesh Kolte]**

BE – Computer Engineering  
Vidyavardhini's College of Engineering & Technology

**Areas of Interest:** Data Analytics | Business Intelligence | Data Visualization | Supply Chain Analytics

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.
