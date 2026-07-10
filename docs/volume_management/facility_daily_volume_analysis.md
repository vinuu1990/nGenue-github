# Review facility daily volume analysis

A parameter-driven analytical component that provides a detailed view of daily gas consumption at the facility and end-user level. This functionality enables users to compare actual, estimated, and nominated volumes to support validation, forecasting, and operational decision-making within **nGenue**.

The **Facility Daily Volume Analysis** screen defines how daily usage data is filtered, reviewed, and analyzed across facilities, pools, and LDCs. Proper use ensures accurate consumption tracking, improved forecasting, and effective anomaly detection.

---

## Prerequisites

Before you review facility daily volume analysis, ensure that:

- You have permission to add or modify records in the **Facility Daily Volume Analysis** screen.
- The [LDC](../ldcs/ldcs_configure.md) is configured and active.
- [Facilities](../facility_management/add_facility.md) and [end users](../getting_started/end_users/create_end_user.md) are properly defined and mapped.
- Daily usage data (actual or estimated) is available.
- Load profiles and nomination data are configured where applicable.

---

## Procedure to review facility daily volume analysis

### Step 1: Access the Facility Daily Volume Analysis screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Facility daily volume analysis_ in the search bar.
4. Select `Facility Daily Volume Analysis` from the results.

    ![facility_daily_volume_analysis_1](./images/facility_daily_volume_analysis_1.png)

5. The **Facility Daily Volume Analysis** screen opens.
6. The screen contains two sections:

    - **Facility Query**: Use this section to define filtering and selection criteria.
    - **Consumption Data**: Displays daily usage and nomination details in a tabular grid.

         ![facility_daily_volume_analysis_2](./images/facility_daily_volume_analysis_2.png)

---

### Step 2: Configure facility query criteria

1. The **Facility Query** section determines which facility consumption records the system retrieves and displays.

    | Field      | Description    |
    | ------- | -------- |
    | Review Method    | Select whether to review a single facility across multiple days or multiple facilities for a single day, depending on the analysis requirement.   |
    | LDC (Required)    | Select the Local Distribution Company for which the system retrieves facility usage data. This field is required because all facilities are associated with an LDC. |
    | Pool      | Selects the pool associated with the facilities to limit results to facilities mapped to the selected pool.    |
    | End Users (Active Only)  | Select an active end user to restrict results to facilities associated with that end user.   |
    | Marketer   | Filter results by marketer to review consumption associated with a specific commercial relationship. |
    | Facility   | Select a specific facility for focused day-by-day analysis.  |
    | From Date   | Specify the start date for reviewing daily usage data.   |
    | Usage Comparison Date  | Specify the comparison date used to analyze usage variance between periods.   |
    | Auto Refresh when Facility Changes | Automatically refreshes consumption data when a different facility is selected so the grid always reflects the latest selection.   |

2. After defining the required criteria, click `Load Facility Consumption Data` to retrieve the results.

---

### Step 3: Review consumption data

1. The **Consumption Data** section displays daily facility usage in a detailed tabular grid.

2. This section provides a consolidated view of actual usage volumes, estimated usage volumes, daily nomination values, facility and end-user associations.

    | Field    | Description    |
    | --------- | ------------|
    | Date     | Displays the gas day for which the system shows usage data.        |
    | End User  | Displays the end user associated with the facility for the selected date.   |
    | Facility    | Displays the facility where gas consumption occurred.     |
    | Facility Account | Displays the account associated with the facility and end user for tracking and settlement purposes. |
    | Daily Usage  | Displays the actual or estimated gas consumption for the facility on the selected date in standard volume units. |
    | Facility Status  | Indicates whether the facility is active for the selected date.  |
    | End User Status  | Indicates whether the end user is active for the selected date.  |
    | Current Nomination | Displays the nominated volume associated with the facility for the gas day to support usage variance analysis.   |

    This grid supports daily-level analysis and helps users identify usage spikes, drops, and inconsistencies quickly.

---

### Step 4: Analyze historical data and statistics

The left-side panels provide supporting analytical context.

#### Day History panel

The **Day History** panel displays recent historical usage records for the selected facility to support short-term consumption trend analysis.

Use the **Recent Days** selector to control the number of historical days displayed in the panel.

#### Statistics panel

1. The **Statistics** panel displays calculated usage metrics for the selected facility and date range.

2. Use the displayed values to review the following metrics:

    - **Average**: Displays the average daily usage calculated for the selected period.
    - **High**: Displays the highest recorded daily usage within the selected period.
    - **Low**: Displays the lowest recorded daily usage within the selected period.
    - **Base** Load: Displays the baseline or minimum expected daily usage for the facility.

3. Use these values to validate load profiles and evaluate consistency in facility consumption behavior.

---

### Step 6: Verify the configuration

1. Confirm that:

    - Data reflects accurate usage values.
    - Filters are correctly applied.
    - Statistical insights align with expectations.

2. Analysis is complete and ready for operational use.

---

## Key points

- Provides detailed daily consumption analysis.
- Supports both facility-level and system-wide review.
- Enables comparison of actual, estimated, and nominated volumes.
- Helps identify anomalies and usage trends.
- Supports forecasting and settlement processes.

---

## Summary

The **Facility Daily Volume Analysis** screen enables you to review and analyze daily gas consumption within **nGenue**.

By validating usage data and comparing trends, you ensure accurate forecasting, improved operational decisions, and reliable settlement outcomes.

---