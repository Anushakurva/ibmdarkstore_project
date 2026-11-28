# 🏪 Dark Store Stockouts & 10-Minute Delivery Bottleneck Analysis

> An end-to-end data analysis project examining inventory stockout patterns and delivery SLA breaches across dark stores in Hyderabad, India.

---

## 📌 Project Overview

Quick-commerce platforms promise **10-minute delivery**, but two silent killers break that promise:
1. **Stockouts** — products unavailable when customers order
2. **Delivery bottlenecks** — fulfillment taking nearly 2× the promised SLA

This project analyzes operational data from **8 dark stores across Hyderabad** (Aug–Nov 2026) to identify root causes, high-risk locations, and actionable fixes.

---

## 🎯 Business Questions Answered

| # | Question |
|---|----------|
| 1 | Which dark stores have the highest stockout rates? |
| 2 | What are the primary reasons for stockouts? |
| 3 | How far is actual delivery time from the 10-minute SLA? |
| 4 | Which hours of the day cause the most delivery delays? |
| 5 | Is the stockout situation improving or worsening over time? |
| 6 | Which stores need priority operational intervention? |

---

## 📊 Dashboards

### Dashboard 1 — Stockout Analysis
![Stockout Analysis Dashboard](assets/stockout_dashboard.png)

**Key Metrics:**
- Total Demand Units: **322K**
- Total Stockout Units: **23K**
- Average Stockout Rate: **7.24%**
- Average Fill Rate: **92.21%**

**Key Findings:**
- **Replenishment delay** is responsible for **81.67%** of all stockouts
- **Inbound delay** accounts for the remaining **14.71%**
- Monthly stockout rate peaked in **September 2026** (~108%) and declined sharply through November
- **Gachibowli** and **Hyderabad Central** recorded the highest stockout volumes

---

### Dashboard 2 — 10-Minute Delivery Bottleneck
![Delivery Bottleneck Dashboard](assets/delivery_dashboard.png)

**Key Metrics:**
- Total Orders: **5K**
- Average Delivery Time: **19.13 minutes** *(target: 10 minutes)*
- SLA Breach Rate: **99.29%**
- Orders Analyzed: **4.8K**

**Key Findings:**
- Delivery time is consistently ~19 minutes across all months — no seasonal improvement
- **All 8 stores** are breaching the 10-minute SLA at nearly identical rates
- Peak hour analysis shows delivery time spikes during specific order windows
- **Hyderabad (East/Central)** stores show the highest total delivery minutes

---

## 🔎 Root Cause Analysis

### Stockouts
| Root Cause | Impact | Detail |
|---|---|---|
| Replenishment delay | 🔴 Critical (81.67%) | Reorder triggers are reactive, not predictive |
| Inbound delay | 🟡 Moderate (14.71%) | Supplier/warehouse lead time inconsistency |
| Demand spike | 🟢 Minor | Unforecasted demand surges at store level |

### Delivery Delays
| Root Cause | Impact | Detail |
|---|---|---|
| Last-mile distance | 🔴 Critical | Dark store coverage radius exceeds 10-min delivery range |
| Peak hour overload | 🔴 Critical | Rider capacity insufficient during high-demand windows |
| No SLA improvement over time | 🟡 Moderate | No operational changes observed Aug–Nov 2026 |

---

## ✅ Recommendations

### Immediate (0–30 days)
- **Implement automated reorder triggers** with safety stock buffers at Gachibowli and Hyderabad Central
- **Add rider capacity** during identified peak hours to reduce last-mile delays
- **Audit inbound lead times** with suppliers causing the 14.71% inbound delay stockouts

### Short-term (1–3 months)
- **Introduce demand forecasting** (even simple 7-day moving averages) to anticipate spikes
- **Redefine delivery zones** per store to match realistic 10-minute radius
- **Set store-level KPIs** for fill rate (target >97%) and delivery time (target <12 min initially)

### Long-term (3–6 months)
- Build a **real-time stockout alert system** integrated with inventory management
- Pilot a **dynamic rider dispatch model** to reduce SLA breach rate below 20%
- Expand analysis to include **customer churn correlation** with stockout and delay events

---

## 🗂️ Project Structure

```
dark-store-analysis/
│
├── data/
│   ├── raw/                    # Original dataset files
│   └── processed/              # Cleaned and transformed data
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb  # Data preprocessing steps
│   ├── 02_stockout_analysis.ipynb
│   └── 03_delivery_analysis.ipynb
│
├── dashboards/
│   ├── stockout_dashboard.pbix # Power BI dashboard file
│   └── delivery_dashboard.pbix
│
├── assets/
│   ├── stockout_dashboard.png  # Dashboard screenshots
│   └── delivery_dashboard.png
│
├── reports/
│   └── final_analysis_report.pdf
│
└── README.md
```

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Power BI** | Dashboard creation and visualization |
| **Python / Pandas** | Data cleaning and preprocessing |
| **Excel / CSV** | Raw data storage |
| **GitHub** | Version control and project sharing |

---

## 📈 Dataset Summary

| Field | Detail |
|---|---|
| Time Period | August 2026 – November 2026 |
| Stores Covered | 8 dark stores across Hyderabad |
| Total Orders | ~5,000 |
| Total Demand Units | 322,000 |
| Key Columns | `store_name`, `order_id`, `order_hour`, `avg_delivery_min`, `total_delivery_min`, `breach_rate_pct`, `stockout_units`, `stockout_reason`, `demand_units`, `avg_fill_rate` |

---

## 👤 Author

Anusha — Data Analyst  
📧 [anushamiss28@gmail.com]  
🔗 [LinkedIn Profile](https://github.com/Anushakurva)  
🐙 [GitHub](https://github.com/Anushakurva)

---

## 📄 License

This project is licensed under the MIT License.
