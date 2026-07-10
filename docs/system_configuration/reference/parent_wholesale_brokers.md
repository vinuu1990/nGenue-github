# Configure parent wholesale brokers

Parent wholesale brokers are used to organize and manage multiple wholesale brokers under a centralized broker hierarchy within **nGenue**. These parent entities support broker-fee management, settlement routing, consolidated reporting, commission processing, and operational oversight across wholesale and financial trading workflows.

The **Parent Wholesale Brokers** screen in **nGenue** is used to create, manage, update, and maintain parent broker records and associated wholesale-broker relationships. Parent broker configurations help ensure consistent accounting, settlement processing, payment routing, and communication management across broker-related workflows.

Proper parent-broker configuration helps organizations improve broker management, maintain centralized settlement structures, support accurate financial posting, and streamline operational broker administration.

---

## Business benefits

* Supports centralized broker and settlement management.  
* Improves broker-fee allocation and financial tracking.  
* Enables structured broker hierarchy management.  
* Supports consolidated broker reporting and communication workflows.  
* Improves operational visibility across wholesale-broker relationships.  
* Supports accurate payment routing and accounting integration.  

---

## Prerequisites

Before configuring parent wholesale brokers, ensure that:

* You have permission to add or modify records in the **Parent Wholesale Brokers** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* GL accounts are configured in the [Chart Of Accounts](../../system_configuration/configure_chart_of_accounts.md) screen.  
* Broker-fee handling is enabled within wholesale or financial deal workflows.  
* Organizational broker-management and settlement requirements are reviewed before configuration.  

---

## Procedure to configure parent wholesale brokers

### Step 1: Access the Parent Wholesale Brokers screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Parent Wholesale Brokers* in the search bar.  
3. Select `Parent Wholesale Brokers` from the results.  

     ![parent_wholesale_brokers](../../system_configuration/images/parent_wholesale_brokers_nav.png)

4. The **Parent Wholesale Brokers** screen opens.  

5. Review the available sections on the screen:

     * **Parent Broker List**: Displays configured parent wholesale broker records available within the application. This section is used to search, review, and select parent brokers for modification or review.  

     * **Parent Broker Details**: Displays detailed configuration information associated with the selected parent broker and is used to create, update, or manage parent wholesale broker records.  

6. Review the available tabs within the **Parent Broker Details** section:

     * **General Info**: Used to configure parent broker profile information, operational details, and organizational contact information.  

     * **Brokers**: Displays wholesale brokers associated with the selected parent broker and allows broker-association management through the Wholesale Brokers workflow.  

         ![parent_wholesale_brokers](../../system_configuration/images/parent_wholesale_brokers_screen.png)

---

### Step 2: Add a parent wholesale broker

1. In the **Parent Broker Details** section, click the `Add a Parent Broker Record` icon.  

2. In the **General Info** tab, complete the following fields:

    | Field | Description |
    |------|-------------|
    | Parent Broker ID | Displays the system-generated unique identifier associated with the parent wholesale broker record. |
    | Code | Enter the short internal reference code associated with the parent broker. |
    | Name | Enter the legal or operational name associated with the parent wholesale broker organization. |
    | Address | Enter the primary street address associated with the parent broker organization. |
    | City | Enter the city associated with the parent broker address. |
    | State | Enter the state or regional designation associated with the parent broker address. |
    | Zip | Enter the postal or ZIP code associated with the parent broker address for settlement and communication workflows. |

     ![parent_wholesale_brokers](../../system_configuration/images/parent_wholesale_brokers_tab1.png)

3. Open the **Brokers** tab and review the associated wholesale-broker details.

