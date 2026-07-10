# Configure wholesale brokers

Wholesale brokers are third-party entities that facilitate wholesale gas transactions, financial trades, and brokered deal activities within **nGenue**. These brokers support transaction execution, broker-fee calculation, settlement routing, financial posting, and communication workflows associated with wholesale and financial operations.

The **Wholesale Brokers** screen in **nGenue** is used to create, manage, update, and maintain wholesale-broker records associated with settlement processing, fee calculations, payment routing, contact management, and operational reporting workflows.

Proper wholesale-broker configuration helps organizations maintain accurate broker-fee processing, streamline settlement workflows, support financial posting accuracy, and improve operational traceability across wholesale and financial transactions.

---

## Business benefits

* Supports structured wholesale-broker and transaction management.  
* Improves broker-fee calculation and settlement accuracy.  
* Supports automated financial posting and accounting workflows.  
* Enables consistent settlement and confirmation communication routing.  
* Improves operational visibility across wholesale trading workflows.  
* Supports auditable and centralized broker-management processes.  

---

## Prerequisites

Before configuring wholesale brokers, ensure that:

* You have permission to add or modify records in the **Wholesale Brokers** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* GL accounts are configured in the [Chart Of Accounts](../../system_configuration/configure_chart_of_accounts.md) screen.
* Broker-fee handling is enabled within wholesale or financial deal workflows.  
* Organizational settlement and broker-management requirements are reviewed before configuration.  

---

## Procedure to configure wholesale brokers

### Step 1: Access the Wholesale Brokers screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Wholesale Brokers* in the search bar.  
3. Select `Wholesale Brokers` from the results.  

     ![wholesale_brokers](../../system_configuration/images/wholesale_brokers_nav.png)

4. The **Wholesale Brokers** screen opens.  

5. Review the available sections on the screen:

     * **Wholesale Broker Selection**: Displays configured wholesale-broker records available within the application. This section is used to search, review, and select wholesale brokers for modification or review.  

     * **Wholesale Broker Details**: Displays detailed configuration information associated with the selected wholesale broker and is used to create, update, or manage wholesale-broker records.  

6. Review the available tabs within the **Wholesale Broker Details** section:

     * **General Info**: Used to configure broker profile information, settlement details, accounting mappings, and communication settings.  

     * **Default Fees/Rates**: Used to configure default broker-fee structures and rate-processing information associated with the selected broker.  

     * **Contacts**: Used to configure contact information and associated contact roles for the selected broker.  

         ![wholesale_brokers](../../system_configuration/images/wholesale_brokers_screen.png)

---

### Step 2: Add a wholesale broker

1. In the **Wholesale Broker Details** section, click the `Add a Wholesale Broker Record` icon.  

2. In the **General Info** tab, complete the following fields:

    | Field | Description |
    |------|-------------|
    | Broker ID | Displays the unique identifier associated with the wholesale broker record. |
    | Business Name | Enter the legal or operational business name associated with the wholesale broker. |
    | Settlement Bank | Enter the bank associated with settlement-processing workflows for the broker. |
    | Settlement ABA | Enter the ABA routing number associated with electronic settlement payments. |
    | Settlement Account | Enter the bank account number used for broker settlement processing. |
    | Frank DODD USI Namespace | Enter the namespace identifier associated with regulatory reporting and trade-tracking workflows. |
    | Contact Name | Enter the primary operational or settlement contact associated with the wholesale broker. |
    | GL Default A/R Account | Select the default General Ledger Accounts Receivable account associated with broker-related receivable transactions. |
    | GL Default A/P Account | Select the default General Ledger Accounts Payable account associated with broker-fee payable transactions. |
    | GL Default Expense Account | Select the default General Ledger expense account used to record broker-fee expenses. |
    | Default Settlement Address | Enter the address used for settlement statements and settlement-processing communication workflows. |
    | Default Confirmation Address | Enter the address used for broker-confirmation communication workflows. |
    | Default Settlement Recipient Email | Enter the default email address used for settlement-related communication and notifications. |
    | Default Confirmation Recipient Email | Enter the default email address used for broker-confirmation notices and communication workflows. |
    | Parent Broker | Select the parent broker associated with the selected wholesale broker. |
    | Clearing Broker | Select the clearing broker associated with settlement and financial clearing workflows. |
    | Execution Broker | Select the execution broker responsible for transaction execution workflows. |

