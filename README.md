# Banking Operations & Customer Analytics - MS SQL Server & Power BI

## Situation & Task
Retail banking teams needed to clean inconsistent multi-table customer, account, and transaction records and build an interactive business intelligence dashboard to monitor account balances, transaction volumes (`Credit` vs. `Debit`), customer demographics, and dormant/inactive accounts.

## Action (Tech Stack & Workflow)
* **Tools Used:** MS SQL Server (T-SQL), Power BI Desktop, DAX, Power Query
* **SQL Data Cleaning & Modeling:**
  * Designed relational staging tables (`Customers`, `Accounts`, `Transactions`) in MS SQL Server (`Power_BI2`) to ingest raw records with mixed date formats and referential mismatches.
  * Standardized inconsistent date strings (`MM/dd/yyyy`) using `TRY_CONVERT` and `FORMAT` functions across formats (`111`, `105`, `103`).
  * Joined `Transactions`, `Accounts`, and `Customers` tables into a consolidated analytical view (`CombinedBankingDataset`) for BI reporting.
* **DAX & Two-Page Power BI Dashboard:**
  * Built a dedicated `MeasuresTable` containing custom DAX measures, including **Inactive Account** detection (`MAX(TransactionDate) < TODAY() - 90`), **Monthly Transaction Amount**, **Total Balance**, and **Account/Customer Counts**.
  * Designed a 2-page interactive report with currency slicers (`INR` / `USD`) tracking transaction splits, net balances by account type (`Savings` vs. `Current`), age-group distribution, and customer balance rankings.

## Result & Key Business Insights
* **Transaction Volume Split:** Tracked balanced transaction activity across **Credit (~50%)** and **Debit (~50%)** channels alongside monthly cash-flow fluctuations.
* **Account Type & Balance Distribution:** Segmented customer accounts across **Current** and **Savings** tiers while flagging dormant accounts with no transaction activity in the past **90 days**.
* **Demographic & Customer Concentration:** Analyzed customer distribution across age groups (`18–30` vs. `31–45`) and gender segments, highlighting high-value individual account balances and overdraft outliers.

## Repository Structure
* `Perplexity_PBI_project.pbix` - Power BI Desktop report file with `CombinedBankingDataset`, custom `MeasuresTable` DAX formulas, and 2-page visual layout
