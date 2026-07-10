# Review daily imbalances

A **Daily Imbalance** represents the difference between the volume of natural gas that was scheduled or nominated and the volume that was actually received or delivered for a pipeline, pool, storage facility, interconnect, or downstream delivery point on a given gas day.

Daily imbalances occur because natural gas operations are dynamic and actual flows rarely match scheduled volumes exactly due to operational constraints and changing system conditions. These imbalances are monitored to maintain system integrity, support operational decision-making, and provide the foundation for monthly imbalance resolution, cash-out, and settlement processing.

---

## Prerequisites

Before you review daily imbalances, ensure that:

- You have add or modify permissions for the **Daily Imbalances (Pipeline Operations)** screen.
- Required [Pipeline Transport Agreements](../../etrm/pipeline_contracts.md#transport-agreement-tab), [Pipeline Storage Contracts](../../getting_started/pipeline_storage/pipeline_storage_overview.md), [Pools](../../ldcs/pool_management/configure_pool_management.md), Meters, and [Nominations](../../etrm/configure_pipeline_scheduling.md#step-4-create-a-nomination) configurations are properly set up.
- Actual flow, meter, and scheduling data is available for the selected gas days.

## Procedure to review daily imbalances

### Step 1: Access the Daily Imbalances screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Daily imbalances_ in the search bar.
4. Select `Daily Imbalances (Pipeline Operations)` from the results.
 ![daily_imbalance](../images/daily_imbal_nav.png)

5. The screen contains two sections:
    - **Imbalance Query** – Used to define the pipeline, contracts, grouping, and time period for imbalance evaluation.
    - **Imbalance Results** – Displays calculated imbalances across transportation, storage, pooling, interconnects, and delivery points. <br>
     ![daily_imbalance](../images/daily_imbal_screen.png)

### Step 2: Execute the imbalance query

1. In the **Imbalance Query** section, complete the required fields:

| Fields    | Description       |
| -------------------- | ------ |
| Pipeline                     | Select the pipeline for which scheduled, delivered, and imbalance volumes are evaluated.    |
| Pipeline Transport Agreement | Select the transportation agreement included in the imbalance calculation. |
| Pipeline Storage Contract    | Select the storage contract to include storage activity in the imbalance calculation.   |
| From (To)                    | Specify the date range for the imbalance review.   |
| Grouped Drop-Down            | Select how imbalance results are grouped (for example, by Transport Contracts, Storage Contracts, Pooling, Interconnects, Deals, or Retail Demand). |
| Layout Name                  | Specify the saved layout defining column configuration and grid arrangement.     |
| Public/Private               | Specify whether the selected layout is Public or Private.   |
| Select Layout                | Select the layout to refresh the imbalance results grid with the chosen configuration.  |

2. Click `Execute Report` to retrieve imbalance data based on the selected criteria.
3. The results are displayed in the **Imbalance Results** section.

### Step 3: Review imbalance results

Once the report executes, imbalance data is displayed across multiple tabs within the **Imbalance Results** section. Columns may be rearranged using drag-and-drop functionality.

##### Transport Activity

This tab displays imbalances associated with pipeline transportation activity.

| Fields        | Description                                                   |
| ------------- | ------------------------------------------------------------- |
| Up Contract   | Upstream transportation agreement associated with the flow.   |
| Down Contract | Downstream transportation agreement associated with the flow. |
| Month_Year    | Gas month corresponding to the gas day.                       |
| Date          | Gas day for which the imbalance is calculated.                |
| Agmt #        | Transportation agreement identifier.                          |
| Grand Total   | Net imbalance volume for the selected grouping.               |

##### Storage Activity

This tab displays imbalances related to storage injections and withdrawals.

| Fields            | Description                               |
| ----------------- | ----------------------------------------- |
| Contract-Location | Storage contract and associated location. |
| Month_Year        | Gas month of the storage activity.        |
| Date              | Gas day being evaluated.                  |
| Grand Total       | Net storage-related imbalance volume.     |

##### Receipt Vs Delivery

This tab displays differences between receipt and delivery volumes across contracts and locations.

| Fields        | Description                                     |
| ------------- | ----------------------------------------------- |
| Up Contract   | Contract associated with receipt activity.      |
| Down Contract | Contract associated with delivery activity.     |
| Month_Year    | Gas month for the imbalance.                    |
| Date          | Gas day evaluated.                              |
| Agmt #        | Agreement number contributing to the imbalance. |
| Grand Total   | Net receipt versus delivery imbalance.          |

##### Pooling

This tab displays imbalances at pooling locations.

| Fields        | Description                              |
| ------------- | ---------------------------------------- |
| Up Contract   | Contract contributing gas into the pool. |
| Down Contract | Contract withdrawing gas from the pool.  |
| Month_Year    | Gas month for the pool imbalance.        |
| Date          | Gas day being evaluated.                 |
| Pool Location | Pool location identifier.                |
| Grand Total   | Net pool imbalance volume.               |

##### Interconnect

This tab displays imbalances at interconnect and meter locations.

| Fields                       | Description                                                  |
| ---------------------------- | ------------------------------------------------------------ |
| Interconnect Name            | Name of the interconnect location.                           |
| Imbalance Type               | Indicates imbalance type (Receipt or Delivery).              |
| Rec/Del                      | Identifies receipt or delivery direction.                    |
| Date                         | Gas day being evaluated.                                     |
| Transp Agmt Name             | Transportation agreement associated with the flow.           |
| Pipe                         | Pipeline associated with the interconnect.                   |
| Location                     | Location identifier.                                         |
| Meter #                      | Meter identifier.                                            |
| Location Name                | Descriptive name of the location.                            |
| Receipt_Point_ID             | Identifier of the receipt point.                             |
| Pipeline_Storage_Contract_ID | Identifier of the pipeline storage contract.                 |
| Nomination_ID                | ID assigned to the nomination contributing to the imbalance. |
| Delivery_Point_ID            | Delivery point identifier.                                   |
| Grand Total                  | Net imbalance volume.                                        |

##### Under/Overscheduled Deals

This tab displays differences between planned, scheduled, and actual deal volumes.

| Fields          | Description                                     |
| --------------- | ----------------------------------------------- |
| Abbreviation    | Location or deal abbreviation.                  |
| Loc_Name        | Location name.                                  |
| Loc_Abbrev      | Location abbreviation.                          |
| MeterID         | Meter identifier.                               |
| Volume_State    | Indicates Actual, Scheduled, or Planned volume. |
| Planned         | Planned retail demand volume.                   |
| Over Scheduled  | Volume exceeding scheduled demand.              |
| Under Scheduled | Volume below scheduled demand.                  |
| Deal #          | Associated deal identifier.                     |
| Period          | Gas period.                                     |
| Date            | Gas day being evaluated.                        |
| Buy_Sell        | Indicates Buy or Sell deal.                     |
| Grand Total     | Net deal imbalance volume.                      |

##### Retail Demand

This tab displays imbalances associated with downstream retail or distribution demand.

| Fields          | Description                                     |
| --------------- | ----------------------------------------------- |
| Abbreviation    | Retail location abbreviation.                   |
| Name            | Retail location name.                           |
| Loc_Name        | Location name.                                  |
| Loc_Abbrv       | Location abbreviation.                          |
| MeterID         | Meter identifier.                               |
| Volume_State    | Indicates Actual, Scheduled, or Planned volume. |
| Planned         | Planned retail demand volume.                   |
| Over Scheduled  | Volume exceeding scheduled demand.              |
| Under Scheduled | Volume below scheduled demand.                  |
| Deal #          | Associated deal identifier.                     |
| Period          | Gas period.                                     |
| Date            | Gas day being evaluated.                        |
| LDC_Pool        | Pool associated with retail demand.             |
| Grand Total     | Net retail imbalance volume.                    |

### Step 4: Validate imbalance data

After reviewing the imbalance results, confirm that the scheduled volumes align with nomination records and that the actual volumes reflect the corresponding meter and flow data.

Ensure the calculated imbalances remain within contractual and operational tolerance limits, and investigate any significant variances before initiating month-end settlement processing.

## Key points

- Daily imbalances identify discrepancies between scheduled and actual volumes.
- Imbalance review supports operational corrections before month-end.
- Grouping and layout tools allow flexible data analysis.
- Accurate imbalance monitoring reduces downstream settlement adjustments.
- Daily imbalance tracking supports cash-out and financial reconciliation processes.

## Summary

The **Daily Imbalances (Pipeline Operations)** screen provides a detailed, gas-day-level view of how scheduled volumes compare to actual system activity. Regular review of daily imbalances helps ensure system balance, contractual compliance, operational transparency, and accurate financial settlement outcomes.




<!-- 
Before working on the **Daily imbalances (Pipeline operations)** screen, ensure the following prerequisites are met: 

- Ensure the **nGenue** application is installed and use valid login credentials to log into the application.
- Configure the user permissions including [**User type**](../../system_configuration/security_group/user_types.md), [**Security user**](../../system_configuration/security_group/security_user_configuration.md), [**Security group**](../../system_configuration/security_group/security_group_configuration.md), [**Security assign user**](../../system_configuration/security_group/security_group_assign_users.md), and [**Security assign permissions**](../../system_configuration/security_group/security_group_assign_permissions.md) in their respective screens to enable access to the **Daily imbalances (Pipeline operations)** screen.
- Ensure that Pipeline transport agreements, Storage contracts, [**Pools**](../../ldcs/pool_management/configure_pool_management.md), Meters, and [**Nominations**](../../etrm/configure_pipeline_scheduling.md/#step-2-create-a-nomination) are configured.
- Ensure that actual flow, meter, and scheduling data is available for the selected gas days.

---

## Procedure to review daily imbalances         

### Step 1: Navigate to the Daily imbalances screen:

1. Log in to **nGenue** application.
2. Click Search icon and enter *Daily imbalances* in the search bar.
3. Double-click **Daily imbalances** to open the respective screen. 

    ![daily_imbalance](../images/daily_imbal_nav.png)

4. In **Daily imbalances (Pipeline operations)** screen, contains two sections
   
   - **Imbalance query**: This section defines which pipelines, contracts, and time period are evaluated.
   - **Imbalance results**: This section displays calculated imbalances across transport, storage, pooling, and delivery points.

        ![daily_imbalance](../images/daily_imbal_screen.png)

### Step 2: Execute the query

1. Complete the necessary fields available in the **Imbalance query** section to retrieve the imbalances data.

    | Fields | Description |
    |------------|------------|
    | Pipeline | Select the pipeline for which scheduled, delivered, and imbalance volumes are evaluated.  |
    | Pipeline transport agreement | Select the transportation agreement included in the imbalance calculation. |
    | Pipeline storage contract | Select the storage contract from the available dropdown options to include storage activity in the imbalance calculation. |
    | From (To) | Specify the date range for the imbalance review. |
    | Grouped drop-down | Select how daily imbalance results are grouped and displayed in the results grid (for example, by transport contracts, storage contracts, pooling, interconnects, deals, or retail demand).  |
    | Layout name |Provide the name of a saved layout that defines which columns are displayed and how the results grid is arranged. |
    | Public/private | Specify whether the selected layout is shared across users either to be Public or Private. |
    | Select layout | Select the layout to refresh the imbalance results grid with chosen column configuration. |

2. Click **Execute report** to load the data of daily imbalances based on the selected criteria.

### Step 3: Review imbalances

Once the report runs, imbalance data is displayed in the **Imbalance results** section. These results show how gas moved through the system and where mismatches occurred. Data fields provided in the following table can be rearranged dynamically using drag-and-drop functionality to organize the view.

**Transport activity**

This tab displays imbalances associated with pipeline transportation activity.

| Fields | Description |
|------------|------------|
| Up contract | Specifies the upstream transportation agreement associated with the flow.  |
| Down contract | Specifies the downstream transportation agreement associated with the flow. |
| Month_year | Specifies the gas month corresponding to the gas day. |
| Date | Specifies the gas day for which the imbalance is calculated. |
| Agmt # | Specifies the identifier of the transportation agreement. |
| Grand total | Indicates the net imbalance volume for the selected grouping. |

**Storage activity**

This tab displays imbalances related to storage injections and withdrawals.

| Fields | Description |
|------------|------------|
| Contract-location | Specifies the storage contract and associated location.  |
| Month_year | Specifies the gas month of the storage activity. |
| Date | Specifies the gas day being evaluated. |
| Grand total | Indicates the net storage related imbalance volume. |

**Receipt vs Delivery**

This tab displays differences between receipt and delivery volumes across contracts and locations.

| Fields | Description |
|------------|------------|
| Up contract | Specifies the contract associated with receipt activity.  |
| Down contract | Specifies the contract associated with delivery activity. |
| Month_year | Specifies the gas month for the imbalance. |
| Date | Specifies the gas day evaluated. |
| Agmt # | Specifies the agreement number contributing to the imbalance. |
| Grand total | Indicates the net receipt and delivery imbalance. |

**Pooling**

This tab displays imbalances at pooling locations.

| Fields | Description |
|------------|------------|
| Up contract | Specifies the contract contributing gas into the pool.  |
| Down contract | Specifies the contract taking gas out of the pool. |
| Month_year | Specifies the gas month for the pool imbalance. |
| Date | Specifies the gas day being evaluated. |
| Pool location | Specifies the pool location identifier. |
| Grand total | Indicates the net pool imbalance volume. |

**Interconnect**

This tab displays imbalances at interconnect and meter locations.

| Fields | Description |
|------------|------------|
| Interconnect name | Specifies the name of the interconnect location. |
| Imbalance type | Indicates imbalance type either receipt or delivery. |
| Rec/Del | Identifies receipt or delivery direction. |
| Date | Specifies the gas day being evaluated. |
| Transp Agmt name | Specifies the transportation agreement associated with the flow. |
| Pipe | Specifies the pipeline associated with the interconnect.  |
| Location | Specifies the location identifier. |
| Meter # | Specifies the meter identifier. |
| Location name | Specifies the descriptive name of the location. |
| Receipt_point_ID | Specifies the identifier of the receipt point. |
| Pipeline_storage_contract_ID | Indicates the identifier of the pipeline storage contract. |
| Nomination_ID | Indicates the ID assigned to the nomination contributing to the imbalance. |
| Delivery_point_ID | Indicates the delivery point identifier. |
| Grand total | Indicates the net imbalance volume. |

**Under/overscheduled deals**

This tab displays differences between planned, scheduled, and actual deal volumes.

| Fields | Description |
|------------|------------|
| Abbreviation | Specifies the location or deal abbreviation.  |
| Loc_name | Specifies the location name. |
| Loc_abbrev | Specifies the location abbreviation. |
| MeterID | Specifies the meter identifier.  |
| Volume_state | Indicates actual, scheduled, or planned volume. |
| Planned | Indicates planned retail demand volume. |
| Over scheduled | Indicates the volume exceeding scheduled demand. |
| Under scheduled | Indicates the volume below scheduled demand. |
| Deal # | Indicates the associated deal identifier. |
| Period | Specifies the gas period. |
| Date | Specifies the gas day being evaluated. |
| Buy_sell | Indicates the buy or sell deal. |
| Grand total | Indicates the net deal imbalance volume. |

**Retail demand**

This tab displays imbalances associated with downstream retail or distribution demand.

| Fields | Description |
|------------|------------|
| Abbreviation | Specifies the retail location abbreviation.  |
| Name | Specifies the retail location name. |
| Loc_name | Specifies the location name. |
| Loc_abbrv | Specifies the location abbreviation. |
| MeterID | Specifies the meter identifier.  |
| Volume_state | Indicates actual, scheduled, or planned volume. |
| Planned | Indicates planned retail demand volume. |
| Over scheduled | Indicates the volume exceeding scheduled demand. |
| Under scheduled | Indicates the volume below scheduled demand. |
| Deal # | Indicates the associated deal identifier. |
| Period | Specifies the gas period. |
| Date | Specifies the gas day being evaluated. |
| LDC_pool | Indicates the pool associated with retail demand. |
| Grand total | Indicates the net retail imbalance volume. |

Select a record to view its corresponding details. You can also adjust column configurations to refine or expand the displayed imbalances data in the data grid.

---

## Summary

The **Daily imbalances** screen provides a detailed, gas-day-level view of how scheduled volumes compare to actual system activity. Regular review of daily imbalances helps ensure pipeline system balance, contractual compliance, and accurate financial settlement.

--- -->