# Review storage contract daily activity

The **Storage Contract Daily Activity** screen is used to review and analyze day-level operational activity for pipeline storage contracts within a selected date range.

It provides a consolidated view of daily injections, withdrawals, balances, and contractual limits, helping users monitor storage utilization, compliance, and operational performance.

The primary purpose of the **Storage Contract Daily Activity** screen is to:

* Review daily storage activity for one or more storage contracts.
* Analyze injections and withdrawals against contractual limits.
* Track cumulative storage balances over time.
* Monitor maximum and minimum storage constraints.
* Support operational reconciliation and audit requirements.
* Identify potential storage capacity or compliance issues.

---

## Prerequisites

Before using the **Storage Contract Daily Activity** screen, ensure that:

- You have permission to view or modify records in the **Storage Contract Daily Activity** screen.  
- [Storage contracts](../etrm/pipeline_contracts.md#) are configured and active.  
- Daily storage activity data is available for the selected period.  
- The associated [pipeline](../getting_started/configure_pipeline.md) is configured and accessible.

---

## Procedure to review storage contract daily activity

### Step 1: Access the Storage Contract Daily Activity screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Storage Contract Daily Activity* in the search bar.
4. Select `Storage Contract Daily Activity` from the results.

     ![storage_contract_daily_activity_1](./images/storage_contract_daily_activity_1.png)

5. The **Storage Contract Daily Activity** screen opens.
6. The screen contains two main sections:

    - **Filter Storage Contracts**: In this section, you can define which storage contracts and time period should be analyzed.
    - **Storage Contract Daily Activity Details**: This section displays storage contracts's daily operational data in a tabular format.

        ![storage_contract_daily_activity_2](./images/storage_contract_daily_activity_2.png)

         The **Storage Contract Daily Activity** screen is opened and ready for analysis.

---

### Step 2: Filter and load storage contract data

1. In the **Filter Storage Contracts** section:

     - Select the `Pipeline` (required). This determines which pipeline’s storage contracts are available for review.  
     - Optionally select one or more `Storage Contracts`.  
     - Enable `Date Range` and enter the *From* and *To* dates.  

2. Click `Load Storage Contracts`.

     ![storage_contract_daily_activity_3](./images/storage_contract_daily_activity_3.png)

     Storage contract data is loaded successfully for the selected filters.

---

### Step 3: Review daily storage activity details

1. In the **Storage Contract Daily Activity Details** section, review the data displayed for each contract, location, and date.

    This section provides both contract attributes and quantitative storage metrics, allowing users to validate daily movements and cumulative balances.

    ![storage_contract_daily_activity_4](./images/storage_contract_daily_activity_4.png)

2. Analyze contract attributes:

    | Fields       | Description                                                                                   |
    | ------------ | --------------------------------------------------------------------------------------------- |
    | Date         | Displays the gas day for which storage activity is reported.                                  |
    | Abbreviation | Displays the short code or abbreviation associated with the storage contract or storage type. |
    | Location     | Displays the physical or logical storage location associated with the contract.               |
    | Pipeline Id  | Displays the internal pipeline identifier linked to the storage contract.                     |
    | Location M   | Displays the mapped or market location used for storage accounting and valuation.             |

3. Review quantitative metrics:

    | Fields      | Description                                                                                 |
    | ----------- | ------------------------------------------------------------------------------------------- |
    | Max Storage | Displays the maximum storage capacity allowed under the contract for the given date.        |
    | Min Storage | Displays the minimum storage level that must be maintained under the contract.              |
    | Max Inj Qty | Displays the maximum allowable injection quantity for the day based on contract limits.     |
    | Max WTD Qty | Displays the maximum allowable withdrawal quantity for the day based on contract rules.     |
    | Net Volume  | Displays the net change in storage for the day (injection minus withdrawal).                |
    | Cumulative  | Displays the cumulative storage balance as of the selected date.                            |
    | Value Per M | Displays the valuation or cost per unit associated with the storage balance, if applicable. |
    | Perc of Max | Displays the percentage of utilized storage relative to the maximum storage capacity.       |

4. Data interpretation:

    Once storage contract data is loaded. Use this data to:

    - Validate injections and withdrawals.  
    - Monitor cumulative balances.  
    - Identify constraint violations.  
    - Assess storage utilization.

---

### Step 4: Verify storage activity and trends

1. Confirm that:

    - Daily net volumes reflect expected operations  
    - Cumulative balances are within contractual limits  
    - Maximum and minimum constraints are not violated  
    - Storage utilization aligns with operational expectations

2. Identify any anomalies or trends requiring further investigation.
3. Storage activity and trends are verified successfully.

---

## Key points

- Pipeline selection is required to load storage contracts.  
- Date range controls which daily records are displayed.  
- Net Volume represents daily operational impact.  
- Cumulative values track storage balance over time.  
- Storage limits help identify compliance risks.  
- This screen is analytical and does not modify data.  

----

## Summary

The **Storage Contract Daily Activity** screen provides a detailed, day-by-day view of storage operations.

By reviewing daily movements, cumulative balances, and contractual limits, you can monitor performance, ensure compliance, and support reconciliation and reporting processes within **nGenue**.

---