# Manage retail contacts

A retail contact represents an individual associated with a retail customer, end user, or facility who participates in operational, billing, contractual, or communication workflows. Retail contacts are associated with customer-facing entities such as end users, facilities, pools, rates, and LDCs.

The **Retail Contacts Home Page** screen allows users to review, manage, and maintain retail contact records associated with customers and operational entities. This screen supports customer communication workflows, billing distribution, contract administration, service notifications, and operational correspondence activities.

---

## Prerequisites

Before you manage retail contacts, ensure that:

- You have permission to add or modify records in the **Retail Contacts Home Page** screen.
- Required security configurations, including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.
- [LDC](../ldcs/ldcs_configure.md), [pool](../ldcs/pool_management/configure_pool_management.md), [rate rider](../ldcs/ldcs_rider/configure_ldcs_riders.md), [end user](../getting_started/end_users/create_end_user.md), and facility records are configured.
- Required customer and contact information is available in the system.

---

## Procedure to manage retail contacts

### Step 1: Access the Retail Contacts Home Page screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Retail Contacts Home Page* in the search bar.
4. Select `Retail Contacts Home Page` from the results.

    ![retail_contacts_home](../user_tools/images/retail_contact_home_nav1.png)

5. The **Retail Contacts Home Page** screen opens.
6. The screen contains two sections:

     - **Retail Contacts Query**: Defines filter criteria used to retrieve retail contact records.
     - **Retail Contacts Records**: Displays retrieved retail contact records.

        ![retail_contacts_home](../user_tools/images/retail_contact_home_scrn.png)

---

### Step 2: Load retail contact records

1. In the **Retail Contacts Query** section, enter the required filter criteria.

    | Field   | Description  |
    | ------| --------- |
    | Filter by Contact Purpose Codes | Select the functional purpose code used to filter the contacts. |
    | LDC   | Select the LDC used to filter retail contacts associated with the selected Local Distribution Company.  |
    | Rate/Rider  | Select the applicable rate or rider used to retrieve related contacts.     |
    | Pool   | Select the pool used to filter contacts associated with the selected pool.     |
    | State  | Select the state used to filter contacts associated with end users or facilities in the selected state. |
    | Filter by Customer  | Select the customer used to narrow the results to a specific retail customer.     |
    | End User  | Select the active end user group used to retrieve associated contacts.    |
    | Filter by Facility  | Select the facility used to filter contacts associated with a specific facility.   |
    | Search Contact | Enter a contact name or related text to quickly locate a specific contact.    |

2. Click `Load Retail Contacts` to retrieve matching contact records.
3. Retail contact records matching the selected criteria are displayed in the **Retail Contacts Records** section.

---

### Step 3: Review retail contact records

1. In the **Retail Contacts Records** section, review the displayed retail contact records.

2. Review the available retail contact details.

    | Field       | Description                                                                           |
    | ----------- | ------------------------------------------------------------------------------------- |
    | Contact ID  | Review the unique system-generated identifier associated with the retail contact.     |
    | First Name  | Review the first name associated with the contact.                                    |
    | Middle Name | Review the middle name or middle initial associated with the contact, when available. |
    | Last Name   | Review the last name associated with the contact.                                     |
    | Title       | Review the role or job title associated with the contact.                             |
    | Address     | Review the primary address associated with the contact record.                        |

3. The selected retail contact records are displayed successfully.

---

### Step 4: Manage retail contact records

1. In the **Retail Contacts Records** section, select the required contact record.
2. Perform the required action:

    | Icon | Action  | Description  |
    | ---- | ------- | --------     |
    | ![Add Record](../getting_started/images/icons/add_record_icon.png) | Add a Retail Contact Record  | Click to open the **Retail Contacts** screen and create a new contact record.  |
    | ![Edit Record](../getting_started/images/icons/edit_record_icon.png) | Edit Current Retail Contact  | Click to open and modify the selected retail contact record.                   |
    | ![Delete](../getting_started/images/icons/delete_icon.png) | Delete Retail Contact Record | Click to remove the selected retail contact record from the system.    |

3. To create a new retail contact:
     
     - Click `Add New Contact`.
     - Complete the required contact information in the **Retail Contacts** screen.
     - Click `Save Changes to Current Retail Contact` to save the record.

4. Retail contact records are updated successfully.

---

## Key points

- Retail contacts support customer communication and operational workflows.
- Contact records can be associated with LDCs, pools, facilities, and end users.
- Query filters help isolate contacts by customer, facility, or operational context.
- Accurate contact records support billing distribution and service notifications.
- Maintaining updated retail contact information helps reduce communication errors.

---

## Summary

The **Retail Contacts Home Page** screen enables users to review and manage retail contact records within **nGenue**.

By maintaining accurate contact information and operational associations, users can support customer communication, billing distribution, service coordination, and operational workflow management activities.

---