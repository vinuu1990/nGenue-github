# Configure addresses for end users and facilities

Address configuration is used to maintain accurate contact and location details for end users and their associated facilities. These details are required to support billing, regulatory compliance, and communication processes such as invoice delivery, service notifications, and operational alerts.

The address configuration functionality supports both legacy and centralized contact management approaches based on system configuration.

---

## Business benefits

- Ensures accurate billing and delivery of invoices to the correct address.  
- Supports regulatory and compliance requirements through maintained address records.  
- Enables consistent communication for operational and critical notifications.  
- Reduces duplication of contact data through centralized management (new contact).  
- Improves data accuracy across end users and facilities.  

---

## Prerequisites

Before configuring addresses, ensure that:

- You have permission to add or modify records in the relevant address or contact screens.  
- The **Contact functionality** is configured in the **Global Settings** screen.  
- Required end user and facility records are already created.  

    !!! note "Note"
        The configuration path depends on the contact type selected in **Global Settings**:<br>
             1. **Old contact** – End user-level addresses are managed using the **End User Address** screen.  
             2. **New contact** – End user-level addresses are managed using the **Retail Contact** screen.  

---


## Procedure to configure address using old contact

### Step 1: Access the End User Address screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *end user configuration* in the search bar.
4. Double-click `End User Configuration` from the search results to open the screen.

     ![create_end_user_1](../images/create_end_user_1.png)

5. Click the **End User Level Address** icon to open the **End User Address** screen.  

     ![end_user_level_addresses](./images/end_user_level_addresses_icon.png)

---

### Step 2: Enter address details

1. Enter the required details in the **Address Configuration** section.

      | Field | Description |
      |------|-------------|
      | Contact | Enter the primary contact person’s name used for communication and correspondence. |
      | Title | Enter the job title or designation of the contact. |
      | Address | Enter the street address or location. |
      | City | Enter the city of the contact. |
      | State | Select the state or province where the contact resides. |
      | Zip Code | Enter the postal or zip code. |
      | Voice | Enter the primary phone number for voice communication. |
      | Ext | Enter the phone extension, if applicable. |
      | Fax | Enter the fax number, if applicable. |
      | Ext (Fax) | Enter the fax extension, if applicable. |
      | E-mail | Enter the email address of the contact. |
      | Home | Enter the home phone number (optional). |
      | Mobile | Enter the mobile phone number for direct contact. |
      | Copy Address From | Select **End user** or **Facility**, then choose the respective address from the dropdown and click **Copy** to reflect that address in the current record. |
      | Copy Address To | To copy the address to all facilities, select **All facilities**. To copy to specific facilities, select **Selected Facilities**, then choose the specific facility in the **Facility (Required)** field (enabled when **Selected Facilities** is chosen). |
      | This Address Applies To | Select the applicable options: <br> • **Sales Contact**: Marks this address as the primary sales contact for the end user. <br> • **Collections**: Uses this address for payment collection. <br> • **Critical Day Contact**: Uses this address for urgent notifications, such as service changes or critical updates. <br> • **Billing**: Reflects this address in billing documents and invoices (this checkbox is auto-selected and disabled when applicable). <br> • **Duplicate Billing**: Uses the same address as the billing address. A small box next to the checkbox shows the number of duplicate billing addresses assigned. <br> • **Price Confirmation**: Uses this address for price confirmation communications. |
      | Delivery Methods | Select one or more of the following: <br> • **Postal Service**: For physical mail. <br> • **Email**: For digital communication. <br> • **Fax**: For document transmission. |
      | Web Username | Auto-populated based on **Company Name (from Global Settings screen)** and **End User ID**. |
      | Password | Auto-populated based on **End User Contact** (if present) and **End User Address ID**. |
      | Managed Accounts | Displays the number of accounts managed under this contact. |

2. Click **Save** to store the address details.  

    ![old_contact](./images/old_address.png)

---

## Procedure to configure address using new contact

### Step 1: Create contact

1. Access the **End user** screen.  
2. Select **LDC**, click **Load End Users (Active Only)**, then click the **End User Level Addresses** icon.  

    ![end_user_level_addresses](./images/end_user_level_addresses_icon.png)

3. The **Retail Contact** screen is displayed. Click **Add New Contact**.  

4. Enter the contact details:

      | Field | Description |
      |------|-------------|
      | First Name | Enter the contact’s first name. |
      | Middle Name | Enter the contact’s middle name, if any. |
      | Last Name | Enter the contact’s last name. |
      | Title | Enter the professional title or designation. |
      | E-mail | Enter a valid email address. |
      | Phone Voice | Enter the primary phone number. |
      | Phone Cell | Enter the mobile number. |
      | Phone Fax | Enter the fax number, if available. |
      | Address | Enter the full street address. |
      | City | Enter the city. |
      | State | Select the state from the dropdown. |
      | ZIP | Enter the postal code. |

5. Click **Save** to store the new contact information.  

    ![retail_contact](./images/retail_contact_screen.png)

---

### Step 2: Assign contact to end user or facility

1. Click the **Edit** icon next to the contact.  
2. In the **Assign This Contact as Follows** section, select **End User** or **Facility**, and choose the appropriate option from the dropdown.  
3. The **Retail Purpose Codes** will auto-populate.  
4. Click **Save** to apply the assignment.  

    ![assign_contact](./images/assign_this_contact.png)

---

## Key points

1. Address configuration supports both old and new contact models.  
2. The **This Address Applies To** field determines how the address is used across system processes.  
3. Delivery methods control how communication is sent to the contact.  
4. Copy address functionality reduces manual data entry and ensures consistency.  
5. Centralized contact management supports reuse across end users and facilities.  
6. Accurate address configuration is required for billing, compliance, and communication processes.  

---

## Summary

Address configuration is used to maintain accurate contact and location details for end users and facilities. It supports both legacy and centralized approaches, ensuring flexibility based on system configuration.

This process ensures that billing, communication, and operational workflows use consistent and correct address information.

---
