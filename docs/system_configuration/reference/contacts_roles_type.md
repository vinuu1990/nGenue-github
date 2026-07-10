# Configure contact role types

Contact role types are used to define the responsibilities, classifications, and communication purposes associated with contacts within **nGenue**. These role types help organizations categorize contacts based on operational functions such as billing, scheduling, operations, customer support, legal communication, or primary account management.

The **Contact Role Types** screen in **nGenue** is used to create, manage, update, and maintain standardized contact-role definitions that can be assigned throughout operational workflows and customer-management processes.

Maintaining structured contact role types helps improve communication routing, operational organization, workflow clarity, and contact-management consistency across the application.

---

## Business benefits

* Standardizes contact classifications across operational workflows.  
* Improves communication routing and operational coordination.  
* Supports structured contact-management processes.  
* Helps organize billing, operational, and customer-support contacts.  
* Improves consistency across customer and account-management workflows.  
* Supports operational visibility and contact traceability.  

---

## Prerequisites

Before configuring contact role types, ensure that:

* You have permission to add or modify records in the **Contact Role Types** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed. 
* Organizational communication and contact-management requirements are reviewed before configuration.  
* Standardized operational contact classifications are established before creating contact role types.  

---

## Procedure to configure contact role types

### Step 1: Access the Contact Role Types screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Contact Role Types* in the search bar.  
3. Select `Contact Role Types` from the results.  

     ![Contacts_roles_type](../images/contacts_roles_type_1.png)

4. The **Contact Role Types** screen opens.  

5. Review the available sections on the screen:

     * **Roles Selection**: Displays configured contact-role records available within the application. This section is used to search, review, and select contact role types for modification or review.  

     * **Roles Detail**: Displays detailed configuration information associated with the selected contact role type and is used to create, update, or manage contact-role records.  

         ![Contacts_roles_type](../images/contacts_roles_type_3.png)

---

### Step 2: Add a contact role type

1. In the **Roles Detail** section, click the `Add a Contact Role Types Record` icon.  

     ![Contacts_roles_type](../images/contacts_roles_type_4.png)

2. Complete the following fields:

     * **ID**: Displays the system-generated internal identifier associated with the contact role type record.  

     * **Contact Role Name**: Enter the descriptive name associated with the contact role type, such as *Billing Contact*, *Operations Contact*, *Primary Account Representative*, or *Customer Support Contact*.  

     * **Description**: Enter a detailed description explaining the purpose, responsibility, or operational function associated with the contact role type.  

3. Click the `Save Changes to Current Contact Role Type` icon to store the configuration.  

     ![Contacts_roles_type](../images/contacts_roles_type_2.png)

4. The system creates and stores the new contact-role type record.  

---

### Step 3: Edit a contact role type (optional)

1. In the **Roles Selection** section, select the required contact-role type record.  

2. Click the `Edit Current Contact Role Types` icon.  

3. Update the required fields such as:

     * Contact-role name  
     * Operational description  
     * Communication responsibility details  

4. Click the `Save Changes to Current Contact Role Type` icon to apply the updates.  

5. The system updates the selected contact-role type record.  

---

### Step 4: Delete a contact role type (optional)

1. In the **Roles Selection** section, select the required contact-role type record.  

2. Click the `Delete Current Contact Role Types Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected contact-role type record.  

    !!!note "Note"
        Contact role types currently associated with active contacts, customer accounts, or operational workflows may not be eligible for deletion.

---

## Contact role types screen elements

The **Contact Role Types** screen includes toolbar icons used to manage contact-role type records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![alt text](../images/icons/add_record_icon.png) | Add a Contact Role Types Record | Creates a new contact-role type record within the application. |
| ![alt text](../images/icons/edit_record_icon.png) | Edit Current Contact Role Types | Opens the selected contact-role type record for modification. |
| ![alt text](../images/icons/save_icon.png) | Save Changes to Current Contact Role Types | Saves newly created or modified contact-role type records. |
| ![alt text](../images/icons/edit_current_icon.png) | Cancel Changes to Contact Role Types Record | Discards unsaved changes associated with the current contact-role type record. |
| ![alt text](../images/icons/delete_icon.png) | Delete Current Contact Role Types Record | Permanently removes the selected contact-role type record from the application. |

---

## Key points

* Contact role types help categorize contacts based on operational responsibilities.  
* Standardized role definitions improve communication routing and workflow clarity.  
* Contact role types can be used across billing, operations, support, and account-management workflows.  
* Descriptive role names help improve operational visibility and contact organization.  
* Review contact-role types regularly to maintain consistency across operational processes.  
* Avoid deleting contact-role types currently associated with active customer or workflow records.  

---

## Summary

The **Contact Role Types** screen is used to create, manage, and maintain standardized contact-role definitions within **nGenue**.

By configuring contact role types, organizations can improve communication management, maintain consistent contact classification, support operational coordination, and ensure structured contact-management workflows across customer, billing, operational, and support activities.

---