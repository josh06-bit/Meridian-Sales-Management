# Retail Sales Performance Dashboard

## Project Overview

<img width="1605" height="900" alt="image" src="https://github.com/user-attachments/assets/67feff48-ee71-4b8d-ad14-aaede1c414f9" />

[View Interactive Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNzViMDM5NTAtNTY2Mi00NDJjLWE1YTctYmY5YTBlYThjNDVkIiwidCI6ImE1ZjVhMjkzLWFhZjItNGMzYy04NWYxLTUyYjkxYTdlY2EyZSIsImMiOjEwfQ%3D%3D)
<br>

This project is an interactive **Power BI Retail Sales Dashboard** created to analyze sales performance across revenue, orders, products, customers, countries, and time.

The dashboard is divided into four pages:

- **Executive Overview** – overall business performance and key insights
- **Orders Overview** – order volume, average items per order, and order trends
- **Products Overview** – product revenue and units sold
- **Customers Overview** – customer value, top customers, and customer concentration

The dashboard contains two interactive filters:

- **Country dropdown** – select a specific market or view all countries
- **Date slider** – change the analysis period

All KPIs, charts, and tables update based on the selected filters.

----

# Business Questions

The dashboard was designed to answer the following 10 retail business questions.

## 1. How much revenue did the business generate?

**Answer:**  
The business generated approximately **10.0M in total revenue** during the full analysis period.
<br><br>
<img width="285" height="117" alt="image" src="https://github.com/user-attachments/assets/0c0e8848-c63a-43b0-81f2-34bace5389e8" />
<br><br>

---

## 2. How many orders and units were sold?

**Answer:**  
The dataset contains approximately **23.64K orders** and **5.57M units sold**.
<br><br>
<img width="521" height="138" alt="image" src="https://github.com/user-attachments/assets/5c1d8a8c-d512-4d53-81fa-8a57d3354eda" />
<br><br>
<img width="524" height="135" alt="image" src="https://github.com/user-attachments/assets/8122bf05-1fea-4228-8461-fc8b9715a663" />
<br><br>

---

## 3. What is the average value of a customer order?

**Answer:**  
The Executive Overview reports an **Average Order Value of about 423.22**, with a **median basket value of 242.75**.
<br><br>
<img width="299" height="119" alt="image" src="https://github.com/user-attachments/assets/c058e52b-8722-4721-ab07-aae057acc6de" />
<br><br>

---

## 4. Which country generates the most revenue?

**Answer:**  
The **United Kingdom is the dominant market**, generating approximately **8.44M** and contributing about **84% of total revenue** across **38 markets**.
<br><br>
<img width="399" height="435" alt="image" src="https://github.com/user-attachments/assets/52ad1550-1b2d-4bb0-826e-3d9dd470c63d" />
<br><br>
<img width="665" height="126" alt="image" src="https://github.com/user-attachments/assets/fddb5981-1c8a-4677-890c-e9de60a08cff" />
<br><br>

---

## 5. How does sales performance change over time?

**Answer:**  
Sales generally strengthen toward the later months of 2011, with a noticeable increase from **September through November**. November shows the strongest monthly performance in the trend chart.

<br><br>
<img width="750" height="479" alt="image" src="https://github.com/user-attachments/assets/9dbbb443-c294-4afd-b0fb-dc822ae08d0a" />
<br><br>
---

## 6. What was the strongest sales period?

**Answer:**  
The dashboard identifies **2011-11-14** as the peak trading date, with approximately **112.29K in revenue**.

<br><br>
<img width="212" height="143" alt="image" src="https://github.com/user-attachments/assets/8d3eca8d-38b1-4c21-a105-be77735508de" />
<br><br>

---

## 7. Which products generate the most revenue?

**Answer:**  
The leading products shown in the dashboard include:

<br><br>
<img width="382" height="248" alt="image" src="https://github.com/user-attachments/assets/84d32f3a-bbaf-4529-8e41-3271d552740e" />
<br><br>

---

## 8. Who are the highest-value customers?

**Answer:**  
**Customer 14646** is the highest-revenue customer at approximately **279.49K**. Other major customers include **18102, 17450, 14911, and 12415**.

<br><br>
<img width="1543" height="472" alt="image" src="https://github.com/user-attachments/assets/e13abeec-541f-446f-924c-002b458c64e0" />
<br><br>


---

## 9. How concentrated is revenue among the top customers?

