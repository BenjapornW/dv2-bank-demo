# Data Vault 2.0 in Snowflake — Australian Banking Demo

A hands-on **Data Vault 2.0** implementation in **Snowflake** modeled around an Australian retail banking domain. It demonstrates multi-source integration, full history tracking, adding a new source system, and handling schema evolution.

## Architecture

![Data Vault 2.0 Architecture](./dv2-architecture.svg)

- **`LANDING`**: Raw source tables (`CORE_CUSTOMERS`, `CORE_ACCOUNTS`, `CRM_CUSTOMERS`, `LOAN_CUSTOMERS`).
- **`STAGE`**: Views that cleanse keys and generate SHA-256 **Hash Keys** and **Hash Diffs**.
- **`RAW_VAULT`**: Insert-only **Hubs** (`HUB_CUSTOMER`, `HUB_ACCOUNT`, `HUB_LOAN`), **Links** (`LINK_CUSTOMER_ACCOUNT`, `LINK_CUSTOMER_LOAN`), and **Satellites** (`SAT_CUSTOMER_CORE`, `SAT_CUSTOMER_CRM`, `SAT_ACCOUNT`, `SAT_LOAN`, `SAT_CUSTOMER_RISK`).
- **`MART`**: Reporting views (`CUSTOMER_VIEW`, `CUSTOMER_ACCOUNTS_VIEW`).

## Scripts

| File | Purpose |
| :--- | :--- |
| **`01_setup.sql`** | Creates database, schemas, landing tables, staging views, and core vault tables. |
| **`02_load_procedure.sql`** | Creates `RAW_VAULT.LOAD_BATCH(BATCH_ID)` to load Hubs, Links, and Satellites. |
| **`03_load_batches.sql`** | Runs 6 batch scenarios (initial load, city move, new offset account, status change, replay, CRM-first customer). |
| **`04_reporting_validation.sql`** | Builds `MART` views and runs row-count and join checks. |
| **`05_New_source.sql`** | Adds a new **Loan Department** source (`HUB_LOAN`, `LINK_CUSTOMER_LOAN`, `SAT_LOAN`). |
| **`06_existing_sat_new_attribute.sql`** | **Schema Evolution 1:** Adds `CUSTOMER_SEGMENT` to existing `SAT_CUSTOMER_CRM`. |
| **`07_new_sat_new_attribute.sql`** | **Schema Evolution 2:** Creates `SAT_CUSTOMER_RISK` to track `RISK_CATEGORY` independently. |
| **`08_validation.sql`** | Validates history tracking across both schema evolution approaches. |
| **`99_cleanup.sql`** | Drops `DV2_BANK_DEMO`. |

## How to Run

1. Run **`01_setup.sql`** through **`08_validation.sql`** in order inside a Snowflake Worksheet or Workspace.
2. Run **`99_cleanup.sql`** when finished.

## Acknowledgements

Adapted from Deepti Agrawal's tutorial, [*The Ultimate guide to Data Vault 2.0 in Snowflake | Hands On & Advanced Scenarios*](https://youtube.com), and localized to an Australian banking context.
