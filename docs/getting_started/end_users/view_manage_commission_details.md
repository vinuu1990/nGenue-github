# View and manage commission details

Commission details provide a complete record of calculated commissions, settlement activities, payment status, billing references, and accounting information associated with sales transactions. These records help organizations validate commission calculations, monitor outstanding liabilities, reconcile commission payments, and ensure that commission-related transactions are accurately reflected in financial systems.

The commission review process is an important part of commission management because it provides visibility into calculated amounts, commission recipients, billing references, settlement status, and General Ledger (GL) integration. Reviewing commission details helps identify discrepancies before payments are processed and supports auditing, reporting, and reconciliation activities.

The **View Commission Details** screen allows users to review detailed commission transactions, validate commission calculations, process commission settlements, and monitor commission payment status for sales representatives, brokers, and consultants.

---

## Business benefits

Using the **View Commission Details** screen helps organizations:

- Validate commission calculations before payment processing.
- Monitor commission payment and settlement status.
- Reconcile commission liabilities with billing and invoice data.
- Improve visibility into commission transactions and recipients.
- Support General Ledger reconciliation activities.
- Simplify commission auditing and compliance reviews.
- Maintain detailed historical commission records.

---

## Prerequisites

Before you view and manage commission details, ensure that:

- You have permission to add or modify records in the **View Commission Details** screen.
- Required security configurations, including [user type](../../system_configuration/security_group/user_types.md), [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- [Local Distribution Company (LDC)](../../ldcs/ldcs_configure.md), [pool](../../ldcs/pool_management/configure_pool_management.md), [end user](../../getting_started/end_users/create_end_user.md), sales representative and retail consultant records are configured.
- Relevant [billing](../../data_management/billing_generation/configure_billing_generation.md) and [invoices](../../data_management/invoice_generation/configure_invoice_generation.md) have been generated.
- [Sales commission](../../getting_started/end_users/create_sales_commission.md) configurations and commission rules are configured.
- [Commissions](../end_users/calculate_commissions.md) have been calculated.

---

## Procedure to view and manage commission details

### Step 1: Access the View Commission Details screen

1. Log in to **nGenue**.
2. Click `Quick Access` in the upper-right corner of the application.

     ![quick_access](../../assets/images/icons/new_ui/quick_access.png)

3. Enter _View commission details_ in the search field.
4. Select `View Comm` from the results.

    ![review_commission](../end_users/images/new_ui_enduser/view_commissions_search.png)

5. The **View Commission Details** screen opens.
6. The screen contains the following sections:
    
     * **Commission Query**: Enables you to define filters used to retrieve commission records and settlement information.
     * **Commission Records**: Displays detailed commission and settlement records that match the selected criteria. 

         ![review_commission](../end_users/images/new_ui_enduser/view_commissions_results.png)

7. The **Commission Records** section contains the following tabs:
           
     - **Detailed Commission Records**: Displays line-level commission transaction details.
     - **Commission Settlements**: Displays settlement records generated from processed commissions.

---

### Step 2: Load commission records

1. In the **Commission Query** section, configure the required filters.
2. Complete the fields listed in the table below:

    | Field   | Description    |
    | ------| ---------------- |
    | LDC    | Select the LDC used to filter commission records associated with the selected LDC.  |
    | End User (Active Only)   | Select the end user used to filter commission records for active customers only.  |
    | Retail Consultant Parent | Select the retail consultant parent used to filter commission records associated with consultants under the selected parent. |
    | Pool     | Select the pool used to filter commission records associated with the selected pool.  |
    | Sales Representative | Select the sales representative used to filter commission records associated with the selected representative. |
    | Retail Consultant  | Select the retail consultant used to filter commission records associated with the selected consultant. |
    | Commission Flow Range | Select the start and end month/year used to filter commission records for the specified commission period. |
    | Create Date Range  | Select the start and end dates used to filter commission records based on their creation date.  |
    | Settlement Date  | Select the settlement date used to process commission settlements.   |
    | Process Settlements | Click to process commission settlements for the selected settlement date.  |
    | Show Paid Commissions | Select this option to include commission records that have already been paid. |

     ![load_commission_details](../end_users/images/new_ui_enduser/view_commissions_query.png)

2. Click `Load` to display commission records.
3. Click `Clear` to discard all selected filter criteria and restore the default filter settings.

---

### Step 3: Review detailed commission records 

1. Select the `Detailed Commission Records` tab.
2. Review the available commission information.
3. The tab displays information such as:

    | Field       | Description                                      |
    | ----------- | ------------------------------------------------ |
    | End User                 | Displays the end user associated with the commission record.  |
    | Account #                | Displays the account number associated with the end user.       |
    | Facility                 | Displays the facility associated with the end user account.           |
    | Facility Acct            | Displays the account number assigned to the facility.        |
    | LDC                      | Displays the Local Distribution Company serving the account or facility.     |
    | Commission Amount        | Displays the commission amount calculated for the record.              |
    | Description              | Displays additional details describing the transaction or commission record.     |
    | Month                    | Displays the month associated with the commission record.     |
    | Year                     | Displays the year associated with the commission record.        |
    | Volume                   | Displays the volume used in the commission calculation.         |
    | Sale Price               | Displays the sales price used in the commission calculation.          |
    | Cost                     | Displays the cost associated with the transaction.            |
    | Commission Rate          | Displays the rate used to calculate the commission.          |
    | Calc Method              | Displays the calculation method used to determine the commission amount.         |
    | Calc Notes               | Displays notes related to the commission calculation.           |
    | Date Calculated          | Displays the date on which the commission was calculated.                 |
    | Billing Item Desc        | Displays the description of the billing item associated with the commission.         |
    | Billed Price             | Displays the price charged for the billed item.               |
    | Billed Volume            | Displays the billed quantity associated with the transaction.       |
    | Exp To GL                | Displays whether the record has been exported to the General Ledger.        |
    | Export Date              | Displays the date on which the record was exported to the General Ledger.        |
    | Commission Setup ID      | Displays the identifier of the commission setup used to generate the commission.    |
    | Commission ID            | Displays the unique identifier assigned to the commission record.           |
    | Price ID                 | Displays the identifier of the pricing record associated with the commission.         |
    | Marketier ID             | Displays the identifier associated with the marketer tier used in the commission calculation.  |
    | EU ID                    | Displays the unique identifier assigned to the end user.           |
    | Representative ID        | Displays the identifier assigned to the sales representative.       |
    | Hedge ID                 | Displays the identifier associated with the hedge record linked to the transaction.  |
    | Period ID                | Displays the identifier of the billing or commission period.         |
    | Commission Source        | Displays the source from which the commission record originated.            |
    | Facility ID              | Displays the unique identifier assigned to the facility.               |
    | LDC ID                   | Displays the unique identifier assigned to the LDC.                      |
    | Account ID               | Displays the unique identifier assigned to the account.               |
    | On Hold                  | Displays whether the commission record is currently on hold.               |
    | Unpaid Inv #             | Displays the invoice number associated with an unpaid transaction.         |
    | Release Mon              | Displays the month in which the commission was released.           |
    | Release Yr               | Displays the year in which the commission was released.            |
    | Release DateTime         | Displays the date and time the commission was released.           |
    | Item ID                  | Displays the unique identifier assigned to the billing or commission item.          |
    | Cal Start Dt             | Displays the start date of the commission calculation period.           |
    | Cal End Dt               | Displays the end date of the commission calculation period.     |
    | End User Abbrev          | Displays the abbreviated name of the end user.        |
    | Pool                     | Displays the pool associated with the commission record.            |
    | Item Cal Start           | Displays the start date of the item's calculation period.          |
    | Item Cal End             | Displays the end date of the item's calculation period.            |
    | Agmt Start               | Displays the agreement start date.                           |
    | Agmt End                 | Displays the agreement end date.                            |
    | Payee                    | Displays the individual or organization receiving the commission payment.        |
    | Tier Desc                | Displays the description of the commission tier.           |
    | Tier #                   | Displays the number assigned to the commission tier.           |
    | Year-Mon Str             | Displays the year and month as a formatted value.           |
    | Outside Conslt ID        | Displays the identifier assigned to the outside consultant.      |
    | Retail Consultant Parent | Displays the parent consultant or consulting organization associated with the retail consultant.|
    | End User Account         | Displays the account associated with the end user.      |
    | End User Name            | Displays the full name of the end user.        |
    | Settlement ID            | Displays the identifier assigned to the settlement record.      |
    | Total Amount             | Displays the total amount associated with the commission or settlement record.     |
    | Recipient Addr           | Displays the address of the commission recipient.        |
    | Due Dt                   | Displays the due date associated with the commission or settlement.     |
    | Statement #              | Displays the statement number associated with the commission record.       |
    | Ref Payee Type ID        | Displays the identifier of the payee type associated with the commission.      |
    | Employee ID              | Displays the identifier assigned to the employee associated with the commission.    |
    | Is Reversed              | Displays whether the commission record has been reversed.       |
    | Original Commission ID   | Displays the identifier of the original commission record associated with a reversal or adjustment. |
    | Settlement Date          | Displays the settlement date associated with the commission payment.     |
    | Retail Consultant        | Displays the retail consultant associated with the commission record.       |
    | Sales Representative     | Displays the sales representative associated with the commission record.    |

    ![view_commission_details](../end_users/images/new_ui_enduser/view_commissions_records.png)

    !!! note "Note"
        Additional system fields and identifiers may be available depending on system configuration and commission source.

---

### Step 4: Process commission settlements 

1. Select one or more commission records from the displayed results.
2. Enter or select a `Settlement Date`.
3. Click `Process Settlements` to generate settlement records for the selected commissions.

    - Click `Yes` to confirm and update the Settlement due date for all currently displayed records to the selected date.
    - Click `No` to cancel the update and return to the **View Commission Details** screen without making changes.

        ![view_commission_details](../end_users/images/new_ui_enduser/view_commissions_process_settlements.png)

4. The system creates settlement entries and associates them with the selected commission records.

5. Click `Load` to refresh the displayed information.
  
---

### Step 5: Review commission settlements

1. Select the `Commission Settlements` tab.
2. Review the settlement information listed in the table below:

    | Field                        | Description                                                                      |
    | ---------------------------- | -------------------------------------------------------------------------------- |
    | Settlement ID                | Displays the unique identifier assigned to the settlement record.                |
    | Settlement Suffix            | Displays the suffix used to distinguish related settlement records.              |
    | Payee                        | Displays the individual or organization receiving payment.                       |
    | Supplier                     | Displays the supplier associated with the settlement transaction.                |
    | Counterparty Contract ID     | Displays the contract identifier associated with the counterparty.               |
    | Pipeline                     | Displays the pipeline associated with the settlement transaction.                |
    | Pipeline Transport Agmt ID   | Displays the transportation agreement identifier associated with the pipeline.   |
    | Broker                       | Displays the broker associated with the settlement transaction.                  |
    | Settlement Status            | Displays the current status of the settlement record.                            |
    | Total Amount                 | Displays the total amount included in the settlement.                            |
    | Payment Info                 | Displays payment details associated with the settlement.                         |
    | Recipient Addr               | Displays the payment recipient address.                                          |
    | PO #                         | Displays the purchase order number associated with the settlement.               |
    | Paid Amount                  | Displays the amount paid through the settlement.                                 |
    | Due Dt                       | Displays the payment due date.                                                   |
    | Paid Dt                      | Displays the date payment was issued.                                            |
    | Created On                   | Displays the date the settlement record was created.                             |
    | Created By                   | Displays the user who created the settlement record.                             |
    | Sent Dt                      | Displays the date the settlement was sent to the recipient.                      |
    | EFT Account ID               | Displays the electronic funds transfer account used for payment.                 |
    | Document Path                | Displays the storage location of the settlement document.                        |
    | GL Month                     | Displays the General Ledger posting month.                                       |
    | GL Year                      | Displays the General Ledger posting year.                                        |
    | Marketier ID                 | Displays the identifier assigned to the marketer associated with the settlement. |
    | Settlement Source            | Displays the source from which the settlement record originated.                 |
    | Pipeline Storage Contract ID | Displays the storage contract identifier associated with the pipeline.           |
    | Pipeline Rate Schedule ID    | Displays the pipeline rate schedule identifier used for the settlement.          |
    | Employee ID                  | Displays the employee associated with the settlement record.                     |
    | Outside Conslt ID            | Displays the identifier assigned to the outside consultant.                      |
    | Volume                       | Displays the quantity associated with the settlement transaction.                |
    | Commodity Charge             | Displays commodity-related charges included in the settlement.                   |
    | Broker Commission Amount     | Displays the commission amount payable to the broker.                            |

    ![view_commission_details](../end_users/images/new_ui_enduser/view_commissions_settlements.png)

3. Verify settlement information before payment processing and reporting activities.

---

## Key points

- Commission details provide complete visibility into commission calculations and payment status.
- Detailed commission records support validation and reconciliation activities.
- Settlement processing converts commission liabilities into payable records.
- General Ledger export status helps track accounting integration activities.
- Paid and unpaid commissions can be reviewed from a single interface.
- Settlement records provide visibility into payment processing and commission disbursements.
- Commission details support auditing, compliance, and reporting requirements.

---

## Summary

The **View Commission Details** screen enables you to review commission calculations, process settlements, and verify payment information within nGenue.

By reviewing both detailed commission records and settlement information, you can validate commission calculations, track payment activity, support General Ledger reconciliation, and maintain accurate commission reporting and settlement workflows.

---