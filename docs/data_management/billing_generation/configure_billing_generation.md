# Generate a bill

A parameter-driven billing process that consolidates all chargeable transactions-such as deliveries, fixed fees, LDC charges, taxes, and adjustments-into structured billing items. This process is implemented within the billing engine to generate, review, and validate billing batches in **nGenue**.

**Billing Generation** defines how billing items are created, grouped, and processed for invoicing. Proper configuration ensures accurate charge calculation, validation, and efficient billing operations.
<!-- 
The following article will help you understand the process to generate and review billing batches in nGenue. This process consolidates all chargeable transactions-such as deliveries, fixed fees, LDC-based charges, taxes, and adjustments-into a single invoice record for each facility or customer.

Invoices generated through this process can be previewed, validated, and finalized before submission to the accounting or settlement systems. The Generate Bill screen acts as a central workspace where billing teams can filter, review, and process billing records efficiently for each billing cycle. -->

---

## Prerequisites

Before you configure billing generation, ensure that:

- You have permission to add or modify records in the **Generate Billing Items** screen
- The **[LDC](../../ldcs/ldcs_configure.md)** is configured with valid charge definitions, pools, and rate structures.
- All [**facilities**](../../facility_management/add_facility.md) are active and linked to end users.
- All applicable charge types (such as fixed fees, delivery charges, LDC rate-based charges, taxes, and miscellaneous daily charges) should be predefined under the **[LDC charge definitions](../../ldcs/charge_definition.md)** screen.
- Any dependent data (such as meter reads or prior billing items) has been validated to ensure consistency before creating manual charges.

---

## Procedure to configure billing generation

### Step 1: Access the Generate billing items screen

1. Log in to **nGenue**.
2. Click the Search icon.
3. Enter _Generate billing items_ in the search bar.
4. Select `Generate Billing Items` from the results.

    ![billing_generation_1](../images/billing_generation_1.png)

5. The Generate billing items (Billing) screen opens.

    ![billing_generation_2](../images/billing_generation_2.png)

### Step 2: Configure customer selection criteria

The **Generate Billing Items** screen includes several fields and options that define how the system generates the billing batch. The following sections describe each field in detail.

Use this section to define the customer accounts and associated records to include in the billing generation process. The fields let you filter records by delivery month, LDC, pool, rate/rider, and other identifiers.

![billing_generation_3](../images/billing_generation_3.png)

| Field | Description |
|---|---|
| Current Delivery Month | Defines the delivery month for which billing is being generated. All usage, charges, and price agreements will be calculated for this specific month. For example, if the current delivery month is set to *August 2025*, all billing items generated will relate to that month’s consumption and pricing terms. |
| [LDC (Required)](../../ldcs/ldcs_overview.md) | Refers to the LDC for which billing is being prepared. Since different LDCs may have unique billing structures, selecting the correct LDC ensures that the right pricing, riders, and charges are applied to the end users under that service territory. |
| [Pool](../../ldcs/pool_management/understand_pool_management.md) | A pool is a grouping of end users under a particular LDC. Pools often represent a specific service area, load group, or delivery arrangement. Selecting the right pool ensures that the system applies charges correctly to the intended customer group. |
| [Rate/Rider](../../ldcs/ldcs_rider/understand_ldcs_riders.md) | Determines which pricing structure or rider should be applied to the billing. A rider may include special surcharges, discounts, or additional fees. This field ensures that customer contracts tied to specific rates are billed according to their agreed terms. |
| [End Users (Active Only)](../../getting_started/end_users/overview.md) | Specifies the active end users to include in billing. Only customers with active contracts for the chosen delivery month will be billed. |
| [Legal Entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) | Represents the registered company that owns the billing relationship. This allows billing to be tied to a specific legal entity in multi-entity organizations. |
| Marketer | Identifies the marketer or supplier responsible for the gas supply. This field allows billing runs to be filtered by marketer, if applicable. |
| Read End Dates Through | Sets an end date for including meter reads or usage records. Only reads with dates on or before the selected value are considered. |
| Test for Duplicate Items | Ensures that billing does not generate duplicate line items for the same customer, contract, and delivery month. This is a safeguard against billing errors. |

### Step 3: Configure batch information

Use this section to create and manage billing batches. A batch serves as a container for billing results and supports tracking, auditing, and reprocessing when needed.

![billing_generation_4](../images/billing_generation_4.png)