4. Configure the following broker-related fields:

    | Field | Description |
    |------|-------------|
    | ID | Displays the identifier associated with the wholesale broker linked to the selected parent broker. |
    | Business Name | Displays the legal or operational business name associated with the wholesale broker. |
    | Contact Name | Enter the primary contact responsible for broker communication and settlement coordination. |
    | Bank | Enter the financial institution associated with broker settlement processing. |
    | ABA | Enter the ABA routing number used for electronic settlement and payment processing. |
    | Account | Enter the bank account number associated with broker settlement payments. |
    | GL Account Default AP | Select the default Accounts Payable General Ledger account used for broker-fee payment transactions. |
    | GL Account Default AR | Select the default Accounts Receivable General Ledger account used for broker receivable transactions. |
    | GL Account Default EXP | Select the default expense General Ledger account used to record broker-fee expenses. |
    | EFT Account ID | Enter the Electronic Funds Transfer (EFT) profile identifier associated with payment processing workflows. |
    | Terms Type | Select the payment-term type associated with broker settlement processing. |
    | Term Days | Enter the number of days used to calculate payment due dates for settlement workflows. |
    | Settlement Address | Enter the address associated with settlement statements and payment documentation. |
    | Confirmation Address | Enter the address associated with broker-confirmation communication workflows. |
    | Default Settlement Recipient Email | Enter the default email address used for settlement-related communications. |
    | Default Confirmation Recipient Email | Enter the default email address used for broker-confirmation notices and communications. |

     ![parent_wholesale_brokers](../../system_configuration/images/parent_wholesale_brokers_tab2.png)

5. Click the `Save Changes to Current Parent Broker` icon to store the configuration.  

6. The system creates and stores the new parent wholesale broker record.  

---

### Step 3: Edit a parent wholesale broker (optional)

1. In the **Parent Broker List** section, select the required parent broker record.  

2. Click the `Edit Current Parent Broker` icon.  

3. Update the required fields such as:

     * Parent broker information  
     * Broker associations  
     * Settlement details  
     * Banking information  
     * GL-account mappings  
     * Communication and payment settings  

4. Click the `Save Changes to Current Parent Broker` icon to apply the updates.  

5. The system updates the selected parent wholesale broker record.  

---

### Step 4: Delete a parent wholesale broker (optional)

1. In the **Parent Broker List** section, select the required parent broker record.  

2. Click the `Delete Current Parent Broker Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected parent broker record.  

    !!!note "Note"
        Parent wholesale brokers currently associated with active wholesale brokers, settlements, commissions, or deal workflows may not be eligible for deletion.

---

## Parent wholesale brokers screen elements

The **Parent Wholesale Brokers** screen includes toolbar icons used to manage parent broker records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![Add Record](../../getting_started/images/icons/add_record_icon.png) | Add a Parent Broker Record | Creates a new parent wholesale broker record within the application. |
| ![Edit Record](../../getting_started/images/icons/edit_record_icon.png) | Edit Current Parent Broker | Opens the selected parent wholesale broker record for modification. |
| ![Save](../../getting_started/images/icons/save_icon.png) | Save Changes to Current Parent Broker | Saves newly created or modified parent wholesale broker records. |
| ![Cancel](../../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to Current Parent Broker Record | Discards unsaved changes associated with the current parent broker record. |
| ![Delete](../../getting_started/images/icons/delete_icon.png) | Delete Current Parent Broker Record | Permanently removes the selected parent wholesale broker record from the application. |

These toolbar actions are available directly within the **Parent Wholesale Brokers** screen.

---

## Key points

* Parent wholesale brokers help organize multiple wholesale brokers under a centralized operational hierarchy.  
* Broker configurations support settlement processing, commission tracking, and payment routing workflows.  
* GL-account mappings ensure accurate financial posting of broker-related transactions.  
* Banking and EFT information support electronic payment and settlement workflows.  
* Parent brokers improve operational visibility and broker-management consistency.  
* Review broker configurations regularly to maintain accurate settlement and accounting workflows.  
* Avoid deleting parent brokers currently associated with active deals, brokers, or settlement activities.  

---

## Summary

The **Parent Wholesale Brokers** screen is used to create, manage, and maintain centralized wholesale-broker hierarchy structures within **nGenue**.

By configuring parent brokers, broker associations, settlement details, GL-account mappings, and communication settings, organizations can improve broker management, streamline settlement processing, support accurate financial reporting, and maintain operational consistency across wholesale and financial trading workflows.

---