# Review invoice item batch details

A validation and review component that provides a detailed view of invoice-level billing data before finalization. This functionality enables users to analyze, verify, and correct billing items to ensure accuracy and compliance within **nGenue**.

**Invoice Item Batch Review** defines how billing records are filtered, validated, and adjusted prior to invoice generation. Proper use ensures accurate billing, prevents discrepancies, and supports audit transparency.

---

## Prerequisites

Before you review invoice item batch details, ensure that:

- You have permission to add or modify records in the **Review Invoice Item Batch Details** screen.
- The billing cycle for the required delivery month is completed or partially processed.
- [**Invoice items**](../invoice_generation/configure_invoice_generation.md) are generated and available in the system.
- Key configurations such as [**LDC setup**](../../ldcs/ldcs_configure.md), [**tax setup**](../../ldcs/ldc_sales_tax_definition.md), and [**rate-based charge definitions**](../../getting_started/configure_rates_tariffs.md) are completed.
- Relevant batch or delivery month data exists in the system.

---

## Procedure to review invoice item batch details

### Step 1: Access the Review invoice item batch details screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Review invoice_ in the search bar.
4. Select `Review Invoice Item Batch Details` from the results.

    ![review_invoice_1](../images/review_invoice_1.png)

5. The **Review Invoice Item Batch Details** screen opens.
6. The screen contains two sections:

    - **Invoice Items Query**: Defines filters for retrieving invoice data.
    - **Invoice Item Details**: Displays billing records.

         ![review_invoice_2](../images/review_invoice_2.png)

### Configure invoice item filters

The **Invoice Items Query** section lets you apply filters to retrieve specific invoice item records for analysis. 

You can filter by batch, LDC, facility, or delivery month and use additional options to exclude unwanted records, such as reversals or voided transactions.

**General Filters**

