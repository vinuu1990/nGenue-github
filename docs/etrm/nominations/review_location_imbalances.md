# Review location imbalances

A **Location Imbalance** represents the difference between the total gas received into a specific pipeline location and the total gas delivered out of that location for a given gas day, month, or year. Location imbalances are measured at physical or logical points such as city gates, pooling points, plant inlets, market zones, or storage interconnects.

Location imbalances occur when scheduled or actual receipts and deliveries at a location are not fully aligned. The **Location Imbalances (Pipeline Operations)** screen provides visibility into daily, monthly, and yearly imbalance positions at the location level. This enables operational and commercial teams to monitor exposure, analyze imbalance drivers, and manage financial and operational risk.

## Prerequisites

Before you review location imbalances, ensure that: 
    - You have add or modify permissions for the **Location Imbalances (Pipeline Operations)** screen.
    - Required [Pipeline](../../getting_started/configure_pipeline.md), [Pipeline Location](../../getting_started/pipeline.md#pipeline-location), and volume data configurations are properly set up and available for the selected date range.

## Procedure to review location imbalances

### Step 1: Access the Location Imbalances screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Location imbalances_ in the search bar.
4. Select `Location Imbalances (Pipeline Operations)` from the results.
 ![location_imbalance](../images/location_imbal_nav.png)

5. The screen contains two sections:
    - **Selection Criteria** – Used to define the scope and filters for imbalance analysis.
    - **Yearly/Monthly/Daily Imbalances** – Displays calculated imbalance results based on selected criteria.
 ![location_imbalance](../images/location_imbal_screen.png)

### Step 2: Load imbalance records

1. In the Selection Criteria section, complete the required fields:

| Fields            | Description                                                                                |
| ----------------- | ------------------------------------------------------------------------------------------ |
| Date Range (To)   | Specify the start and end date for the imbalance analysis period.                          |
| Pipeline          | Select the pipeline for which imbalances are reviewed.                                     |
| Pipeline Location | Select the pipeline location acting as the receipt or delivery point.                      |
| Layout Name       | Provide the name of a saved layout defining displayed columns and grid arrangement.        |
| Public/Private    | Specify whether the selected layout is Public or Private.                                  |
| Select Layout     | Select a saved layout to refresh the imbalance results grid with the chosen configuration. |

2. Click `Load Imbalances` to retrieve imbalance data based on the selected criteria.
3. The results are displayed in the Yearly/Monthly/Daily Imbalances section.

### Step 3: Review imbalance results

The Yearly/Monthly/Daily Imbalances section displays the following fields:

| Fields           | Description                                                       |
| ---------------- | ----------------------------------------------------------------- |
| Day              | Gas day for which the imbalance is calculated.                    |
| Year             | Calendar year associated with the imbalance record.               |
| Month            | Month associated with the imbalance record.                       |
| Vol Date         | Gas day or volume effective date.                                 |
| Location         | Pipeline location where the imbalance occurred.                   |
| Rec Vol          | Total receipt volume at the location.                             |
| Del Vol          | Total delivery volume at the location.                            |
| Imbalance        | Net difference between receipt and delivery volumes.              |
| Cumul Imbalances | Running cumulative imbalance position for the selected period.    |
| Cashout          | Indicates whether the imbalance is subject to cashout settlement. |
| Grand Total      | Aggregated imbalance total across the selected period.            |

 ![location_imbalance](../images/location_imbal_result.png)

> _**Note:** You may sort, filter, and rearrange columns using drag-and-drop functionality to customize the imbalance analysis view._

### Verify imbalance positions

After reviewing the results, confirm that receipt and delivery volumes reflect accurate scheduling data, cumulative imbalance positions align with operational expectations, and the selected Date Range and Pipeline Location are correct.
Review locations flagged for Cashout to assess financial impact and prevent operational discrepancies or downstream settlement issues.

## Summary

The **Location Imbalances (Pipeline Operations)** screen provides detailed visibility into receipt and delivery variances at the location level. By reviewing daily, monthly, and yearly imbalance positions, users can proactively manage imbalance exposure, support accurate settlement processing, and ensure operational reliability across the pipeline network.





<!-- 
Before working on the **Location imbalances (Pipeline operations)** screen, ensure the following prerequisites are met: 

- Ensure the **nGenue** application is installed and use valid login credentials to log into the application.
- Configure the user permissions including [**User type**](../../system_configuration/security_group/user_types.md), [**Security user**](../../system_configuration/security_group/security_user_configuration.md), [**Security group**](../../system_configuration/security_group/security_group_configuration.md), [**Security assign user**](../../system_configuration/security_group/security_group_assign_users.md), and [**Security assign permissions**](../../system_configuration/security_group/security_group_assign_permissions.md) in their respective screens to enable access to the **Location imbalances (Pipeline operations)** screen.
- Ensure that [**Pipeline**](../../etrm/configure_pipeline_scheduling.md), **location** and volume data is available for the selected date range.

---

## Procedure to review daily imbalances

### Step 1: Navigate to the Daily imbalances screen:

1. Log in to **nGenue** application.
2. Click Search icon and enter *Location imbalances* in the search bar.
3. Double-click **Location imbalances** to open the respective screen. 

    ![location_imbalance](../images/location_imbal_nav.png)

4. In **Location imbalances (Pipeline operations)** screen, there are two sections
   
   - **Selection criteria**: This section provides filterable fields necessary to define the scope of imbalance analysis.
   - **Yearly/monthly/daily imbalances**: This section displays calculated imbalance results.

        ![location_imbalance](../images/location_imbal_screen.png)

### Step 2: Execute the query

1. Complete the fields available in the **Imbalance query** section to retrieve the imbalances data.

    | Fields | Description |
    |------------|------------|
    | Date range (to) | Specify the start and end date for the imbalance analysis period. |
    | Pipeline | Select the pipeline for which imbalances are reviewed. |
    | Pipeline location | Select the pipeline location that acts as receipt or delivery point. |
    | Layout name | Provide the name of a saved layout that defines which columns are displayed and how the results grid is arranged. |
    | Public/private | Specify whether the selected layout is shared across users either to be Public or Private. |
    | Select layout | Select the layout to refresh the imbalance results grid with chosen column configuration. |

2. Click **Load imbalances** to run the query to retrieve the data of location imbalances based on the selected criteria.

### Step 3: Review imbalances

1. Once the imbalances are generated, results are displayed in the **Yearly/monthly/daily imbalances** section. Data fields provided in the following table can be rearranged dynamically using drag-and-drop functionality to organize the view.

    | Fields | Description |
    |------------|------------|
    | Day | Specifies the gas day for which the imbalance is calculated.  |
    | Year | Specifies the calendar year associated with the imbalance record. |
    | Rec vol | Indicates the total receipt volume at the location. |
    | Del vol | Indicates the total delivery volume at the location. |
    | Cumul imbalances | Displays the running cumulative imbalance position for the period. |
    | Imbalance | Indicates the net difference between the receipt and delivery volumes. |
    | Cashout | Indicates whether the imbalance is subject to cash-out settlement.  |
    | Location | Specifies the pipeline location where the imbalance occurred. |
    | Month | Specifies the month associated with the imbalance record. |
    | Vol date | Specifies the gas day or volume effective date. |
    | Grand total | Indicates the aggregated imbalance total across the selected period. |

    ![location_imbalance](../images/location_imbal_result.png)

---

## Summary

The **Location imbalances (Pipeline operations)** screen in nGenue provides critical visibility into receipt and delivery variances at the location level. By reviewing daily, monthly, and yearly imbalance positions, helps to manage operational risk, support accurate billing, and ensure reliable natural gas supply across the pipeline network.

--- -->