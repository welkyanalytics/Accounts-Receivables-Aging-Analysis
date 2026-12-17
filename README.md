markdown
# Accounts Receivable (AR) Aging & Cash Flow Analysis

## 🎯 Project Overview
This project focuses on analyzing credit sales and accounts receivable data to optimize cash flow management and minimize bad debt risks. Using **PostgreSQL** for data transformation and **Power BI** for interactive visualization, this analysis helps the finance team track outstanding balances, evaluate collection effectiveness, and identify high-risk customers.

---

## 💼 Business Problem
Slow collection cycles and unmonitored overdue invoices directly impact the company's operational liquidity. The business needs a systematic way to:
*   Identify total outstanding debt and partition it by risk levels (Aging Buckets).
*   Track customer payment behaviors (Fully Paid vs. Installments vs. Unpaid).
*   Pinpoint high-risk debtors who have invoices overdue by more than 90 days.

---

## 🛠️ Tech Stack & Methodology
*   **Database Engine:** PostgreSQL (pgAdmin 4) for advanced data manipulation and masking.
*   **Data Modeling:** Star Schema design implementation (`fact_ar`, `dim_customers`, `calendar`).
*   **BI & Analytics Platform:** Power BI Desktop & Power Query for ETL and dashboard creation.
*   **Data Transport:** CSV format for optimized portability between systems.

---

## 📊 Data Modeling (Star Schema)
To ensure optimal performance and standard data warehousing practices, the dataset was normalized into a Star Schema:
*   `fact_ar`: Stores transactional fields (`invoice_id`, `gross_amount`, `amount_paid`, `outstanding_balance`,payment_status, aging_bucket).
*   `dim_customers`: Contains anonymized customer data (`customer_id`, `customer_name`).
*   `dim_calendar_full`: Handles time intelligence analytics (`date`, `month`, `quarter`, `year`).

---

## 💻 Advanced SQL Implementation
Below is the PostgreSQL script utilizing **CTEs (Common Table Expressions)**, **Conditional Logic (CASE WHEN)**, and date metrics to dynamically calculate the aging days and segment the invoices:

WITH total_payments AS (
    -- CTE 1: Calculate the total amount paid per invoice
    SELECT 
        invoice_id,
        SUM(amount_paid) AS total_amount_paid
    FROM fact_accounts_receivable
    GROUP BY invoice_id
),

ar_aging_analysis AS (
    -- CTE 2: Join receivables fact table with total payments and calculate aging metrics
    SELECT 
        i.invoice_id,
        i.customer_id,
        i.invoice_date,
        i.gross_amount,
        COALESCE(p.total_amount_paid, 0) AS total_amount_paid,
        (i.gross_amount - COALESCE(p.total_amount_paid, 0)) AS outstanding_balance,
        
        -- Calculate Days Past Due (DPD) dynamically in PostgreSQL
        (CURRENT_DATE - i.invoice_date) AS days_past_due
    FROM fact_accounts_receivable i
    LEFT JOIN total_payments p ON i.invoice_id = p.invoice_id
)

-- Main Query: Determine Payment Status and Categorize into AR Aging Buckets
SELECT 
    invoice_id,
    customer_id,
    invoice_date,
    gross_amount,
    total_amount_paid,
    outstanding_balance,
    
    -- Conditional Logic for Payment Status
    CASE 
        WHEN outstanding_balance = 0 THEN 'Fully Paid'
        WHEN outstanding_balance > 0 AND total_amount_paid > 0 THEN 'Installment'
        ELSE 'Unpaid'
    END AS payment_status,
    
    days_past_due,
    
    -- Standard Industry AR Aging Buckets for Power BI Slicers
    CASE 
        WHEN outstanding_balance = 0 THEN 'Current'
        WHEN days_past_due <= 30 THEN '0-30 Days'
        WHEN days_past_due <= 60 THEN '31-60 Days'
        WHEN days_past_due <= 90 THEN '61-90 Days'
        ELSE '> 90 Days (High Risk)'
    END AS aging_bucket
FROM ar_aging_analysis;

## 📈 Power BI Dashboard & Insights
*(Tip: Take a screenshot of your Power BI dashboard and insert the image here)*
![Dashboard Screenshot](link-to-your-screenshot-image.png)

### Key Metrics Tracked:
1.  **Total Outstanding Balance:** The absolute sum of uncollected credits.
2.  **Collection Effectiveness Index (CEI):** Percentage of credit successfully recovered.
3.  **Aging Buckets:** Breakdown of debt segments (Current, 0-30 days, 31-60 days, 61-90 days, >90 days).

### Actionable Business Recommendations:
*   **Immediate Action Required:** Customers in the `>90 Days` bucket should be automatically flagged, and further credit approvals must be frozen.
*   **Proactive Reminders:** Automate notification sequences for accounts entering