<div align="center">

# 📦 Amazon Sales & Delivery Logistics Dashboard (Excel)

**Multi-Sheet Relational Consolidation (`XLOOKUP`), Pivot Analytics & Interactive 2023 Sales/Fulfillment Dashboard in Microsoft Excel**

[![Excel](https://img.shields.io/badge/Microsoft%20Excel-XLOOKUP%20%7C%20Pivots%20%7C%20KPIs-217346?style=flat-square&logo=microsoftexcel&logoColor=white)](workbook/Amazon_Sales_Analysis_Dashboard.xlsx)
[![Orders](https://img.shields.io/badge/Orders%20Analyzed-100%20Orders%20(2023)-blue?style=flat-square)](data/Amazon_Sales_Raw_Dataset.xlsx)
[![Portfolio](https://img.shields.io/badge/Back%20to%20Profile-namitak2403--wq-181717?style=flat-square&logo=github)](https://github.com/namitak2403-wq)

</div>

---

## 📌 Project Overview

An end-to-end **Microsoft Excel** business intelligence workbook transforming raw 2023 Amazon sales logs and three lookup tables (`CustomerMaster`, `ProductMaster`, `RegionGoals`) into a unified analytical data model (`CONSOLIDATED`), multi-dimensional Pivot Tables, KPI cards, and an interactive **Amazon Sales Dashboard 2023 (Jan–Dec)** with **Brainstorming Reflection** notes.

---

## 📊 Key Metrics & Insights

| Metric | Observed Value | Operational Finding |
| :--- | :---: | :--- |
| **Total Orders Analyzed** | `100` orders | `34` Delivered (`34%`), `36` In Transit (`36%`), `30` Cancelled (`30%`) |
| **Total Effective Sales** *(Delivered only)* | `$13,656` | North leads (`$4,075`), followed by West (`$3,666`) and Central (`$3,010`) |
| **Top Product Category & SKU** | **Electronics** (`$6,126` effective) | **Smartphone** is #1 SKU (`$4,866`), followed by **Cookware Set Pro** (`$3,220`) |
| **Delivery Speed Breakdown** | `11` Fast (`11%`), `23` Slow (`23%`) | Only `11` orders delivered within ≤2 days (`1` in 1 day, `10` in 2 days) |
| **Regional Cancellation Risk** | High in North (`40%`), Central (`35.7%`), West (`34.8%`) | `36` in-transit orders represent controllable recovery potential via partner SLA tracking |

---

## 📈 Visual Overview

<p align="center">
  <img src="assets/01_regional_sales_and_delivery.png" alt="Effective Sales by Region and Delivery Performance Breakdown" width="96%" />
</p>

---

## 📑 Workbook Structure (`Amazon_Sales_Analysis_Dashboard.xlsx`)

| Worksheet | Purpose & Analytical Features |
| :--- | :--- |
| `AmazonSales`, `CustomerMaster (2)`, `ProductMaster (2)`, `RegionGoals (2)` | Normalized order logs + customer, product cost/category, and regional sales target tables |
| `CONSOLIDATED` | `100` orders × `21` columns enriched via `XLOOKUP`, delivery-time formulas, performance tiers (`Fast`, `Slow`, `Pending`, `Cancellation`), and `Effective Sales` |
| `PIVOT TABLE` | Regional/category revenue pivots, delivery status & performance counts, regional cancellation %, monthly trends, top-3 regions & top products |
| `DASHBOARD` | **Amazon Sales Dashboard 2023 (Jan–Dec)** with KPI cards, regional target vs. actuals, doughnut cancellation charts & slicers |
| `BRAINSTORMING` | 5 structured business reflection Q&As covering category leadership, regional cancellation drivers, `XLOOKUP` advantages & fulfillment recommendations |

---

## 🗂️ Repository Structure

```text
amazon-sales-logistics-excel/
├── assets/
│   └── 01_regional_sales_and_delivery.png
├── data/
│   └── Amazon_Sales_Raw_Dataset.xlsx           # Raw multi-tab source workbook
├── workbook/
│   └── Amazon_Sales_Analysis_Dashboard.xlsx    # Completed XLOOKUP model, Pivot Tables & Dashboard
└── README.md
```

---

## 🚀 How to Explore

Open [`workbook/Amazon_Sales_Analysis_Dashboard.xlsx`](workbook/Amazon_Sales_Analysis_Dashboard.xlsx) in **Microsoft Excel** (desktop recommended for interactive slicers and pivot filters) starting on the **`DASHBOARD`** and **`BRAINSTORMING`** tabs.

---

<div align="center">
  <b>Author:</b> <a href="https://github.com/namitak2403-wq">Namita Kumari</a> · Data Analyst (Fresher) | SQL · Python · Excel · Power BI · Tableau · Gen AI for BI
</div>
