# Review nominations

The review nominations provides a consolidated, read-only view of scheduled pipeline nomination volumes that have already been created and processed through the Pipeline Scheduling workflow. It enables operations, scheduling, and settlement users to validate receipt and delivery quantities across pipelines, contracts, storage, meters, and zones over a selected date range.

This screen is used for verification and reconciliation, ensuring that nomination data aligns with contractual agreements, operational expectations, and downstream processes such as actualization, imbalance analysis, and settlement.

## Prerequisites

Before you review nominations, ensure that:

- You have add or modify permissions for the **Review Nominations** screen.
- Required [pipeline](../../getting_started/pipeline.md), [pipeline transport agreement](../../etrm/pipeline_contracts.md#transport-agreement-tab), [pipeline storage contract](../../getting_started/pipeline_storage/pipeline_storage_overview.md), receipt point, delivery Point, Meter, and Zone configurations are properly set up.
- Nominations have been created and scheduled through the Pipeline Scheduling workflow.

## Procedure to review nominations

### Step 1: Access the Review Nominations screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Review Nominations_ in the search bar.
4. Select `Review Nominations (Pipeline Operations)` from the results.
 ![review_nominations_1](../images/review_nominations_1.png)

5. The screen contains two sections:
    - **Nomination Query** – Used to filter and retrieve nominations for review.
    - **Nomination Results** – Displays nomination data in a hierarchical, expandable grid format.
     ![review_nominations_2](../images/review_nominations_2.png)

### Step 2: Define nomination query criteria

1. In the **Nomination Query** section, complete the required fields:

 ![review_nominations_3](../images/review_nominations_3.png)

| Fields                       | Description                                                   |
| ---------------------------- | ------------------------------------------------------------- |
| From                         | Specify the start date for the nomination review period.      |
| To                           | Specify the end date for the nomination review period.        |
| Pipeline                     | Select the pipeline for which nominations are being reviewed. |
| Pipeline Transport Agreement | Filter nominations by a specific transportation agreement.    |
| Pipeline Storage Contract    | Filter nominations associated with a storage contract.        |

2. Click `Load Nominations` to retrieve records.
3. The results are displayed in the **Nomination Results** section.

> The query controls visibility only and does not modify data.


<!-- 



Before reviewing nominations, ensure the following prerequisites are met:

* The user has the *add* or *modify* permissions for the **Review Nominations** screen.
* Pipelines are configured and active in nGenue.
* Transportation and storage contracts are created and effective for the selected period.
* Nominations have been created and scheduled through the nomination workflow.
* Receipt points, delivery points, meters, and zones are properly mapped.

---

## Procedure to review nominations

### Step 1: Navigate to the Review Nominations screen

1. Log in to the **nGenue** application.
2. Click the **Search** icon and enter *Review Nominations* in the search bar.
3. Double-click **Review Nominations** to open the **Review Nominations (Pipeline Operations)** screen.
    ![review_nominations_1](../images/review_nominations_1.png)
4. The screen is divided into two sections:
    1. **Nomination Query** section: This section is used to filter nominations for review.
    2. **Nomination Results**: This section displays nominations in a hierarchical and expandable grid format, enabling users to analyze data at multiple levels.
     ![review_nominations_2](../images/review_nominations_2.png) -->

### Step 2: Define nomination criteria

The **Nomination Query** section controls which nominations are displayed. It pulls data from:

* [Pipeline Transport Agreements](../../getting_started/transport_contract.md)
* [Pipeline Storage Contracts](../pipeline_contracts.md)
* Scheduled nominations created through the [nomination](../configure_pipeline_scheduling.md#step-4-create-a-nomination) workflow.

The query does **not** modify data; it strictly controls visibility and scope of the review.

The key fields available are as follows:

1. **From**: Enter the start date for the nomination review period.
2. **To**: Enter the end date for the nomination review period.
3. **Pipeline**: Select the pipeline for which nominations are reviewed.
4. **Pipeline Transport Agreement**: Filter the nomination by a specific transportation agreement.
5. **Pipeline Storage Contract**: Filter the nomination associated with a storage contract.
6. Click **Load Nominations** to retrieve nominations matching the selected criteria.
    ![review_nominations_3](../images/review_nominations_3.png)

### Step 3: Verify nomination results

The **Nomination Results** section provides a read-only, drill-down view of nomination data:

* Supports hierarchical expansion for contracts, points, meters, and zones.
* Displays daily receipt, fuel, and delivery volumes.
* Enables quick identification of missing, duplicate, or unexpected nomination values.

<!-- The data is grouped and organized by:

* Transport Agreement
* Storage Contract (if applicable)
* Receipt / Delivery Point
* Receipt / Delivery Meter
* Receipt / Delivery Zone -->

This structure allows users to drill down from a high-level contract view to daily nomination volumes.
![review_nominations_5](../images/review_nominations_5.png)

### Step 4: Review nomination volume details

At the lowest level of the hierarchy, the grid displays daily nomination quantities.

* **Nom Date**: Number of days for which the nomination applies.
* **Rec Volume**: Scheduled receipt volume for the gas day.
* **Fuel Volume**: Fuel quantity deducted during transportation.
* **Del Volume**: Scheduled delivery volume after fuel deduction.

Each row represents a single gas day’s nomination, enabling precise day-by-day validation.

At the bottom of the grid, the system displays a **Grand Total** row:

* Aggregates receipt volumes across all displayed days.
* Aggregates delivery volumes for the same period.
* Helps confirm that monthly or period totals align with expectations from contracts and forecasts.
    ![review_nominations_4](../images/review_nominations_4.png)

---

## Key points

1. This screen is **read-only** and does not allow updates.
2. Data displayed is sourced from scheduled nominations.
3. Fuel volumes directly impact delivery quantities.
4. Hierarchical grouping enables efficient analysis at multiple operational levels.
5. Grand totals assist in validating period-level nomination accuracy.

---

## Summary

The **Review Nominations** screen serves as a critical validation checkpoint within pipeline operations. By providing a structured, hierarchical view of nomination data, it enables users to confidently verify receipt and delivery volumes before progressing to actualization, imbalance processing, or settlement.

This ensures operational accuracy, contractual compliance, and data integrity across the entire gas scheduling and settlement lifecycle.

---
