# Configure billing item types

Billing item types in **nGenue** define how individual billing line items behave during invoicing, taxation, general ledger posting, invoice formatting, and third-party exports. They control how charges are categorized, processed, displayed, exported, and financially posted throughout billing workflows.

The **Billing Item Types** screen in **nGenue** is used to create, manage, update, and maintain billing-item configurations used across invoicing, taxation, settlement, reporting, and financial-accounting processes.

Proper billing-item-type configuration helps organizations maintain billing accuracy, improve invoice consistency, support reliable financial posting, streamline third-party integrations, and ensure compliance across operational and accounting workflows.

---

## Business benefits

* Supports accurate invoice and billing-line processing.  
* Improves taxation and revenue-posting consistency.  
* Enables controlled invoice formatting and display behavior.  
* Supports external billing-data exports and integrations.  
* Improves General Ledger posting accuracy and traceability.  
* Reduces billing-processing and accounting errors.  

---

## Prerequisites

Before configuring billing item types, ensure that:

* You have permission to add or modify records in the **Billing Item Types** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* Required GL revenue accounts are configured before setup.  
* Invoice formatting and billing-export requirements are reviewed before configuration.  
* Taxation and revenue-posting rules are defined for operational workflows.  

---

## Procedure to configure billing item types

### Step 1: Access the Billing Item Types screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Billing Item Types* in the search bar.  
3. Select `Billing Item Types` from the results.  

     ![billing_items_types](../images/billing_item_types.png)

4. The **Billing Item Types** screen opens.  

5. Review the billing-item-type records available within the application.  

---

### Step 2: Create or edit a billing item type

1. Click the `Insert Record (+)` option to create a new billing item type.  

2. To modify an existing billing item type, select the required record and click the `Edit Record (⏶)` option.  

3. Complete the following fields:

    | Field | Description |
    |------|-------------|
    | ID | Displays the system-generated unique identifier associated with the billing item type. |
    | Name | Enter the descriptive name associated with the billing item type. This name is displayed throughout invoicing and billing workflows. |
    | Output Order | Define the sequence in which the billing item type appears on invoices, statements, and operational reports. |
    | Reserved | Indicates whether the billing item type is system-reserved and protected from modification. |
    | Taxable | Specifies whether taxes are applied to transactions associated with the billing item type. |
    | Allow Third Party Export | Enables the billing item type to be included in external or third-party export-processing workflows. |
    | Export Code | Enter the external-system reference code associated with third-party export processing. |
    | Display Facility Name | Controls whether the associated facility name appears on invoices and billing documents for this billing item type. |
    | Format Section | Specifies the invoice-formatting section where the billing item type is displayed during invoice generation. |
    | GL Rev Account | Select the General Ledger revenue account used for financial posting associated with this billing item type. |
    | Block Auto Reversals | Prevents the system from automatically reversing transactions associated with this billing item type during adjustment or correction workflows. |

4. Click the `Post Edit (✓)` option to save the configuration.  

5. To discard unsaved changes, click the `Cancel Edit (✕)` option.  

     ![billing_items_types](../images/billing_item_types_1.png)

6. The system creates or updates the billing-item-type record.  

---

### Step 3: Delete a billing item type (optional)

1. Select the required billing-item-type record.  

2. Click the `Delete Record (-)` option.  

3. Confirm the deletion request.  

4. The system permanently removes the selected billing-item-type record.  

    !!!note "Note"
        Billing item types currently associated with invoices, settlements, taxation workflows, financial postings, or external integrations may not be eligible for deletion.

---

## Key points

* Billing item types control invoice behavior, taxation, financial posting, and export-processing workflows.  
* Taxable settings determine whether taxes are applied during invoice generation.  
* GL revenue-account mappings support accurate financial posting and reporting.  
* Format-section settings control where billing items appear on invoices and statements.  
* Third-party export options support integration with external accounting or reporting systems.  
* Reserved billing item types may be protected from modification by the system.  
* Review billing-item-type configurations regularly to maintain operational and accounting accuracy.  

---

## Summary

The **Billing Item Types** screen is used to create, manage, and maintain billing-line-item configurations within **nGenue**.

By configuring taxation behavior, invoice formatting, GL-account mappings, export settings, and billing-display options, organizations can improve invoice accuracy, maintain consistent revenue posting, support external integrations, and streamline operational and financial billing workflows throughout the application.

---