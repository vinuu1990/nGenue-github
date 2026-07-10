# Configure contract language

Contract language records are used to maintain standardized text, terminology, and phrasing associated with customer contracts within **nGenue**. These records help organizations maintain consistency in legal wording, commercial terminology, contract formatting, and reusable contract content across operational workflows.

The **Contract Language** screen in **nGenue** is used to create, manage, update, and maintain reusable contract language records used during contract generation, amendments, quotes, and related contract-management processes.

Maintaining centralized contract language records helps reduce manual document editing, improve contractual consistency, and support standardized customer agreement workflows throughout the application.

---

## Business benefits

* Standardizes contract wording and legal terminology across agreements.  
* Supports reusable contract language during contract-generation workflows.  
* Reduces manual editing and document inconsistencies.  
* Improves consistency across customer contracts, amendments, and quotes.  
* Supports internal compliance and contracting standards.  

---

## Prerequisites

Before configuring contract language, ensure that:

* You have permission to add or modify records in the **Contract Language** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* Contract templates or downstream contract-generation workflows are configured before maintaining contract language records.  
* Organizational legal and commercial terminology standards are reviewed before creating contract language entries.  

---

## Procedure to configure contract language

### Step 1: Access the Contract Language screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Contract Language* in the search bar.  
3. Select `Contract Language` from the results.  

     ![contract_language](../../system_configuration/images/contract_language_nav.png)

4. The **Contract Language** screen opens.  

5. Review the available sections on the screen:

     * **Contract Language Selection**: Displays existing contract language records available within the application. This section is used to search, filter, review, and select contract language entries for modification or review.  

     * **Contract Language Configuration**: Displays detailed configuration information associated with the selected contract language record and is used to create, update, or manage contract language entries.  

         ![contract_language](../../system_configuration/images/contract_lang_screen.png)

---

### Step 2: Add a contract language

1. In the **Contract Language Configuration** section, click the `Add a Contract Language Record` icon.  

2. Complete the following fields:

     * **Status ID**: Displays the system-generated internal identifier associated with the contract language record. This value is automatically generated and cannot be modified.  

     * **Sequence Order**: Specify the display order or processing priority associated with the contract language record.  

     * **Status Name**: Enter the descriptive name associated with the contract language entry. This value is displayed in contract-related workflows and document-generation processes.  

3. Click the `Save Changes to Current Contract Language` icon to store the configuration.  

     ![contract_language](../../system_configuration/images/contract_lang_add.png)

4. The system creates and stores the new contract language record.  

---

### Step 3: Edit a contract language (optional)

1. In the **Contract Language Selection** section, select the required contract language record.  

2. Click the `Edit Current Contract Language` icon.  

3. Update the required fields such as:

     * Sequence order  
     * Contract language name  
     * Operational terminology details  

4. Click the `Save Changes to Current Contract Language` icon to apply the updates.  

5. The system updates the selected contract language record.  

---

### Step 4: Delete a contract language (optional)

1. In the **Contract Language Selection** section, select the required contract language record.  

2. Click the `Delete Current Contract Language Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected contract language record.  

    !!!note "Note"
        Before deleting a contract language record, ensure that it is not referenced within active contract templates, customer agreements, or downstream contract-generation workflows.

---

## Contract language screen elements

The **Contract Language** screen includes toolbar icons used to manage contract language records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![Add Record](../../getting_started/images/icons/add_record_icon.png) | Add a Contract Language Record | Creates a new contract language record within the application. |
| ![Edit Record](../../getting_started/images/icons/edit_record_icon.png) | Edit Current Contract Language | Opens the selected contract language record for modification. |
| ![Save](../../getting_started/images/icons/save_icon.png) | Save Changes to Current Contract Language | Saves newly created or modified contract language records. |
| ![Cancel](../../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to Current Contract Language Record | Discards unsaved changes associated with the current contract language record. |
| ![Delete](../../getting_started/images/icons/delete_icon.png) | Delete Current Contract Language Record | Permanently removes the selected contract language record from the application. |

These toolbar actions are available directly within the **Contract Language** screen.

---

## Key points

* Contract language records help standardize legal and commercial wording across customer agreements.  
* Reusable language records reduce manual editing during contract-generation workflows.  
* Sequence order controls the display or processing priority of contract language entries.  
* Review contract language records regularly to maintain consistency with organizational standards.  
* Avoid deleting language records currently associated with active contract templates or agreements.  
* Centralized contract language management improves operational consistency and document quality.  

---

## Summary

The **Contract Language** screen is used to create, manage, and maintain reusable contract language records within **nGenue**.

By maintaining centralized contract language definitions, organizations can improve consistency across customer agreements, streamline contract-generation workflows, reduce manual document maintenance, and support standardized legal and commercial terminology throughout operational contracting processes.

---