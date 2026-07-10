# Configure chart of accounts (COA) list

The chart of accounts (COA) is used to organize and classify financial accounts within the system. It provides the accounting structure required to record, track, and report financial transactions across billing, settlements, invoicing, and operational accounting workflows.

The **Chart Of Accounts List** screen in nGenue is used to create, manage, and maintain GL accounts used throughout the application. These accounts are associated with legal entities, business units, and downstream accounting integrations to support financial processing and reporting activities.

The COA structure helps maintain financial consistency, supports integration with external GL systems, and provides traceability for operational and accounting transactions.

---

## Business benefits

* Centralizes management of financial account structures.  
* Supports consistent financial classification across operational workflows.  
* Enables integration with external GL and ERP systems.  
* Improves financial traceability and reporting accuracy.  
* Supports downstream accounting, billing, settlement, and reconciliation processes.  

---

## Prerequisites

Before configuring chart of accounts (COA), ensure that:

* You have permission to add or modify records in the **Chart Of Accounts List** screen.  
* The [internal book structure](../getting_started/configure_book_structure.md) is configured with valid [legal entities](../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) and [business units](../getting_started/configure_book_structure.md#step-3-add-a-business-unit).  
* Required accounting structures and operational mapping requirements are reviewed before creating GL accounts.  

---

## Procedure to configure chart of accounts

### Step 1: Access the Chart Of Accounts List screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Chart Of Accounts List* in the search bar.  
3. Select `Chart Of Accounts List` from the results.  

     ![coa_1](./images/coa_1.png)

4. The **Chart Of Accounts List** screen opens.  

5. Review the available tabs:

     * **Chart Of Accounts**: Displays all GL accounts configured within the system. This tab is used to create, review, update, and manage account-level financial structures used in operational and accounting workflows.  

     * **Integration Points**: Displays how GL accounts are referenced across internal tables, operational workflows, and downstream processing modules.  

         ![coa_2](./images/coa_2.png)

6. Review the available actions on the screen.

     The screen supports:

     * Creating new GL accounts.  
     * Editing existing account records.  
     * Saving configuration changes.  
     * Discarding unsaved updates.  

         ![coa_3](./images/coa_3.png)

---

### Step 2: Create a new GL account

1. Click the ![add_new](./images/icons/add_record_icon.png) icon to create a new GL account.  

2. In the **GL Account** popup window, complete the following fields:

    | Field | Description |
    |------|-------------|
    | Account Name | Enter a descriptive name for the GL account. The account name should clearly represent the operational or financial purpose of the account, such as *Natural Gas Sales Revenue* or *Customer Receivables*. Used across accounting and reporting workflows. |
    | Account Number | Enter a unique numeric or alphanumeric identifier associated with the GL account. This number should follow the organization's internal chart of accounts numbering structure and is used during transaction posting and financial reporting workflows. |
    | Account Type | Select the financial classification associated with the account. The selected type controls how transactions are categorized within financial reports and accounting workflows. Available options include: <br><br> * **Cash** – Used for liquid fund accounts and cash-related balances. <br> * **Other Asset** – Used for non-cash assets such as inventory or receivables. <br> * **Liability** – Used for obligations such as payables or accrued expenses. <br> * **Income** – Used for revenue-generating transactions and operational income tracking. <br> * **Expense** – Used for operational costs such as utilities, salaries, or administrative expenses. <br> * **Cost of Goods** – Used for direct production or service-related costs. |
    | Mapping to GL System | Enter the external GL account reference or ERP mapping value associated with the account. This field supports integration between nGenue and external accounting or financial systems. |
    | Accounting Group | Select the legal entity or accounting group associated with the account. This value is populated from the configured internal book structure and supports legal and operational segregation of financial activity. |
    | [Business Unit](../getting_started/inbook_structure.md) | Select the business unit responsible for transactions processed under the GL account. The available values are populated from configured business units associated with the selected legal entity. |

3. Click `Accept` to save the GL account record.  

4. After saving, the new record appears in the **Chart Of Accounts** tab.  

     ![coa_5](./images/coa_5.png)

5. Review the available columns in the **Chart Of Accounts** tab:

    | Column | Description |
    |------|-------------|
    | Account Type | Displays the financial classification associated with the account, such as income, liability, expense, or asset. This value controls how transactions are categorized during accounting and reporting workflows. |
    | Account Name | Displays the descriptive account label configured during account creation. This value is used throughout operational and financial reporting workflows. |
    | nGenue Account | Displays the unique account identifier configured within nGenue. This value is used as the internal reference during transaction posting and operational processing activities. |
    | GL Acct Mapping | Displays the mapped external GL account number associated with ERP or downstream accounting system integrations. |
    | GL Account ID | Displays the system-generated internal identifier associated with the GL account record. This value is maintained internally and is not editable. |
    | LE (Legal Entity Code) | Displays the legal entity code associated with the GL account. This value is populated from the configured internal book structure. |
    | [Legal Entity](../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) | Displays the full legal entity name associated with the account. This supports financial segregation, audit traceability, and legal reporting workflows. |
    | [Business Unit](../getting_started/configure_book_structure.md#step-3-add-a-business-unit) | Displays the operational business unit responsible for transactions associated with the GL account. |
    | Business Unit Code | Displays the code associated with the configured business unit. This value is used during reporting, integrations, and backend operational mapping workflows. |

---

### Step 3: Review COA integration points

The **Integration Points** tab helps administrators understand where GL accounts are referenced throughout the application. This visibility supports audit traceability, troubleshooting, and downstream accounting validation.

1. Navigate to the **Integration Points** tab.  

2. Review how GL accounts are referenced across operational modules and internal processing tables.  

     ![coa_4](./images/coa_4.png)

3. Review the available columns in the **Integration Points** tab:

    | Column | Description |
    |------|-------------|
    | Integration Point | Displays the integration reference type associated with the GL account. This identifies whether the account is mapped directly to a table, process, or operational integration workflow. |
    | nGenue Table | Displays the internal nGenue table where the GL account is referenced or utilized during transaction processing workflows. Examples may include settlement, invoice, or accounting-related tables. |
    | Column or Integration Point | Displays the specific column, field, or integration reference where the GL account is utilized within the application. This information supports technical traceability and operational analysis. |
    | Referenced By | Displays the operational modules, workflows, or downstream processes that reference the GL account. This helps identify dependencies across settlements, billing, deal management, and accounting workflows. |

---

## Key points

* The chart of accounts structure controls how financial transactions are classified within the application.  
* GL accounts are associated with legal entities and business units configured in the internal book structure.  
* Account type configuration impacts financial reporting and transaction categorization.  
* External GL mapping supports integration with ERP and downstream accounting systems.  
* The **Integration Points** tab provides visibility into how accounts are referenced throughout operational workflows.  
* Proper COA configuration supports billing, settlements, reconciliation, and accounting accuracy.  

---

## Summary

The **Chart Of Accounts List** screen is used to create, manage, and maintain financial account structures within nGenue.

By associating GL accounts with legal entities, business units, and downstream integration mappings, organizations can maintain consistent accounting structures and support financial workflows such as billing, settlements, reconciliation, and reporting.

---