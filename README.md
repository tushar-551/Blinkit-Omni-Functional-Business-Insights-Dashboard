# Blinkit Omni-Functional Business Insights Dashboard

&#x20;&#x20;

## 1. Project Title

**Blinkit Omni-Functional Business Insights Dashboard (Sales, Customer, Feedback, Inventory & Marketing)**

## 2. Project Overview

This Power BI report provides an end-to-end analytical view of Blinkit’s business ecosystem, covering **Sales**, **Customers**, **Feedback Sentiment**, **Inventory**, and **Marketing Performance**. Designed for **business managers, category teams, inventory planners, marketing analysts, and leadership**, the dashboard consolidates multi-domain KPIs into a unified reporting experience.

The report enables stakeholders to:

- Track sales trends, quantities, and growth across multiple months
- Identify top-performing products, customers, and regions
- Understand customer behavior (new vs lost customers, customer segments, monthly patterns)
- Analyze feedback sentiment and text-level details
- Monitor stock flow, stock availability %, and damaged stock
- Evaluate marketing funnel performance including clicks, impressions, conversions & ROAS
- Navigate across all pages via a modern top-bar navigation menu

### Report Pages Included

- **Home Page** – Branding, navigation, and dashboard entry
- **Sales Overview Page** – KPIs, product performance, customer segments, payment methods
- **Customer Page** – New/lost customers, top customers, customer counts by month
- **Feedback Page** – Sentiment distribution, feedback categories, detailed table view
- **Inventory Page** – Stock movement %, damage stock %, stock availability trends
- **Marketing Page** – Clicks, conversions, revenue, spend, impressions, and multi-metric trends

## 3. Dashboard Preview


<img width="1311" height="738" alt="blinkit 1" src="https://github.com/user-attachments/assets/33c27757-cc98-4b24-9780-5c5503471241" />
<img width="1308" height="718" alt="blinkit 2" src="https://github.com/user-attachments/assets/63af818e-7fb1-436c-9a52-36f50ea9ffb5" />
<img width="1310" height="713" alt="blinkit 3" src="https://github.com/user-attachments/assets/36c3eeef-0080-45ec-bc07-c6b17eec2a5f" />
<img width="1297" height="708" alt="blinkit 4" src="https://github.com/user-attachments/assets/3e362754-ce42-4f27-86c4-43b0f8a46c70" />
<img width="1303" height="701" alt="blinkit 5" src="https://github.com/user-attachments/assets/9283764a-6dc0-4be8-9423-1549e96be7b4" />
<img width="1308" height="706" alt="blinkit 6" src="https://github.com/user-attachments/assets/be74352e-2a50-486a-b3e6-ae0c5d0a2ecd" />


## 4. Key Features

- Multi-page interactive reporting
- Modern UI/UX with custom icons and navigation buttons
- KPI Cards for Sales, Customer, Inventory & Marketing metrics
- Top-N selectors (Top 5, Top 10, Top 20, Top 50, Top 100)
- Product, customer, and region-level rankings
- Donut charts for payment method and customer segments
- Line & bar combo charts for trends
- Feedback sentiment segmentation (Positive/Negative/Neutral)
- Detailed feedback table with category & text
- Stock health analytics including damaged stock & availability %
- Marketing funnel KPIs – clicks, conversions, impressions, revenue, spend
- Time intelligence calculations comparing 2024 vs 2023
- Custom DAX measures for growth %, customer count, stock % & ROAS
- Conditional formatting in visual highlights
- Interactive slicers and value selectors

## 5. Insights from the Dashboard

### Sales Overview Insights

- Sales quantity is higher in 2023 than 2024 for the last 3 months.
- Growth indicator shows **+2.35%**, indicating slight improvement.
- Top 5 products include Dish Soap, Pet Treats, Toilet Cleaner, Cough Syrup, and Cat Food.
- Customer segments are evenly distributed across Regular, Premium, New, and Inactive.
- Daily trends show mid-week peaks with lower weekend activity.
- Orai, Bathinda, and Nandyal lead in area-level sales.

### Customer Insights

- Customer count and sales were higher in 2023 compared to 2024.
- Growth shows **+3.23%**.
- Top 50 customers include Theodor…, Guneet…, Gopal…, and Tanveer…
- Customer activity dips significantly in June.
- Only one new customer contributed sales in the selected period.

### Feedback Insights

- Feedback categories include Delivery, Customer Service, App Experience, and Product Quality.
- Sentiment split: Neutral \~34%, Positive \~32%, Negative \~33%.
- Rating distribution shows Ratings 3 and 4 dominating.

### Inventory Insights

- Available stock: **4.1K units**
- Damaged stock: **355 units (\~4.99%)**
- Stock availability: **57.7%**
- Stock movement: **42.3%**
- Stock received trends drop midweek.

### Marketing Insights

- Clicks: **921.28K**
- Conversions: **90.27K**
- Impressions: **9.1M**
- Revenue: **10.04M**
- Spend: **5.05M**
- Daily trends show high early-week impressions and stable conversions.

## 6. Data Model & Techniques Used

### Data Modeling

- Star schema using fact tables (Sales, Customers, Inventory, Marketing, Feedback)
- Dimension tables for Products, Customers, Dates, Regions, and Categories
- Relationships based on ProductID, CustomerID, DateKey, etc.

### Power Query

- Column renaming & data type correction
- Cleaning nulls and invalid records
- Calendar table creation
- Merges and joins for enriched datasets
- Dynamic filtering for last 3/9 months

### DAX Measures

- YOY comparison
- Growth %
- Customer new/lost logic
- ROAS, stock %, damaged stock %, conversions
- Top-N dynamic measure logic

### Filters & Hierarchies

- Report-level date filters
- Page-level segment and category filters
- Drill-down via customer, product, or region

### Performance Optimization

- Removed unnecessary columns
- Disabled auto date/time
- Leveraged measure branching
- Summary tables for heavy visuals

## 7. Tools Used

- Power BI Desktop
- Power Query Editor
- DAX
- Excel/CSV Source Files
- Custom Icons & Navigation

## 8. How to Use This Report

1. Download the `.pbix` file.
2. Open the report in **Power BI Desktop**.
3. Navigate pages using the top menu.
4. Interact with slicers and Top-N selectors.
5. Hover over visuals for detailed tooltips.

## 9. Future Enhancements

- Add forecasting models
- Power BI Service scheduled refresh
- Add Row-Level Security (RLS)
- Mobile layout optimization
- NLP-based advanced sentiment classification
- Customer churn prediction model

## 10. Author / Contact

**Name:** Your Name Here\
**Portfolio:** Add Portfolio Link\
**LinkedIn:** Add LinkedIn URL\
**Email:** Add Email Address
