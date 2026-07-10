# Configure miscellaneous contact list

The **Miscellaneous Contact List** screen provides centralized management of external and internal contacts used across operational workflows in **nGenue**. These contacts are not system users, but represent individuals such as LDC representatives, brokers, consultants, billing contacts, and document recipients who participate in communication and operational processes.

The **Miscellaneous Contact List** screen allows users to create, review, update, and maintain reusable contact records and contact roles used in billing distribution, customer service, contract notifications, exception handling, and regulatory communication workflows.

---

## Prerequisites

Before you configure miscellaneous contact list records, ensure that:

- You have permission to add or modify records in the **Miscellaneous Contact List** screen.
- Required security configurations, including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.
- Required operational and communication workflows are configured in the system.
- Required contact types and document distribution settings are available.

---

## Procedure to configure contact list

### Step 1: Access the Miscellaneous Contact List screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Miscellaneous Contact List* in the search bar.
4. Select `Miscellaneous Contact List` from the results.

     ![misc_contacts_list](../user_tools/images/misc_contact_nav1.png)

5. The **Miscellaneous Contact List** screen opens.
6. The screen contains two sections:

     - **Contact List**: Displays retrieved miscellaneous contact records.
     - **View Contact Info**: Displays detailed contact information and role assignments.

          ![misc_contacts_list](../user_tools/images/misc_contact_scrn.png)

---

### Step 2: Load contact records

1. In the **Contact List** section, enter the required filter criteria.
2. Select the required value in `Filter by Contact type`.
3. Enter the required value in `Search String`.
4. Click `Load Contacts` to retrieve matching contact records.

     ![misc_contacts_list](../user_tools/images/misc_contact_list.png)

5. Contact records matching the selected criteria are displayed successfully.



---

### Step 3: Review contact management actions

1. In the **View Contact Info** section, review the available contact management actions.

     | Icon | Action | Description |
     |---- |--------|-------------|
     | ![Add Record](../getting_started/images/icons/add_record_icon.png) | Add a contact record | Opens a new form to create a contact record. |
     | ![Edit Record](../getting_started/images/icons/edit_record_icon.png) | Edit current contact | Opens the selected contact record for modification. |
     | ![Save](../getting_started/images/icons/save_icon.png) | Save contact changes | Saves updates made to the current contact record. |
     | ![Cancel](../getting_started/images/icons/edit_current_icon.png) | Cancel changes | Discards unsaved changes made to the contact record. |
     | ![Delete](../getting_started/images/icons/delete_icon.png) | Delete contact record | Removes the selected contact record from the system. |

---

### Step 4: Add a contact record

1. Click `Add a Record` to create a new contact record.

2. In the **General** tab, enter the required contact details.

    | Field   | Description     |
    | ------ | --------- |
    | Type  | Select the contact category used to define how the contact is used in workflows.   |
    | First Name        | Enter the first name associated with the contact.                                                     |
    | Middle Name           | Enter the middle name or middle initial associated with the contact.  |
    | Last Name             | Enter the last name associated with the contact.   |
    | Title                 | Enter the contact’s job title or functional designation. |
    | E-Mail                | Enter the primary email address used for notifications and document distribution. |
    | Phone Voice           | Enter the primary voice contact number.  |
    | Phone Cell            | Enter the mobile phone number associated with the contact. |
    | Phone Fax             | Enter the fax number associated with the contact.   |
    | Contact Type          | Select how the contact is functionally used within the system.  |
    | Address               | Enter the mailing address associated with the contact. |
    | Document Distribution | Select the preferred document delivery method, such as **Send Docs by Email** or **Send Docs by PO**. |

3. Click `Save Changes to the Current` to save the contact record.

4. The contact record is saved successfully.

---

### Step 5: Review additional contact information tabs

The **View Contact Info** section contains additional tabs that help users maintain supporting contact information and workflow role assignments.

#### 1. General tab

Use the **General** tab to maintain primary contact details and communication preferences for the selected contact record.

#### 2. Notes tab

Use the **Notes** tab to maintain supplemental information related to the contact record.

This tab allows users to store operational comments, communication details, special handling instructions, or additional reference information associated with the contact.

#### 3. Contact Roles tab

Use the **Contact Roles** tab to assign operational or workflow-related roles to the selected contact.

Contact roles determine how the contact participates in business processes, notifications, settlement activities, customer service workflows, or document distribution processes.

Assigned roles help ensure that workflows route communications and operational activities to the correct contact records.

---

## Key points

- Miscellaneous contacts support operational and communication workflows.
- Contact roles define how contacts participate in workflows.
- Contact records can be reused across multiple operational processes.
- Accurate contact information supports billing distribution and notification workflows.
- Centralized contact management helps reduce duplicate contact data.

---

## Summary

The **Miscellaneous Contact List** screen enables users to create and manage reusable contact records within **nGenue**.

By maintaining centralized contact information and assigned workflow roles, users can support operational communication, document distribution, customer service, and workflow coordination activities.

---