# Data Model & Key Performance Metrics (KPIs) 🌿

This project analyzes the sales and cost performance of the **Plant Co.** product line. The data model is constructed from three primary CSV files (originally sheets in an Excel file) to allow for detailed analysis across product lines and customer accounts.

***

## 📊 Data Schema Overview

The data model uses a **Star Schema** centered around the **`Plant_FACT`** table, which contains transactional-level sales data.

### 1. Fact Table (Transactions)

| File Name | Key Fields | Description |
| :--- | :--- | :--- |
| **`Plant_FACT.csv`** | `Product_id`, `Account_id`, `Date_Time` | Contains all transactional data: Sales, Costs, Quantity, and Price per unit. This is the central table for metric calculation. |

### 2. Dimension Tables (Lookups)

| File Name | Key Fields | Description |
| :--- | :--- | :--- |
| **`Plant_Hierarchy.csv`** | `Product_Name_id` (relates to `Product_id` in FACT) | Provides hierarchical details about the products, including **Product\_Family**, **Product\_Group**, **Product\_Size**, and **Produt\_Type**. |
| **`Accounts.csv`** | `Account_id` | Provides geographical and customer details for each transaction, including the **Account** name, **country\_code**, **country2**, and **Postal\_code**. |

### Relationships

The tables are linked as follows:
* `Plant_FACT.Account_id` **<-- One-to-Many -->** `Accounts.Account_id`
* `Plant_FACT.Product_id` **<-- One-to-Many -->** `Plant_Hierarchy.Product_Name_id`

***

## 🧮 Derived Key Performance Metrics (KPIs)

The performance report relies on several calculated metrics, derived directly from the columns in the **`Plant_FACT.csv`** table:

### 1. Total Sales (USD)
The sum of all sales revenue across all transactions.

$$
\text{Total Sales} = \sum (\text{Sales\_USD})
$$

### 2. Total Cost of Goods Sold (COGS)
The sum of the direct costs attributable to the production of the goods sold.

$$
\text{Total COGS} = \sum (\text{COGS\_USD})
$$

### 3. Gross Profit
The core profitability metric, representing sales revenue minus the cost of the goods sold.

$$
\text{Gross Profit} = \text{Total Sales} - \text{Total COGS}
$$

### 4. Gross Profit Margin (%)
This metric expresses Gross Profit as a percentage of Total Sales, indicating how efficiently the company is producing its products.

$$
\text{Gross Profit Margin (\%)} = \frac{\text{Gross Profit}}{\text{Total Sales}} \times 100
$$

### 5. Average Price per Unit
The average realized price for a single unit of product across all transactions.

$$
\text{Avg. Price per Unit} = \frac{\sum (\text{Sales\_USD})}{\sum (\text{quantity})}
$$