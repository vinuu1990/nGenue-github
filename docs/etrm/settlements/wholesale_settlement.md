# Configure wholesale settlements

**Wholesale Settlements** ensure that transactions are correctly invoiced, recorded in the **General Ledger (GL)**, and reconciled with physical and financial positions. Accurate settlement management supports billing integrity, financial reporting, and audit compliance within the wholesale trading workflow.

The **Wholesale Settlements** screen enables users to load, initialize, review, process, and validate settlement transactions for wholesale energy deals.


<!-- Wholesale settlements are essential for ensuring that transactions are correctly invoiced, recorded in the **General Ledger (GL)**, and reconciled with physical and financial positions. Accurate settlement management directly impacts billing integrity, financial reporting, and audit compliance within the wholesale trading workflow.

This screen facilitates the management, review, and processing of settlement transactions related to wholesale energy deals. -->


## Prerequisities

Before you configure wholesale settlements, ensure that:

- You have permission to add or modify records in the **Wholesale Settlements** screen
- Required [Deal management](../../deal_management/types_of_deal/physical_deal.md), [Pipeline](../../etrm/configure_pipeline_scheduling.md), [Counterparty](../../getting_started/counterparty/create_counterparty.md) and [Chart of accounts](../../system_configuration/configure_chart_of_accounts.md), [Settlement Status Definition (Settlements)](../../etrm/settlements/settlement_status_definition.md), [Rate Schedules](../../getting_started/configure_rates_tariffs.md), [Billing](../../prospect_quote_engine/billing_configuration.md), and [Pricing](../../pricing/configure_pricing.md) configurations are properly set up and active
- Settlement workflows and approval structures are defined
- Relevant deal activity for the selected flow month is finalized

## Procedure to configure wholesale settlements

### Step 1: Access the Wholesale Settlements screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Wholesale settlements_ in the search bar.
4. Select `Wholesale Settlements` from the results.
     
     ![wholesale_settlements](./images/wholesale_settlement_nav.png)

5. The screen contains two primary tabs:
    1. **Generate Settlement Records**: This section is used to load, initialize, and manage settlement records. This tab includes:
        - **Settlement Activity Query** – Filterable fields used to retrieve deal activity.
        - **Settlement Records** – Displays unsettled, settled, and adjusted deals.

    2. **Settlement Compare**: Used to compare settlement results across different runs or periods to identify discrepancies and validate financial accuracy.

         ![wholesale_settlements](./images/wholesale_settlement_img1.png)
<!-- 
Subsections within Settlement Records:
Physical Deals Being Settled – Newly created or unprocessed deals.
Staged Physical PPAs – Deals requiring prior period adjustments.
Physical Deal Settlement Records – Generated settlement records. -->

### Step 2: Load settlement records

1. In the **Generate Settlement Records** tab, under the **Settlement Activity Query** section, select the required filters:

    | Fields          | Description                       |
    | --------| ----------------- |
    | Settlement Type | Select settlement category such as physical deal activity, pipeline activity, financial deal activity, broker fee, production deal activity, or physical NG option. |
    | Flow Month      | Select the applicable month and year.         |
    | Pipeline      | Select the associated pipeline.                |
    | Location      | Select delivery or contractual location.           |
    | Transport Agreement(s)    | Select associated transport contracts.     |
    | Storage Contract          | Select linked storage agreement if applicable.    |
    | Rate Schedule             | Apply the relevant rate or tariff schedule.        |
    | Counterparty              | Select the trading counterparty.          |
    | Counterparty Agreement(s) | Select one or more agreements tied to the counterparty.       |
    | Deal #(s)                 | Select one or more deal identifiers.            |

2. Click `Load Settlement Records` to retrieve matching deals.

     ![wholesale_settlements](./images/load_settlement_rec.png)

    **Result:** Settlement records are loaded based on selected filters.

---

### Step 3: Settlement initialization

