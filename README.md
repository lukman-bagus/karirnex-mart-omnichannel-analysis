# KarirNex Mart - Omnichannel Retail Performance Analysis

**Objective:** Evaluate omnichannel retail and FMCG performance across channels, cities, products, and fulfillment statuses to identify revenue leaks, margin risks, and operational bottlenecks.

**Tools:** Power BI, Tableau, Google Looker Studio, Excel / Power Query

**Data:** Three ~20K-row datasets from the KarirNex Data Visualization Bootcamp (Power BI, Tableau, Looker Studio tracks). Each dataset is designed to demonstrate a different BI tool; metrics are not directly comparable across tools.

---

## 🎯 Problem Statement

KarirNex Mart needed a clear view of revenue, profitability, channel performance, and fulfillment quality across its omnichannel operations. The goal was to turn ~20K-row retail datasets into decision-ready insights and recommendations.

## 🔍 Key Findings

### Power BI - Sales KPI Dashboard
- **Rp773.0M revenue**, **99.9% target achievement**, average rating **4.03**.
- Revenue dips in **April and August** correlate with underperforming channels such as **Toko Hijau** (success rate below 80%).
- **Prescriptive:** prioritize budget toward top-performing products and audit low-performing channel fulfillment.

### Tableau - Profitability & Product Story
- **Rp773.0M revenue**, **Rp237.9M profit**, **30.8% profit ratio**.
- **Minyak Goreng** was the biggest revenue contributor but had the **lowest profit margin**.
- Top-performing product **Pembersih Wajah 100g** had a **low average rating**, a quality/service risk.
- Offline sales dropped sharply in **April 2025**, revenue was uneven across cities.

### Looker Studio - FMCG Sales & Fulfillment Dashboard
- **875.6M total sales**, **20.0K transactions**, **39.9K products sold**, **25.2% sales success rate**.
- **5,089 failed orders vs 5,043 successful** a major fulfillment/checkout anomaly.
- **Makanan** led category sales at **334.2M** and **Kopi** was the top product at **134.1M**.
- **Prescriptive:** automate alerts for failed orders and audit return/pending queues.

## 💡 Recommendations

1. Reallocate marketing budget to counter April offline decline.
2. Audit product quality/service for high-revenue, low-rating products.
3. Restructure margins for high-revenue, low-margin items like Minyak Goreng.
4. Build automated alerts for failed orders and audit fulfillment bottlenecks.

## ⚠️ Limitations

- Datasets are bootcamp-designed samples (~20K rows each) and metrics differ by tool; they are not directly comparable.
- Some KPIs (e.g., “failed order”) need clearer business definitions before production use.
- Insights are directional and should be validated with live operational data.

---

## 📊 Live Dashboards

- **Power BI:** screenshots below; interactive `.pbix` in `dashboards/powerbi/`
- **Tableau Public:** screenshots below; interactive `.twb` in `dashboards/tableau/`
- **Looker Studio:** [[link](https://datastudio.google.com/reporting/7f83bcc4-e986-4336-917a-0f69fee6830b)]

## 🖼️ Dashboard Previews

### Power BI
![Power BI Overview](dashboards/power-bi/screenshots)

### Tableau Story
![Tableau Story](dashboards/tableau/screenshots)

### Looker Studio
![Looker Studio Dashboard](dashboards/looker-studio/screenshots)

---

## 📂 Repository Contents

- `dashboards/` — Power BI, Tableau, and Looker Studio files + screenshots
- `data/` — three source datasets
- `docs/` — portfolio deck PDF

## 🎓 Source & Credit

Project completed through the **KarirNex by PT Ebiz Karisma Internasional — Exclusive Bootcamp: Data Visualization (Power BI, Tableau, Google Looker Studio)**.