| Field | Description |
|-------|-------------|
| New Batch | Allows the creation of a new billing batch. A batch acts as a container for all billing records generated in a single run. Each batch can be uniquely identified, stored, and re-run if needed. This helps track billing activities separately by time period, customer group, or LDC. |
| Batch # | The unique identifier for the billing batch. It helps track and retrieve batches in future processing. |
| Created By | Displays the username of the person who initiated the billing batch. Useful for audit and accountability. |
| Create Date | The system-generated timestamp when the batch was created. |
| Description | An optional text field for describing the purpose of the batch, such as *“September 2024 Retail Billing”*. |
| Log File Name | Stores the name of the log file generated during billing. This log contains system messages and helps troubleshoot issues. |

### Step 4: Select billing item types

Use this section to select the types of charges to include when generating billing items. Each checkbox controls a specific category of fees or adjustments.

![billing_generation_5](../images/billing_generation_5.png)

**Current Month Deliveries**

When the **Current Month Deliveries** checkbox is selected, billing is calculated based on the customer’s usage for the selected delivery month.

* For **Daily Customers**, billing is processed using daily meter readings.  
* For **Monthly Customers**, billing is processed using monthly meter readings.

**Fixed Charges**

Select this checkbox to include recurring fees configured in the [Price Agreements](../../getting_started/end_users/add_price_agreement.md) screen. 

!!!note "Note"
    1. Selecting the **Fixed Fee** checkbox enables the **Only if Commodity Exists** checkbox.
    2. Select **Only if Commodity Exists** to apply the fixed fee only to customers with usage.

**Pool-Based Charges**

Select this checkbox to include charges that apply to all end users in a specific LDC pool.

For example, if all customers in a pool must pay a transportation or administrative fee, configure the fee at the pool level instead of adding it manually for each customer.

To configure pool-based charges:

1. Go to the [**LDC Pool**](../../ldcs/pool_management/configure_pool_management.md) screen and select a pool.  
2. Click the `View or Assign LDC charges to this pool` icon. 
3. Assign charges to the pool.
4. When you select the **Pool-Based Charge** checkbox, the system applies these charges to all end users in the selected pool.  

**Rate-Based Charges**

Select this checkbox to include charges that apply to all end users assigned to a specific rate or tariff.

For example, if all customers under a rate plan must pay a service or regulatory fee, configure the charge at the rate level instead of assigning it individually.

To configure rate-based charges:

1. Go to the [**LDC Rate class**](../../ldcs/ldcs_rider/configure_ldcs_riders.md) screen and define the rate/rider.  
2. Click the `Assign LDC Charges to this tariff` icon.  
3. Add charges at the rate level.  
4. The system assigns these charges to all end users linked to the selected rate or rider.  
5. When you select the **Rate-Based Charge** checkbox, the system includes the charge in billing.

**Late Charges**

Select this checkbox to include late fees for payments made after the invoice due date. 

**To configure late charges:**

1. Configure the effective date for late fee calculation in the **Finance Charge Type** screen.  
2. The system applies the charge based on the configured rate and effective date.
3. Set the calculation method from the **Finance Method** dropdown in the **A/R** tab on the **[End User](../../getting_started/end_users/create_end_user.md)** screen.

    !!!note "Note"  
        1. Selecting the **Late Charges** checkbox enables the **Do not create late fee if facility has no other charges** checkbox.
        2. Select this option to prevent late fees when the facility has no other charges. 

**Cashout**

Select this checkbox to include **Cashouts** configured in the **[Price Agreements](../../getting_started/end_users/add_price_agreement.md)** screen. Cashouts adjust billing when actual usage differs from scheduled or contracted volumes.

!!!note "Note"
    These cashouts can be set up in the **Retail Cashouts** tab in the [**Price Agreements**](../../getting_started/end_users/add_price_agreement.md) screen.  


**LDC Cashouts** *(currently not in use)*

Select this checkbox to apply cashouts settled at the **LDC level** instead of the end-user level.

For example, the LDC may settle imbalances for an entire delivery pool.

!!!note "Note"
    Configure these charges in the **Other Cashouts** tab in the [**Price agreements**](../../getting_started/end_users/add_price_agreement.md) screen.  

**Misc Charges / Adjustments**

Select this checkbox to generate invoice items for miscellaneous charges or adjustments within a valid date range. These charges include **Non-Standard Fees or Credits** outside regular billing items.

Examples include:

1. Manual adjustments to correct previous billing errors
2. Refunds or credits

!!!note "Note"
    Configure miscellaneous charges in the **[Miscellaneous Daily Charges](../miscellaneous_daily_charges/configure_miscellaneous_daily_charges.md)** screen. 

**True-Up Est Cycle Reads** *(currently not in use)*

Select this checkbox to adjust billing when the system replaces an estimated meter reading with an actual reading. The system reverses previously invoiced items and generates corrected billing.

