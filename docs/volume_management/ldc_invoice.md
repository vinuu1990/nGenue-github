# Configure LDC invoice

A parameter-driven billing and settlement component that defines how Local Distribution Company (LDC) invoice data is captured, structured, reviewed, and applied within **nGenue**. This functionality enables users to manage LDC delivery, usage, storage, balancing, and related invoice charges accurately across billing workflows.

The **LDC Invoices** screen define how invoice records are associated with end users, facilities, pools, and storage accounts. Proper configuration ensures accurate billing allocation, transparent reconciliation, and compliance with operational and contractual requirements.

---

## Prerequisites

Before you configure LDC invoices, ensure that:

- You have permission to add or modify records in the **LDC Invoice** screen.
- The [LDC](../ldcs/ldcs_configure.md), [pool](../ldcs/pool_management/configure_pool_management.md), [rate/rider](../ldcs/ldcs_rider/configure_ldcs_riders.md), and  configurations are completed and active.
- Applicable invoice and usage data exists for the selected records.
- Ensure the required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), [security assign user](../system_configuration/security_group/security_group_assign_users.md) [security assign permissions](../system_configuration/security_group/security_group_assign_permissions.md), and [user type](../system_configuration/security_group/user_types.md) configurations are completed.


---

## Procedure to configure LDC invoice

### Step 1: Access the LDC Invoice screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _LDC Invoice_ in the search bar.
4. Select `LDC Invoice` from the results.

    ![ldc_invoice](../volume_management/images/ldc_invoice_nav.png)

5. The **LDC Invoice** screen opens.
6. The screen contains two sections:

    - **LDC Invoice Query**: Defines retrieval criteria
    - **LDC Invoice Configuration**: Displays invoice setup and details

        ![ldc_invoice](../volume_management/images/ldc_invoice_screen1.png)

---

### Step 2: Configure LDC invoice query criteria

Use the **LDC Invoice Query** section to retrieve invoice records.

1. Complete the required fields in the **LDC Invoice Query** section to define the invoice retrieval criteria.

    - **LDC**: Select the LDC for which invoice data is to be reviewed. 
    - **Pool**: Select the pool associated with the invoice data. 
    - **Rate/Rider**: Select the applicable rate and rider that applies to the invoice. 
    - **End User Acct # (Active Only)**: Select the active end user account for which invoice data is retrieved. 
   
2. Click `Get Invoice Data` to retrieve matching records.

    ![ldc_invoice](../volume_management/images/ldc_invoice_query.png)

---

### Step 3: Configure LDC invoice settings

Use the **LDC Invoice Configuration** section to define invoice behavior and applicability.

**General Invoice Settings**

| Field     | Description   |
| --------  | ------------- |
| Input Date               | Enter or review the date on which the invoice data is entered into the system.  |
| Input By                 | Review the user who entered or imported the invoice data.  |
| Detail Level Available   | Select the invoice detail level to display. Available options include **End User**, **Facility**, and **Meter Reads**. |
| Input Method             | Select whether the invoice data is entered manually or imported into the system. |
| Posted                   | Select this checkbox to indicate that the invoice has been posted and finalized.|
| Forward Copy to Customer | Select this checkbox to forward a copy of the invoice to the customer. |


**End User Summary Information**

This section defines invoice-level usage and delivery details.

| Field      | Description   |
| ---------  | ------ |
| Usage Period    | Enter or review the billing period covered by the invoice. |
| InvDays         | Enter or review the total number of invoice days within the billing period.  |
| Issue Date      | Enter or review the date on which the LDC issued the invoice.    |
| Received Date   | Enter or review the date on which the invoice was received.  |
| Delivery Period | Enter or review the delivery date range applicable to the invoice.   |
| Rate and Rider  | Select or review the rate and rider applied to the invoice.   |
| Consumption Est | Enter or review the estimated consumption values used for billing calculations, such as **Metered**, **Net**, and **Meter Adjs** values. |
| Deliveries Est  | Enter or review the estimated delivery components included in the invoice, such as **Gate Dels**, **Brn Tip Dels**, and **Other Dels**.  |


**Facility Summaries**

This section provides facility-level storage and delivery information.

| Field        | Description                                                                |
| ------------ | -------------------------------------------------------------------------- |
| Storage Type | Select or review the type of storage facility associated with the invoice. |
| Maximum      | Enter or review the maximum storage or delivery quantity.                  |
| Beginning    | Enter or review the beginning balance for the billing period.              |
| Ending       | Enter or review the ending balance for the billing period.                 |


**Storage Banks**

This section defines storage-related usage and metered values.

| Field      | Description                                                             |
| ---------- | ----------------------------------------------------------------------- |
| Facility   | Select or review the storage facility associated with the invoice.      |
| Account    | Enter or review the account linked to the storage bank.                 |
| Start Date | Enter or review the start date of the storage period.                   |
| End Date   | Enter or review the end date of the storage period.                     |
| Metered    | Enter or review the metered quantities recorded for the storage period. |
| Net Use    | Enter or review the net storage usage values.                           |
| Est        | Review the estimated values used when actual values are unavailable.    |


![ldc_invoice](../volume_management/images/ldc_invoice_config.png)

---

### Step 4: Verify the configuration

1. Confirm that:

    - Invoice records are accurate.
    - Posting and forwarding settings are correct.
    - Storage and facility summaries align with operational data.

2. LDC invoices are ready for downstream billing and reconciliation workflows.

---

## Key points

- LDC invoices drive downstream billing and settlement.
- Detail levels determine invoice visibility granularity.
- Posted invoices become part of official billing workflows.
- Storage and delivery data impact reconciliation accuracy.
- Configuration changes take effect immediately for selected records.

---

## Summary

The **LDC Invoice** screen enables you to configure and manage LDC invoice data within **nGenue**.

By defining invoice structure, detail levels, usage periods, and storage applicability, you ensure accurate billing allocation, transparent reconciliation, and reliable customer invoicing across operational workflows.

---