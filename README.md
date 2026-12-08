# 💊 El Ezaby - Supply Chain Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-measures-blue?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-green?style=for-the-badge)
![HTML5 & CSS3](https://img.shields.io/badge/HTML5%20%26%20CSS3-custom%20visuals-orange?style=for-the-badge)

## 📌 Executive Summary
A four-page interactive Power BI dashboard for a pharmacy supply chain: beauty and personal-care products moving from suppliers through warehouses and out to retail pharmacies. It covers sales, locations, product quality and shipping in one report, with custom HTML/CSS visuals in the El Ezaby light-blue brand identity and navigation buttons between the four pages. Pages: Overview, Sales & Locations, Quality & Shipping, Insights.

## 🗃️ Data Source
- **Practice data.** This is a practice project built on a public sample dataset of 100 SKUs (skincare, haircare, cosmetics) across five cities. It is not El Ezaby data, and no figure in this report describes El Ezaby's real business. The El Ezaby name and brand colours are used as a design theme only.
- The dataset carries the supply-chain facts for each SKU: sales and order volumes, city, product category, quality ratings, shipping cost, shipping time and stock levels.

## 🎯 Key Business Questions
1. Which categories and cities carry the sales, and which are underperforming?
2. Where do quality ratings and shipping performance hurt the most?
3. How do shipping cost and delivery time move against sales?
4. What should a supply-chain team look at first?

## 🛠️ Technical Highlights
- **Power Query** for cleaning and shaping the raw file: type handling, trimming, derived columns.
- **DAX measures** for every KPI and ratio, calculated from totals rather than averaged from row-level columns.
- **Data modelling** with separate fact and dimension tables instead of one flat table.
- **HTML/CSS visuals** built as measures and rendered in Power BI's HTML Content visual, so the page layout, KPI cards and navigation are code rather than a background image.

## 📁 Repository Structure
```text
el-ezaby-supply-chain-dashboard/
├── bi/
│   └── El-Ezaby-Supply-Chain-Dashboard.pbix
└── README.md
```

## 📁 How to View
1. Download `bi/El-Ezaby-Supply-Chain-Dashboard.pbix`.
2. Open it in Power BI Desktop (the HTML Content custom visual is embedded).
