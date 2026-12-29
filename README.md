# End-to-End Logistics & Supply Chain Analytics (Python | SQL Server | Power BI)

## Project Overview
An end-to-end data analytics project analyzing **2,000 commercial shipments** (`$396.12K` total freight spend) across multiple warehouses and carriers. The goal was to clean raw operational records, audit carrier reliability vs. freight cost efficiency, pinpoint warehouse delay bottlenecks, and build an interactive two-page Power BI executive dashboard.

---

## Tech Stack & Workflow
1. **Data Cleaning & Preprocessing (`Python` — `pandas`, `numpy`):**
   - Identified **41 missing `Cost` records** across active completed shipments (`36 Delivered`, `5 Delayed`).
   - Ran correlation analysis (`Distance_miles` $r = 0.436$ vs. `Weight_kg` $r = 0.021$) and imputed missing freight bills using **carrier-specific median cost-per-mile rates** rather than dropping valid records.
   - Detected and corrected **decimal-shift data entry typos** in `Weight_kg` (`1062.2 kg` $\rightarrow$ `10.62 kg`, `5404.2 kg` $\rightarrow$ `54.04 kg`) and `Cost` (`$6,229.12` $\rightarrow$ `$622.91`, `$6,562.21` $\rightarrow$ `$656.22`, `$1,597.99` $\rightarrow$ `$159.80`), and replaced an impossible `0.0 kg` shipment weight with the median (`20.7 kg`).
2. **Exploratory Data Analysis (`SQL Server` — T-SQL):**
   - Audited row counts, date ranges (`2023–2024`), and delivery status distributions (`82.40%` Delivered, `9.95%` Delayed, `3.80%` In Transit, `2.25%` Lost, `1.60%` Returned).
   - Built carrier scorecards, warehouse bottleneck rankings, and route-level spend/delay aggregations.
3. **Interactive Business Intelligence (`Power BI Desktop` — DAX):**
   - **Page 1 (`Executive Overview`):** High-level KPI cards, Carrier Cost per Mile vs. Lost Rate combo chart, Origin Warehouse Delay Rate bar chart, Monthly Freight Spend seasonality trend, and Shipment Status breakdown.
   - **Page 2 (`Logistics KPI & SLA Scorecard`):** Latest-month KPI trend cards benchmarked against SLA targets (`90.0%` On-Time, `$0.150/mi` cost, `1.50%` Lost Rate, `3.5` Transit Days), Carrier SLA Matrix with conditional icons, and Top High-Delay Shipping Lanes table.

---
<img width="1317" height="806" alt="image" src="https://github.com/user-attachments/assets/8b1ec2ff-a501-4d8e-a74d-a2ac91c1289b" />

<img width="1337" height="807" alt="image" src="https://github.com/user-attachments/assets/6b07a187-7625-4033-abbb-01ff1b129be6" />


## Key Business Insights & Recommendations
- **Carrier Cost vs. Reliability Trade-Off:** Budget carriers **Amazon Logistics** (`$0.147/mi`) and **USPS** (`$0.146/mi`) offer the lowest rates per mile but suffer the highest lost-package rates (**`4.38%`** and **`4.11%`**). Shifting high-value shipments to **UPS** (**`0.00%` lost rate** at `$0.157/mi`) minimizes inventory loss for a `$0.01/mi` premium.
- **Warehouse Delay Bottlenecks:** **Warehouse_Hou (`11.79%`)** and **Warehouse_Mia (`11.44%`)** experience nearly double the delay rate of top-performing **Warehouse_Nyc (`5.88%`)**. Auditing dispatch workflows at Houston and Miami is the highest-impact operational fix.
- **Seasonal Spend Peaks:** Monthly freight spend peaks in **November (`$41K`)**—**58% higher** than the **February low (`$26K`)**—highlighting the need for early Q4 carrier capacity lock-ins.
