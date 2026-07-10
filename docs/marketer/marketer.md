# Add marketer record

A marketer represents a natural gas supplier or entity responsible for managing customer accounts, pricing structures, and contracts with Local Distribution Companies (LDCs). Marketers act as intermediaries between customers and LDCs. They define pricing terms, assign customers to LDCs, and support billing, scheduling, and communication workflows.

The **Marketer** screen to create and manage marketer records, assign marketers to LDCs, and configure pricing and communication settings used throughout operational and billing workflows.

---

## Prerequisites

Before you add marketer records, ensure that:

- You have permission to add or modify records in the **Marketer** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including [user type](../system_configuration/security_group/user_types.md), [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), [security assign user](../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- [LDC](../ldcs/ldcs_configure.md) records are configured.
- Required marketer contact and operational information is available.

---

## Procedure to configure marketer

### Step 1: Access the Marketer screen

1. Log in to **nGenue**.
2. Click `Quick Access` in the upper-right corner of the application.

    ![marketer_screen](../getting_started/images/icons/new_ui/quick_access.png)

3. Enter _Marketer_ in the search field.
4. Select `Marketer` from the results.
        
    ![marketer_screen](../getting_started/images/icons/new_ui/search.png)

5. The **Marketer Details** screen opens.

6. The screen contains two sections:
	- **Marketers**: Displays all existing marketer records configured in the system.
	- **Marketer Details**: Enables the add, modify, or delete marketer records. This section is divided into two functional tabs that manage marketer-specific configurations and their associations with LDC.

        ![marketer_screen](../getting_started/images/icons/new_ui/marketer_details.png)


---

### Step 2: Create a marketer record

1. In the **Marketers** section, click the `Add a Marketer Record` icon.

    ![marketer](../getting_started/images/icons/new_ui/add_new_marketer.png)

3. Complete the required fields available in the **Marketer** tab as listed in the table below:

    | Field              | Description                                                                                     |
    | ------------------ | ----------------------------------------------------------------------------------------------- |
    | Name               | Enter the full marketer name.                                                                |
    | Abbreviation       | Enter the short name used throughout the application.               |
    | URL                | Enter the marketer website address.                                                                |
    | Phone Customer     | Enter the customer service phone number.                                |
    | Phone Scheduling   | Enter the scheduling contact phone number. |
    | Critical Day Email | Enter the email address that receives critical day notifications.                  |
    | Critical Day Text  | Enter the phone number that receives critical day text notifications.             |
    | Address            | Enter the marketer mailing or physical address.                                    |

    ![marketer_fields](../getting_started/images/icons/new_ui/add_marketer_details.png)

    !!!note
        The system automatically generates the marketer ID when you save the record.

4. Click `Save` to create the marketer record.
5. Click `Cancel` to discard your changes.

    ![save_changes_to_current_marketer](../getting_started/images/icons/new_ui/save_marketer_details.png)




---

### Step 3: Assign marketer to an LDC

1. Select the **Authorized LDCs** tab.
2. Click the `Add New Marketer LDC (+)` icon.

    ![authorized_ldc](../getting_started/images/icons/new_ui/add_authorized_ldc.png)

3. The **Marketer LDC Configuration** screen opens.

4. The screen contains the following tabs:

    - **General**: This tab allows the assignment of a marketer to a specific Local Distribution Company (LDC). Establishing this association ensures that all subsequent configurations, transactions, and reporting activities are accurately aligned with the selected LDC.
    - **Price Codes and Rates**: This tab defines the pricing structures, rate schedules, and billing parameters applicable to the assigned LDC.

5. In the **General** tab, complete the required fields listed in the table below:

    | Field     | Description                          |
    | ------------------------------- | -------------------------------------------------------------------- |
    | LDC                             | Select the Local Distribution Company associated with the marketer.   |
    | Marketer                        | Select the marketer associated with the LDC.  |
    | Marketer Status                 | Select the marketer status for the LDC.     |
    | Start Date                      | Select the date when the marketer status becomes effective.      |
    | End Date                        | Select the date when the marketer status expires.    |
    | Phone Customer                  | Enter the customer service phone number for the selected LDC.  |
    | Phone Scheduling                | Enter the scheduling contact phone number. |
    | Critical Day Email Recipient(s) | Enter one or more email addresses that receive critical day notifications. |
    | Critical Day Text Recipients    | Enter one or more phone numbers that receive critical day text notifications. |
    | FTP Root Folder                 | Enter the primary FTP folder used for file exchanges.  |
    | FTP Archive Folder              | Enter the FTP archive folder used to store exchanged files. |
    | Comments                        | Enter additional notes or configuration details. |


    ![ldc_accepts](../getting_started/images/icons/new_ui/general.png)

6. Click `Save` to apply the marketer-LDC configuration.

    !!!note
        The system automatically generates the marketer-LDC relationship ID when you save the record.

---

### Step 4: Configure price codes and rates

1. Go to the **Price Codes and Rates** tab.

2. In the **Price Code Grid**:
     1. Click the `Add a New Price Code` icon.
        
         ![](../getting_started/images/icons/new_ui/add_price_codes.png)

    2. Enter the required price code details.
    3. Select the appropriate start and end dates.
    4. Click the `Save` icon.

        ![](../getting_started/images/icons/new_ui/save_price_code.png)

3. In the **Rates Grid**:
    1. Click the `Add a New Contract Period` icon.
    2. Enter the required rate information.
    3. Select the appropriate start and end dates.
    4. Click the `Save` icon.

4. Click `Save` to finalize the pricing configuration.

---

## Available toolbar actions

The following table describes the toolbar actions available on the **Marketer** screen:

| Icon               | Icon name      | Description     |
| -------------------| --------------------| --------------------------|
| ![Add Record](../getting_started/images/icons/new_ui/add_a_record.png)   | Add a Marketer Record  | Creates a new marketer record. |
| ![Edit Record](../getting_started/images/icons/new_ui/edit_a_record.png) | Edit Current Marketer | Opens the selected marketer record for editing.|
| ![Delete](../getting_started/images/icons/new_ui/delete_a_record.png) | Delete Current Marketer Record | Permanently removes the selected marketer record. |
| ![Save](../getting_started/images/icons/new_ui/save_a_record.png) | Save Changes to Current Marketer  | Saves the modifications made to the current marketer record.|
| ![Cancel](../getting_started/images/icons/new_ui/discard_changes.png) | Cancel Changes to Marketer Record | Discards unsaved changes to the current marketer record. |

---

## Key points

- Marketer records support billing, pricing, scheduling, and communication workflows.
- Authorized LDC configurations define relationships between marketers and Local Distribution Companies.
- Price codes and rates determine billing and pricing behavior associated with marketers.
- FTP configuration fields support automated file exchange activities.
- Critical day notification settings support operational communication workflows.

---

## Summary

The **Marketer** screen enables users to create and manage marketer records within **nGenue**.

By configuring marketer details, assigning marketers to LDCs, and defining pricing structures, users can support operational processing, billing workflows, scheduling activities, and communication management processes.

---
