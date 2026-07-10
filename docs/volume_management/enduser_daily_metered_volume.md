# View end user daily metered volume

A parameter-driven analytical component that provides a day-level breakdown of metered gas volumes, deliveries, imbalances, and adjustments for end users. This functionality enables users to validate daily usage, analyze operational data, and support billing and settlement activities within **nGenue**.

The **End User Daily Metered Volume** screen defines how daily metered data is retrieved, reviewed, and analyzed across end users, pools, pipelines, and LDCs. Proper use ensures accurate billing validation, imbalance tracking, and operational transparency.

---

## Prerequisites

Before you review end user daily metered volumes, ensure that:

- You have permission to add or modify records in the **End User Daily Metered Volume** screen.
- The [LDC](../ldcs/ldcs_overview.md) is configured and active.
- [End users](../getting_started/end_users/create_end_user.md) and related accounts are configured.
- Daily volume data exists for the selected date range.
- Rate, rider, and weather zone configurations are available.

---

## Procedure to view end user daily metered volumes

### Step 1: Access the End User Daily Metered Volume screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _End User Daily_ in the search bar.
4. Select `End User Daily Metered Volume` from the results.

     ![enduser_daily_metered_volume_1](./images/enduser_daily_metered_volume_1.png)

5. The **End User Daily Metered Volume** screen opens.
6. The screen contains two sections:

     - **End User Volume Query**: Defines the criteria used to retrieve end user volume data.
     - **End User Volume Records**: Displays the retrieved daily volume data results.

           ![enduser_daily_metered_volume_2](./images/enduser_daily_metered_volume_2.png)

---

### Step 2: Configure end user volume query criteria

1. In the **End User Volume Query** section, define the criteria for retrieving daily end user volume data.

     | Field                      | Description                                                                 |
     | -------------------------- | --------------------------------------------------------------------------- |
     | One End User for Many Days | Retrieves daily volume records for a selected end user across a date range. |
     | All End Users for One Day  | Retrieves daily volume records for all end users for a specific gas day.    |
     | LDC                        | Select the Local Distribution Company from the dropdown. |
     | Pool                       | Filter volumes by pool, if applicable.                                      |
     | Rate / Rider               | Filter volumes based on rate or rider configuration.                        |
     | Pipeline                   | Filter volumes by pipeline.                                                 |
     | Marketer                   | Filter volumes by marketer.                                                 |
     | End Users (Active Only)    | Select the end user whose daily volumes are displayed.                      |
     | Date Range                 | Define the start and end dates for which daily volume data is retrieved.   |

2. Click `Load Volumes` to retrieve the matching records.

---

### Step 3: Review end user volume records

1. The **End User Volume Records** section displays daily volume data in a tabular grid format. Each row represents a single gas day for an end user.

     | Field                 | Description                                       |
     | --------------------- | ------------------------------------------------- |
     | Date                  | Gas day for which volume data is displayed.       |
     | Account               | Account number associated with the end user.      |
     | Net Usage             | Net usage calculated for the gas day.             |
     | End User              | Name of the end user.                             |
     | OV Code               | Override code applied to the volume, if any.      |
     | Pool Realloc          | Pool reallocation volume applied to the day.      |
     | Grp Balanced Delivery | Group-balanced delivery volume.                   |
     | Used Bal Svc          | Indicates usage of balancing services.            |
     | Cash Outs             | Cashout volumes applied for the day.              |
     | Total Misc Delivery   | Miscellaneous delivery adjustments.               |
     | Fuel Loss             | Fuel loss volume applied.                         |
     | End User Trades       | Trade volumes associated with the end user.       |
     | LDC Supplied          | Volume supplied by the LDC.                       |
     | Net Delivery          | Net delivered volume for the day.                 |
     | Final Imbalance       | Final imbalance after all adjustments.            |
     | Day Fac               | Day factor used in calculations.                  |
     | Rate Rider            | Rate or rider applied for the gas day.            |
     | End User Status       | Status of the end user on the gas day.            |
     | Weather Zone          | Weather zone applied to the end user for the day. |

2. The grid supports sorting, filtering, and aggregation to assist with volume validation and analysis.

     ![enduser_daily_metered_volume_3](./images/enduser_daily_metered_volume_3.png)

---

### Step 4: Verify the configuration

1. Confirm that:

     - Daily volume records are accurate.
     - Filters are correctly applied.
     - Operational calculations align with expected results.

2. Daily metered volume analysis are complete.

---

## Icons available on this screen

### Toolbar icons