For example: A bill is generated with an estimated read of `1200 MMBtu` for July. Later, the actual read shows `1100 MMBtu`. When you select this checkbox, the system reverses the `1200 MMBtu` billing generates corrected billing for `1100 MMBtu`.

**Do Not Create Late Fee If Facility Has No Other Charges**

This checkbox is available only when you select the **Late Charges** checkbox. It prevents the system from applying late fees when the facility has no usage or other charges.

**PMAs Generated After** *(currently not in use)*

Use this option to filter price management agreements (PMAs) created after a specified date.

**Estimated Price Adjustments** *(currently not in use)*

Use this option to adjust billing when estimated prices used earlier must be corrected with actual values.


#### Action buttons

Use the action buttons at the bottom of the screen to process and review billing runs.

![billing_generation_6](../images/billing_generation_6.png)

| Button    | Description                                                                                                |
| --------- | ---------------------------------------------------------------------------------------------------------- |
| Generate  | Starts the billing process using the selected parameters and options.                                      |
| Abort     | Stops the billing process if it is running.                                                                |
| Review    | Displays detailed billing output, including usage, rates, amounts, taxes, and adjustments.                 |
| Print     | Prints the batch results or review screen for offline validation.                                          |
| Error log | Opens a log of errors encountered during billing generation so users can resolve issues before finalizing. |
| Cancel    | Closes the billing generation screen without saving or processing.                                         |


<!-- | Field | Description |
|-------|-------------|
| **Current delivery month** | Defines the delivery month for which billing is being generated. All usage, charges, and price agreements will be calculated  for this specific month. For example, if the current delivery month is set to *August 2025*, all billing items generated will relate to that month’s consumption and pricing terms. |
| **New batch** | Allows the creation of a new billing batch. A batch acts as a container for all billing records generated in a single run. Each batch can be uniquely identified, stored, and re-run if needed. This helps track billing activities separately by time period, customer group, or LDC. |
| **Select LDC** | Refers to the LDC for which billing is being prepared. Since different LDCs may have unique billing structures, selecting the correct LDC ensures that the right pricing, riders, and charges are applied to the end users under that service territory. |
| **Pool** | A pool is a grouping of end users under a particular LDC. Pools often represent a specific service area, load group, or delivery arrangement. Selecting the right pool ensures that the system applies charges correctly to the intended customer group. |
| **Rate/Rider** | Determines which pricing structure or rider should be applied to the billing. A rider may include special surcharges, discounts, or additional fees. This field ensures that customer contracts tied to specific rates are billed according to their agreed terms. |
| **Billing items to generate** | This field allows users to select the types of charges that should be included in the billing run. Options may include: <br> - **Fixed charges**: Recurring charges independent of usage. <br> - **Rate-based charges**: Charges calculated based on actual usage and rates. <br> - **Late charges**: Penalties applied for overdue payments. <br> - **LDC cashouts**: Adjustments related to imbalances or true-ups with the LDC. <br> - **Current month deliveries**: Charges for gas delivered during the selected delivery month. By selecting these items, users can control the scope of charges included in the batch. | -->


### Step 5: Generate a bill

1. After entering the required parameters, generate the billing batch. Before you generate billing, enter values for the following required fields:

    - LDC
    - Batch
    - Delivery month
    - End user
    - Pool

2. Click `Generate` to start the billing process.

3. During billing generation, the system calculates charges based on usage, price agreements, and tiered pricing structures. The system then generates detailed billing line items that you can review before finalizing invoices. Use the **Review** invoice item batch function to review:

    - Usage recorded for the delivery month.  
    - Price per unit as defined in the rate or rider.  
    - Final billing amount after calculations.  
    - Sales tax applied based on jurisdiction.  
    - Tier-wise breakdown if the pricing agreement includes multiple usage tiers.  

4. This review step validates billing calculations before invoice generation.  

## Error handling in billing generation

Billing generation can fail because of missing or mismatched data. When this happens, the system displays the following warning message:

> *“There are errors while generating billing. Do you want to view them?”*  

If the user selects `Yes`, the system displays an error log that lists the issues preventing billing from completing successfully.

Common errors include:

- A charge effective date does not match the delivery month.
- Missing required fields in the price agreement, such as tier rates.
- Incomplete tier configurations or incorrect tier mappings. 

Resolve all errors before finalizing billing. This process helps prevent inaccurate invoices and billing disputes.

If billing completes successfully, the system displays the following confirmation message:

> *“Process complete.”*  

This message confirms that the system generated the billing items successfully and they are ready for invoicing.

---

