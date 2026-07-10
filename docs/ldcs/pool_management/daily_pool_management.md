# View daily pool management

This guide explains how to monitor pool balances, member usage, balancing services, banking limits, MDQ exposure, and demand forecasts using the **Daily Pool Management** screen in **nGenue**.

The **Daily Pool Management** screen provides a consolidated, day-level operational view of LDC pools. It enables operations, scheduling, and balancing teams to track usage, manage imbalances, validate tolerance limits, and respond to daily supply and demand conditions.

---

## Prerequisites

Before reviewing daily pool management, ensure that:

- You have permission to add or modify records in the **Daily Pool Management** screen.
- An [LDC](../ldcs_configure.md) is configured with active pools and pool members.
- Pool rules such as nomination source, tolerance, MDQ, and banking limits are defined.
- Member usage data (actual or estimated) is available for the selected date range.
- Storage and balancing services are configured (if applicable).

---

## Procedure to view daily pool management

### Step 1: Access the Daily Pool Management screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Daily Pool Management* in the search bar.
4. Select `Daily Pool Management` from the results.

    ![daily_pool_management_1.png](./images/daily_pool_management_1.png)

5. The **Daily Pool Management** screen opens.
6. The screen contains two main sections:

     - **Pool Query and Settings**: Defines LDC, pools, date range, calculation options, and data scope.
     - **Pool Management and Balancing**: Displays pool-level daily data and discrepancies.

         ![daily_pool_management_2.png](./images/daily_pool_management_2.png)

---

### Step 2: Configure pool query filters

1. In the **Pool Query and Settings** section, select the required filters.
2. Enter or select the following fields:

    | Field | Description |
    | --- | --- |
    | LDC| Selects the Local Distribution Company for which pool data is displayed. All pools and members are scoped to the selected LDC. |
    | Pool | Filters results to a specific pool. When left blank, all eligible pools for the selected LDC are included. |
    | Marketer | Filters pool data by marketer associated with pool members.|
    | View Multiple Pools| Allows multiple pools to be loaded and reviewed simultaneously.|
    | Date Range | Defines the gas day range for which daily pool balances and usage are calculated.|
    | Display Level| Controls whether data is grouped across selected pools or displayed for individual pools.|
    | Calculate Member Usage as| Determines whether member usage is calculated using **Actual Meter Reads** or **Estimated Usage**. |
    | Highlight the next *n* Days| Highlights upcoming gas days to help focus on near-term balancing risks. |
    | Recalculate Member Usage Estimates | When enabled, recalculates estimated usage based on the latest available inputs. |
    | Round to Whole #s| Rounds displayed volumes to whole numbers for simplified operational review. |

3. Select the required **[LDC](../ldcs_configure.md)** before proceeding.
4. Click `Load Pool Dailies`.
5. The pool data scope is defined based on selected filters.

---

### Step 3: Review pool attributes

1. Review the **Pool Attributes** section for configuration details.

    | Field | Description |
    | --- | --- |
    | Pool Account # | Unique identifier assigned to the pool by the LDC.|
    | Active Member Count| Number of currently active members participating in the pool. |
    | Nomination Source| Indicates whether nominations are managed at the pool level or member level.|
    | Multi-Point Volumes| Indicates whether the pool supports volumes across multiple receipt or delivery points. |
    | Location Count | Number of pipeline locations associated with the pool.|
    | Unit of Measure| Unit in which pool volumes are managed (for example, Dth or MMBtu). |
    | LDC Required Noms Enabled| Indicates whether LDC-mandated nominations are enforced for this pool.|
    | Month End Tolerance Method | Defines how month-end tolerance is calculated and applied.|
    | Pool Peak Months | Identifies peak months used for tolerance and MDQ calculations. |
    | Daily Storage Enabled| Indicates whether daily storage balancing is enabled. |
    | Imbalance Ownership| Specifies whether imbalances are owned by the pool or individual members. |
    | Pool Storage Target Category | Storage target classification used for pool balancing.|
    | MDN Effective Months | Months during which MDN rules apply.|
    | MDQ Effective Months | Months during which MDQ rules apply.|

---

### Step 4: Review month-end values

Review the **Month End Values** section that summarizes cumulative pool-level performance and compliance metrics.

