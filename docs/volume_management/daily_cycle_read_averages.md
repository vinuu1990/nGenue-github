# Review cycle billing daily averages

A parameter-driven validation component that provides visibility into daily average gas consumption values used during cycle billing when complete meter reads are unavailable. This functionality enables users to review, validate, and audit daily averages applied across facilities, end users, pools, and LDCs within **nGenue**.

The **Cycle Billing Daily Averages** screen define how daily consumption values are derived, whether from actual meter reads or estimation logic. Proper review ensures accurate billing, reliable volume estimation, and compliance with billing rules.

---

## Prerequisites

Before you review cycle billing daily averages, ensure that:

- You have permission to add or modify records in the **Cycle Billing Daily Averages** screen.
- The [LDC](../ldcs/ldcs_configure.md) is configured and active.
- [Facilities](../facility_management/add_facility.md) and [end users](../getting_started/end_users/create_end_user.md) are mapped correctly to LDCs and pools.
- Cycle billing configuration is completed for the billing period.
- Actual meter reads or estimation data are available for the selected dates.

---

## Procedure to review cycle billing daily averages

### Step 1: Access the Cycle Billing Daily Averages screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Cycle Billing Daily Averages_ in the search bar.
4. Select `Cycle Billing Daily Averages` from the results.

     ![cycle_billing_daily_averages_1](./images/cycle_billing_daily_averages_1.png)

5. The **Cycle Billing Daily Averages** screen opens.
6. The screen contains two sections:

    - **Daily Cycle Read Averages Query**: Use this section to define the criteria for retrieving daily cycle read average records for review.
    - **Daily Cycle Read Averages Records**: Use this section to view detailed daily cycle read average records used during cycle billing.

         ![cycle_billing_daily_averages_2](./images/cycle_billing_daily_averages_2.png)

---

### Step 2: Configure query criteria

1. The **Daily Cycle Read Averages Query** section defines the criteria used to load daily average records for review and validation.

    | Field       | Description     |
    | ------ | ------------ |
    | One Facility for Many Days | Retrieves daily average values for a single facility across multiple gas days. Use this option to analyze consumption trends, validate estimation logic over time, or troubleshoot billing issues for a specific facility.     |
    | All Facilities for One Day | Retrieves daily average values for all facilities for a single gas day. Use this option to validate daily averages applied across the system for a specific billing date.    |
    | LDC                        | Selects the Local Distribution Company for which the system retrieves daily average billing values. Results include only facilities, pools, and end users associated with the selected LDC.   |
    | Pool                       | Filters daily average records for a specific pool within the selected LDC. Use this option to review pool-level billing behavior and validate pool allocation impacts.    |
    | Pipe             | Filters records based on the pipeline associated with the facility. Use this option when billing logic or volume behavior varies by pipeline.     |
    | Rate       | Filters records based on the billing rate or rate category applied during cycle billing. Use this option to review daily averages for a specific rate structure. Available options include <br> **Commercial**, <br> **Residential**, and <br> **Small Business**. |
    | End Users (Active Only)    | Limits results to currently active end users. The system excludes inactive or terminated end users from the results.|
    | Facility (Active Only)     | Limits results to currently active facilities to ensure the system displays only operational facilities.  |
    | Sort By Name       | Controls the display order of results for easier analysis. Available options include **Sort By Name**, **Sort By Account Number**, **Sort By Optional ID**, and **Cust Num**.     |

2. After configuring the required criteria, click `Load Daily Cycle Read Average Data` to retrieve the records.

    ![cycle_billing_daily_averages_3](./images/cycle_billing_daily_averages_3.png)

---

### Step 3: Review daily average records

1. The **Daily Cycle Read Averages Records** section displays detailed daily average records used during cycle billing. Each row represents a single daily average calculation applied to a facility and end user for a specific gas day.

    | Field      | Description        |
    | ----- | -------------- |
    | Profile Date     | Displays the gas day for which the system calculates and applies the daily average value.   |
    | End User         | Identifies the end user associated with the daily average calculation.   |
    | Facility         | Identifies the facility where gas consumption occurred and where the system applied the daily average calculation.   |
    | LDC              | Displays the Local Distribution Company associated with the facility and end user.   |
    | Pool             | Displays the pool associated with the facility and end user. Pool membership affects allocation and balancing during billing.  |
    | Actual Source    | Indicates the source of actual usage data used in the calculation, such as meter reads. A populated value confirms that the system used actual consumption data.               |
    | Est Source       | Indicates the estimation method or source used when actual meter reads are unavailable. This may include historical averages, projections, or system-defined estimation logic. |
    | Actual Daily Avg | Displays the calculated daily average based on actual meter reads.      |
    | Next Yr Proj     | Displays the projected daily average value used for future estimation or fallback scenarios.    |
    | Act Prior To     | Indicates whether the system used actual usage data prior to the profile date during the daily average calculation.    |
    | Is Act End Date  | Indicates whether the record represents a confirmed actual end-date value instead of an estimated or interim value.     |

---

### Step 4: Validate daily averages

The system derives the daily cycle read averages displayed on this screen from the following components:

- **Meter Reads**: Provide actual usage data when available.
- **Estimation Rules**: Apply system-defined estimation logic when meter reads are unavailable.
- **Cycle Billing Configuration**: Defines how the system distributes averages across billing cycles.
- **Facility and End User Mapping**: Ensures the system applies averages to the correct billing entities.
- **Historical and Projected Usage**: Supports estimation accuracy and continuity across billing periods.

This multi-source approach ensures the system generates daily averages that are consistent, defensible, and audit-ready.

---

### Step 5: Verify the configuration

1. Confirm that:

    - Daily averages are accurate and consistent.
    - Data sources are correctly identified.
    - Values align with billing and meter data.

2. Daily averages are validated for billing use.

---

## Key points

- The system uses daily averages when actual meter reads are incomplete or unavailable.
- The selected inquiry type determines whether the analysis is facility-focused or date-focused.
- The system clearly identifies actual and estimated data sources to maintain transparency.
- These records support billing validation, reconciliation, and audit review processes.
- This screen is informational only and does not modify billing data.

---

## Summary

The **Cycle Billing Daily Averages** screen enables you to review and validate daily consumption values within **nGenue**.

By analyzing data sources and calculated averages, you ensure accurate billing, improve estimation reliability, and maintain transparency in volume management and settlement processes.

---