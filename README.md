# Power BI Sales Analytics Dashboard

This repository contains the end-to-end portfolio project developed to demonstrate **Advance Power BI**. The project transforms raw sales data into a high-impact, interactive dashboard to answer critical business questions and drive data-driven strategies.

[View the Full Dashboard here](https://app.powerbi.com/groups/me/reports/6e5bed28-d495-44f9-8bbc-5c40d3315124/55dc2fbb6ee707016750?experience=power-bi&bookmarkGuid=deec63304dab087d83d4)

## 📊 Project Overview
The primary goal of this dashboard is to provide a holistic view of sales performance, focusing on key metrics such as total revenue, unit sales, shipments, and profitability. The project covers the entire data lifecycle from modeling to interactive storytelling.

### Key Business Questions Addressed:
*   How are sales, units, and profit percentage trends evolving over time?
*   Which products and salespeople are the top performers?
*   What are the geographic patterns in sales and shipment costs?
*   Can we identify operational bottlenecks, such as "low-box" shipments (under 50 boxes)?

## 🛠️ Technical Workflow

### 1. Data Preparation & Power Query
*   **Connecting to Data:** Importing raw sales data from Excel/CSV formats.
*   **Transformation:** Streamlining data cleaning using Power Query (SQL for non-SQL users) to handle missing values and structure the data for analysis.
*   **Unpivoting:** Restructuring data into a flat format to enable flexible reporting.

### 2. Data Modeling
*   **Star Schema:** Architected a robust semantic model using a central fact table and related dimension tables (Product, Geography, People, Calendar).
*   **Relationships:** Established one-to-many relationships to eliminate the need for complex Excel formulas like VLOOKUP.

### 3. DAX Calculations
*   **KPI Metrics:** Developed explicit measures for Total Revenue, Shortfall, and Profitable Transaction %.
*   **Time Intelligence:** Used DAX to calculate Month-over-Month (MoM) growth and Year-to-Date (YTD) values.
*   **Visual Tricks:** Leveraged Emojis within DAX for more engaging labels.

### 4. Visualizations & UI Design
*   **Interactive Dashboard:** Designed a multi-layered interface with:
    *   **New Card Visuals:** For clear KPI reference labels.
    *   **Ribbon & Area Charts:** To visualize trends and composition changes over time.
    *   **Small Multiples:** To compare categories side-by-side efficiently.
    *   **Operational Histograms:** To identify bottlenecks in shipment sizes.
*   **Interactivity Features:**
    *   **Bookmarks:** To toggle between different views (e.g., Table vs. Chart).
    *   **Tooltips:** Engineered for on-hover detail without cluttering the main page.
    *   **Slicer Panel:** A clean, collapsible navigation panel for filtering by region or date.

## 🚀 Key Features
*   **Drill-down Capability:** Move from high-level summaries to individual transaction details.
*   **Dynamic Storytelling:** Field parameters allow users to switch the entire report's perspective (e.g., viewing data by Salesperson vs. Product).
*   **Automated Refresh:** Structured to update all charts and DAX measures instantly when new data is added to the source folder.

## 📂 Project Structure
*   `/Data`: Sample CSV/Excel datasets (raw and extra data for refresh testing).
*   `/Report`: The completed .pbix file ready for publishing to the Power BI Service.
*   `/Assets`: Background images and icons used for the UI.

## Porject Resultes
![Result](https://github.com/pranavsingh2608-hue/Sales-Performance-Power-Bi-Dashboard/blob/main/Dashboard%20Image.png)

## 🎓 Credit
This project was built following the **Chandoo Masterclass** on end-to-end Power BI development. Special thanks to Chandoo for the advanced design tricks and storytelling techniques.


