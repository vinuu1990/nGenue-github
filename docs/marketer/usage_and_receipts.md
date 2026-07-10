# View daily usage and receipts

Daily usage and receipts represent actual gas consumption, scheduled volumes, and imbalance activity associated with marketers, pools, and Local Distribution Companies (LDC). Monitoring this information helps users validate whether actual gas usage aligns with scheduled and received quantities.

The **Usage and Receipts** screen allows users to review and analyze daily gas activity by marketer and pool. Users can apply filters to retrieve usage, receipt, and imbalance information associated with selected pipelines, marketers, pools, and LDCs. This screen supports balancing, scheduling, operational analysis, reconciliation, and reporting workflows.

---

## Prerequisites

Before you view daily usage and receipts, ensure that:

- You have permission to add or modify records in the **Usage and Receipts** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including [user type](../system_configuration/security_group/user_types.md), [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), [security assign user](../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- [LDC](../ldcs/ldcs_configure.md) records are configured.
- [LDC Pool](../ldcs/pool_management/configure_pool_management.md) records are configured.
- [LDC Rate Configuration](../ldcs/ldcs_rider/configure_ldcs_riders.md) records are configured.
- [End User](../getting_started/end_users/create_end_user.md) records are configured.
- [Facility](../facility_management/add_facility.md) records are configured.

---

## Procedure to view daily usage and receipts

### Step 1: Access the Usage and Receipts screen

1. Log in to **nGenue**.
2. Click `Quick Access` in the upper-right corner of the application.

    ![marketer_screen](../getting_started/images/icons/new_ui/quick_access.png)

3. Enter *Usage and receipts* in the search field.
4. Select `Usage and Receipts` from the results.

    ![daily_usage](../marketer/new_ui_images/usage_and_receipts_results.png)

5. The **Usage and Receipts Records** screen opens.
6. The screen contains the following sections:

    - **Usage and Receipts Query**: Enables users to refine and customize the displayed data using criteria such as LDC, pool, marketer, pipeline, and date range. This section helps narrow large datasets to focus on records relevant to the analysis and supports efficient data retrieval.
    - **Usage and Receipts Records**: Displays the results based on the selected filters and provides a comprehensive view of gas usage and receipt details.

        ![usage_and_receipts](../marketer/new_ui_images/usage_and_receipts.png)

---

### Step 2: Execute daily usage and receipts query

1. In the **Usage and Receipts Query** section, configure the required report filters.

2. Complete the fields listed in the table below:

    | Field             | Description                                                                                                                  |
    | ----------------- | ---------------------------------------------------------------------------------------------------------------------------- |
    | Start Date        | Enter the start date used to define the beginning of the reporting range.                                                    |
    | End Date          | Enter the end date used to define the end of the reporting range.                                                            |
    | Pipeline          | Select one or more pipelines used to filter records transmitted through the selected pipeline.                                        |
    | Pipeline Location | Select one or more pipeline locations associated with the selected pipelines used to filter results for a specific delivery or receipt point.                                |
    | Pool              | Select one or more pools used to filter records associated with the selected pool.                                                    |
    | LDC               | Select one or more Local Distribution Companies (LDCs) to include in the query. The system displays only pools associated with the selected LDC. |
    | Marketer          | Select one or more marketers used to filter pools and transactions associated with the selected marketer.                             |

    ![load_records](../marketer/new_ui_images/daily_usage_and_receipts_query.png)

3. Click `Load` to retrieve matching records.

4. The system displays matching records in the **Daily Usage and Receipts** and **Daily Imbalance By Core And Marketers** tabs.

---

### Step 3: Review daily usage and receipts details

The **Daily Usage and Receipts** tab displays detailed daily usage information for each marketer and LDC pool, including actual metered volumes, projected demand, best-known volumes, receipts, and imbalances.

1. Select the **Daily Usage and Receipts** tab.
2. Review the information listed in the table below:

    | Field             | Description      |
    | ----------------- | ---------------------- |
    | Date              | Review the specific date for which gas usage and receipt data are recorded.     |
    | Entity            | Review the facility name associated with the selected pool.       |
    | LDC               | Review the LDC identifier associated with the transaction record.       |
    | Pool Description  | Review the descriptive name of the pool associated with the gas supply.        |
    | LDC Pool ID       | Review the unique system-generated identifier associated with the LDC pool.    |
    | Rate Name         | Review the rate class name associated with the selected LDC rate configuration.    |
    | City Gate         | Review the city gate or delivery point where gas enters the LDC system.       |
    | Supplier          | Review the marketer or supplier associated with the gas delivery.                |
    | Owner             | Review the account owner responsible for the gas supply or billing.         |
    | Projected Demand  | Review the system-estimated gas volume required for the selected date.      |
    | Actual Metered    | Review the actual metered gas volume consumed at the pool level.         |
    | Best Known Volume | Review the best available estimated gas volume when final metered data is unavailable.     |
    | Actual Receipt    | Review the scheduled or confirmed gas receipt volume delivered to the pool.     |
    | Imbalance         | Review the calculated difference between the received volume and consumed volume. Positive values indicate over-supply, while negative values indicate under-supply. |

    ![daily_usage_and_receipts_tab](../marketer/new_ui_images/daily_usage_and_receipts_tab.png)

3. Review the displayed usage and receipt records.

---

### Step 4: Review daily imbalance details

The **Daily Imbalance By Core And Marketers** tab summarizes daily usage, receipts, and imbalance activity by marketer and core pool. This tab provides a consolidated view for identifying trends, monitoring cumulative imbalances, and detecting supply-demand mismatches across marketers and LDCs.

1. Select the **Daily Imbalance By Core And Marketers** tab.
2. Review the available imbalance information listed in the table below:

    | Field        | Description                                                                              |
    | ------------ | ---------------------------------------------------------------------------------------- |
    | Date         | Review the transaction date associated with the recorded activity. |
    | Day           |    Review the day of the week associated with the transaction date. | 
    | Usage        | Review the total daily usage volume associated with the selected marketer and LDC pool.  |
    | Receipts     | Review the total daily gas receipt volume recorded for the marketer and pool.            |
    | Imbalance    | Review the calculated difference between total daily usage and receipt volumes.          |
    | Cumulative   | Review the running total of daily imbalances across the selected reporting period.       |

    ![daily_imbalance_by_core_and_marketers](../marketer/new_ui_images/daily_imbalance_core_marketers.png)

3. Review the displayed imbalance records.

---

## Key points

- Daily usage and receipts data supports balancing, scheduling, and reconciliation workflows.
- Filters help isolate records by LDC, Pool, marketer, pipeline, and reporting period.
- Daily imbalance calculations help identify supply and demand discrepancies.
- Projected demand and actual metered values support operational validation activities.
- Cumulative imbalance tracking helps monitor ongoing overages and shortages.

---

## Summary

The **Usage and Receipts** screen enables users to review daily gas usage, receipts, and imbalance activity within **nGenue**.

By filtering and reviewing daily operational data, users can support balancing activities, scheduling validation, operational analysis, and gas flow management workflows.

---
