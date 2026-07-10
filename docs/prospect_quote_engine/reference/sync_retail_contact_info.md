# Sync retail contact information to Prospect Quote Engine

Retail data synchronization helps users reuse existing customer, facility, contact, sales, tax, daily quantity, and credit information during the quote process. Instead of entering the same information again in the **Prospect Quote Engine (PQE)**, users can sync the latest available data from the relevant retail configuration screens.

This functionality helps ensure that quote-related information remains consistent with the existing retail setup. It reduces duplicate data entry, minimizes manual errors, and helps users generate quotes using updated information such as retail contact details, sales representative or consultant details, sales tax exemptions, daily quantity values, and credit status.

In nGenue, the **Sync** action in the PQE pulls configured information from screens such as **Retail Contact**, **End User**, **Facility**, and **Facility DQ Values**. After synchronization, the copied information becomes available in the applicable quote, prospect, facility, DQ values, or credit detail sections.

---

## Business benefits

* Reduces duplicate data entry during quote creation.
* Keeps quote information aligned with existing retail configuration data.
* Helps users reuse retail contact details in the quote process.
* Ensures sales representative or consultant information is reflected correctly in the quote.
* Supports accurate sales channel reference assignment based on synced sales information.
* Helps maintain accurate sales tax exemption details in prospect facility records.
* Allows daily quantity values to be reused during quote preparation.
* Ensures credit status information is available in the quote workflow.
* Improves consistency between retail setup and quote generation.

---

## Prerequisites

Before syncing retail information to the Prospect Quote Engine, ensure that:

* You have permission to add or modify records in the **Prospect Quote Engine (PQE)** screen.
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* The required **LDC** is available in the system.
* The required **End User** is available in the system.
* The required **Facility** is available, if facility-level information must be synced.
* Retail contact information is configured in the **Retail Contact** screen, if contact details must be synced.
* Sales representative or consultant information is configured in the **End User** screen, if sales channel information must be synced.
* Sales tax exemption information is configured in the **Facility** screen, if tax exemption details must be synced.
* Daily quantity values are configured in the **Facility DQ Values** screen, if DQ values must be synced.
* Credit status is configured in the **End User** screen, if credit details must be synced.

---

## Procedure to sync retail contact information to Prospect Quote Engine

### Step 1: Add retail contact details

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter `Retail Contact` in the search bar.
4. Select `Retail Contact` from the search results.
5. The **Retail Contact** screen opens.
6. Select the required `LDC` and `End User` from the dropdown fields.
7. Click the `Add a Retail Contact` icon.
8. Enter the contact details.

    | Field | Description |
    |------|-------------|
    | First Name | Enter the contact's first name. |
    | Middle Name | Enter the contact's middle name, if applicable. |
    | Last Name | Enter the contact's last name. |
    | Title | Enter the contact’s professional title or designation. |
    | E-mail | Enter a valid email address for communication. |
    | Phone Voice | Enter the primary voice contact number. |
    | Phone Cell | Enter the mobile phone number for the contact. |
    | Phone Fax | Enter the fax number, if available. |
    | Address | Enter the full street address of the contact. |
    | City | Enter the city where the contact is located. |
    | State | Select the state from the dropdown list. |
    | ZIP | Enter the 8-digit postal code for the location. |

9. Click `Save` to store the retail contact information.

     ![retail_contact_sync](../images/retail_contract_screen.png)

---

### Step 2: Sync retail contact details to Prospect Quote Engine

1. Click the `Search` icon from the **nGenue** homepage.
2. Enter `Quote Engine` in the search bar.
3. Select `Quote Engine` from the search results.
4. The **Quote Engine** screen opens.
5. Select the same `LDC` and `End User` that were selected in the **Retail Contact** screen.
6. Click the `Sync` icon to refresh and update the details.
7. Verify that the contact information entered in the **Retail Contact** screen appears in the **Quote Engine**.

     ![sync_to_quote_engine_retail](../images/retail_contract_sync_to_quote_engine.png)

---

### Step 3: Update primary representative information

1. Navigate to the **End user** screen.
2. Select the required `LDC` and `End User`.
3. Edit the **Primary Rep** information.
4. Click `Save` to apply the changes.

     ![primary_rep](../images/primary_rep_1.png)

---

### Step 4: Sync primary representative information to Prospect Quote Engine

1. Navigate to the **Quote Engine** screen.
2. Select the same `LDC` and `End User` that were selected in the **End User** screen.
3. Click the `Sync` icon to refresh and update the details.
4. Verify that the **Quote Engine** displays the updated **Primary Rep**.
5. Verify that the **Sales Channel Ref** is set to **Direct**.

     ![primary_rep](../images/primary_rep_2.png)

---