1. Newly created deals appear under **Physical Deals Being Settled** with status **Not Started**.
2. Select the `Settlement Date`.
3. Right-click within `Physical Deals Being Settled` to open the context menu.

4. Choose one of the following options:
     - **Initialize Settlement For Selected Deal**: Initiates the settlement process for the currently selected deal only.
     - **Initialize Settlement For Selected Counterparty**: Begins the settlement process for all deals associated with the selected counterparty.
     - **Initialize Settlement For All**: Triggers the settlement process for all deals and counterparties listed in the section.

         ![wholesale_settlements](./images/settlement_initialization.png)

5. After initialization:
     - Records move to **Physical Deal Settlement Records**.
     - Status is automatically set to **In Review** by default.

        **Result:** Selected deals are initialized and moved to settlement records for processing.

---     

### Step 4: Modify and review settlement records

1. Double-click a record under `Physical Deal Settlement Records`.
2. The `Add/Edit Settlement` screen opens.
3. Review and update the following fields:

    | Fields            | Description        |
    | ----------------- | ------------------ |
    | ID                | Unique identifier (read-only).    |
    | Status            | Indicates current processing stage (In Review, Approved, Pending Approval, Calculating, Not Started, Paid In Full, Sent, Supply Approved). |
    | Total Amount      | Total settlement amount; editable.      |
    | Paid Amount       | Amount paid toward the settlement.     |
    | GL Month-Year     | General Ledger posting month and year.  |
    | Supplier          | Counterparty or supplier.                 |
    | Contract          | Associated counterparty contract.      |
    | Due Date          | Payment due date.            |
    | Paid Date         | Date payment was completed.    |
    | Sent Date         | Date settlement was sent.      |
    | Payment Info      | Payment-related information.   |
    | Recipient Address | Address where settlement is sent.      |
    | EFT Account ID    | Electronic Funds Transfer account reference.     |
    | PO Number         | Purchase Order number.     |
    | Created By        | User who created the settlement (read-only).       |
    | Document Path     | Location of generated settlement document.    |
    | Created Date      | Date settlement was created (read-only).      |

4. Click `Save Changes to Current` to apply updates.

     ![wholesale_settlements](./images/add_edit_settlement.png)

    **Result:** Settlement details are updated and saved successfully.

---

### Step 5: Manage settlement workflow actions

1. Enable and select the **Settle status** to display the settlements by status.
2. Right-click the selected settlement record within the **Physical deal settlement records** to open context menu and choose from the available actions below:
    * **Update selected settlement to new status**: Updates the status of the currently selected settlement record from In review to Pending approval. This action is typically performed after verifying settlement accuracy and indicates that the record is ready for approval and subsequent invoicing. 
    
    * **Update selected counterparty to new status**: Changes the status of all settlement records associated with the selected counterparty from In review to Pending approval. This allows batch status updates for all deals tied to a specific counterparty, ensuring consistent workflow progression.

    * **Update all settlements to new status**: Updates the status of all settlement records displayed in the current settlement records section. This bulk action is used to advance multiple settlements from In review to Pending approval at once, streamlining processing for large settlement batches. 

    * **Schedule automated settlement delivery**: Automatically schedules the electronic delivery of the selected settlement document to the counterparty. The system sets the delivery to occur one hour from the time of selection, ensuring timely distribution without manual intervention.

    * **Print settlements**: Generates a finalized PDF version of the settlement invoice using predefined templates. The generated document can be downloaded, printed, or sent to the counterparty for billing and audit purposes.

    * **Delete/Restart settlements**: Removes the selected settlement records from the current view and resets the associated deals to the Deals Being Settled section. This function allows reprocessing of settlements when configuration errors, data corrections, or updates are required.

    * **Add task**: Creates a manual task entry related to settlement delivery or processing. This can be used to schedule a settlement action at a specific time or to track follow-up activities within the settlement workflow.

    * **Open item**: Opens a detailed view of the selected deal or settlement record. This allows review of transaction-level information such as pricing, quantities, counterparty details, and accounting entries for validation or troubleshooting. 

    * **Add task for settlement**: Adds a specific task linked directly to a settlement record. This function is useful for assigning actions, reminders, or workflow steps related to settlement approval, delivery, or reconciliation.

    * **Regenerate settlement**: Recreates the selected settlement record to reflect any modifications made to the underlying deal after the initial settlement was generated. This ensures that the latest contract terms, prices, or adjustments are accurately captured in the updated settlement. 

    * **Add deal for wholesale and settlement**: Enables the creation of a new deal directly within the settlement process. This option is used to record additional wholesale transactions or settlement-related adjustments without leaving the current workflow.

         ![wholesale_settlements](./images/manage_settlement_rec.png)

