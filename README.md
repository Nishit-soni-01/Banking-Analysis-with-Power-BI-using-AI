# Banking-Data-Analysis-Dashboard

### Dashboard Link: https://app.powerbi.com/links/SPIT86XoI9?ctid=3ad87f0e-1f93-41bd-94f4-82c37d971c88&pbi_source=linkShare

## Problem Statement

This project demonstrates an end-to-end business intelligence workflow, starting from the ground up with AI-powered synthetic data generation in SQL. The primary objective was to simulate a real-world data scenario by intentionally creating a "dirty" dataset with inconsistencies, errors, and outliers. The data was then cleaned and transformed within SQL Server. Finally, the prepared dataset was connected to Power BI to build an analytical dashboard. The dashboard aims to analyze key banking metrics related to customers, accounts, and transactions, including identifying inactive accounts and tracking monthly trends.

### Methodology and Steps Followed

The project was executed in three distinct phases: Data Generation in SQL, Data Cleaning in SQL, and finally, Data Analysis in Power BI.

---
### **Phase 1: AI-Powered Synthetic Data Generation (SQL)**

The entire dataset was created from scratch to mimic a banking environment. This involved creating the database schema and then populating it with synthetic data that included deliberate data quality issues.

-   **Database Schema:** A relational model with three core tables was created.
    ```sql
    -- Customers Table
    CREATE TABLE Customers (
        CustomerID    INT PRIMARY KEY,
        Name          NVARCHAR(100),
        Gender        VARCHAR(10) NULL,
        DateOfBirth   VARCHAR(20),
        -- ... other columns
    );

    -- Accounts Table
    CREATE TABLE Accounts (
        AccountID   INT PRIMARY KEY,
        CustomerID  INT,
        Type        NVARCHAR(20),
        OpenDate    VARCHAR(20),
        Balance     DECIMAL(18,2)
    );

    -- Transactions Table
    CREATE TABLE Transactions (
        TransactionID   INT,
        AccountID       INT,
        TransactionDate VARCHAR(20),
        Type            VARCHAR(20),
        Amount          DECIMAL(18,2),
        -- ... other columns
    );
    ```
-   **Synthetic Data:** 10,000 transaction records were generated with intentional issues like mixed date formats, inconsistent capitalization (e.g., 'Credit' vs 'DEBIT'), negative amounts, outliers, nulls, and mismatched foreign keys to simulate a realistic cleaning challenge.

---
### **Phase 2: Data Cleaning & Transformation (SQL)**

Before analysis, the "dirty" data was cleaned and standardized directly within SQL Server.

-   **Date Standardization:** Mixed date formats across all three tables were cleaned using `TRY_CONVERT` and `FORMAT` to create a single, consistent `MM/dd/yyyy` format.
    ```sql
    UPDATE Customers
    SET DateOfBirth = 
        CASE
            WHEN TRY_CONVERT(date, DateOfBirth, 101) IS NOT NULL 
                 THEN FORMAT(TRY_CONVERT(date, DateOfBirth, 101), 'MM/dd/yyyy')
            -- ... other formats handled
            ELSE DateOfBirth
        END;
    ```
-   **Final Dataset Creation:** The cleaned tables were joined together into a single, denormalized table named `CombinedBankingDataset` for easy analysis in Power BI.
    ```sql
    SELECT ...
    INTO CombinedBankingDataset
    FROM
        Transactions t
        LEFT JOIN Accounts a ON t.AccountID = a.AccountID
        LEFT JOIN Customers c ON a.CustomerID = c.CustomerID;
    ```
---
### **Phase 3: Data Analysis and Visualization (Power BI)**

The `CombinedBankingDataset` from SQL Server was connected to Power BI as the data source for the dashboard.

-   **DAX Measures:** The following DAX measures were created to drive the report's visuals and insights:
    ```dax
    Account Count by Type = COUNT(CombinedBankingDataset[Account_AccountID])

    Count of Transcations = COUNT(CombinedBankingDataset[TransactionID])

    Customer Count by Gender = DISTINCTCOUNT(CombinedBankingDataset[CustomerID])

    Inactive Accounts = CALCULATE(DISTINCTCOUNT(CombinedBankingDataset[Account_AccountID]), FILTER(VALUES(CombinedBankingDataset[Account_AccountID]), CALCULATE(MAX(CombinedBankingDataset[TransactionDate])) < TODAY()-90))

    Monthly Transaction Amount = CALCULATE(SUM(CombinedBankingDataset[Amount]), ALLEXCEPT(CombinedBankingDataset, CombinedBankingDataset[TransactionDate].[Month]))

    Monthly Transaction Balance = CALCULATE(SUM(CombinedBankingDataset[Balance]), ALLEXCEPT(CombinedBankingDataset, CombinedBankingDataset[TransactionDate].[Month]))

    Total Balance = SUM(CombinedBankingDataset[Balance])
    ```
-   **Visualization (Inferred):** The DAX measures were used to create an interactive dashboard featuring:
    -   KPI Cards for Total Balance, Transaction Count, and Inactive Accounts.
    -   Bar/Pie charts showing breakdowns by Account Type and Customer Gender.
    -   A line chart to visualize Monthly Transaction Amount and Balance trends.

---

# Dashboard Snapshot
<img width="1370" height="744" alt="Screenshot 2025-09-27 133220" src="https://github.com/user-attachments/assets/9eb2d034-52f4-41d5-b3b4-4db4aa1e87a0" />
<img width="1372" height="738" alt="Screenshot 2025-09-27 133232" src="https://github.com/user-attachments/assets/f7effe5d-472c-40d0-baa9-93abf36732c4" />


---

# Inferred Insights

This dashboard is designed to answer key business questions about the bank's operations:

-   **Customer Demographics:** What is the distribution of customers by gender?
-   **Account Popularity:** Which account types (e.g., Savings, Current) are the most common among customers?
-   **Account Activity:** How many accounts are currently inactive (no transactions in the last 90 days) and may be at risk of churn?
-   **Financial Trends:** What is the monthly trend of transaction amounts and total account balances? This helps in understanding cash flow and growth over time.