3. Open the **Default Fees/Rates** tab and configure the following fields:

    | Field | Description |
    |------|-------------|
    | Instrument | Select the financial or operational instrument associated with the broker-fee configuration. |
    | Broker | Displays the broker associated with the configured default fee or rate structure. |
    | Counterparty | Select the counterparty associated with the broker-fee processing workflow. |
    | Start Date | Select the effective start date associated with the fee or rate configuration. |
    | End Date | Select the expiration date associated with the fee or rate configuration. |
    | Use Aggreg | Select this option to enable aggregated fee-processing calculations during settlement workflows. |
    | Flat Fee | Enter the flat broker fee applied during transaction processing workflows. |
    | Rate Per Unit | Enter the broker fee calculated per operational or financial unit associated with the transaction. |
    | Adder Type | Select the adder calculation type associated with the fee-processing workflow. |
    | EFT Acc | Select the Electronic Funds Transfer account associated with broker-payment workflows. |
    | Tiered | Select this option to enable tier-based broker-fee calculations. |
    | Tier 1 High | Enter the upper threshold associated with the first broker-fee tier calculation range. |
    | Settlement Address | Enter the settlement-processing address associated with the fee configuration. |
    | Confirmation Address | Enter the confirmation communication address associated with the fee configuration. |
    | Default Settlement Recipient Email | Enter the email address used for settlement communication associated with the fee configuration. |
    | Default Confirmation Recipient Email | Enter the email address used for broker-confirmation communication associated with the fee configuration. |

4. Open the **Contacts** tab and configure the following fields:

    | Field | Description |
    |------|-------------|
    | Full Name | Enter the full name associated with the broker contact record. |
    | Voice Phone | Enter the primary business telephone number associated with the contact. |
    | Cell Phone | Enter the mobile contact number associated with the broker contact. |
    | Fax Phone | Enter the fax number associated with the broker contact. |
    | E-Mail | Enter the email address associated with the broker contact. |
    | Contact ID | Displays the unique identifier associated with the contact record. |
    | Owner ID | Displays the identifier associated with the owner or managing entity linked to the contact record. |

    ![wholesale_brokers](../../system_configuration/images/wholesale_brokers_save.png)

5. Click the `Save Changes to Current Broker` icon to store the configuration.

6. The system creates and stores the new wholesale-broker record.  

---

### Step 3: Edit a wholesale broker (optional)

1. In the **Wholesale Broker Selection** section, select the required broker record.  

2. Click the `Edit Current Broker` icon.  

3. Update the required fields such as:

     * Settlement and banking information  
     * Broker-fee configurations  
     * GL-account mappings  
     * Contact information  
     * Broker relationships  
     * Settlement and communication settings  

4. Click the `Save Changes to Current Broker` icon to apply the updates.  

5. The system updates the selected wholesale-broker record.  

---

### Step 4: Delete a wholesale broker (optional)

1. In the **Wholesale Broker Selection** section, select the required broker record.  

2. Click the `Delete Current Broker Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected broker record.  

    !!!note "Note"
        Wholesale brokers currently associated with active settlements, broker-fee workflows, trades, or financial transactions may not be eligible for deletion.

---

## Wholesale brokers screen elements

The **Wholesale Brokers** screen includes toolbar icons used to manage wholesale-broker records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![Add Record](../../getting_started/images/icons/add_record_icon.png) | Add a Wholesale Broker Record | Creates a new wholesale-broker record within the application. |
| ![Edit Record](../../getting_started/images/icons/edit_record_icon.png) | Edit Current Broker | Opens the selected wholesale-broker record for modification. |
| ![Save](../../getting_started/images/icons/save_icon.png) | Save Changes to Current Broker | Saves newly created or modified wholesale-broker records. |
| ![Cancel](../../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to Current Broker Record | Discards unsaved changes associated with the current broker record. |
| ![Delete](../../getting_started/images/icons/delete_icon.png) | Delete Current Broker Record | Permanently removes the selected wholesale-broker record from the application. |

These toolbar actions are available directly within the **Wholesale Brokers** screen.

---

## Key points

* Wholesale brokers support transaction execution, settlement processing, and broker-fee workflows.  
* GL-account mappings ensure accurate broker-related accounting and financial posting.  
* Default fee and rate configurations support automated broker-fee calculations.  
* Settlement and confirmation settings help streamline operational communication workflows.  
* Broker contacts improve operational coordination and settlement management.  
* Review broker configurations regularly to maintain financial and operational accuracy.  
* Avoid deleting broker records currently associated with active settlements or operational workflows.  

---

## Summary

The **Wholesale Brokers** screen is used to create, manage, and maintain broker-related operational and financial configurations within **nGenue**.

By configuring settlement information, fee structures, GL mappings, broker relationships, and contact-management details, organizations can streamline broker-fee processing, support accurate settlement workflows, improve financial traceability, and maintain consistent wholesale trading operations across the application.

---