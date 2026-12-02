# 🏦 Banking & Loan Analysis – Power BI Dashboard

An interactive Power BI dashboard that analyses a bank's loan portfolio across **loans, customers, risk & delinquency, and branch performance**. It is built on a star-schema data model and helps stakeholders track portfolio health, understand who the borrowers are, and spot risky states and under-performing regions.

---

## 🔗 Quick Links

Click a link to open the respective dashboard screenshot:

| Page | Screenshot | Jump to details |
|---|---|---|
| Loan Analysis | [loan-analysis.png](images/loan-analysis.png) | [Details](#1-loan-analysis) |
| Customer Analysis | [customer-analysis.png](images/customer-analysis.png) | [Details](#2-customer-analysis) |
| Risk & Delinquency | [risk-delinquency.png](images/risk-delinquency.png) | [Details](#3-risk--delinquency) |
| Branch Performance | [branch-performance.png](images/branch-performance.png) | [Details](#4-branch-performance) |

---

## 📁 Repository Structure

```
.
├── project.pbix        # Power BI report (data model + 4 report pages)
├── README.md           # Project documentation
└── images/             # Dashboard screenshots
    ├── loan-analysis.png
    ├── customer-analysis.png
    ├── risk-delinquency.png
    └── branch-performance.png
```

---

## 📊 Dashboard Pages

The report has **4 pages** with a shared header and a page navigator on the left for switching between views.

### 1. Loan Analysis
[![Loan Analysis](images/loan-analysis.png)](images/loan-analysis.png)

- **KPI cards:** Total Loans (16K), Loans Approved (12.5K), Average Funds (2M), Average Interest Rate (11)
- **Donut chart:** Total Loans by Loan Type (Personal, Home, Auto, Business, Gold, Education)
- **Area chart:** Total Loans per Month, grouped by quarter
- **Funnel chart:** Total Loans by Application Status (Approved / Rejected / Under Review)

### 2. Customer Analysis
[![Customer Analysis](images/customer-analysis.png)](images/customer-analysis.png)

- **KPI cards:** Average Annual Income (867.88K), Average Credit Score (714.21), Average Age (37.96), Customer Count (10K)
- **Map:** State-wise funds
- **Region slicer:** Central, East, Main, North, South, West
- **Donut chart:** Customers by Gender
- **Ribbon chart:** Year-wise Loans by Loan Type (2023–2026)
- **Bar chart:** Customers by Employment Type

### 3. Risk & Delinquency
[![Risk & Delinquency](images/risk-delinquency.png)](images/risk-delinquency.png)

- **KPI cards:** Average DTI (34.11), Average LTV (67.74), Principal to be paid (₹25.754bn), Interest Amount paid (₹3.364bn)
- **Pie chart:** Payment Amount by Payment Status (Paid vs Not Paid)
- **Column chart:** Top 5 Risk States
- **Table:** Delinquent Customers Watchlist (Customer ID, State, Remaining Amount, Delinquency Days)
- **Slicers:** Year and Ownership Type (Mortgage, Other, Own, Rent)

### 4. Branch Performance
[![Branch Performance](images/branch-performance.png)](images/branch-performance.png)

- **KPI cards:** Total Branches (75), Total Employees (3.23K)
- **Waterfall chart:** Total Loans by State & Region
- **Decomposition tree:** Employees by State → Region → Branch
- **Slicers:** Year and Region

---

## 🗂️ Data Model

Star schema with one fact table and supporting dimension tables:

| Table | Type | Key fields used in the report |
|---|---|---|
| `Fact_Loan` | Fact | Loan_ID, Loan_Type, Application_Status, Funded_Amount, Delinquency_Days |
| `Dim_customer` | Dimension | Customer_ID, Age, Gender, Annual_Income, Credit_Score, Employment_Type, Home_Ownership, State |
| `Dim_loantra` | Dimension (loan transactions) | Loan_ID, Payment_Amount, Payment_Status, Interest_Paid |
| `Dim_Branch` | Dimension | Branch_ID, Branch_Name, Region, State, Employee_Count |
| `Dim_Product` | Dimension | Product attributes |
| `Dim_date` | Dimension | Date attributes (Year, Month, Quarter) |

### DAX Measures

| Measure | Table |
|---|---|
| Average Interest | Fact_Loan |
| Average Funds | Fact_Loan |
| avg ltv | Fact_Loan |
| avg | Fact_Loan |
| Remaining Amount | Dim_loantra |

---

## 💡 Key Insights

- **Portfolio size:** 16K loans in total, of which about 12.5K were approved; a small share (about 0.8K) are still under review.
- **Loan mix:** Personal Loans are the largest category at roughly 30% of all loans.
- **Seasonality:** Loan volume peaks in July and again in December, with dips in May, August and September.
- **Customers:** The 10K customers have an average credit score of about 714 and an average age of about 38. The gender split is close to even (about 51% female, 49% male), and Salaried customers are by far the largest employment group.
- **Repayment:** About 83% of the payment amount is Paid and about 17% is Not Paid.
- **Risk hotspots:** Rajasthan, Gujarat, Tamil Nadu, Telangana and Maharashtra are the top 5 risk states by remaining amount.
- **Branches:** The network has 75 branches and about 3.2K employees, spread across all six regions.

---

## 🛠️ Tools & Features Used

- **Power BI Desktop** (PBIR report format, Fluent 2 base theme with a custom dark/orange style)
- **Power Query** for data loading and transformation
- **DAX** for calculated measures
- **Visuals:** cards, donut, pie, funnel, area/line, ribbon, bar/column, waterfall, decomposition tree, map, table
- **Interactivity:** slicers, page navigator, cross-filtering and drill-down

---

## 🚀 How to Open the Project

1. Install the latest [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Clone or download this repository:
   ```bash
   git clone https://github.com/girishsatya2005-afk/<your-repo-name>.git
   ```
3. Open `project.pbix` in Power BI Desktop.
4. If prompted, refresh the data or update the data source path under **Home → Transform data → Data source settings**.

---

## 📌 Notes

- Data source: _add your dataset description here (e.g. CSV / Excel files, synthetic banking dataset)_
- Large `.pbix` files can be tracked with [Git LFS](https://git-lfs.com/) if the file grows beyond GitHub's size limits.

---

## 👤 Author

**Girish Bhatlapenumarthi**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/girish-bhatlapenumarthi/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?logo=github&logoColor=white)](https://github.com/girishsatya2005-afk)
