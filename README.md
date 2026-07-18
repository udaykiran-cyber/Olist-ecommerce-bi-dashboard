# Olist-ecommerce-bi-dashboard
End-to-end e-commerce BI project: data cleaning, EDA, and RFM customer segmentation in Python, visualized through an interactive Power BI dashboard.

# Olist E-Commerce Business Intelligence & Customer Analytics

End-to-end e-commerce analytics project built on the [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). Covers data cleaning, exploratory analysis, and RFM-based customer segmentation in Python, visualized through an interactive Power BI dashboard.

## Project Overview

This project analyzes ~100K orders from a Brazilian e-commerce marketplace to answer key business questions:
- How are orders trending over time?
- Which states and product categories drive the most revenue?
- How does delivery performance affect customer satisfaction?
- Who are our most valuable customers, and how do we segment them?

## Tools & Technologies

- **Python** (pandas, numpy) — data cleaning, merging, feature engineering
- **Matplotlib** — exploratory visualizations
- **Power BI** — interactive dashboard and business reporting
- **RFM Analysis** — customer segmentation (Recency, Frequency, Monetary)

## Workflow

1. **Data Cleaning** — imported 9 raw Olist tables (orders, items, products, customers, payments, reviews, sellers, geolocation, category translations), checked nulls and duplicates, and standardized date columns.
2. **Merging** — joined tables into a single analysis-ready dataset on `customer_id`, `order_id`, and `product_id`.
3. **Feature Engineering** — created `delivery_days` (actual delivery time) and `late_delivery` (flag for orders delivered after the estimated date).
4. **Exploratory Analysis** — monthly order trends, top states by order volume, revenue by product category, average delivery time by state, and review scores vs. delivery performance.
5. **RFM Segmentation** — calculated Recency, Frequency, and Monetary scores per customer, then classified customers into segments: **Champions**, **Loyal Customers**, **Big Spenders**, and **Others**.
6. **Dashboarding** — rebuilt all key metrics and visuals as an interactive 3-page Power BI dashboard with cross-filtering slicers.

## Key Insights

- Late deliveries are associated with a noticeably lower average review score compared to on-time deliveries.
- Order volume is heavily concentrated in a handful of states, led by São Paulo (SP).
- The majority of customers fall into the "Others" segment, with a smaller high-value group of Champions and Big Spenders driving disproportionate revenue.

## Repository Structure

```
olist-ecommerce-bi-dashboard/
├── notebook/
│   └── AI-Powered_E-Commerce_Business_Intelligence_Customer_Analytics.ipynb
├── screenshots/
│   ├── overview.png
│   ├── operations.png
│   └── customer_segments.png
└── README.md
```

## Dashboard Preview

### Overview
KPI summary, monthly order trend, top states by orders, top product categories by revenue, and average delivery time by state.

![Overview](screenshots/overview.png)

### Operations
Late delivery rate and average review score comparison between on-time and late deliveries.

![Operations](screenshots/operations.png)

### Customer Segments
RFM-based customer segment distribution and a Frequency vs. Monetary vs. Recency scatter plot.

![Customer Segments](screenshots/customer_segments.png)

## Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) — real commercial data from 100K+ orders made at multiple marketplaces in Brazil (2016–2018).

## Author

Built by [udaykiran-cyber](https://github.com/udaykiran-cyber)
