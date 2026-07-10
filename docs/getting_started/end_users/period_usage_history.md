# Manage and track period usage history

Accurate usage data is essential for billing, settlements, forecasting, reporting, and customer account management. Business users frequently need to review consumption history, validate billing quantities, investigate usage discrepancies, reconcile imported meter reads, and create new usage records for customer facilities. Maintaining complete and accurate usage records helps ensure that invoices, operational reports, and downstream processes reflect actual customer consumption.

The **Periodic Usage History** screen provides a centralized location for creating, reviewing, and managing usage records associated with end users and facilities. Users can retrieve historical consumption data, review billing status, track meter information, analyze usage volumes, and maintain accurate records throughout the billing lifecycle.

---

## Business benefits

Using the **Periodic Usage History** screen helps organizations:

- Centralize customer usage and consumption history.
- Improve billing accuracy through detailed usage validation.
- Support reconciliation of imported meter read data.
- Simplify investigation of billing and consumption discrepancies.
- Provide visibility into historical and current usage records.
- Improve reporting, forecasting, and operational analysis.
- Support audit and compliance requirements through complete usage history tracking.

---

## Prerequisites

Before working on the **Periodic Usage History** screen, ensure that:

- You have permission to add or modify records in the **Periodic Usage History** screen.
- Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
- The required [LDC](../../ldcs/ldcs_configure.md), [LDC Pool](../../ldcs/pool_management/configure_pool_management.md), [End User](./create_end_user.md), and [Facility](../../facility_management/add_facility.md) records are configured.
- Meter configurations are available for the selected facility.
- Usage history records are available if historical data review is required.

---

## Procedure to manage and track period usage history

### Step 1: Access the Periodic Usage History screen

1. Navigate to the [End User](./create_end_user.md) screen.
2. Select the required end user.
3. Click the `Period Usage History` icon.

     ![period_usage_history](./images/period_usage_history.png)

4. The **Periodic Usage History** screen contains the following sections:

     - **Usage History Query**: Allows users to define criteria used to retrieve usage history records.
     - **Usage History Records**: Displays usage records that match the selected criteria.
     - **Usage Entry Section**: Allows users to create and maintain usage records.

---

### Step 2: Define usage history query criteria

1. In the **Usage History Query** section, enter the required search criteria.

     | Field | Description |
     | --- | --- |
     | Filter By LDC | Select the Local Distribution Company associated with the usage records. |
     | End User (Active Only) | Select the active end user whose usage history needs to be reviewed. |
     | Filter By Pool | Select the LDC pool associated with the end user. |
     | Facility (Active Only) | Select the facility whose usage history needs to be reviewed or maintained. This field is required when creating a new usage record. |
     | Parent Customer | Select a parent customer to retrieve usage information across related accounts. |
     | Account | Enter or select a specific account number to narrow the search results. |
     | Import Session | Select an import session identifier to review imported usage records. |
     | Billing Month / End Month | Select the billing month or ending month associated with the usage records. |
     | Cycle Month / Cycle Year | Select the utility cycle month and cycle year used to retrieve usage records. |
     | Marketer | Select the marketer associated with the usage records. |
     | Filter By Starting Read Date | Select the beginning meter read date used for filtering records. |
     | Filter By Ending Read Date | Select the ending meter read date used for filtering records. |
     | Filter By Date And Time Imported | Select a date and time range used to retrieve imported records. |
     | LDC Ref Number | Enter the LDC reference number associated with the usage record. |
     | Only Show Non-Actualized Estimates | Select this option to display only estimated records that have not yet been actualized. |
     | Billing Status | Select the billing status. Options include:<br><br> **Not For Billing**: Excludes the record from billing.<br> **Ready To Bill**: Marks the record as eligible for billing generation.<br> **Billed**: Indicates the record has already been billed.<br> **Billing Held Up**: Prevents the record from being billed until the issue is resolved. |
     | Source | Select the source of the usage record. Options include:<br><br> **Volume To Invoice**: Generates billing from actual consumption volume.<br> **History**: Displays historical usage records.<br> **Cancel**: Stops the billing process for the selected record.<br> **Estimated Billing**: Uses estimated consumption for billing purposes.<br> **Miscellaneous**: Creates non-standard billing adjustments or entries. |
     | View Mode | Select how usage records are displayed within the grid. |
     | Entry Mode | Select the data entry mode used for creating or maintaining usage records. |
     | Sort By | Select the sorting criteria used to organize the results. |

2. Click `Load Meter Reads` to retrieve matching records.

     ![load_meter_reads](./images/load_meter%20reads.png)

