# Supplier Evaluation System

**Data Analytics Project | Python, Excel, Power BI**

A weighted vendor-ranking framework that scores suppliers on **cost, quality and logistics** metrics using purchase-order data, with statistical validation, trend analysis, an Excel report and a Power BI-ready data model.

![KPI Dashboard](images/kpi_dashboard.png)

---

## Dataset
- **Source:** Kaggle – *Procurement KPI Analysis Dataset*
- **Size:** 777 purchase orders, 11 columns
- **Coverage:** 5 suppliers, 5 item categories, orders from Jan 2022 to Jan 2024

## Pipeline
1. **Load & clean:** automated checks with a data-quality report (missing dates and defects, invalid lead times, cancelled orders)
2. **Feature engineering:** savings %, price index, spend, lead time, defect rate, compliance flags, time periods
3. **EDA:** distributions and correlation matrix
4. **Supplier KPIs:** delivery variability (std dev, CV), defect rate, non-compliance, cancellation rate, savings
5. **Weighted scoring:** min-max scaled metrics → Cost (30%), Quality (40%) and Logistics (30%) pillars → final score and tier
6. **Sensitivity analysis:** ranking tested under 5 weighting scenarios
7. **Statistical tests:** ANOVA, Kruskal-Wallis, chi-square and Spearman correlation
8. **Trends:** quarterly, by category and supplier × category
9. **Outputs:** charts, KPI dashboard, Excel report with native charts, CSVs and a Power BI star-schema model with DAX measures

## Key Results

| Rank | Supplier | Cost | Quality | Logistics | Final Score | Tier |
|---|---|---|---|---|---|---|
| 1 | Alpha_Inc | 75.2 | 95.1 | 57.7 | **77.9** | Preferred |
| 2 | Gamma_Co | 24.3 | 73.6 | 97.7 | **66.0** | Approved |
| 3 | Epsilon_Group | 28.7 | 96.5 | 30.4 | **56.3** | Approved |
| 4 | Beta_Supplies | 22.0 | 40.5 | 14.5 | **27.2** | Watchlist |
| 5 | Delta_Logistics | 50.0 | 0.0 | 13.9 | **19.2** | Watchlist |

| KPI | Value |
|---|---|
| Purchase orders | 777 |
| Total spend | 45.4M |
| Negotiated savings | 3.93M |
| Avg lead time | 10.7 days |
| Defect rate | 6.7% |
| Compliance rate | 82% |
| Cancellation rate | 8.1% |

**Insights**
- **Alpha_Inc** ranks first in 4 of the 5 weighting scenarios. It has strong quality and the best negotiated savings (8.2%).
- **Delta_Logistics** has the highest defect rate (14.3%) and non-compliance (39% of orders), so it is placed on the watchlist.
- Suppliers differ **significantly** in defect rate and compliance (p < 0.05).
- Lead time, savings, price and cancellations are **not** significantly different between suppliers, so gaps on those metrics are only indicative.

## Power BI Dashboard
File: [`powerbi/Supplier_Evaluation_Dashboard.pbix`](powerbi/Supplier_Evaluation_Dashboard.pbix). Open it in Power BI Desktop, which is free.

**Page 1: Overview**
- KPI cards: Total Orders (777), Total Spend (45.37M), Negotiated Savings (3.93M), Avg Lead Time (10.73 days), Defect Rate (6.75%), Compliance Rate (82.37%), Cancellation Rate (8.11%)
- Supplier ranking: final weighted score by supplier (bar chart)
- Quarterly spend (columns) with defect rate (line). 2024Q1 is excluded because it holds only one order.

**Page 2: Supplier Scorecard**
- Scorecard table sorted by rank: cost, quality and logistics pillar scores, final score and tier
- Sensitivity matrix: each supplier's rank under the 5 weighting scenarios

**DAX measures**
```DAX
Total Orders        = COUNTROWS(Clean_Data)
Total Spend         = SUM(Clean_Data[spend])
Negotiated Savings  = SUM(Clean_Data[savings_value])
Avg Lead Time       = CALCULATE(AVERAGE(Clean_Data[lead_time_days]), Clean_Data[is_cancelled] = 0)
Defect Rate %       = VAR t = FILTER(Clean_Data, Clean_Data[is_cancelled] = 0 && NOT ISBLANK(Clean_Data[defective_units]))
                      RETURN DIVIDE(SUMX(t, Clean_Data[defective_units]), SUMX(t, Clean_Data[quantity])) * 100
Compliance Rate %   = DIVIDE(CALCULATE(COUNTROWS(Clean_Data), Clean_Data[compliance] = "Yes"), COUNTROWS(Clean_Data)) * 100
Cancellation Rate % = AVERAGE(Clean_Data[is_cancelled]) * 100
```
Every card value matches the Python notebook output.

## Visuals
| | |
|---|---|
| ![Ranking](images/ranking_and_pillars.png) | ![Radar](images/supplier_radar.png) |
| ![Trends](images/procurement_trends.png) | ![Variability](images/variability_and_tradeoff.png) |

## Repository Structure
```
├── Supplier_Evaluation_System.ipynb        # full analysis notebook (already run)
├── Procurement_KPI_Analysis_Dataset.csv    # dataset
├── images/                                 # charts and KPI dashboard (PNG)
├── outputs/
│   ├── Supplier_Evaluation_Report.xlsx     # Excel report with native charts
│   ├── supplier_scorecard.csv
│   └── sensitivity.csv
├── powerbi/
│   ├── Supplier_Evaluation_Dashboard.pbix  # Power BI dashboard
│   └── data_model/                         # star-schema CSVs, DAX measures, build guide
└── README.md
```

## How to Run
1. Open the notebook in **Google Colab** and upload the CSV when prompted. In **Jupyter**, keep the CSV in the same folder as the notebook.
2. Run all cells. All outputs are saved to `outputs/`.
3. Open `powerbi/Supplier_Evaluation_Dashboard.pbix` in Power BI Desktop to see the dashboard.

## Tech Stack
Python (Pandas, NumPy, SciPy, Matplotlib, Seaborn), Excel (XlsxWriter), Power BI (DAX)
