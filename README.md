# Emergency Room (ER) Wait Time & Throughput Analysis

An interactive Power BI Desktop dashboard designed to analyze hospital Emergency Room operations, patient wait times, staffing utilization, and department bottlenecks across 9,216 unique ER encounters.

## Key Metrics & Insights
- **Unique ER Encounters:** 9,216
- **Average Wait Time:** 35.3 mins (Critical Wait %: 39.96%)
- **Admission Rate:** 50.04% (4,612 Admitted Patients)
- **Average Satisfaction Score:** 4.99 (Survey Response Rate: 27.31%)
- **Peak Wait Hour Alert:** Saturday at 23:00 (40.7m)

## Dashboard Pages & Features
1. **ER Executive Overview:** High-level KPI cards, Peak Wait Hour Alert banner, day-by-hour Staffing Heatmap, Department Bottleneck Breakdown, Demographics & Acuity stacked bar chart, and Volume vs. Satisfaction trend chart.
2. **Patient Drill-Through (`Patient_Drillthrough`):** Encounter-level table with conditional formatting on wait times and wait-time tiers, allowing deep-dive inspection by age group, day of week, or department referral.
3. **Custom Tooltip (`TT_Slot_Details`):** Hover-over report-page tooltip showing total visits, wait time, department referral breakdown, and admission status split.
4. **Data Model:** Star schema built with `Fact_ER_Encounters`, `Dim_Date`, `Dim_Department`, and a dedicated `_Measures` table.

## Dashboard Previews

### ER Executive Overview
![ER Executive Overview](ER_Executive_Overview.jpg)

### Patient Drill-Through
![Patient Drill-Through](Patient_Drillthrough.jpg)

### Custom Slot Details Tooltip
![Custom Tooltip](TT_Slot_Details.png.png)

## Tools & Technologies
- **Microsoft Power BI Desktop** (Power Query, DAX, Data Modeling, Drill-Through, Custom Tooltips)
- **Visual Design:** Cohesive dark theme with custom Flaticon PNG icons

## How to Use
1. Download `ER_DASHBOARD.pbix` from this repository.
2. Open it using **Power BI Desktop**.
3. Use the **Year**, **Month Name**, **Department Referral**, and **Admission Status** slicers to filter the report.
4. Hover over visuals to view the custom `TT_Slot_Details` tooltip, or right-click an encounter/segment to drill through to `Patient_Drillthrough`.
```[cite: 2, 3, 4]
