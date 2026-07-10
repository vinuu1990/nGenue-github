# Configure Prior Period Adjustments (PPA)

A parameter-driven billing correction process that captures and processes retroactive changes to previously invoiced data. These adjustments account for revised usage, pricing updates, or tax corrections and are managed through a centralized staging workflow in **nGenue**.

**Prior Period Adjustments** (PPA) define how billing corrections are reviewed, validated, and applied to historical billing periods. Proper configuration ensures billing accuracy, audit compliance, and financial transparency.

The **[Retail PPA Staged](../prior_period_adjustment/configure_prior_period_adjustment.md#step-1-access-the-retail-ppa-staged-screen)** screen helps users capture, review, and process retroactive adjustments accurately to maintain billing integrity and financial transparency.

---

## Prerequisites

Before you configure prior period adjustments, ensure that:

- You have permission to add or modify records in the **Retail PPA Staged** screen.
- The [**End user**](../../getting_started/end_users/create_end_user.md), **[Facility](../../facility_management/add_facility.md)**, and **[LDC](../../ldcs/ldcs_configure.md)** are configured and active.
- All related [**rate configurations**](../../ldcs/ldc_charges.md) and **[LDC charge definitions](../../ldcs/charge_definition.md)** are validated.
- Reconcile all required source data, such as meter reads, rate tables, and previous invoices, before generating PPA records.
- Finalize all dependent adjustments, such as storage or imbalance corrections, to prevent duplicate corrections.

---

## Procedure to configure prior period adjustments

### Step 1: Access the Retail PPA Staged screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Retail PPA_ in the search bar.
4. Select `Retail PPA Staged` from the results.

    ![PPA_1](../images/PPA_1.png)

5. The Retail PPA Staged (Billing) screen opens.
6. The screen contains two sections:

    - **Retail PPA Query**: Defines filters for retrieving adjustments
    - **Retail PPA Results**: Displays adjustment records

         ![PPA_2](../images/PPA_2.png)

### Step 2: Configure PPA query filters

The **Retail PPA Query** section lets users retrieve and filter staged PPA records based on selected criteria. This helps isolate adjustments by time period, pool, or LDC for validation. The available filters are:

| Field        | Description                                                            |
| ------------ | ---------------------------------------------------------------------- |
| Select Month | Select the month for which the system retrieves prior period adjustments. Choosing a specific month narrows the results to a single billing cycle.       |
| LDC          | Select a Local Distribution Company to filter PPA records for that distributor.       |
| Pool         | Filter records by pool. Pools represent groups of accounts or delivery points under a single balancing or pricing arrangement.  |
| PPA Status   | Filter records based on processing status. Available options include: <br> **PPA Was Staged**: The system has prepared and staged the PPA, but has not processed it for billing. <br> **PPA Was Ignored**: The system excluded the PPA from processing based on defined business rules or conditions. <br> **PPA Was Staged to Bill**: The PPA has passed staging validation and moved to the billing queue. <br> **PPA Was Billed**: The system has successfully completed billing for the PPA. |
| Load Data    | Runs the query based on the selected filters and displays matching records in the **Retail PPA Results** grid. |

![PPA_3](../images/PPA_3.png)

After the query is executed, the system retrieves all relevant PPA records for review and analysis.

### Step 3: Review PPA records

The **Retail PPA Results** section displays the queried data in a tabular grid, where each row represents a prior period adjustment that users can review before finalization.

Analysts use this section to validate key billing attributes such as the end user, facility, LDC, price identifiers, and adjustment values. This helps ensure that all corrections are accurate and aligned with upstream or LDC-provided data.

| Field | Description |
| --- | --- |
| PPA Staged ID | A unique identifier assigned to each staged PPA record for reference and audit tracking. |
| PPA Source Table| Identifies the database table or data source from which the PPA originated (for example, Invoice Details, Meter Reads, or Rate Adjustments). |
| PPA Year| Indicates the year for which the adjustment applies. |
| PPA Month | Indicates the month for which the adjustment applies. Used to align the correction with the affected billing period. |
| PPA Date| The date on which the adjustment record was created or staged. |
| End User| Displays the name of the customer or account associated with the adjustment. |
| Facility| Identifies the physical facility or service location to which the PPA relates. |
| LDC | The Local Distribution Company responsible for gas delivery and source of the revised billing information. |
| LDC Pool| Displays the LDC pool under which the customer or facility is grouped. |
| Price ID| Refers to the pricing configuration or rate plan that applies to this adjustment. Useful for rate validation.|
| Market Tier ID| Identifies the market tier (for example, Residential, Commercial, or Industrial) used for rate calculation.|
| Period ID | The internal billing period reference to which the adjustment belongs. |
| PPA Billed Flow Month | The original billing month during which the corrected flow or volume was billed. |
| PPA Billed Flow Year| The year corresponding to the billed flow month. |
| PPA Amount| Displays the adjustment amount (positive for charges, negative for credits). |
| PPA Status| Shows the processing stage of the PPA record (for example, Staged, Approved, or Billed).|

![PPA_4](../images/PPA_4.png)
    
---

### Step 4: Validate and process adjustments

1. Click `Load Data` to retrieve records.
2. Review:

    - Adjustment amounts
    - Pricing references
    - Billing period alignment

3. Confirm that:

    - No duplicate adjustments exist
    - All corrections align with source data

4. Proceed with approval and billing processing.

---

### Step 5: Verify the configuration

1. Confirm that:

    - All required PPA records are retrieved
    - Adjustments are accurate and complete
    - Status reflects correct processing stage

2. Prior period adjustments are ready for billing integration.

<!-- ### Example scenario

A billing analyst identifies that the LDC **ABC Gas** has provided revised usage data for **January 2024** after meter recalibration.
To ensure accurate billing, the analyst performs the following steps:

1. Opens the **Retail PPA Staged (Billing)** screen.
2. Selects:
    * **Select Month:** January 2024
    * **LDC:** ABC Gas
    * **PPA Status:** PPA Was Staged to Bill

3. Clicks **Load Data** to retrieve all pending adjustments.
4. Reviews the **Retail PPA Results** grid to verify each record’s facility, billed flow month, and adjustment amount.
5. Once validated, marks the records for approval and proceeds to process them into the billing system.

This ensures all historical corrections are accurately reflected in future billing cycles and financial reports. -->

---

## Key points

- PPAs correct previously billed data.
- Supports retroactive adjustments for usage and pricing.
- Ensures audit compliance and financial accuracy.
- Centralized staging prevents duplication or omission.
- Enables validation before billing integration.

---

## Summary

The **Retail PPA Staged** process enables you to manage and validate prior period adjustments within **nGenue**.

By reviewing and processing staged adjustments, you ensure accurate billing corrections, maintain financial integrity, and support transparent audit reporting.
