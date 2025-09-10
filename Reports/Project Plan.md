

# 📊 Project Plan – Online Store Sales Dashboard

## 📑 Table of Contents

1. [Background](#-background)
2. [Objectives](#-objectives)
3. [Data Source](#-data-source)
4. [Workflow](#-workflow)

   * Step 1 – Data Collection
   * Step 2 – Data Cleaning (Power Query)
   * Step 3 – Exploratory Pivot Tables
   * Step 4 – Dashboard Design
   * Step 5 – Sales Forecasting
   * Step 6 – Exporting Dashboard
5. [Deliverables](#-deliverables)
6. [Insights for Stakeholders](#-insights-for-stakeholders)
7. [Future Enhancements](#-future-enhancements)

---

## 🎯 Background

A company runs an online retail store generating thousands of customer orders daily.
While raw data exists, stakeholders struggled to answer key questions:

* *How are monthly sales trending?*
* *Who are our top customers and products?*
* *What payment methods are most preferred?*
* *What should we expect in the next 12 months?*

This project delivers a **single Excel-based dashboard** to bridge that gap.

---

## 🚀 Objectives

* Clean & transform raw orders into structured, analyzable data.
* Summarize sales through pivot tables and KPIs.
* Design an **interactive dashboard** with slicers & charts.
* Forecast future sales to support planning.
* Export high-quality visuals for stakeholder reporting.

---

## 📂 Data Source

Dataset: **Online Store Orders** (simulated real-world)

**Key Fields:**
`OrderID, Date, CustomerID, Product, Quantity, UnitPrice, ShippingAddress, PaymentMethod, OrderStatus, TrackingNumber, ItemsInCart, CouponCode, ReferralSource, TotalPrice`

---

## 🛠 Workflow

### 🔹 Step 1 – Data Collection

* Imported raw dataset into Excel (`Online-Store-Orders.xlsx`).
* Created dedicated **Raw Data** sheet.

### 🔹 Step 2 – Data Cleaning (Power Query)

* Removed duplicates, standardized formats.
* Derived **Year** & **Month** from Date.
* Added calculated column → `TotalPrice = Quantity * UnitPrice`.

### 🔹 Step 3 – Exploratory Pivot Tables

Developed insights with 4 pivot tables:

1. **Monthly Sales Trend**
2. **Top 10 Customers**
3. **Product-wise Performance**
4. **Payment Method & Order Status**

### 🔹 Step 4 – Dashboard Design

* Combined pivots into a single **Dashboard sheet**.
* Visuals included:

  * Line chart → Monthly sales trend
  * Bar chart → Top customers
  * Pie chart → Payment methods
  * Column chart → Top products
* Added **slicers** for Customer, Product, Year, Payment Method, Order Status.

### 🔹 Step 5 – Sales Forecasting

* Applied Excel’s Forecast Sheet to monthly sales.
* Generated **12-month forward projection** with confidence intervals.
* Forecast section intentionally **static (not slicer-driven)** for accuracy.

### 🔹 Step 6 – Exporting Dashboard

* Exported dashboard as **PDF (landscape, fit to one page)**.
* Converted PDF → **PNG (1200 DPI)** using Python (`pdf2image`) for GitHub embedding.

---

## 📦 Deliverables

* 📂 `Data/Online-Store-Orders.xlsx` (raw + cleaned)
* 📂 `Dashboard/Dashboard.xlsx` (pivot + slicers + forecast)
* 📂 `Reports/Sales_Dashboard.png` (for README)
* 📄 `README.md` (project overview)
* 📄 `ProjectPlan.md` (this document)

---

## 🔍 Insights for Stakeholders

* **Seasonality:** Sales peak mid-year; dips observed in early months.
* **Customers:** Top 10 customers drive a disproportionate share of revenue.
* **Products:** A few SKUs dominate sales performance.
* **Payments:** Shift towards digital modes, reducing COD dependency.
* **Forecast:** Steady revenue growth expected with minor seasonal fluctuations.

---

## 🔮 Future Enhancements

* Automate refresh & export with VBA macros.
* Enable **category-level forecasting** using Power Query parameters.
* Introduce customer segmentation (loyalty vs. one-time buyers).
* Migrate dashboard to **Power BI** for real-time analytics.

---