| Field | Description |
| --- | --- |
| Demand Pool | Total aggregated pool demand for the selected month.|
| Monthly Out of Tolerance| Indicates whether the pool has exceeded defined tolerance thresholds. |
| Month End Balance | Net imbalance position of the pool at month end.|
| Outer/Lower Tolerance Limit | Defined tolerance limits used to evaluate imbalance exposure. |
| Beginning Storage | Storage balance at the beginning of the month.|
| Ending Storage| Storage balance at the end of the month.|
| LDC Required Delivery | Delivery obligation imposed by the LDC for the pool.|

---

### Step 5: Analyze daily pool balances

In the **Pool Management and Balancing** section, review daily records. Each row represents a pool-day combination, enabling users to analyze daily balancing status and forecast alignment.

#### Daily balance fields

| Field | Description |
| --- | --- |
| Pool Name| A pool identifier / Name of the pool being managed.  |
| Pooling Date | Gas day for which balances are calculated.|
| Day| Day of the week for operational reference.|
| Purchased Balancing Svc| Volumes procured through balancing services.|
| Purchased Balancing Cost | Cost associated with purchased balancing services.|
| Used Balancing Svc | Actual balancing service volumes utilized.|
| Maximum Allowable Bank % | Maximum percentage of imbalance allowed to be banked. |
| Allowable Bank | Calculated allowable bank volume. |
| Pool MDQ | Maximum Daily Quantity limit applicable to the pool.|
| Member Usage per System| Aggregated member usage across all systems. |
| AI Pool Forecast | AI-generated forecast of expected pool demand.|
| Latest AI Forecast | Most recent forecast value reflecting updated inputs. |

#### Transaction-level context

Although pool data is displayed at an aggregated level, values are derived from underlying sources such as:

- Member usage and meter reads.
- Pool nominations and balancing service usage.
- Storage injections and withdrawals.
- LDC-defined rules and tolerance configurations.

This ensures transparency and traceability of pool-level balances.

---

### Step 6: Use toolbar actions (optional)

Use available toolbar **global actions** that control data refresh, configuration, calculations, imports, exports, and pool-level operations.

#### Horizontal action toolbar icons

The horizontal toolbar provides operational controls for managing activities across different views and time periods, supporting daily balancing and compliance tasks.

![daily_pool_management_3.png](./images/daily_pool_management_3.png)

| Icons | Icons name | Description|
| --- | --- |--- |
| ![](../../assets/images/icons/refresh_records.png) | Refresh| Reloads the screen data based on the current Pool Query and Settings without modifying any selections. Typically used after data updates or recalculations.|
| ![](../../assets/images/icons/save_to_excel_file.png) | Save to Excel File | Saves the currently loaded pool management data into an Excel file for offline analysis, reconciliation, or audit purposes.|
| ![](../../assets/images/icons/open_grid_excel.png) | Open Grid Data in Excel| Opens the pool management grid directly in Excel, preserving the current layout and visible columns for interactive analysis.|
| ![](../../assets/images/icons/configure_grid_column.png) | Configure grid columns | Allows users to configure grid layout by showing, hiding, reordering, or resizing columns in the Pool Management and Balancing grid. |
| ![](../../assets/images/icons/freeze_columns.png) | Freeze Columns | Freezes selected grid columns so they remain visible while horizontally scrolling through pool daily data. |
| ![](../../assets/images/icons/pool_imbalance_report.png)| Pool Imbalance Reports | Generates and opens pool imbalance reports for the selected LDC, pool(s), and date range, supporting compliance and audit review.|
| ![](../../assets/images/icons/input_manual_facility_volumes.png) | Input Manual Facility Volumes| Allows users to manually enter or adjust facility-level volumes (such as storage or balancing facilities) that impact pool calculations. |
| ![](../../assets/images/icons/input_manual_meter_reads.png) | Input Manual Meter Reads | Enables manual entry or override of meter reads used in member usage and pool balance calculations.|
| ![](../../assets/images/icons/view_pool_definition.png) | View Pool Definition | Opens the pool definition screen in read-only mode, displaying configuration details such as tolerance rules, MDQ, nomination source, and imbalance ownership. |
| ![](../../assets/images/icons/view_member_details.png) | View Member Details| Displays detailed information for pool members, including usage, nominations, marketer association, and allocation behavior. |
| ![](../../assets/images/icons/import_daily_pool_values.png) | Import Daily Pool Values | Imports externally prepared daily pool values (such as usage or balancing data) into the system for the selected period. |
| ![](../../assets/images/icons/resum_member_nominations.png) | Re-sum Member Nominations| Recalculates and aggregates member-level nominations to refresh pool-level totals and balances.|
| ![](../../assets/images/icons/set_mdqs.png) | Set MDQs and/or Daily Volume Allocations to Delivery Points| Allows users to define or adjust MDQs and allocate daily pool volumes across delivery points based on operational requirements.|
| ![](../../assets/images/icons/view_daily_delivery_points_allocations.png) | View Daily Delivery Points Allocations | Displays daily allocation of pool volumes across delivery points, including quantities assigned to each point. |
| ![](../../assets/images/icons/reallocate_to_delivery_points.png) | Re-Allocate to Delivery Points | Reallocates pool volumes across delivery points based on updated rules, targets, or operational adjustments. |
| ![](../../assets/images/icons/force_recalculation_of_demand_pool.png) | Force Recalculation of Demand Pool Allocations into Demand Deals | Forces recalculation of demand pool allocations and pushes updated volumes into downstream demand deals. |
| ![](../../assets/images/icons/full_recalculation_from_start_to_finish.png) | Do a full recalculation from start to finish for retail demands and push to supply deals | Performs a full end-to-end recalculation of retail demand, pool balances, and allocations, and propagates the results into associated supply deals.|