### Step 5: Update consultant information (if required)

1. Navigate to the **End user** screen.
2. Select the required `LDC` and `End User`.
3. Edit the **Consultant** information.
4. Click `Save` to apply the changes.

     ![consultant](../images/consultant.png)

---

### Step 6: Sync consultant information to Prospect Quote Engine (if required)

1. Navigate to the **Quote Engine** screen.
2. Select the same `LDC` and `End User` that were selected in the **End User** screen.
3. Click the `Sync` icon to refresh and update the details.
4. Verify that the **Quote Engine** displays the updated **Primary Rep**.
5. Verify that the **Sales Channel Ref** is set to **Consultant**.

    ![consultant](../images/consultant_1.png)

---

### Step 7: Add sales tax exemption details

This feature ensures that any sales tax exemptions added at the facility level are automatically reflected in the quote engine.

1. Go to the **Facility** screen.
2. Select the required facility.
3. Open the `Physical Address and Sales Tax` tab.
4. If the **Sales Tax Exemptions** section is empty, right-click the `Applicable Sales Taxes` section and select `Add Exemption for Selected Tax`.

     ![add_exemption](../images/sales_tax_sync.png)

5. Modify the existing value in the **LDC Exemption** field.
6. Click `Save` to store the changes.

     ![add_exemption_save](../images/sales_tax_sync-1.png)

---

### Step 8: Sync sales tax exemption details to Prospect Quote Engine

1. Go to the **Quote Engine** screen.
2. Select the same `LDC` and `End User` that were selected in the **End User** screen.
3. Select the same `Facility` that was updated in the **Facility** screen.
4. Click the `Sync` icon to refresh and update the details.
5. Verify that the updated sales tax exemption values appear in the **Prospect Facility** screen.

     ![sync_sales_exemption_to_quote](../images/sales_tax_sync_2.png)

---

### Step 9: Add daily quantity values

This option allows syncing of historical or forecasted daily quantity (DQ) values from the **Facility DQ values** screen into the quote engine.

1. Navigate to the **Facility DQ Values** screen.
2. Select the required `LDC` and `End User`.
3. Select the required month and year.
4. Enter the daily quantity value.
5. Click the `Create` icon.
6. Verify that the system adds the daily quantity values.

     ![daily_limit_record](../images/dq_values_sync.png)

---

### Step 10: Sync daily quantity values to Prospect Quote Engine

1. Navigate to the **Quote Engine** screen.
2. Select the same `LDC` and `End User` that were selected in the **Facility DQ Values** screen.
3. Go to the `DQ Values` tab.
4. Click `Sync`.
5. Verify that the DQ values appear in the **DQ Values** tab.

     ![sync_dq_values](../images/dq_values_sync_1.png)

---

### Step 11: Update credit status

This process ensures that credit ratings or statuses assigned to an end user are accurately reflected in the quote engine.

1. Navigate to the **End User** screen.
2. Select the required `LDC` and `End User`.
3. Go to the `Billing Settings` tab.
4. Click `Edit`.
5. Change the `Credit Status` to `Credit Qualified – Manual`.
6. Click `Save`.

     ![credit_status](../images/credit_status_sync.png)

---

### Step 12: Sync credit status to Prospect Quote Engine

1. Navigate to the **Quote Engine** screen.
2. Select the same **LDC** and **End User** that were selected in the **End User** screen.
3. Open the **Credit Details** tab.
4. Click `Sync`.
5. Verify that the credit status appears in the **Credit Details** tab.

     ![credit_status_sync](../images/credit_status_sync_1.png)

---

## Key points

* The **Sync** action in the PQE pulls configured retail information into the quote workflow.
* Retail contact details are maintained in the **Retail Contact** screen and synced to the **Quote Engine**.
* **Primary Rep** information from the **End User** screen sets the **Sales Channel Ref** to **Direct** after sync.
* **Consultant** information from the **End User** screen sets the **Sales Channel Ref** to **Consultant** after sync.
* Sales tax exemption details are maintained in the **Facility** screen and synced to the **Prospect Facility** screen.
* DQ values are maintained in the **Facility DQ Values** screen and synced to the **DQ Values** tab in the **Quote Engine**.
* Credit status is maintained in the **End User** screen and synced to the **Credit Details** tab in the **Quote Engine**.
* Select the same LDC, end user, and facility, where applicable, before syncing data.

---

## Summary

Retail information synchronization allows users to pull existing retail setup data into the **Prospect Quote Engine (PQE)** during the quote process.

By syncing retail contact details, sales representative or consultant information, sales tax exemptions, daily quantity values, and credit status, users can reduce duplicate data entry, maintain consistency between retail and quote records, and ensure that quote generation uses the latest available customer and facility information.

---