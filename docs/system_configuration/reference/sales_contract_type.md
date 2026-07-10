# Configure sales contract type

Sales contract types are used to define how contracts, deals, and financial transactions are processed, settled, reported, and posted within **nGenue**. These contract types determine the accounting behavior, General Ledger (GL) mappings, business-unit associations, integration configurations, and operational processing rules applied during contract execution workflows.

The **Sales Contract Type** screen in **nGenue** is used to create, manage, update, and maintain contract-type records associated with wholesale, retail, financial, and operational contract-management workflows.

Proper sales-contract-type configuration helps organizations maintain accurate financial reporting, streamline settlement processing, support external-system integrations, and ensure operational consistency across deal-management activities.

---

## Business benefits

* Standardizes contract-processing and settlement workflows.  
* Supports accurate General Ledger posting and financial reporting.  
* Improves consistency across wholesale, retail, and financial contract operations.  
* Supports integration with external ETRM, CRM, GL, and sales-portal systems.  
* Helps streamline deal-management and settlement workflows.  
* Improves operational visibility and accounting traceability.  

---

## Prerequisites

Before configuring a sales contract type, ensure that:

* You have permission to add or modify records in the **Sales Contract Type** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* GL accounts are configured in the [Chart of accounts](../../system_configuration/configure_chart_of_accounts.md).  
* Business units are configured in the [Internal book structure](../../getting_started/configure_book_structure.md).  
* Organizational accounting, settlement, and integration requirements are reviewed before configuration.  

---

## Procedure to configure sales contract type

### Step 1: Access the Sales Contract Type screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Sales Contract Type* in the search bar.  
3. Select `Sales Contract Type` from the results.  

     ![contract_type](../../system_configuration/images/contract_type_nav.png)

4. The **Sales Contract Type (System Configuration)** screen opens.  

5. Review the available sections on the screen:

     * **Contract Type Selection**: Displays configured sales-contract-type records available within the application. This section is used to search, review, and select contract types for modification or review.  

     * **Contract Type Configuration**: Displays detailed configuration information associated with the selected sales contract type and is used to create, update, or manage contract-type records.  

         ![contract_type](../../system_configuration/images/contract_type_screen.png)

---

### Step 2: Add a sales contract type

1. In the **Contract Type Configuration** section, click the `Add a Contract Type Record` icon.  

2. Complete the following fields:

    | Field | Description |
    |------|-------------|
    | Sales Region ID | Displays the unique identifier associated with the sales region linked to the contract type. |
    | Code | Enter the internal reference code associated with the sales contract type. |
    | Sales Region Name | Enter the descriptive name associated with the contract type or operational sales region. |
    | Business Unit | Select the business unit responsible for processing, settling, and managing deals associated with the contract type. |
    | GL Expense Account | Select the General Ledger expense account used to post contract-related expenses and operational charges. |
    | GL A/P Account | Select the General Ledger Accounts Payable account used when the contract type generates payable transactions. |
    | GL A/R Account | Select the General Ledger Accounts Receivable account used for revenue and receivable postings associated with the contract type. |
    | Description | Enter additional operational or accounting details associated with the contract type configuration. |

3. Configure the following integration fields:

    | Field | Description |
    |------|-------------|
    | ETRM ID | Enter the identifier used to map the contract type with external Energy Trading and Risk Management (ETRM) systems for trade-processing and reporting workflows. |
    | CRM ID | Enter the CRM-system identifier associated with the sales contract type for customer-management and sales-workflow integration. |
    | GL ID | Enter the identifier used to map the contract type with external financial or accounting systems for General Ledger integration workflows. |
    | Sales Portal ID | Enter the identifier associated with the sales portal linked to the selected contract type. |

4. Click the `Save Changes to Current Contract Type` icon to store the configuration.  

     ![contract_type](../../system_configuration/images/contract_type_save.png)

5. The system creates and stores the new sales-contract-type record.  

---

### Step 3: Edit a sales contract type (optional)

1. In the **Contract Type Selection** section, select the required sales-contract-type record.  

2. Click the `Edit Current Contract Type` icon.  

3. Update the required fields such as:

     * Business-unit assignments  
     * GL-account mappings  
     * Contract descriptions  
     * External-system integration identifiers  
     * Settlement and operational configurations  

4. Click the `Save Changes to Current Contract Type` icon to apply the updates.  

5. The system updates the selected sales-contract-type record.  

---

### Step 4: Delete a sales contract type (optional)

1. In the **Contract Type Selection** section, select the required sales-contract-type record.  

2. Click the `Delete Current Contract Type Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected sales-contract-type record.  

    !!!note "Note"
        Sales contract types currently associated with active deals, settlements, invoices, or operational workflows may not be eligible for deletion.

---

## Sales contract type screen elements

The **Sales Contract Type** screen includes toolbar icons used to manage sales-contract-type records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![Add Record](../../getting_started/images/icons/add_record_icon.png) | Add a Contract Type Record | Creates a new sales-contract-type record within the application. |
| ![Edit Record](../../getting_started/images/icons/edit_record_icon.png) | Edit Current Contract Type | Opens the selected sales-contract-type record for modification. |
| ![Save](../../getting_started/images/icons/save_icon.png) | Save Changes to Current Contract Type | Saves newly created or modified sales-contract-type records. |
| ![Cancel](../../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to Current Contract Type Record | Discards unsaved changes associated with the current sales-contract-type record. |
| ![Delete](../../getting_started/images/icons/delete_icon.png) | Delete Current Contract Type Record | Permanently removes the selected sales-contract-type record from the application. |

These toolbar actions are available directly within the **Sales Contract Type** screen.

---

## Key points

* Sales contract types determine how deals and contracts are processed, settled, and accounted for.  
* GL-account mappings control revenue, expense, receivable, and payable postings.  
* Business-unit assignments determine operational ownership and settlement responsibility.  
* Integration identifiers support ETRM, CRM, GL, and sales-portal integration workflows.  
* Proper contract-type configuration helps maintain accurate financial reporting and operational consistency.  
* Review contract-type configurations regularly to maintain alignment with accounting and operational requirements.  
* Avoid deleting contract types currently associated with active operational workflows or settlements.  

---

## Summary

The **Sales Contract Type** screen is used to create, manage, and maintain sales-contract-type records within **nGenue**.

By configuring contract-processing rules, GL mappings, business-unit associations, and integration identifiers, organizations can improve settlement accuracy, maintain consistent financial reporting, support external-system integrations, and streamline operational contract-management workflows across wholesale, retail, and financial operations.

---