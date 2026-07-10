# Configure alternate billing entity

Alternate billing entities are used to define billing organizations that differ from the primary legal entity associated with an end user, contract, or operational workflow. These entities allow organizations to issue invoices using different company names, addresses, or legal identifiers without modifying the customer’s core account or contractual configuration.

The **Alternate Billing Entity** screen in **nGenue** is used to create, manage, update, and maintain alternate billing entity records used during invoice generation, billing workflows, and customer-facing financial processes.

Maintaining alternate billing entities helps organizations support multi-entity billing operations, maintain legal and regulatory compliance, and ensure invoices display the correct corporate and operational information.

---

## Business benefits

* Supports multi-entity and multi-company billing workflows.  
* Improves billing accuracy and invoice presentation.  
* Helps maintain legal and regulatory compliance across billing operations.  
* Allows organizations to issue invoices from different corporate entities without modifying customer accounts.  
* Supports operational flexibility across business units and legal entities.  
* Improves consistency in customer-facing billing documentation.  

---

## Prerequisites

Before configuring an alternate billing entity, ensure that:

* You have permission to add or modify records in the **Alternate Billing Entity** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed. 
* Organizational billing structures and legal-entity requirements are reviewed before configuration.  
* Billing workflows and invoice-generation requirements are established before maintaining alternate billing entities.  

---

## Procedure to configure alternate billing entity

### Step 1: Access the Alternate Billing Entity screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Alternate Billing Entity* in the search bar.  
3. Select `Alternate Billing Entity` from the results.  

     ![alternate_billing_entity](../images/alternate_billing_entity_1.png)

4. The **Alternate Billing Entity** screen opens.  

5. Review the available sections on the screen:

     * **Entity Selection**: Displays configured alternate billing entity records available within the application. This section is used to search, review, and select alternate billing entities for modification or review.  

     * **Alternate Billing Entity Configuration**: Displays detailed configuration information associated with the selected alternate billing entity and is used to create, update, or manage alternate billing entity records.  

---

### Step 2: Add an alternate billing entity

1. In the **Alternate Billing Entity Configuration** section, click the `Add an Alternate Billing Entity Record` icon.  

     ![alternate_billing_entity](../images/alternate_billing_entity_2.png)

2. Complete the following fields:

    | Field | Description |
    |------|-------------|
    | ID | Displays the system-generated internal identifier associated with the alternate billing entity record. |
    | Company Name | Enter the legal or operational company name that should appear on invoices and customer-facing billing documents. |
    | Address 1/Address 2 | Enter the primary and secondary address details associated with the alternate billing entity. |
    | City | Enter the city associated with the alternate billing entity address. |
    | State Code | Enter the state or regional abbreviation associated with the billing address. |
    | Zip Code | Enter the postal or ZIP code associated with the billing address. |
    | Alternate Log Path | Enter the directory location used to store invoice files, operational logs, or billing-related output associated with the alternate billing entity. |

3. Click the `Save` icon to store the configuration.  

     ![alternate_billing_entity](../images/alternate_billing_entity_3.png)

4. The system creates and stores the new alternate billing entity record.  

---

### Step 3: Edit an alternate billing entity (optional)

1. In the **Entity Selection** section, select the required alternate billing entity record.  

2. Click the `Edit Current Alternate Billing Entity` icon.  

3. Update the required fields such as:

     * Company name  
     * Billing address information  
     * State and postal information  
     * Alternate log-path settings  

4. Click the `Save Changes to Current Alternate Billing Entity` icon to apply the updates.  

5. The system updates the selected alternate billing entity record.  

---

### Step 4: Delete an alternate billing entity (optional)

1. In the **Entity Selection** section, select the required alternate billing entity record.  

2. Click the `Delete Current Alternate Billing Entity Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected alternate billing entity record.  

    !!!note "Note"
        Alternate billing entities currently associated with active invoices, contracts, or billing workflows may not be eligible for deletion.

---

## Alternate billing entity screen elements

The **Alternate Billing Entity** screen includes toolbar icons used to manage alternate billing entity records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![alt text](../images/icons/add_record_icon.png) | Add an Alternate Billing Entity Record | Creates a new alternate billing entity record within the application. |
| ![alt text](../images/icons/edit_record_icon.png) | Edit Current Alternate Billing Entity | Opens the selected alternate billing entity record for modification. |
| ![alt text](../images/icons/save_icon.png) | Save Changes to Current Alternate Billing Entity | Saves newly created or modified alternate billing entity records. |
| ![alt text](../images/icons/edit_current_icon.png) | Cancel Changes to Alternate Billing Entity Record | Discards unsaved changes associated with the current alternate billing entity record. |
| ![alt text](../images/icons/delete_icon.png) | Delete Current Alternate Billing Entity Record | Permanently removes the selected alternate billing entity record from the application. |

---

## Key points

* Alternate billing entities allow invoices to be issued using different company names or legal entities.  
* Billing-entity configuration does not modify the customer’s core account setup.  
* Accurate billing address information helps maintain invoice and regulatory compliance.  
* Alternate billing entities support multi-company and multi-entity operational structures.  
* Review alternate billing entity records regularly to maintain billing accuracy.  
* Avoid deleting billing entities currently associated with active contracts, invoices, or billing workflows.  

---

## Summary

The **Alternate Billing Entity** screen is used to create, manage, and maintain alternate billing entity records within **nGenue**.

By configuring alternate billing entities, organizations can support multi-company billing operations, maintain accurate invoice presentation, improve regulatory compliance, and ensure customer-facing billing documents display the correct corporate and operational information throughout billing workflows.

---