### Step 6: Review staged physical PPAs

A **Prior Period Adjustment (PPA)** corrects quantities, prices, or transactions from previously settled periods.

To review:

- Locate records under **Staged Physical PPAs**.
- Double-click a record to open it in the **Physical Deal Setup** screen.
- Review and update deal-level information as required.
     
     ![wholesale_settlements](./images/physical_deal_setup.png)

    **Result:** Prior period adjustments are reviewed and updated for accuracy.

---

### Verify the configuration

After processing settlements, confirm that settlement records are generated for the selected Flow Month and that records move correctly from **Physical Deals Being Settled** to **Physical Deal Settlement Records**.

Then verify that PPAs appear only when applicable, settlement statuses follow the defined workflow sequence, the GL Month-Year aligns with accounting requirements, settlement totals reflect updated pricing and quantities, and automated delivery, PDF generation, and approval workflows function as expected.

---

## Key points

- Central control point for wholesale settlement lifecycle management.
- Supports batch initialization and status progression for operational efficiency.
- Integrates with GL posting for financial accuracy.
- Enables automated delivery, document generation, and audit tracking.
- Supports prior period adjustments to maintain accounting integrity.
- Ensures alignment between deal activity, pricing, billing, and settlement workflows.

---

## Summary

The **Wholesale Settlements** screen provides a comprehensive workflow for loading, initializing, reviewing, approving, and finalizing wholesale deal settlements. By managing settlement statuses, financial details, approvals, and prior period adjustments, organizations maintain billing accuracy, financial transparency, and full audit readiness within the wholesale trading lifecycle.

---










<!-- 
## Prerequisites

Before working on the **Wholesale settlements** screen, ensure the following prerequisites are met: 

- Ensure the **nGenue** application is installed and use valid login credentials to log into the application.
- Configure the user permissions including [**User type**](../system_configuration/security_group/user_types.md), [**Security user**](../system_configuration/security_group/security_user_configuration.md), [**Security group**](../system_configuration/security_group/security_group_configuration.md), [**Security assign user**](../system_configuration/security_group/security_group_assign_users.md), and [**Security assign permissions**](../system_configuration/security_group/security_group_assign_permissions.md) in their respective screens to enable access to the **Wholesale settlements** screen.
- Ensure the [**Deal management**](../deal_management/types_of_deal/physical_deal.md), [**Pipeline**](../etrm/configure_pipeline_scheduling.md), [**Counterparty**](../getting_started/counterparty/create_counterparty.md) and [**Chart of accounts**](../system_configuration/configure_chart_of_accounts.md) are properly configured and active.
- Ensure the required [**settlement statuses**](../settlements/settlement_status_definition.md) and [**rate schedules**](../ldcs/ldcs_rider/configure_ldcs_riders.md) are defined.
- Ensure related [**billing**](../data_management/billing_generation/configure_billing_generation.md) and **pricing** data has been finalized.
 
 
---

# Procedure to manage wholesale settlements

### Step 1: Navigate to Wholesale settlements screen

1. Log in to the **nGenue** application.
2. Click the **Search** icon and enter *Wholesale settlements* in the search bar.
3. Double-click **Wholesale settlements** to open respective screen.

    ![wholesale_settlements](../etrm/settlements/images/wholesale_settlement_nav.png)