**Answer:**  
The dashboard insight indicates that the **top 6 customers contribute about 10.9% of total revenue**, with Customer **14646** as the largest individual contributor.

<br><br>
<img width="493" height="461" alt="image" src="https://github.com/user-attachments/assets/f6d81a9d-a874-49da-b3dc-b963eb2200de" />
<br><br>


---

## 10. What is the overall customer value and customer base?

**Answer:**  
The dashboard contains approximately **4.37K registered customers**, with an **average LTV of about 2.29K**.

<br><br>
<img width="1587" height="138" alt="image" src="https://github.com/user-attachments/assets/1b047ed1-ae56-4d91-ba4c-e8be06dd5b80" />
<br><br>

> If the LTV measure is calculated only as revenue divided by customers for this dataset period, consider naming it **Average Revenue per Customer** instead of Lifetime Value unless it truly measures the customer's full lifetime relationship.

---

# Business Recommendations

Based on the dashboard findings:

1. **Reduce dependence on the United Kingdom**  
   Around 84% of revenue comes from the UK. The business should explore growth opportunities in other markets such as Switzerland and Sweden and use the Country filter to identify markets with increasing demand.

2. **Prepare inventory and campaigns before the September–November peak**  
   Revenue increases strongly toward November. Inventory, staffing, and promotions should be planned before the peak period rather than after demand has already increased.

3. **Protect and grow high-value customer relationships**  
   Customers such as 14646, 18102, and 17450 contribute significant revenue. Consider VIP offers, loyalty programs, personalized promotions, or account-based retention campaigns.

4. **Prioritize top-performing products while continuing product discovery**  
   Products such as DOTCOM POSTAGE and REGENCY CAKESTAND 3 TIER are strong revenue contributors. Maintain availability for these products, but continue monitoring the broader catalog because the top 10 products represent only a limited portion of overall product revenue.

5. **Use AOV strategies to increase revenue without relying only on more orders**  
   Product bundles, quantity discounts, recommendations, and cross-selling can help increase the value of each transaction.

6. **Investigate peak days and unusual drops**  
   Review the products, customers, and countries responsible for the November peak. Also be careful when interpreting December because the displayed dataset ends on **December 9, 2011**, so December is only a partial month.

7. **Standardize KPI definitions before final presentation**  
   Make sure AOV / Avg Order Revenue, currency symbols, customer-share percentages, and other repeated KPIs use consistent definitions across all dashboard pages.

---

# How to Use the Interactive Filters

### Country Dropdown

Use the Country dropdown to answer questions such as:

- Which country produces the most revenue?
- Which products perform best in a selected country?
- Which customers are most valuable within that market?
- Does the country's sales trend follow the overall business trend?

### Date Slider

Use the Date slider to:

- Compare different months or periods
- Identify seasonal changes
- Investigate the November sales peak
- Compare customer and product performance over time
- Avoid comparing a partial month directly with a complete month

Using **Country + Date together** allows the dashboard to move from a general company overview to a focused market and time-period analysis.

---

# Dashboard Pages and Their Purpose

| Page | Main Purpose |
|---|---|
| Executive Overview | Overall revenue, orders, units, AOV, trends, country performance, and smart insights |
| Orders Overview | Order volume, average order size, order revenue, daily trend, and detailed invoices |
| Products Overview | Unique products, units sold, product revenue, top products, and detailed product performance |
| Customers Overview | Customer count, customer value, top customers, concentration, and customer insights |

---

# Tools Used

- **Power BI**
- **Power Query** for data cleaning and transformation
- **DAX** for KPIs, measures, rankings, and dynamic insights
- **Excel / CSV source data** for retail transaction records

---

# Key Skills Demonstrated

- Data cleaning and preparation
- Data modeling
- DAX measure creation
- KPI development
- Time-series analysis
- Product analysis
- Customer analysis
- Market analysis
- Interactive filtering
- Business insight generation
- Dashboard design and storytelling

---

# Conclusion

This dashboard transforms retail transaction data into business-focused insights covering **sales, orders, products, customers, markets, and time**.

The main findings show a business with approximately **10M in revenue**, strong dependence on the **United Kingdom**, a major sales peak around **November 2011**, several high-value products and customers, and opportunities to improve customer retention, geographic diversification, and seasonal planning.

The Country dropdown and Date slider make the report interactive, allowing users to move from the overall business view to more specific questions about individual markets and time periods.