---

### Step 3: Create a periodic usage history record

1. Select a value in the **Facility (Active Only)** field.
2. Click the `Add Meter Read Record` icon.

    !!! note "Note"
        The **Facility (Active Only)** field must be selected before creating a usage record.

3. Enter the required usage information.

     | Field | Description |
     | --- | --- |
     | Volume | Enter the total consumption volume for the billing period. |
     | UOM | Select the unit of measure used for the recorded volume. Examples include Therms, MCF, and kWh. |
     | Converted Volume | Displays or enters the volume converted into a standardized unit of measure. |
     | Converted UOM | Displays the unit of measure associated with the converted volume. |
     | Source | Select the source used to generate the usage record. Options include **Volume To Invoice**, **History**, **Cancel**, **Estimated Billing**, and **Miscellaneous**. |
     | Billing Status | Select the billing status. Options include **Not For Billing**, **Ready To Bill**, **Billed**, and **Billing Held Up**. |

    !!! note "Note"
        To generate billing, select **Volume To Invoice** in the **Source** field and **Ready To Bill** in the **Billing Status** field.

4. Click `Save` to create the usage record.

     ![create_periodic_history](./images/creat_periodic_usage_history.png)

---

### Step 4: Review usage history records

1. After the record is saved, the system automatically populates additional information.

2. Review the generated usage details.

     | Field | Description |
     | --- | --- |
     | LDC | Displays the Local Distribution Company associated with the usage record. |
     | End User | Displays the customer associated with the usage record. |
     | Facility | Displays the facility associated with the usage record. |
     | Facility Account | Displays the account number assigned to the facility. |
     | Start Date | Displays the beginning date of the usage period. |
     | End Date | Displays the ending date of the usage period. |
     | Volume | Displays the recorded consumption volume. |
     | Volume Billed | Displays the volume used for billing calculations. |
     | Rev Volume | Displays the revenue volume used during billing calculations. |
     | Meter # | Displays the meter identifier associated with the usage record. |
     | WACOG Price | Displays the Weighted Average Cost of Gas used for billing calculations. |
     | Proj Vol | Displays the projected volume used for forecasting purposes. |
     | Facility ID | Displays the unique facility identifier. |
     | Period ID Billed | Displays the billing period identifier. |
     | Commission Paid | Indicates whether commissions have been paid on the usage record. |
     | Bill Month | Displays the billing month associated with the record. |
     | Bill Year | Displays the billing year associated with the record. |
     | Rec ID | Displays the unique record identifier. |
     | EU_ID | Displays the unique identifier assigned to the end user. |
     | LDC ID | Displays the unique identifier assigned to the LDC. |
     | LDC Pooling ID | Displays the pooling identifier associated with the LDC. |
     | Date/Time Imported | Displays the date and time when the record was imported. |
     | Import Run | Displays the import batch identifier used to create the record. |
     | LDC Billing Date | Displays the billing date supplied by the LDC. |
     | LDC Read Code | Displays the meter read code supplied by the LDC. |
     | True-Up Link | Displays references to reconciliations or adjustments associated with the usage record. |
     | Cycle Mo | Displays the utility cycle month. |
     | Cycle Yr | Displays the utility cycle year. |
     | LDC Ref Number | Displays the reference number assigned by the LDC. |
     | End User Status | Displays the current status of the end user. |
     | SIC Code | Displays the Standard Industrial Classification code associated with the customer. |
     | Review Status | Displays the review status of the usage record. |

---

### Step 5: View usage history records

1. Enter the required search criteria in the **Usage History Query** section.
2. Click `Load Meter Reads`.
3. Review the usage records displayed in the results section.
4. Validate usage volumes, billing status, meter information, billing periods, and imported data.
5. Reconcile the records as required.

---

## Key points

- The **Periodic Usage History** screen provides centralized management of customer usage records.
- Users can create new usage records and review historical consumption data.
- Usage records support billing, forecasting, settlements, reporting, and operational analysis.
- Billing generation requires **Volume To Invoice** as the source and **Ready To Bill** as the billing status.
- Historical records can be filtered using customer, facility, meter, billing, import, and cycle criteria.
- Accurate usage data improves billing accuracy and supports audit and compliance requirements.

---

## Summary

The **Periodic Usage History** screen provides a centralized location for creating, reviewing, and maintaining customer consumption records throughout the billing lifecycle. By combining flexible search capabilities with detailed usage tracking, the screen helps organizations validate consumption data, reconcile imported records, support billing generation, and maintain accurate historical usage information for operational, reporting, and compliance purposes.

---