4. **Wholesale settlements (Settlements)** screen has two sections:
   
   1. **Generate settlement records**: Settlement records can be loaded, initialized, and managed for deals through this section.
       
       1. **Settlement activity query**: This section provides the filterable fields to execute a query for fetching the settlement records.
       1. **Settlement records**: This section displays the unsettled, settled deals and adjusted deals.

        - **Physical deals being settled**: This section displays the deals that are newly created or unprocessed.
        - **Staged physical PPAs**: This section logs the deal records that require adjustments.
        - **Physical deal settlement records**: This section displays the settlement records.
 
   1. **Settlement compare**: This section allows to compare and validate settlement results across different runs or periods to identify discrepancies.

    ![wholesale_settlements](../etrm/settlements/images/wholesale_settlement_img1.png)

### Step 2: Load settlement records

1. In the **Generate settlement records** tab, under the **Settlement activity query** section, enable and select the required fields from the table below to filter deal data for settlement generation.

    | Fields | Description |
    |------------|------------|
    | Settlement type | Select the type of settlement either physical deal activity, pipeline activity, financial deal activity, broker fee, production deal activity or physical NG - option.  |
    | Flow month | Select the month and year for which the settlement applies. |
    | Pipeline | Select the pipeline associated with the deal. |
    | Location | Choose the physical or contractual delivery location. |
    | Transport agreement(s) | Select the associated transport contract. |
    | Storage contract | Select the linked storage agreement, if applicable. |
    | Rate schedule | Applies the rate or tariff schedule relevant to the settlement. |
    | Counterparty | The trading counterparty involved in the deal.  |
    | Counterparty agreement(s) | Lists one or more agreements tied to the counterparty. |
    | Deal #(s) | Allows selection of one or more deal identifiers to include in settlement processing.  |

2. Click **Load settlement records** to display deals matching the selected criteria.

    ![wholesale_settlements](../etrm/settlements/images/load_settlement_rec.png)

### Step 3: Settlement initialization

1. Newly created or unprocessed deals appear under **Physical deals being settled** section with a status of **Not started**.
2. To begin settlement processing, select the **Settlement date** and right-click within the **Physical deals being settled** section, to open the context menu.
3. From the menu, select one of the following initialization options:

    - **Initialize settlement for selected deal**: Initiates the settlement process for the currently selected deal only. 
    - **Initialize settlement for selected counterparty**: Begins the settlement process for all deals associated with the selected counterparty. 
    - **Initialize settlement for all**: Triggers the settlement process for all deals and counterparties listed in the section.

        ![wholesale_settlements](../etrm/settlements/images/settlement_initialization.png)

4. After initialization, the deals from **Physical deals being settled** section are transferred to the **Physical deal settlement records** section, with their status automatically set to **In review** by default.

### Step 4: Manage deal settlement records

#### Modify and review settlement details

1. Double-click a settlement record in the **Physical deal settlement records** section to open it in the **Add/Edit settlement** screen.
2. In **Add/Edit settlement** screen, under the **Settlement** section review and update the settlement details as outlined below:

    | Fields | Description |
    |------------|------------|
    | ID | A unique identifier for each settlement. This field is read-only and cannot be edited.  |
    | Status | Select the settlement status to indicate the current stage of processing. Available status options include: In Review, Approved, Pending Approval, Calculating, Not Started, Paid in Full, Sent, Supply Approved. |
    | Total amount | The full amount of the settlement; can be edited or entered manually. |
    | Paid amount | The amount paid from the total settlement; can be added or updated. |
    | GL month-year | Specifies the General Ledger (GL) month and year; editable field.  |
    | Supplier | Represents the counterparty or supplier; can be edited. |
    | Contract | Allows selection or modification of the counterparty contract. |
    | Due date | Indicates the payment due date; editable. |
    | Paid date | The date on which the payment was made. |
    | Sent date | The date the settlement was sent to the counterparty. |
    | Payment info | Contains payment-related details. |
    | Recipient address | The address to which the settlement is sent.  |
    | EFT account ID | Electronic Funds Transfer account identifier.  |
    | PO number | Purchase Order number related to the settlement.  |
    | Created by | Displays the user who created the settlement. Read-only field. |
    | Document path | The date on which the payment was made. |
    | Created date | Date when the settlement was created. Read-only field.  |