| Field | Description |
| --- | --- |
| Batch| Select a specific billing batch to review invoices processed within that batch. This helps focus on a defined billing run for validation. |
| [LDC](../../ldcs/ldcs_overview.md)| Select the Local Distribution Company (LDC) whose invoices you want to review. This helps narrow results to a specific service provider. |
| Taxing State | Filter invoice records by the applicable taxing state to validate jurisdiction-specific tax calculations. Example: Alaska, California.|
| [Facility (Active Only)](../../facility_management/add_facility.md) | Display only active facilities with generated billing items to avoid reviewing inactive or outdated records. |
| [Invoice #](../invoice_generation/configure_invoice_generation.md) | Search for a specific invoice number to quickly locate and review its details. |
| Export Code| Filter invoice items by export code to identify records prepared for external reporting. |
| Filter by Date | View invoices created or modified within a specific date range for period-based analysis. |
| Delivery Month / Year| Filter invoice items by billing month and year to display only records from the selected billing period. |
| [Select a Single Pool](../../ldcs/pool_management/configure_pool_management.md) | Filter data for a specific LDC pool to validate billing for grouped accounts. |
| [Parent Customer](../../getting_started/end_users/add_parent_customer.md) | Display invoices linked to a specific parent customer hierarchy for enterprise-level analysis. Useful for analyzing large enterprise customers with multiple sub-accounts. |
| [Legal Entity](../../getting_started/inbook_structure.md) | Filter invoices by legal entity to ensure review of the correct financial records per company. |
| Description| Perform keyword search within invoice descriptions to locate specific charges or comments. |
| Marketer | Filter records by marketer name to identify the associated trader or marketer for transactions. |
| Cycle Month| Displays invoices associated with a particular billing cycle month. This helps track recurring charges for the same period. |
| [Select a Single Rate](../../ldcs/ldc_rate_value.md) | Enables filtering by a specific rate schedule (e.g., residential, commercial), ensuring the rate plan is correctly applied to the billing data. |
| [End User (Active Only)](../../getting_started/end_users/create_end_user.md) | Displays only active end users for selection. This ensures that the billing items reviewed belong to currently active accounts. |
| All Master Agreement Members | Include all customers under a master agreement for consolidated review of related accounts. |
| Exclude Voided | Excludes all invoices that were voided, keeping the focus on valid and active transactions. |
| Exclude Invoiced | Filters out invoices that are already finalized and invoiced, displaying only pending or review-stage records.|
| Exclude Reversals| Removes reversal entries (created during corrections) to avoid confusion with actual invoice items. |
| Missing Prices | Displays invoice items that are missing price information, helping analysts identify and correct incomplete billing data. |
| Hide Bundled | Hide line items included in bundled charges to simplify review of standalone items. |
| Exclude Fuel | Exclude fuel surcharge-related charges when they are not required for analysis. |
| Load Invoice Items |  Execute the query and load invoice items based on the selected filters. |

![review_invoice_3](../images/review_invoice_3.png)


**Charge Type Filters**

The following filters narrow results by specific charge categories. Selecting these checkboxes helps users focus on particular billing item types for review or validation.

| Field | Description|
| --- | --- |
| Current Delivery | Represent charges associated with the current billing period’s gas delivery. These are the standard charges calculated based on the volume delivered within the billing cycle.|
| Prepayment | Indicates advance payment amounts made by the customer for future usage. Typically used in prepaid billing arrangements or to offset upcoming consumption costs. |
| Fixed Fee | A standard recurring fee not tied to consumption levels. This may include service, meter, or administrative fees applied each billing cycle. |
| PMA | Refers to pipeline management agreement charges. These cover costs incurred for managing pipeline capacity and scheduling gas transportation for customers.|
| PMA- EST Price| Represents estimated PMA charges calculated based on projected gas prices or volume forecasts. Adjustments are made later when actual data is available. |
| MISE Daily Charge| A daily recurring charge related to MISE (Market Integration and Scheduling Engine) operations. Typically applied to recover daily system costs. |
| Prepaid Storage Credit | Credits applied when prepaid amounts are used to cover storage-related costs or offset prior storage debits. |
| Pool Based LDC Charges | Charges allocated to end users based on their participation in a pool managed by a Local Distribution Company (LDC). The cost distribution depends on the pool’s aggregated usage. |
| Rate Based LDC Charges | Charges calculated based on the LDC’s approved tariff rates rather than pooled allocations. These reflect standard rate-based billing from the LDC.|
| Manual Pipeline Charges | User-entered or manually adjusted pipeline transportation charges applied outside of automated calculation processes.|
| End User Trades | Represents charges or credits resulting from trades or gas exchanges between end users within the same pipeline or pool. |
| Storage | Charges associated with gas storage, including injection, withdrawal, and inventory management fees. |
| MISE Message | Refers to charges or credits resulting from MISE system communications such as imbalance adjustments or reconciliations tied to facility-level messages. |
| Mise message - no facility | Similar to *Mise message*, but applies when charges are not associated with a specific facility. Used for generalized system-level adjustments.|
| Miscellaneous LDC Charges| Covers any additional or special LDC-applied fees not categorized under standard billing types, such as one-time adjustments.|
| Prior Period County Taxes| County-level tax adjustments applied retroactively to correct or reconcile charges from prior billing periods. |
| Manual Correction| Represents manual billing corrections or journal entries made by users to adjust previous charges or credits.|
| Prior Period State Taxes | State-level tax corrections applied for previous billing periods to reflect accurate tax computation.|
| St Tax | Refers to *state tax* applied to the current billing period’s transactions as per state taxation rules.|
| Co Tax | Refers to *county tax* applied to current billing cycle charges based on local county regulations. |
| Local Tax | Represents city or municipal-level tax charges applied on top of state and county taxes. |
| School Fee | A specific surcharge levied for funding educational or school district initiatives, applicable in certain jurisdictions. |
| St Tax - pass through| State tax directly passed through from the supplier or LDC without modification. The end user bears the full tax amount. |
| Co Tax - pass through| County-level tax passed directly to the end user as billed by the LDC, without additional processing.|
| Local Tax - pass through | Local (city/municipal) tax that is transferred directly to the customer in its original form.|
| Other Tax - pass through | Covers any other category of pass-through tax such as environmental surcharges or regional regulatory fees.|
| Tax Adjustment | Used for reconciling discrepancies between estimated and actual tax amounts or applying tax corrections for previous invoices. |
| PMA- Pass through | PMA-related charges directly passed to customers without internal adjustments, typically reflecting actual pipeline costs. |
| Late Charges | Penalty fees imposed on overdue balances or unpaid invoices beyond the due date. |
| Early Termination Fee| Charges levied when a customer ends a service or contract before the agreed term duration. |
| Pass Through - Non Tax | Represents non-taxable pass-through charges such as supplier service fees, administrative recovery, or transport adjustments.|
    
![review_invoice_4](../images/review_invoice_4.png)

### Step 3: Review invoice item details

1. Click `Load Invoice` Items.
2. Review detailed billing records in the **Invoice Item Details** section.

    ![review_invoice_5](../images/review_invoice_5.png)

3. Verify:

    - Charge types
    - Quantities and rates
    - Tax calculations
    - Total amounts

    !!!note
        After invoice items are loaded, this section displays detailed records for review. Each line item represents a specific billing entry that users can validate for accuracy, including charge type, quantity, rate, and tax application.
        
        Users and analysts use this section to verify itemized charges before finalizing invoices. They can also correct any incorrect or missing data to maintain billing integrity.

### Step 4: Create manual invoice item (optional)

When adjustments, additional charges, or corrections are required, users can manually create an invoice item.

1. In the **Review Item Details** section, select `Manually Create Single Invoice Item`.

    ![review_invoice_6](../images/review_invoice_6.png)

2. The **Input Billing Item** details pop-up window opens.
3. Enter all required fields as described below:

    | Field | Description |
    | --- | --- |
    | Filter Facility List by | Allows filtering facilities by parameters such as [LDC](../../ldcs/ldcs_configure.md), [parent customer](../../getting_started/end_users/add_parent_customer.md), [pool](../../ldcs/pool_management/configure_pool_management.md), or [end user](../../getting_started/end_users/create_end_user.md). This helps users quickly locate the specific facility for which the billing item needs to be created. It is necessary to ensure that the invoice item is applied to the correct operational entity, avoiding errors in billing allocations. |
    | Batch Information | Displays the batch name or number under which the invoice item will be created. Grouping related invoice items into a batch helps maintain organized records, simplifies reconciliation, and allows bulk posting or approval actions. If no batch exists, click the **New batch** icon to create one by providing details like batch date, log file path and name, and a brief description. Once created, click **Accept** to select it.|
    | Advance to Next Facility on Save| When enabled, this option automatically moves to the next facility in the list after saving an invoice item. This is particularly useful when creating multiple invoice items in bulk for several facilities, improving efficiency by reducing repetitive navigation. |
    | Entry Type| Defines how the system calculates the charge amount. You can choose between **Volume & price** or **Fixed amount**. Selecting the correct entry type ensures accurate billing calculations—whether it’s consumption-based or a fixed recurring fee. |
    | [Facility (Active only)](../../facility_management/add_facility.md) | Specifies the facility to which the invoice item applies. Only active facilities are shown in the list, ensuring that charges are linked only to valid, operational facilities. This prevents billing against deactivated or obsolete entities. |
    | For Tax Purposes, Treat as| Determines how the charge is handled for tax computation—whether it is fully taxable, partially exempt, or fully exempt. This field is crucial for compliance with local tax regulations and ensures accurate reporting during financial audits.|
    | Month / Year| Specifies the billing period for which the invoice item applies (for example, June 2025). Defining this period ensures the charge is applied to the correct billing cycle and aligns with financial reporting and accrual tracking. |
    | Marketer Based Charge | Identifies the marketer responsible for the charge. This helps in attributing costs or revenues correctly between marketers, supporting transparent accounting and marketer-level profitability analysis. |
    | Metering Period | Defines the start and end dates of the metered usage that the invoice item covers. This is necessary for usage-based charges, ensuring that consumption data aligns with the billing period.|
    | Calendar Period | Indicates the overall calendar period during which the transaction occurred. This helps in reconciling usage and billing data when analyzing seasonal trends or reporting across months.|
    | Invoice Item Type | Specifies the type of charge being created—such as current delivery, fixed fee, storage, or miscellaneous charge. The available options correspond to those listed under the **Charge type filter**. Selecting the correct charge type is critical to ensure the charge is categorized properly in reporting and taxation.|
    | LDC Charge Type | Defines the specific charge associated with the selected LDC. The dropdown list is populated from the [LDC charge definition](../../ldcs/ldc_charges.md) screen. Selecting the appropriate LDC charge type ensures alignment with the utility’s charge structure and prevents mismatched billing entries. |
    | Therms / Per Therm| Specifies the gas quantity (in therms) and the rate per therm used to compute the total charge. These fields are enabled only when **Entry type** is set to **Volume & price**. They are necessary for accurately calculating consumption-based billing amounts.|
    | Amount| Represents a fixed charge amount applied regardless of consumption. This field is enabled when **Entry Type** is set to **Fixed Amount**. It ensures that one-time or flat-rate charges are handled correctly without depending on metered data.|
    | Exempt portion| Indicates the portion of the charge or usage that is exempt from billing or taxation. This is necessary for customers or services qualifying for tax exemptions or special rate structures. |
    | This item is taxable| Specifies whether the created item is subject to taxation. This ensures that taxes are applied correctly during invoice generation and prevents tax calculation errors in reports.|
    | This is a cycle read based item | Identifies whether the item was generated from a cycle meter reading. It is required to link billing to specific read cycles for audit traceability and consumption validation. |
    | Line Description| Provides a clear, user-friendly description of the line item. The text entered here appears on the customer’s invoice, helping both customers and internal teams understand the purpose of the charge.|
    | Link to Cycle Meter Read| Links the invoice item to a specific meter reading record. This ensures accurate traceability between the billed amount and the actual meter read data. |
    | Link to cycle storage plan| Associates the item with a storage plan, particularly when **Invoice item type** is set to **Storage**. This allows the system to reconcile storage-related charges with inventory or storage capacity allocations. Selecting this opens the **Lookup cycle storage plan** screen to choose a storage record. |
    | Save this Invoice Item| Commits the newly entered invoice item to the system and refreshes the review list. This is essential for persisting the record and ensuring that the billing data is available for validation, approval, or posting. |
    | Delete Last Entry | Removes the most recently entered invoice item or clears the latest modification from the review list. This feature helps correct entry errors quickly before saving the batch. |
    | Tab Stops (entry type, facility, tax basis, etc.) | Allows users to customize tab navigation across input fields. Configuring tab stops ensures smoother and faster data entry by defining the order in which fields receive focus when pressing the Tab key. This improves usability and consistency when processing multiple records. |

4. Click `Save This Invoice Item`.

    ![review_invoice_7](../images/review_invoice_7.png)

5. After saving the details, the new item appears in the **Review Item Details** section for further review.

---

### Step 5: Verify the configuration

1. Confirm that:

    - All invoice items are accurate.
    - Charges align with rate and pricing rules.
    - Taxes are correctly applied.
    - No missing or duplicate records exist.

2. Invoice items are ready for final invoice generation.

---

## Key points

- Enables detailed validation of billing data.
- Supports advanced filtering for targeted review.
- Allows manual correction of billing items.
- Ensures compliance with tax and pricing rules.
- Improves billing accuracy and transparency.

---

!!! example "Example Scenario"
    A **billing analyst**, Maria, is responsible for validating monthly invoices generated for all LDC managed by her team. For the **October 2025** billing cycle, she needs to review and verify invoice items for the LDC **ABC Gas**, ensuring that only finalized and valid transactions are included before releasing the invoices to customers.
    
    To achieve this, Maria applies the following filter criteria on the **Invoice item review** screen:

    * **Delivery Month/Year:** October 2025
    * **LDC:** ABC Gas

    * **Checkboxes:**
        * **Exclude voided**: To ensure that voided or canceled transactions do not appear in the results.
        * **Exclude reversals**: To omit any reversal entries that were created to offset previous incorrect transactions.

    * **Charge type filters:**
        * **Rate based LDC charges**: To view rate-based charges tied to actual consumption rates or tariff-based pricing.
        * **Fixed fee**: To include fixed recurring charges such as service fees or administrative fees.

    Once she clicks **Load invoice items**, the system retrieves all valid invoice line items matching her criteria. Each line item includes details such as:

    * **Customer account and facility**
    * **Delivery date and associated LDC contract**
    * **Charge type and corresponding rate**
    * **Tax components applied (if any)**
    * **Total charge amount**

    Maria then systematically reviews the data for accuracy by cross-verifying:

    * Whether the **rates** align with the current tariff configurations for ABC Gas.
    * Whether **fixed fees** are applied only to eligible customers and not duplicated.
    * Whether **tax calculations** (state, county, and local) are consistent with the configured tax rules.

    If any discrepancies are found (for example, a missing rate-based charge or incorrect tax computation), she flags the record for correction before invoice generation.

    Finally, after completing her review and confirming that all charges are accurate and valid, Maria proceeds to **generate and approve the final invoices** for the October 2025 cycle.

---

## Summary

The **Review Invoice Item Batch Details** screen enables you to validate and refine billing data within nGenue before invoice finalization.

By reviewing, filtering, and correcting invoice items, you ensure accurate billing, reduce discrepancies, and maintain compliance with financial and regulatory requirements.

---

## What’s next

Once invoice items are reviewed:

* Analysts can make corrections to missing or inaccurate billing data.
* Proceed to [**Invoice generation**](./configure_invoice_generation.md) or [**Billing summary report**](../invoice_generation/review_invoice_batch.md) to finalize invoices.
* Export validated data for audit or financial reconciliation.

---