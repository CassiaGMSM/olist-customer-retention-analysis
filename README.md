# Geographic Analysis of Sales Volume vs. Customer Retention (Olist)

![Python](https://shields.io)
![Pandas](https://shields.io)
![NumPy](https://shields.io)
![Seaborn](https://shields.io)

## 📌 Project Overview & Business Question

In e-commerce operations, high order volume does not always guarantee strong customer loyalty. This project analyzes **99,441 customer records** from the public **Olist Brazilian E-Commerce dataset** to answer a core strategic question:

> *"Is our order volume concentrated in the same states where we achieve the highest customer retention, or are there smaller, high-loyalty markets currently underexplored?"*

By combining macro-level state metrics with regional deep dives (**Capital vs. Countryside**, **Urban Dispersion**, and **Long Tail Analysis**), this study provides an actionable logistics and marketing roadmap tailored to each Brazilian market profile.

---

## 🛠️ Tools & Technical Skills Applied

* **Python (Pandas & NumPy):** Data auditing, string standardization, zero-padding zip codes, multi-level aggregations (`.groupby()`, `.agg()`, `.transform()`), median-based market segmentation (`np.where()`), and regional mapping (`.map()`).
* **Data Visualization (Matplotlib & Seaborn):** Horizontal bar rankings, multi-dimensional scatter plots with reference thresholds, dual-panel comparative charts, and 100% stacked dispersion bars.
* **Analytical Methodology:** Small sample size bias mitigation, Pareto/concentration analysis, and business-driven segmentation.

---

## 🔍 Key Analytical Findings

1. **Split Leadership (SP vs. RJ):** São Paulo (`SP`) dominates order volume (**~42% national share**), but Rio de Janeiro (`RJ`) leads national retention, proving higher efficiency in converting first-time buyers into repeat customers.
2. **Retention Bottleneck in High-Volume Countrysides (SP & MG):** In both SP and MG, over **50–60% of orders** occur outside the Top 5 cities, yet retention rates lag behind their state capitals—pointing to shipping cost and delivery lead-time friction in the interior.
3. **Central-West Countryside Loyalty (MT & MS):** Unlike other regions, both Mato Grosso (`MT`) and Mato Grosso do Sul (`MS`) show higher customer retention in the countryside than in their state capitals, reflecting strong e-commerce reliance in interior cities.
4. **Long Tail Regional Aggregation:** Individual low-volume states suffer from small sample size bias. Grouping the Long Tail by macro-region reveals that **Northeastern states** represent a substantial combined volume heavily concentrated in state capitals.

---

## 🎯 Strategic Action Plan & Immediate Priority

* **⚡ Single Immediate Priority (Quick Win):** Optimize shipping policies, carrier variety, and delivery SLAs in **São Paulo's ABC Metropolitan Belt** (e.g., Santo André, São Bernardo do Campo). Because SP drives ~42% of total orders and the ABC Belt sits adjacent to existing capital logistics infrastructure, this offers the highest return with minimal operational friction.
* **High-Volume Countrysides (SP & MG):** Expand capillarized carrier partnerships to improve freight conditions in dispersed interior municipalities.
* **High-Retention Growth Markets (RS & Central-West):** Shift budget toward customer acquisition campaigns backed by statewide logistics coverage.
* **Long Tail Markets (Northeast & North):** Serve demand through **capital-focused regional distribution hubs** rather than isolated state-by-state operations.

---

## 📂 Repository Structure

```text
├── dataset/
│   └── olist_customers_dataset.csv         # Raw dataset from Olist
├── olist_customer_retention_analysis.ipynb # Full Jupyter Notebook with code, charts & insights
└── README.md                               # Executive summary & project documentation
```

---

## 🚀 Future Next Steps

* Cross-reference customer location data with Olist's `orders`, `order_items`, and `geolocation` tables to quantify the exact correlation between freight cost, delivery delay, and repeat purchase rates.
* Enrich state metrics with **IBGE demographic and GDP data** to measure market penetration per capita.