3. Click the **Save changes to current** icon to apply the changes.

    ![wholesale_settlements](../etrm/settlements/images/add_edit_settlement.png)

#### Manage physical deal settlement records

1. Enable and select the **Settle status** to display the settlements by status.
2. Right-click the selected settlement record within the **Physical deal settlement records** to open context menu and choose from the available actions below:

    **Update selected settlement to new status**

    Updates the status of the currently selected settlement record from In review to Pending approval. This action is typically performed after verifying settlement accuracy and indicates that the record is ready for approval and subsequent invoicing. 

    **Update selected counterparty to new status**

    Changes the status of all settlement records associated with the selected counterparty from In review to Pending approval. This allows batch status updates for all deals tied to a specific counterparty, ensuring consistent workflow progression.

    **Update all settlements to new status**

    Updates the status of all settlement records displayed in the current settlement records section. This bulk action is used to advance multiple settlements from In review to Pending approval at once, streamlining processing for large settlement batches. 

    **Schedule automated settlement delivery**

    Automatically schedules the electronic delivery of the selected settlement document to the counterparty. The system sets the delivery to occur one hour from the time of selection, ensuring timely distribution without manual intervention.

    **Print settlements**

    Generates a finalized PDF version of the settlement invoice using predefined templates. The generated document can be downloaded, printed, or sent to the counterparty for billing and audit purposes.

    **Delete/Restart settlements**

    Removes the selected settlement records from the current view and resets the associated deals to the Deals Being Settled section. This function allows reprocessing of settlements when configuration errors, data corrections, or updates are required.

    **Add task**

    Creates a manual task entry related to settlement delivery or processing. This can be used to schedule a settlement action at a specific time or to track follow-up activities within the settlement workflow.

    **Open item**

    Opens a detailed view of the selected deal or settlement record. This allows review of transaction-level information such as pricing, quantities, counterparty details, and accounting entries for validation or troubleshooting. 

    **Add task for settlement**

    Adds a specific task linked directly to a settlement record. This function is useful for assigning actions, reminders, or workflow steps related to settlement approval, delivery, or reconciliation.

    **Regenerate settlement**

    Recreates the selected settlement record to reflect any modifications made to the underlying deal after the initial settlement was generated. This ensures that the latest contract terms, prices, or adjustments are accurately captured in the updated settlement. 

    **Add deal for wholesale and settlement**

    Enables the creation of a new deal directly within the settlement process. This option is used to record additional wholesale transactions or settlement-related adjustments without leaving the current workflow.

    ![wholesale_settlements](../etrm/settlements/images/manage_settlement_rec.png)


#### View staged physical PPAs

A **Prior Period Adjustment (PPA)** refers to a correction or modification made to transactions, quantities, or prices from a previously settled billing period. Such adjustments are applied when updated or corrected data becomes available, ensuring that historical settlements and invoices remain accurate, consistent, and compliant with accounting standards.

Double-click any record listed under **Staged physical PPAs** section to open it in the **Physical deal setup** screen for detailed review and necessary updates.


![wholesale_settlements](../etrm/settlements/images/physical_deal_setup.png)

---

## Summary
 
The wholesale settlements functionality provides a comprehensive workflow for initializing, processing, and finalizing wholesale deal settlements. By managing settlement statuses, updating financial details, and reconciling prior period adjustments, users maintain complete control over wholesale billing accuracy and audit readiness.

---


 -->
