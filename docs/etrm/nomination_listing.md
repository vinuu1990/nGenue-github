# Nomination listing

The **Nomination Listing** screen provides a centralized view to search, filter, review, and export pipeline nomination records across transportation and storage contracts. It is primarily used by schedulers, operations teams, and analysts to monitor gas flow requests, validate contract usage, and support day-to-day operational oversight.


This screen consolidates nomination data at both summary and transaction levels, allowing you to search and filter nominations across pipelines and contracts, review volumes by receipt and delivery points, validate MDQ/MSQ and Firm or IT usage, analyze fuel loss and delivered quantities, and export data for reporting and reconciliation.

## Prerequisites

Before you review nomination listings, ensure that:

- You have add or modify permissions for the **Nomination Listing (Pipeline Operations)** screen.
- Required [Pipeline](../getting_started/configure_pipeline.md), Receipt Point, Delivery Point, Transportation Agreements, and Storage Contracts configurations are properly set up.
- [Nominations](../etrm/configure_pipeline_scheduling.md#step-4-create-a-nomination) have been created and saved in the system through the Pipeline Scheduling workflow.

## Procedure to list nominations

### Step 1: Access the Nomination listing screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Nomination List_ in the search bar.
4. Select `Nomination Listing (Pipeline Operations)` from the results.
 ![nomination_listing_1](./images/nomination_listing_1.png)

5. The screen contains three sections:
    - **Filter Nominations** – Used to define the criteria for retrieving nomination records.
    - **Nominations List** – Displays summary-level nomination records.
    - **Nominations Details** – Displays transaction-level nomination records by gas day.

Step 2: Apply filters in the Filter Nominations section

1. In the **Filter Nominations** section, complete the required fields:

| Fields                       | Description            |
| ---------------------------- | ------------ |
| Pipeline (Required)          | Select the pipeline for which nominations should be retrieved. Only nominations associated with the selected pipeline are loaded. |
| Op Area                      | Filters nominations by operational area within the pipeline.         |
| Receipt Point                | Filters nominations by the receipt point where gas enters the pipeline. |
| Delivery Point               | Filters nominations by the delivery point where gas exits the pipeline.  |
| Pipeline Transport Agreement | Filters nominations associated with a specific transportation agreement.     |
| Nomination Type              | Filters nominations based on type (for example, Timely, Evening, Intraday). |
| Nomination Status            | Filters nominations based on status such as Draft, Submitted, Confirmed, or Scheduled. |
| Nom ID                       | Allows direct lookup of a specific nomination using its unique identifier.  |
| Start Date                   | Filters nominations based on the effective start date.     |
| End Date                     | Filters nominations based on the effective end date.    |
| Pipeline Storage Contract    | Filters nominations linked to a storage contract.     |
| Export Nom Data              | Exports the filtered nomination data into an Excel file for reporting or reconciliation. |
| Load Nominations Records     | Executes the query and loads nomination records into the **Nominations List** grid. |

2. Click `Load Nominations Records` to retrieve records.
3. The results are displayed in the **Nominations List** section.

    ![nomination_listing_2](./images/nomination_listing_2.png)

### Step 3: Review nominations in the nominations list section

The **Nominations List** section displays summary-level nomination information:

| Fields            | Description  |
| ----------------- | ------ |
| Pipe              | Pipeline code associated with the nomination.  |
| Supplier          | Supplier responsible for the nominated gas. |
| Transport Agmt    | Transportation agreement linked to the nomination.     |
| Period Contract # | Contract period identifier associated with the nomination.                |
| F/IT              | Indicates whether the nomination is Firm or Interruptible.                |
| MDQ               | Maximum Daily Quantity allowed under the contract.                        |
| MSQ               | Maximum Scheduled Quantity for the nomination period.                     |
| Nom ID#           | System-generated nomination identifier.                                   |
| Receipt Pt        | Receipt point where gas is nominated into the pipeline.                   |
| Delivery Pt       | Delivery point where gas is nominated out of the pipeline.                |
| Start Date        | Effective start date of the nomination.                                   |
| End Date          | Effective end date of the nomination.                                     |
| Path Mode         | Indicates whether the nomination follows a Pathed or Unpathed flow model. |
| Sum Receipts      | Total receipt volume nominated across all gas days.                       |
| Sum Fuel          | Total fuel volume associated with the nomination.                         |
| Sum Deliveries    | Total delivery volume after fuel deduction.                               |
| Nom Type          | Nomination cycle type (for example, Timely, Evening).                     |
| Plan              | Indicates whether the nomination is Planned or Actual.                    |
| NOTES             | Notes entered during nomination creation.                                 |
| Date Created      | Date on which the nomination record was created.                          |

 ![nomination_listing_3](./images/nomination_listing_3.png)

To edit a nomination, select the record and click `Edit`. The system redirects to the [Add/Edit Nominations (Pipeline Operations)](../etrm/nominations/add_edit_nominations.md) screen.
 ![nomination_listing_4](./images/nomination_listing_4.png)


### Step 4: Review nomination details in the Nominations Details section

The **Nominations Details** section provides transaction-level nomination data broken down by gas day.

| Fields      | Description                                                       |
| ----------- | ----------------------------------------------------------------- |
| NOMINATION  | Nomination identifier linked to the transaction record.           |
| NOM_DATE    | Gas day for which the nomination applies.                         |
| REC_VOLUME  | Receipt volume nominated for the gas day.                         |
| FUEL_VOLUME | Fuel volume calculated for the nominated gas.                     |
| DEL_VOLUME  | Delivery volume after fuel deduction.                             |
| NOTES       | Transaction-level notes.                                          |
| IS_BAV      | Indicates whether the transaction is associated with a BAV cycle. |
| DT_UPDATED  | Date and time when the transaction was last updated.              |
| UPDATEDBY   | User who last updated the transaction.                            |
| FUEL_RATE   | Fuel rate applied for the nomination.                             |
| ABBREVIAT   | Abbreviated contract or point reference.                          |
| PIPE_NAME   | Full pipeline name.                                               |
| NOM_TYPE    | Nomination cycle type for the transaction.                        |
| CONTRACT    | Contract associated with the transaction.                         |
| TRANSP_AG   | Transportation agreement reference.                               |
| FIRM_OR_IT  | Indicates whether the transaction is Firm or Interruptible.       |
| MDQ_CALC    | MDQ calculation reference used for validation.                    |

 ![nomination_listing_5](./images/nomination_listing_5.png)

!!!note "About Push Nominations To Scheduled feature"
    The **Push Nominations To Scheduled** button is available in the **Nominations Details** section. <br> When selected: <br> 1. The system validates the selected nomination records. <br> 2. Eligible nomination records are updated to Scheduled status. <br> 3. Records that do not meet scheduling criteria are not updated. <br> _This feature supports controlled movement of nomination records into the scheduling lifecycle._


 ## Key points

- The Nomination Listing screen provides centralized nomination visibility.
- Filters allow precise control over retrieved records.
- Summary and transaction-level grids support reconciliation.
- MDQ and MSQ validations help ensure contractual compliance.
- Fuel calculations and delivered volumes are clearly traceable.
- Export functionality supports reporting and audit requirements.
- Push To Scheduled supports operational workflow control. 

## Summary

The **Nomination Listing (Pipeline Operations)** screen provides comprehensive operational oversight of pipeline nominations. By combining flexible filtering, summary-level visibility, and transaction-level detail, it enables users to validate contract usage, review fuel impacts, reconcile volumes, and manage scheduling workflows efficiently.

Proper use of this screen strengthens operational transparency, improves compliance monitoring, and enhances day-to-day pipeline scheduling control.





<!-- Before using the **Nomination Listing** screen, ensure the following prerequisites are met:

1. The user has the *add* or *modify* permissions for the **Nomination Listing** screen.
2. [**Pipelines**](../getting_started/configure_pipeline.md), receipt points, delivery points, and contracts are configured.
3. **[Nominations](../etrm/configure_pipeline_scheduling.md)** have been created and saved in the system.

---

## Procedure to list down nominations

### Step 1: Navigate to the Nomination Listing screen

1. Log in to the nGenue application.
2. Click the **Search** icon and enter *Nomination listing*.
3. Double-click **Nomination Listing** to open the **Nomination Listing (Pipeline Operations)** screen.
![nomination_listing_1](./images/nomination_listing_1.png)

4. The screen is divided into three sections:
     * **Filter Nominations** section at the top
     * **Nominations List** (summary grid) in the middle
     * **Nominations Details** (transaction grid) at the bottom.

### Step 2: Apply filters in the Filter Nominations section

The **Filter Nominations** section allows users to control which nomination records are retrieved. Use the available filters to narrow down nomination records before loading data. Filters can be applied individually or in combination.

| Fields | Description |
| --- | --- |
| Pipeline (Required)| Mandatory field used to select the pipeline for which nominations should be retrieved. Only nominations associated with the selected pipeline are loaded. |
| Op Area| Filters nominations by operational area within the pipeline. Useful for region-based operational analysis.|
| Receipt Point| Filters nominations by the receipt point where gas enters the pipeline. |
| Delivery Point | Filters nominations by the delivery point where gas exits the pipeline. |
| Pipeline Transport Agreement | Filters nominations associated with a specific transportation agreement.|
| Nomination Type| Filters nominations based on type (for example, Timely, Evening, Intraday). |
| Nomination Status| Filters nominations based on status such as Draft, Submitted, Confirmed, or Scheduled.|
| Nom ID | Allows direct lookup of a specific nomination using its unique identifier.|
| Start / End Date | Filters nominations based on the nomination effective date range. |
| Pipeline Storage Contract| Filters nominations linked to a storage contract instead of a transportation contract.|
| Export Nom Data| Exports the filtered nomination data into an Excel file for offline analysis or reporting.|
| Load Nominations Records | Executes the query and loads nomination records into the **Nominations List** grid. |

![nomination_listing_2](./images/nomination_listing_2.png)

### Step 3: Nominations List results/ Edit nominations

The **Nominations List** grid displays high-level nomination summaries based on the applied filters. These details are fetched from the **Add/Edit Nominations** screen.

| Fields            | Description                                                               |
| ----------------- | ------------------------------------------------------------------------- |
| Pipe              | Displays the pipeline code associated with the nomination.                |
| Supplier          | Displays the supplier responsible for the nominated gas.                  |
| Transport Agmt    | Displays the transportation agreement linked to the nomination.           |
| Period Contract # | Displays the contract period identifier associated with the nomination.   |
| F/IT              | Indicates whether the nomination is Firm or Interruptible.                |
| MDQ               | Displays the Maximum Daily Quantity allowed under the contract.           |
| MSQ               | Displays the Maximum Scheduled Quantity for the nomination period.        |
| Nom ID#           | Displays the unique system-generated nomination identifier.               |
| Receipt Pt        | Displays the receipt point where gas is nominated into the pipeline.      |
| Delivery Pt       | Displays the delivery point where gas is nominated out of the pipeline.   |
| Start Date        | Displays the effective start date of the nomination.                      |
| End Date          | Displays the effective end date of the nomination.                        |
| Path Mode         | Indicates whether the nomination follows a Pathed or Unpathed flow model. |
| Sum Receipts      | Displays the total receipt volume nominated across all days.              |
| Sum Fuel          | Displays the total fuel volume associated with the nomination.            |
| Sum Deliveries    | Displays the total delivery volume after fuel deduction.                  |
| Nom Type          | Displays the nomination cycle type (for example, Timely, Evening).        |
| Plan              | Displays whether the nomination is planned or actual.                     |
| NOTES             | Displays any notes entered during nomination creation.                    |
| Date Created      | Displays the date on which the nomination record was created.             |

![nomination_listing_3](./images/nomination_listing_3.png)

To edit a nomination, click on the **Edit** button. This will redirect you to the **Add/Edit Nominations** screen where you can edit the details.
![nomination_listing_4](./images/nomination_listing_4.png)


### Step 4: Nominations Details results

The **Nominations Details** grid provides transaction-level nomination data, broken down by gas day.

This section allows users to reconcile summary totals against daily nomination activity.

| Fields      | Description                                                                         |
| ----------- | ----------------------------------------------------------------------------------- |
| NOMINATION  | Displays the nomination identifier linked to the transaction record.                |
| NOM_DATE    | Displays the gas day for which the nomination applies.                              |
| REC_VOLUME  | Displays the receipt volume nominated for the gas day.                              |
| FUEL_VOLUME | Displays the fuel volume calculated for the nominated gas.                          |
| DEL_VOLUME  | Displays the delivery volume after fuel deduction.                                  |
| NOTES       | Displays any transaction-level notes.                                               |
| IS_BAV      | Indicates whether the transaction is associated with a BAV (Best Available Volume). |
| DT_UPDATED  | Displays the date and time when the transaction was last updated.                   |
| UPDATEDBY   | Displays the user who last updated the transaction.                                 |
| FUEL_RATE   | Displays the fuel rate applied for the nomination.                                  |
| ABBREVIAT   | Displays the abbreviated contract or point reference.                               |
| PIPE_NAME   | Displays the full pipeline name.                                                    |
| NOM_TYPE    | Displays the nomination cycle type for the transaction.                             |
| CONTRACT    | Displays the contract associated with the transaction.                              |
| TRANSP_AG   | Displays the transportation agreement reference.                                    |
| FIRM_OR_IT  | Indicates whether the transaction is Firm or Interruptible.                         |
| MDQ_CALC    | Displays the MDQ calculation reference point used for validation.                   |

![nomination_listing_5](./images/nomination_listing_5.png)

!!!note "About Push Notifications to Scheduled feature"
    1. The **Push Nominations to Scheduled** button is available in the **Nominations Details** section and is used to move eligible nomination records from a non-scheduled state into a Scheduled state.
    2. When the **Push Nominations to Scheduled** button is clicked, the system validates the selected nomination records to ensure they meet scheduling criteria. Eligible nomination records are updated to **Scheduled** status.

---

## Summary

The **Nomination Listing** screen serves as a comprehensive operational feature for reviewing and managing pipeline nominations.
By combining flexible filtering, summarized views, and detailed transaction records, it enables users to:

* Quickly locate and analyze nominations
* Validate contract usage and MDQ compliance
* Review fuel impacts and delivered volumes
* Export data for reporting and reconciliation

This screen plays a vital role in **day-to-day pipeline operations**, ensuring transparency, accuracy, and operational control across nomination workflows.

--- -->