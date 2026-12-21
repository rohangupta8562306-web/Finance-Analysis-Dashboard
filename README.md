# Finance Analysis Dashboard | Power BI

An interactive **Power BI Finance Analysis Dashboard** designed to analyze financial transactions, customer behavior, transaction performance, fees, taxes, and regional financial trends.

This project provides insights into transaction volumes, transaction amounts, customer segments, transaction statuses, payment types, and geographical performance through interactive visualizations and detailed transaction-level analysis.

## 📊 Project Overview

The Finance Analysis Dashboard helps monitor and analyze financial transactions across different business dimensions. It provides an overview of financial performance and allows users to explore transaction details using interactive filters and visual reports.

The dashboard consists of two report pages:

1. **Overview Analysis** – Provides a high-level view of financial performance through key performance indicators and interactive charts.
2. **Transaction** – Provides detailed transaction-level information for deeper analysis and drill-down.

## 🎯 Business Objectives

- Analyze overall financial transaction performance.
- Monitor monthly transaction amount trends.
- Compare successful, failed, and pending transactions.
- Understand financial contributions from different customer segments.
- Analyze transaction performance across states.
- Compare transaction types based on amount, fees, and taxes.
- Understand transaction distribution by gender.
- Track year-over-year (YoY) financial performance.
- Provide detailed transaction-level insights for further investigation.

## 📌 Dashboard Features

### 1. Overview Analysis

The Overview Analysis page provides a summary of financial performance using KPIs and interactive visualizations.

**Key Performance Indicators (KPIs):**
- Total Amount (YoY)
- Total Transactions
- Average Transaction Value
- Total Fees
- Total Tax

**Visualizations:**
- Total Amount by Month
- Amount by Transaction Status (Success, Failed, Pending)
- Amount by Customer Segment (Retail, Premium, SME, Corporate, Wealth)
- Amount by State
- Transaction Type Analysis
- Total Amount by Gender

### 2. Transaction Analysis

The Transaction page provides a detailed view of individual financial transactions.

It supports detailed analysis of transaction records and helps users investigate transaction-level information.

## 🎛️ Interactive Filters

The dashboard includes dynamic filters to explore financial data from different perspectives:

- Year
- Dynamic Measure
- Occupation
- Category

These filters allow users to interact with the dashboard and focus on specific business requirements.

## 📂 Project Structure

```text
Finance-Analysis-Dashboard/
│
├── FINANCE ANALYSIS.pbix
│
├── README.md
│
├── finance_transactions.xlsx
│
└── Power BI - Finance Analysis/
    │
    ├── finance_transactions.csv
    │
    ├── customers.csv
    │
    ├── Business Requirements.docx
    │
    └── Images Used/
```

## 📁 Dataset Description

This project uses financial transaction data and customer information.

### 1. Finance Transactions Dataset

**File:** `finance_transactions.xlsx`

The transaction dataset contains approximately **50,069 transaction records** with the following columns:

| Column | Description |
|---|---|
| transaction_id | Unique transaction identifier |
| transaction_date | Date of the transaction |
| account_id | Account identifier |
| customer_id | Customer identifier |
| transaction_type | Type of financial transaction |
| channel | Transaction channel |
| merchant_category | Merchant category |
| amount | Transaction amount |
| fee_amount | Transaction fee |
| tax_amount | Transaction tax |
| currency | Transaction currency |
| transaction_status | Transaction status |
| is_fraud | Fraud indicator |
| risk_score | Transaction risk score |
| reference_no | Transaction reference number |

### 2. Customer Dataset

**File:** `customers.csv`

The customer dataset contains approximately **5,000 customer records** with customer and demographic information.

Key columns include:

- customer_id
- fisrt_name
- second_name
- gender
- date_of_birth
- city
- state
- occupation
- customer_segment
- annual_income
- join_date

## 💳 Transaction Types

The dataset includes the following transaction types:

- Bill Payment
- Card Payment
- Deposit
- Fee Charge
- Interest Credit
- Investment
- Loan EMI
- Refund
- Transfer
- Withdrawal

## 🛠️ Tools & Technologies

- **Power BI Desktop** – Dashboard development and data visualization
- **Microsoft Excel** – Dataset storage and data inspection
- **CSV** – Source data files
- **Power Query** – Data preparation and transformation within Power BI
- **DAX** – Measures and calculations within Power BI

## 📈 Key Insights

The dashboard is designed to help users investigate:

- Overall transaction amount and volume.
- Monthly financial transaction trends.
- Transaction success and failure distribution.
- Customer segment contribution to total transaction amounts.
- State-wise financial performance.
- Transaction type performance based on amount, fees, and taxes.
- Gender-wise transaction distribution.
- Year-over-year changes in financial performance.

## 🚀 How to Use the Project

1. Clone or download this GitHub repository.
2. Install **Microsoft Power BI Desktop**.
3. Open `FINANCE ANALYSIS.pbix` using Power BI Desktop.
4. If prompted, update the data source paths to match the location of the downloaded datasets.
5. Refresh the data if required.
6. Explore the Overview Analysis and Transaction report pages.
7. Use the available filters to analyze different aspects of financial performance.

## 📅 Dataset Coverage

- **Transaction date range:** January 2023 – April 2026
- **Transaction records:** Approximately 50,069
- **Customer records:** Approximately 5,000

## 🔒 Data Privacy Notice

The supplied datasets contain customer-related and financial information, including names, dates of birth, income, customer identifiers, transaction amounts, and reference numbers.

Before making this repository public, ensure that all datasets and report contents are authorized for public sharing. Use anonymized or synthetic data where necessary. Consider keeping the repository private if the data contains confidential or personally identifiable information.

## 👨‍💻 Author

**Rohan Gupta**

GitHub: [rohangupta8562306-web](https://github.com/rohangupta8562306-web)

---

⭐ If you find this project useful, feel free to star the repository!