| Icon | Icon name | Description |
| --- | --- |--- |
| ![](../assets/images/icons/refresh_records.png) | Refresh Data | Reloads the daily metered volume records based on the currently selected query criteria. This is commonly used after recalculations, adjustments, or configuration changes to ensure the latest volume data is displayed. |
| ![](../assets/images/icons/save_to_excel_file.png) | Save to Excel File | Exports the currently displayed end user daily volume data into an Excel file. This option is typically used for offline analysis, reconciliation, internal reviews, or audit documentation. |
| ![](../assets/images/icons/open_grid_excel.png) | Open Grid Data in Excel| Opens the end user daily metered volume grid directly in Microsoft Excel while preserving the visible columns, applied filters, and current grid layout. This allows users to perform interactive analysis using Excel features such as formulas and pivot tables. |
| ![](../assets/images/icons/configure_grid_column.png) | Configure grid columns | Allows users to customize the grid view by selecting which columns to display, hiding unnecessary fields, reordering columns, and adjusting column widths to match analysis or reporting needs. |
| ![](../assets/images/icons/freeze_columns.png) | Freeze Columns | Freezes one or more selected columns so they remain visible while horizontally scrolling through the grid. This is especially useful when reviewing large datasets with many volume-related fields. |
| ![](../assets/images/icons/view_ldc_end_user.png)| View End User Information | Navigates to the **End User Configuration** screen, where users can review detailed information such as end user setup, status, associated accounts, and configuration attributes. |
| ![](../assets/images/icons/build_facility_details_for_pool_invoices.png) | View Facility Information | Navigates to the **Facility** screen associated with the selected end user, allowing users to review facility-level details, configurations, and related operational data. |
| ![](../assets/images/icons/view_allocations_cashouts.png) | View Reallocations, Cash Outs, and Other Deliveries | Navigates to the **Manual Balancing Adjustment** screen, where users can review and manage pool reallocations, cash outs, miscellaneous deliveries, and other balancing-related volume adjustments applied to the selected gas day. |
| ![](../assets/images/icons/view_daily_facility_details.png) | View Daily Facility Details | Opens the **Facility Daily Volume** screen for the selected date, providing a facility-level breakdown of daily volumes that contribute to the end user’s calculated usage and deliveries. |

![enduser_daily_metered_volume_4](./images/enduser_daily_metered_volume_4.png)


### Left-side action icons

| Icon | Icon name | Description |
| --- | --- |--- |
| ![](../assets/images/icons/create_end_user_trade.png) | Create an End User Trade | Opens the end user trade creation workflow, allowing users to record buy or sell trade volumes for the selected end user and gas day. These trades directly impact net delivery and imbalance calculations. |
| ![](../assets/images/icons/view_enduser_trades.png) | View End User Trades | Displays all trade transactions associated with the selected end user and gas day, including buy/sell volumes, counterparties, and trade impacts on daily balances. |
| ![](../assets/images/icons/view_weather_details.png) | View Weather Detail | Opens detailed weather information for the selected gas day, including weather zone data and temperature metrics that influence usage calculations and load profiling. |
| ![](../assets/images/icons/lock_or_unlock_first_of_month_nominations.png) | Lock or Unlock First of Month Nominations | Locks or unlocks first-of-month (FOM) nominations for the selected end user. Locking prevents further recalculation or modification of nomination-driven volumes, ensuring billing and settlement stability. |
| ![](../assets/images/icons/recalculate_usage_nominations.png) | Recalculate Usage Projections | Recalculates usage projections and nomination-driven volumes for the selected end user and date range based on updated inputs such as weather data, load profiles, or configuration changes. |
| ![](../assets/images/icons/view_penalty_adjustments.png)| View Penalty Adjustments | Displays penalty-related volume adjustments applied to the selected end user and gas day, enabling users to review penalties that impact final imbalance and billing outcomes. |
| ![](../assets/images/icons/convert_volumes.png) | Convert Volumes | Converts displayed volume values between supported units of measure, allowing users to analyze volumes in the unit required for operational review, reporting, or billing validation. |
| ![](../assets/images/icons/insert_daily_records_date_range.png) | Insert Daily Records for Date Range | Inserts daily volume records for the selected end user across a specified date range, typically used when initializing missing days or preparing data for recalculation and validation. |
| ![](../assets/images/icons/update_tier_fixed_volumes_with_fom_nominations.png) | Update Tier 1 Fixed Volumes with FOM Noms | Updates Tier 1 fixed volumes using first-of-month nominations, ensuring that fixed volume commitments align with approved nomination values for accurate billing and settlement. |

![enduser_daily_metered_volume_5](./images/enduser_daily_metered_volume_5.png)

---

## Key points

- Provides day-level visibility into end user volume data for detailed analysis.
- Supports billing validation, imbalance calculations, and operational reconciliation.
- Includes weather zones, rate riders, and delivery factors that influence volume calculations.
- Offers flexible query options for retrieving data across days, end users, and scenarios.
- Provides export and grid tools to support auditing, validation, and reporting.
- Supports forecasting and broader operational review activities.

---

## Summary

The **End User Daily Metered Volume** screen enables you to analyze and validate daily gas usage within **nGenue**.

By reviewing detailed operational metrics and adjustments, you ensure accurate billing, reliable imbalance tracking, and informed operational decision-making.

---