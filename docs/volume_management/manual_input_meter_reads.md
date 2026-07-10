# Configure manual meter reads

A parameter-driven volume management process that enables users to manually capture, review, and manage meter read volumes when automated or imported meter data is unavailable, delayed, or requires correction. This functionality ensures continuity in usage calculation, billing, forecasting, and settlement processes within **nGenue**.

The **Manual Meter Reads** screen define how raw and converted meter volumes are entered, validated, and posted for downstream processing. Proper configuration ensures accurate consumption tracking, reliable billing, and operational transparency.

---

## Prerequisites

Before you configure manual meter reads, ensure that:

- You have permission to add or modify records in the **Manually Input Meter Reads** screen.
- The [LDC](../ldcs/ldcs_overview.md) is configured and active.
- [Facilities](../facility_management/add_facility.md) and accounts are configured and associated with the LDC.
- Meter configurations exist for the selected facilities.
- Billing and usage periods are open for data entry.

---

## Procedure to configure manual meter reads

### Step 1: Access the Manually Input Meter Reads screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Manually input meter reads_ in the search bar.
4. Select `Manually Input Meter Reads` from the results.

    ![manual_weather_3](./images/manual_weather_3.png)

5. The **Manually Input Meter Reads** screen opens.
6. The screen contains two sections:

     - **Manual Meter Read Query**: Use this section to filter and retrieve meter read records.
     - **Meter Read Records**: This section displays all meter read records that match the selected query criteria. Each row represents a single meter read record.

           ![manual_weather_4](./images/manual_weather_4.png)

### Step 2: Configure meter read query criteria

1. Use the **Manual Meter Read Query** section to filter and retrieve meter read records.

     | Field | Description |
     | --- | --- |
     | Date Type | Select whether the query is based on **Input Date**, **Start Date**, or **End Date**. This controls how date filters are applied to meter reads. |
     | Filter by Date| Enable and enter a start and end date to restrict meter reads to a specific date range.|
     | LDC | Select the Local Distribution Company associated with the meter reads. |
     | Pool| Filter meter reads by pool, if applicable. |
     | End Users (Active Only) | Limits results to active end users only. |
     | Facility (Active Only)| Limits results to active facilities only.|
     | Rate / Rider| Filters meter reads based on the associated rate or rider configuration. |
     | Read Source | Identifies the origin of the meter read (for example, Faxed, Manual, Imported).|
     | Estimates | Include estimated meter reads in the results.|
     | Show Latest Reads Only| Displays only the most recent meter read per facility and account. |
     | Unposted | Displays meter reads that have not yet been posted to downstream processes.|
     | Hide Today’s Entries| Excludes meter reads entered on the current system date. |
     | Sort By | Determines how meter read records are ordered in the results grid. |

2. After selecting the required criteria, click `Load Meter Reads` to retrieve the matching records.

### Step 3: Review meter read records

1. The **Meter Read Records** section displays all meter read records that match the selected query criteria. Each row represents a single meter read record.

     | Field | Description |
     | --- | --- |
     | Facility | Identifies the facility for which the meter read was recorded. |
     | Account| Displays the customer or account associated with the facility. |
     | Input Date | Date on which the meter read was entered into the system.|
     | Start Date | Beginning date of the meter read period. |
     | End Date | Ending date of the meter read period.|
     | Raw Metered Volume | Original volume captured directly from the meter before conversion.|
     | Converted Volume | Volume converted using configured conversion factors and units.|
     | Est| Indicates whether the meter read is estimated (`Y`) or actual (`N`). |
     | Meters Read| Number of physical meters included in the read.|
     | Read Source| Source of the meter read data (manual, faxed, imported, etc.). |
     | Post | Indicates whether the meter read has been posted to downstream usage calculations. |

2. This grid provides complete visibility into the data used for usage analysis, load profile calculations, and billing processes.

### Step 4: Add a new manual meter read

To manually enter a new meter read, perform the following steps:

1. Click the `Add New Record` icon.
2. Enter the required meter read details:

    | Field | Description |
    | --- | --- |
    | Facility | Select the facility for which the meter read is being entered.|
    | Account| Select the account associated with the facility.|
    | Input Date | Enter the date the meter read is recorded in the system.|
    | Start Date | Enter the start date of the meter read period.|
    | End Date | Enter the end date of the meter read period.|
    | Raw Metered Volume | Enter the measured volume from the physical meter.|
    | Converted Volume | Review or enter the converted volume calculated using system rules. |
    | Estimated| Indicate whether the meter read is estimated or actual. |
    | Read Source| Select the source of the meter read data. |
     
     ![manual_weather_1](./images/manual_weather_1.png)

     ![manual_weather_2](./images/manual_weather_2.png)

3. Click `Save` to store the meter read record.

### Step 5: Post meter reads

To post meter reads:

1. Select one or more meter read records from the grid.
2. From the **Posting Option** dropdown, choose how the meter read volumes should be posted for downstream processing.

     | Posting Option    | Description    |
     | ---------- | ------------- |
     | Post Converted Volume to Override Column               | Select this option to post the converted volume to the **Override** column and replace existing calculated values.   |
     | Post Converted Volume to Average Period Column         | Select this option to post the converted volume to the **Average Period** column for averaging calculations.         |
     | Post Converted Volume to Metered Column                | Select this option to post the converted volume to the **Metered** column as the official metered usage value.       |
     | Post Raw Meter Read Volumes with Conversion Factors    | Select this option to post raw meter read volumes and apply configured conversion factors during processing.         |
     | Post Raw Meter Read Volumes without Conversion Factors | Select this option to post raw meter read volumes without applying conversion factors.                               |
     | Post Converted Volume to Projected Column              | Select this option to post the converted volume to the **Projected** column for forecasting and projection purposes. |

3. Click `Post` to make the meter reads available for downstream processes such as:

     - Usage calculation
     - Load profile generation
     - Billing and settlement

---

### Step 6: Verify the configuration

1. Confirm that:

     - Meter reads are entered correctly.
     - Volumes and dates are accurate.
     - Posting status is updated properly.

2. Meter reads are ready for downstream processing.

---

## Key points

- Use manual meter reads when automated or imported meter data is unavailable or requires correction.
- The screen supports both actual and estimated meter reads.
- Accurate start and end dates are critical for correct usage calculations and billing integrity.
- Posting options control how meter reads are processed in downstream calculations.
- Meter reads must be posted before they can be used for billing, load profiling, forecasting, and settlement processes.
- The data entered on this screen directly impacts usage calculations, forecasting accuracy, and financial settlement.

---

## Summary

The **Manually Input Meter Reads** screen enables you to capture and manage meter data accurately within **nGenue**.

By entering, validating, and posting manual reads, you ensure continuity across billing, forecasting, load profiling, and settlement workflows.

---