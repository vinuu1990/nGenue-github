# Configure sales area

Sales areas are used to define internal organizational regions associated with sales operations, broker assignments, commission processing, financial postings, and operational reporting within **nGenue**. These regions help organizations segment operational workflows by business unit, sales region, or accounting structure to ensure accurate tracking and financial processing.

The **Sales Area** screen in **nGenue** is used to create, manage, update, and maintain sales-area records associated with wholesale, retail, and financial operational workflows. Sales areas are commonly used during deal processing, broker-fee allocation, commission reporting, accounting workflows, and external-system integrations.

Proper sales-area configuration helps organizations maintain operational consistency, improve financial traceability, and ensure accurate regional and business-unit mapping across sales workflows. :contentReference[oaicite:0]{index=0}

---

## Business benefits

* Supports structured regional sales and operational management.  
* Improves broker-fee allocation and commission tracking.  
* Supports accurate General Ledger posting and financial reporting.  
* Enables regional segmentation for operational and accounting workflows.  
* Supports integration with ETRM, CRM, GL, and sales-portal systems.  
* Improves operational visibility and sales-reporting accuracy.  

---

## Prerequisites

Before configuring a sales area, ensure that:

* You have permission to add or modify records in the **Sales Area** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* GL accounts are configured in the [Chart Of Accounts](../../system_configuration/configure_chart_of_accounts.md) screen.  
* Business units are configured in the [Internal Book Structure](../../getting_started/configure_book_structure.md) screen.  
* External integration points are configured and operational before sales-area setup.  
* Organizational sales-region and accounting requirements are reviewed before configuration.  

---

## Procedure to configure sales area

### Step 1: Access the Sales Area screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Sales Area* in the search bar.  
3. Select `Sales Area` from the results.  

     ![sales_area](../../system_configuration/images/sales_area_nav.png)

4. The **Sales Area (System Configuration)** screen opens.  

5. Review the available sections on the screen:

     * **Sales Area Selection**: Displays configured sales-area records available within the application. This section is used to search, review, and select sales areas for modification or review.  

     * **Sales Area Configuration**: Displays detailed configuration information associated with the selected sales area and is used to create, update, or manage sales-area records.  

         ![sales_area](../../system_configuration/images/sales_area_screen.png)

---

### Step 2: Add a sales area

1. In the **Sales Area Configuration** section, click the `Add a Sales Area Record` icon.  

2. Complete the following fields:

    | Field | Description |
    |------|-------------|
    | Sales Region ID | Displays the unique identifier associated with the configured sales region. |
    | Code | Enter the internal reference code associated with the sales area. |
    | Sales Region Name | Enter the descriptive name associated with the sales area or operational sales region. |
    | Business Unit | Select the business unit associated with the sales area for accounting, settlement, operational processing, and reporting workflows. |
    | GL Expense Account | Select the General Ledger expense account used to record broker fees, sales expenses, or operational charges associated with the sales area. |
    | GL A/P Account | Select the General Ledger Accounts Payable account associated with broker payments and sales-related payable transactions. |
    | GL A/R Account | Select the General Ledger Accounts Receivable account associated with sales-related receivable transactions tied to the sales region. |
    | Description | Enter additional operational or accounting notes associated with the sales area configuration. |

3. Configure the following integration fields:

    | Field | Description |
    |------|-------------|
    | ETRM ID | Enter the identifier used to map the sales area with external Energy Trading and Risk Management (ETRM) systems for deal processing and trade-reporting workflows. |
    | CRM ID | Enter the CRM-system identifier associated with the sales area for customer-management and sales-synchronization workflows. |
    | GL ID | Enter the identifier used to map the sales area with external General Ledger or financial systems for accounting integration workflows. |
    | Sales Portal ID | Enter the identifier associated with the external sales portal used for deal intake and sales-processing workflows. |

4. Click the `Save Changes to Current Sales Area` icon to store the configuration.  

     ![sales_area](../../system_configuration/images/sales_area_save.png)

5. The system creates and stores the new sales-area record.  

---

### Step 3: Edit a sales area (optional)

1. In the **Sales Area Selection** section, select the required sales-area record.  

2. Click the `Edit Current Sales Area` icon.  

3. Update the required fields such as:

     * Sales-region information  
     * Business-unit assignments  
     * GL-account mappings  
     * Integration identifiers  
     * Operational descriptions  

4. Click the `Save Changes to Current Sales Area` icon to apply the updates.  

5. The system updates the selected sales-area record.  

---

### Step 4: Delete a sales area (optional)

1. In the **Sales Area Selection** section, select the required sales-area record.  

2. Click the `Delete Current Sales Area Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected sales-area record.  

    !!!note "Note"
        Sales areas currently associated with active deals, broker workflows, commissions, invoices, or financial postings may not be eligible for deletion.

---

## Sales area screen elements

The **Sales Area** screen includes toolbar icons used to manage sales-area records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![Add Record](../../getting_started/images/icons/add_record_icon.png) | Add a Sales Area Record | Creates a new sales-area record within the application. |
| ![Edit Record](../../getting_started/images/icons/edit_record_icon.png) | Edit Current Sales Area | Opens the selected sales-area record for modification. |
| ![Save](../../getting_started/images/icons/save_icon.png) | Save Changes to Current Sales Area | Saves newly created or modified sales-area records. |
| ![Cancel](../../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to Current Sales Area Record | Discards unsaved changes associated with the current sales-area record. |
| ![Delete](../../getting_started/images/icons/delete_icon.png) | Delete Current Sales Area Record | Permanently removes the selected sales-area record from the application. |

These toolbar actions are available directly within the **Sales Area** screen.

---

## Key points

* Sales areas help organize operational and financial sales workflows by region or business unit.  
* GL-account mappings support accurate broker-fee allocation and financial posting.  
* Business-unit associations determine operational ownership and settlement responsibility.  
* Integration identifiers support synchronization with ETRM, CRM, GL, and sales-portal systems.  
* Proper sales-area configuration improves operational reporting and financial traceability.  
* Review sales-area configurations regularly to maintain accounting and operational accuracy.  
* Avoid deleting sales areas currently associated with active operational or financial workflows.  

---

## Summary

The **Sales Area** screen is used to create, manage, and maintain regional sales and operational accounting structures within **nGenue**.

By configuring sales regions, business-unit associations, GL mappings, and integration identifiers, organizations can improve sales tracking, streamline broker-fee processing, support accurate financial reporting, and maintain consistent operational workflows across wholesale, retail, and financial sales activities.

---