#### Vertical action toolbar icons

The vertical toolbar provides **day-level and period-level operational controls**, commonly used during daily balancing and compliance activities.

![daily_pool_management_4.png](./images/daily_pool_management_4.png)

| Icons | Icons name | Description|
| --- | --- |--- |
| ![](../../assets/images/icons/create_daily_pool_records.png) | Create daily pool records for period| Generates daily pool records for the selected date range based on pool configuration and available usage data.|
|![](../../assets/images/icons/force_recalculation.png) | Force recalculation of cumulative balance | Recalculates cumulative pool balances across the selected period, incorporating usage, storage, and balancing services. |
| ![](../../assets/images/icons/calculate_mdq_period.png) | Calculated MDQ for period | Calculates MDQ values for the entire selected period based on pool rules and effective months.|
| ![](../../assets/images/icons/calculate_mdq_single_day.png) | Calculate MDQ for single day| Calculates MDQ for a specific gas day, allowing focused validation or correction. |
| ![](../../assets/images/icons/calculate_max_bank_allowance.png)| Calculate Maximum Bank Allowances | Calculates allowable bank limits for the pool based on configured percentage thresholds and daily balances. |
| ![](../../assets/images/icons/create_nominations_based_targets.png)| Create nominations based on balancing targets | Generates pool-level or member-level nominations based on defined balancing targets and operational rules.|
| ![](../../assets/images/icons/create_trades.png) | Create trades | Creates imbalance or balancing trades resulting from pool imbalances or operational adjustments.|
| ![](../../assets/images/icons/view_trades.png) | View trades | Displays trades that were created from pool balancing activities for review and validation. |
| ![](../../assets/images/icons/lockdown_daily_records.png) | Lock down daily records through selected date | Locks pool daily records up to the selected date, preventing further edits, recalculations, or adjustments. |


!!!note "Note"
    Locking daily pool records is typically performed after balancing is finalized and should only be reversed under controlled operational approval.

---

### Step 7: Verify the configuration

After data is loaded:

- Pool forecasts are compared against actual usage.
- Nominations are validated against member-level activity.
- Delivery percentages highlight performance gaps.
- Discrepancy volumes identify imbalance conditions.
- Data supports proactive balancing and operational decisions.

---

## Key points

- This screen focuses on **daily operational pool balancing**, not financial settlement.
- Pool attributes and tolerance rules directly impact imbalance calculations.
- The **LDC field is mandatory** for loading pool data.
- Forecast and nomination comparison is central to pool balancing.
- Discrepancy volumes highlight pre- and post-period imbalances.
- Member usage accuracy directly impacts pool calculations.

---

## Summary

The **Daily Pool Management** screen provides a real-time operational view of pool activity, enabling users to compare forecasts, nominations, and actual usage within a single interface.

By analyzing discrepancies, delivery percentages, and forecast alignment, users can proactively manage imbalances, optimize pool performance, and maintain operational stability across gas days.

---
