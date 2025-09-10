Perfect 💡 README.md ko ekdum **GitHub landing page** jaisa polish karte hain. Matlab jo banda tere repo pe aaye, usse 2 min me pura workflow samajh aa jaye. Charts ka screenshot bhi highlight karne ki jagah rakhenge.

---

# 🛒 Online Store Sales Dashboard

## 📖 Overview

This project is an **end-to-end Excel dashboard** built on simulated **online retail order data**.
It demonstrates the complete workflow of data cleaning, analysis, visualization, and forecasting — making raw e-commerce transactions actionable for decision-making.

---

## ⚡ Workflow Summary

### 1️⃣ Data Collection

* Source: Online Store Orders dataset
* Columns included: `OrderID, Date, CustomerID, Product, Quantity, UnitPrice, ShippingAddress, PaymentMethod, OrderStatus, ItemsInCart, CouponCode, ReferralSource, TotalPrice`

### 2️⃣ Data Cleaning (Power Query)

* Removed duplicates & nulls
* Derived **Year** & **Month** from order dates
* Added `TotalPrice = Quantity * UnitPrice`

### 3️⃣ Exploratory Analysis (Pivot Tables)

* **Monthly Sales Trend**
* **Top Customers by Revenue**
* **Product-wise Performance**
* **Payment Method Preference**

### 4️⃣ Dashboard Design

* Combined pivots into a single **Dashboard Sheet**
* Visuals included:

  * 📈 Line Chart → Monthly Sales Trend
  * 📊 Bar Chart → Top Customers
  * 🥧 Pie Chart → Payment Method Share
  * 📦 Column Chart → Top Products
* Added slicers for **Year, Customer, Product, Payment Method, Order Status**

### 5️⃣ Forecasting

* Excel’s Forecast tool applied on monthly sales
* Generated **12-month projection** with confidence intervals
* Forecast is static (not slicer-driven) for reliability

### 6️⃣ Exporting Dashboard

* Exported to **PDF (landscape, 1 page fit)**
* Converted into **high-resolution PNG** (for GitHub preview)

---

## 📂 Repository Structure

```
├── Data/
│   └── Online-Store-Orders.xlsx         # Raw + cleaned data
├── Dashboard/
│   └── Dashboard.xlsx                   # Interactive Excel dashboard
├── Reports/
│   ├── ProjectPlan.md                   # Detailed project plan (storyline)
│   └── Sales_Dashboard.png              # Exported dashboard (image)
└── README.md                            # This file
```

---

## 📊 Dashboard Preview


![Sales Dashboard](Reports/Sales_Dashboard.png)

---

## 🔑 Key Insights

* **Seasonality:** Sales show clear peaks mid-year.
* **Customers:** Top 10 customers contribute major revenue.
* **Products:** Few products dominate performance.
* **Payments:** Digital adoption is rising over COD.
* **Forecast:** Steady growth trend with seasonal dips.

---

## 🚀 Future Enhancements

* Automate dashboard refresh & export using VBA.
* Add segmentation (repeat vs. new customers).
* Integrate with **Power BI** for real-time updates.

---

✨ This project shows the **end-to-end Excel data journey**: from raw orders → to clean dataset → to dashboard → to insights & forecast.

---
