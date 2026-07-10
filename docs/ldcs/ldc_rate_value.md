# Review LDC rate values

An LDC rate value represents billing charge values associated with a Local Distribution Company (LDC) and rate class. These values define how charges are applied during billing cycles based on configured charge definitions, billing periods, and usage tiers.

The **LDC Rate Values** screen allows users to review, configure, and maintain monthly charge values associated with LDCs and charge types. This screen supports flat fees, tiered rates, and variable-based charge structures used during billing and settlement processes.

The screen also provides a consolidated view of all configured monthly charges, allowing users to review configurations, perform maintenance updates, and generate reports for validation and audit purposes.

---

## Prerequisites

Before you review LDC rate values, ensure that:

- You have permission to add or modify records in the **LDC Rate Values** screen.
- [LDC](./ldcs_configure.md) records are configured and active.
- [LDC rate class](./ldcs_rider/configure_ldcs_riders.md) records are configured and associated with the required [LDC charge definition](./charge_definition.md).
- [LDC charge definition](./charge_definition.md) records are configured for the required charge types.
- Required billing months, charge structures, and tier definitions are available.

---


## Procedure to review LDC rate values

### Step 1: Access the LDC Rate Values screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *LDC rate values* in the search bar.
4. Select `LDC Rate Values` from the results.

     ![search_ldc_rate_value](./images/ldc_rate_value_3.png)

5. The **LDC Rate Values** screen opens.
6. The screen contains two sections:

     - **LDC Charge Query**: Defines filter criteria used to retrieve charge records.
     - **LDC Charge Details**: Displays charge values, tiers, and usage limits associated with the selected filters.

         ![ldc_rate_value_screen](./images/ldc_rate_value_4.png)

---

### Step 2: Load charge records

1. In the **LDC Charge Query** section, enter the required filter criteria.

    | Field       | Description  |
    | ------ | --------- |
    | LDC         | Select the utility company for which monthly charges are viewed or configured. The system displays only charges associated with the selected LDC. |
    | Charge Type | Select the charge definition type, such as **Flat Fee**, **Tiering**, or **Variable-Based** charges, to filter the displayed records. |
    | Month       | Select the billing month for which charges are displayed or configured.  |
    | Sort By     | Select how the system sorts the displayed charge records for comparison and analysis. <br> **Month**: Sort the charge records by billing month to compare charges across different billing periods. <br> **LDC**:
    Sort the charge records by Local Distribution Company to review charges specific to each LDC. <br> **Charge**:
    Sort the charge records by charge type or structure, such as **Flat Fee**, **Tiering**, or **Demand Charges**.|

2. Click `Load Charge Data` after selecting filters.
3. Charge records matching the selected filters are displayed in the **LDC Charge Details** section.

---

### Step 3: Review charge values

1. In the **LDC Charge Details** section, review configured charge values and usage tiers.

     ![ldc_charge_details](./images/ldc_rate_value_6.png)

2. Review the available charge details.

    | Field       | Description                                                             |
    | ----------- | ----------------------------------------------------------------------- |
    | LDC         | Review the Local Distribution Company associated with the charge value. |
    | Charge Type | Review the configured charge structure associated with the record.      |
    | Month (Mo)  | Review the billing month associated with the charge.                    |
    | Year        | Review the billing year associated with the charge.                     |
    | Tier 1 Rate | Enter or review the rate applied to Tier 1 usage.                       |
    | Tier 1 Max  | Enter or review the maximum usage limit for Tier 1.                     |
    | Tier 2 Rate | Enter or review the rate applied to Tier 2 usage.                       |
    | Tier 2 Max  | Enter or review the maximum usage limit for Tier 2.                     |
    | Tier 3 Rate | Enter or review the rate applied to Tier 3 usage.                       |
    | Tier 3 Max  | Enter or review the maximum usage limit for Tier 3.                     |
    | Tier 4 Rate | Enter or review the rate applied to Tier 4 usage.                       |

3. The selected charge values and tier information are displayed successfully.

---

### Step 4: Manage charge values

1. Select the required charge record from the **LDC Charge Details** section.
2. Perform the required action:

     - Click `Edit record` to modify the selected charge record.
     - Click `Save` to save changes made to the selected record.
     - Click `Delete` to remove the selected charge record.
     - Click `Cancel` to discard unsaved changes.

3. To generate monthly charges, click `Build`, select the required month and year, and then click `Build` again to generate charge records.

     ![build_ldc_charge_details](./images/ldc_rate_value_7.png)

4. Charge records are updated successfully.

--- 

### Step 5: Validate and save the configuration

1. After defining the rates and maximum usage values for each tier in the **LDC Charge Details** section, click `Save` to record your changes.

     ![configure_icons](./images/ldc_rate_value_2.png)

2. The LDC rate value configuration is saved successfully.


---

## Key points

- LDC rate values define billing charge calculations for LDC customers.
- Charge values can be configured using flat fee, tiered, or variable-based structures.
- Tier rates and usage limits affect billing calculations directly.
- Generated charge records are used during billing and invoice generation processes.
- Accurate charge configurations support billing validation and reporting activities.

---

## Summary

The **LDC Rate Values** screen enables users to review and manage billing charge values associated with Local Distribution Companies in **nGenue**.

By maintaining accurate charge values and tier structures, users can support billing calculations, settlement processing, invoice validation, and financial reporting activities.

---
<!-- ---

## What’s next

After reviewing and saving the LDC rate values, the user can:

1. Navigate to the [**Generate billing items**](../data_management/billing_generation/understand_billing_generation.md) screen to verify that the configured rates are correctly reflected in the billing process.
2. Review the [**invoice report**](../data_management/invoice_generation/configure_invoice_generation.md) to confirm that the applied charges match the defined rate structures.
3. If adjustments are needed, the user can return to the **LDC rate values** screen to update or correct the charge tiers.

--- -->
