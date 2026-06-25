# 🛒 RetailScope — Multi-Channel Sales Analytics Dashboard

> An end-to-end sales analytics project built on 1,000 real transactions — exploring performance across regions, sales reps, product categories, channels, and customer segments through two Power BI dashboards.

---

## 📌 Project Overview

This project analyzes **1,000 sales transactions** spanning the full year of **2023** across a multi-region retail business. It delivers insights through two Power BI dashboards, each targeting a different analytical lens:

- **Dashboard2.pbix** — Regional & rep-level sales breakdown with product deep-dive
- **My_newdb.pbix** — Customer segmentation, channel performance, and KPI summary

---

## 🗂️ Project Structure

```
├── sales_data.csv          # Raw dataset (1,000 transactions)
├── Dashboard2.pbix         # Power BI dashboard — Regional & Product Analysis
├── My_newdb.pbix           # Power BI dashboard — Customer & Channel Analysis
└── README.md
```

---

## 📊 Dataset — `sales_data.csv`

**1,000 rows × 14 columns** | Date range: **Jan 2023 – Jan 2024** | No missing values

| Column | Description | Values |
|---|---|---|
| `Product_ID` | Unique product identifier | 1000–1099 |
| `Sale_Date` | Transaction date | 2023-01-01 → 2024-01-01 |
| `Sales_Rep` | Name of the sales representative | Alice, Bob, Charlie, David, Eve |
| `Region` | Geographic region | North, South, East, West |
| `Sales_Amount` | Revenue from the transaction | $100 – $9,989 |
| `Quantity_Sold` | Units sold per transaction | — |
| `Product_Category` | Product family | Electronics, Furniture, Food, Clothing |
| `Unit_Cost` | Cost price per unit | — |
| `Unit_Price` | Selling price per unit | — |
| `Customer_Type` | New or returning customer | New, Returning |
| `Discount` | Discount applied | 0% – 30% |
| `Payment_Method` | Payment used | Cash, Credit Card, Bank Transfer |
| `Sales_Channel` | How the sale was made | Online, Retail |
| `Region_and_Sales_Rep` | Combined dimension (e.g., North-Bob) | — |

---

## 📈 Dashboard 1 — Regional & Product Analysis (`Dashboard2.pbix`)

Focuses on **where** sales are happening and **what** is being sold.

### Page 1 — Sales Performance
| Visual | What it shows |
|---|---|
| Bar Chart | Overall sales volume distribution |
| Column Chart | Sales breakdown by **Region**, **Sales Channel**, and **Sales Rep** |
| Donut Chart | Revenue share by **Payment Method** |
| Scatter Chart | **Quantity Sold** distribution across transactions |
| Slicer | Filter all visuals by **Region** |

### Page 2 — Product Deep-Dive
| Visual | What it shows |
|---|---|
| Pivot Table | Cross-tab of sales by **Product Category** and **Product ID** |
| Table | Filtered summary view by **Product Category** |

---

## 📉 Dashboard 2 — Customer & Channel Analysis (`My_newdb.pbix`)

Focuses on **who** is buying and **how** they're buying.

### Page 1 — Sales Breakdown
| Visual | What it shows |
|---|---|
| Bar Chart | Overall sales distribution |
| Column Chart | Sales by **Sales Rep** and **Customer Type** |
| Pie Chart | Revenue by **Product Category** and **Payment Method** |
| Scatter Chart | **Quantity Sold** spread |

### Page 2 — Segmentation & Channels
| Visual | What it shows |
|---|---|
| Clustered Column Chart | Sales comparison across **Customer Types** (New vs Returning) |
| 100% Stacked Bar Chart | Proportional sales share by **Sales Rep** |
| Pivot Table | Cross-tabulated metrics summary |
| Tables (×2) | Detailed records filtered by **Sales Channel** |
| Slicer | Interactive page-level filter |

### Page 3 — KPI Summary
| Visual | What it shows |
|---|---|
| Card | **Total Sales** |
| Card | **Total Quantity** |

---

## 💡 Key Business Questions Answered

- Which region and sales rep generate the highest revenue?
- Is Online or Retail the more profitable sales channel?
- Which product categories sell the most — and to which customer types?
- How do New vs Returning customers differ in purchase behaviour?
- What payment methods dominate, and does it vary by region?
- Which individual transactions have the highest quantity sold?
- How does discount rate affect overall sales amount?

---

## 🚀 How to Use

### View the Dashboards
1. Download `Dashboard2.pbix` or `My_newdb.pbix`
2. Open with [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Navigate pages using the tabs at the bottom
4. Use slicers to filter by Region, Channel, or other dimensions

### Explore the Raw Data
```python
import pandas as pd

df = pd.read_csv('sales_data.csv')
df['Sale_Date'] = pd.to_datetime(df['Sale_Date'])
df['Profit'] = (df['Unit_Price'] - df['Unit_Cost']) * df['Quantity_Sold']

print(df.describe())
print(df.groupby('Region')['Sales_Amount'].sum().sort_values(ascending=False))
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Power BI Desktop | Interactive dashboards |
| CSV (raw dataset) | Source data — 1,000 sales transactions |
| Python / Pandas | Optional further analysis |

---

## 📄 License

Free to use for learning and portfolio purposes. Attribution appreciated.
