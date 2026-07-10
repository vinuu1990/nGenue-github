# Manage and review journal entry list

The **Journal Entry List** screen provides a centralized view of journal entry records associated with General Ledger (GL) transactions. This screen allows users to review, filter, and delete journal entry records used in accounting and financial reporting workflows.

The **Journal entry list** screen helps users analyze debit and credit entries, review exported transactions, validate GL account activity, and maintain accurate accounting records within the system.

---

## Prerequisites

Before you manage and review journal entry list records, ensure that:

- You have permission to add or modify records in the **Journal Entry List** screen.
- Required security configurations, including user permissions and security groups, are configured.
- Valid GL accounts are configured in the [GL transactions](../system_configuration/configure_gl_transactions.md) screen.
- Journal entry records exist for the selected GL account and reporting period.

---

## Procedure to manage and review journal entry records

### Step 1: Access the Journal entry list screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Journal entry list* in the search bar.
4. Select `Journal Entry List` from the results.

     ![journal_entry_list](../system_configuration/images/journal_entry_list_nav.png)

5. The **Journal Entry List** screen opens.
6. The screen contains two sections:

     - **Journal Entry Query**: Defines filter criteria used to retrieve journal entry records.
     - **Journal Entry Records**: Displays journal entry records based on the selected query criteria.

         ![journal_entry_list](../system_configuration/images/journal_entry_list1.png)

---

### Step 2: Load journal entry records

1. In the **Journal Entry Query** section, enter the required filter criteria.
2. Click `Load Journal Entries` after selecting filters.

    | Field                    | Description                                                                |
    | ------------------------ | -------------------------------------------------------------------------- |
    | Filter by GL Account     | Select a specific GL account used to filter the records.                   |
    | Filter by JE Date Range  | Enter the journal entry date range used to filter the records.             |
    | Filter by Description    | Enter the journal entry description used to filter the records.            |
    | Show Debits              | Select this checkbox to include debit entries in the displayed results.    |
    | Show Credits             | Select this checkbox to include credit entries in the displayed results.   |
    | Exclude Exported Entries | Select this checkbox to exclude previously exported journal entry records. |

     ![journal_entry_list](../system_configuration/images/load_journal_entries1.png)

3. Journal entry records matching the selected criteria are displayed in the **Journal Entry Records** section.

---

### Step 3: Review journal entry records

1. In the **Journal Entry Records** section, review the displayed journal entry records.

2. Review the available journal entry details.

    | Field              | Description                                                            |
    | ------------------ | ---------------------------------------------------------------------- |
    | ID                 | Review the unique identifier associated with the journal entry record. |
    | Date               | Review the date on which the journal entry was recorded.               |
    | Debit              | Review the debit amount associated with the journal entry.             |
    | Credit             | Review the credit amount associated with the journal entry.            |
    | Description        | Review the description associated with the journal entry.              |
    | GL Account         | Review the GL account associated with the journal entry.               |
    | Journal Entry Type | Review the type associated with the journal entry.                     |
    | Date Exported      | Review the date on which the journal entry was exported.               |
    | DR or CR           | Review whether the journal entry is recorded as a debit or credit.     |
    | Export Ticket      | Review the reference associated with the exported journal entry.       |
    | Account            | Review the account associated with the journal entry transaction.      |
    | JE Amount          | Review the total amount associated with the journal entry.             |
    | JE Type Str        | Review the string representation of the journal entry type.            |

3. The selected journal entry records are displayed successfully.

---

### Step 4: Delete journal entry records

1. Select the required journal entry record from the **Journal Entry Records** section.
2. Click `Delete` to remove the selected journal entry record.

     ![journal_entry_list](../system_configuration/images/delete_entry_record.png)

3. The selected journal entry record is removed successfully.

---

## Key points

- Journal entry records support accounting and financial reporting workflows.
- Query filters help isolate records by GL account, date range, and description.
- Debit and credit entries can be reviewed independently.
- Exported journal entries can be excluded during analysis.
- Accurate journal entry validation supports audit and reconciliation activities.

---

## Summary

The **Journal Entry List** screen enables users to review, filter, and manage journal entry records within **nGenue**.

By reviewing journal entry activity and validating GL transaction records, users can support accounting operations, financial reconciliation, audit preparation, and reporting workflows.

---