# Configure WACOG pool expense

WACOG pool expense configuration helps organizations record and manage additional costs that impact the **Weighted Average Cost of Gas (WACOG)** for a pool. These expenses can include transportation charges, storage costs, supplier fees, adjustments, operational expenses, or other financial transactions that must be included in the final gas cost calculation.

Accurately recording pool expenses is important because these costs directly affect the total weighted average gas cost applied to end user deliveries, billing, settlements, and financial reporting. By associating expenses with the correct WACOG pool, organizations can maintain accurate cost allocation, improve financial transparency, and support reconciliation with general ledger transactions.

In nGenue, the **WACOG Pool Expense** screen allows users to create, manage, edit, and delete expense records associated with WACOG pools. The screen also supports GL account mapping, supplier purchase-order export functionality, and expense allocation methods for pool-level cost distribution.

---

## Business benefits

* Helps organizations record additional costs associated with WACOG pools.
* Supports accurate weighted average gas cost calculations.
* Improves financial visibility into transportation, storage, and supplier-related expenses.
* Supports pool-level expense allocation and cost distribution.
* Helps align WACOG expenses with general ledger postings.
* Enables supplier purchase-order export tracking.
* Supports accurate billing, settlement, and reconciliation processes.
* Improves operational and financial reporting accuracy.

---

## Prerequisites

Before configuring a WACOG pool expense, ensure that:

* You have permission to add or modify records in the **WACOG Pool Expense** screen.
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* Required [Chart of Accounts](../system_configuration/configure_chart_of_accounts.md) configurations are completed.
* Required [counterparty](../getting_started/counterparty/create_counterparty.md) configurations are completed.
* Required [WACOG pool](../system_configuration/supply_wacog_pool.md) configurations are completed.
* Required GL expense accounts are available for expense posting.

---

## Procedure to configure WACOG pool expense

### Step 1: Access the WACOG Pool Expense screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *WACOG Pool Expense* in the search bar.
4. Select `WACOG Pool Expense` from the search results.

     ![wacog_pool_expense](./images/wacog_pool_expense_1.png)

5. The **WACOG Pool Expense** screen opens.

6. Review the available screen sections:

     * **WACOG Pool Expense Query**: Allows users to enter the expense date and load existing WACOG expense records.
     * **WACOG Pool Expense Details**: Allows users to create, edit, and delete WACOG pool expense records.

         ![wacog_pool_expense](./images/wacog_pool_expense_2.png)

---

### Step 2: Create a WACOG pool expense record

1. In the **WACOG Pool Expense Details** section, click the `Add New Expense` icon.

2. The **Add/Edit WACOG Pool Expense** screen opens.

3. Enter the required details.

    | Field | Description |
    |------|-------------|
    | Expense Date | Select the date on which the expense occurred. |
    | Description | Enter a description to identify the expense, such as transportation surcharge or storage fee. |
    | Expense Amount | Enter the total expense amount that must be allocated to the WACOG pool. |
    | [GL Expense Account](../system_configuration/configure_chart_of_accounts.md/#step-2-create-a-new-gl-account) | Select the GL account used to record the expense transaction. |
    | Allocation Method | Select how the expense should be distributed across WACOG pools. Refer to *Step 4* for allocation method behavior. |
    | [WACOG Pool](../system_configuration/supply_wacog_pool.md) | Select the WACOG pool that should receive the expense allocation. |
    | Apply Volume to Pool | Enable this option to apply the expense to both cost and volume calculations for the selected pool. |
    | [Export as PO to Supplier](../getting_started/counterparty/create_counterparty.md) | Enable this option to generate a purchase order for supplier tracking. After enabling this option, the supplier dropdown displays the available counterparties. |
    | Exported to GL | Enable this option to mark the expense as exported to the general ledger. |
    | Date Exported to GL | Select the date when the expense was exported to the general ledger. |
    | Exported By | Select the user who exported the expense record to the general ledger. |

4. Review the **Allocation Method** behavior.

    * **Prorate Based on Volume WACOG Pool**:
        * The **WACOG Pool** field becomes disabled.
        * The system automatically distributes the expense across multiple WACOG pools based on pool volume proportions.
        * Expense allocation is calculated using the relative volume contribution of each pool.

    * **Apply to Specific WACOG Pool**:
        * The **WACOG Pool** field becomes enabled.
        * Users must select the specific WACOG pool to which the expense should be applied.
        * The full expense amount is allocated only to the selected WACOG pool.

5. Click `Accept` to save the WACOG pool expense record.

    ![accept_wacog](./images/wacog_pool_expense_3.png)

6. Verify that the newly created expense appears in the **WACOG Pool Expense Details** section.

    ![wacog_pool_expenses_records](./images/wacog_pool_expense_4.png)

---

### Step 3: Edit a WACOG pool expense record (Optional)

1. Select the required expense record from the **WACOG Pool Expense Details** section.

2. Click the `Edit Selected Expense` icon.

3. Update the required details.

4. Click `Accept` to save the changes.

     ![edit_delete](./images/wacog_pool_expense_5.png)

---

### Step 4: Delete a WACOG pool expense record (Optional)

1. Select the required expense record from the **WACOG Pool Expense Details** section.

2. Click the `Delete Selected Expense` icon.

3. Confirm the deletion when prompted.

4. Verify that the expense record is removed from the list.

     ![edit_delete](./images/wacog_pool_expense_5.png)

---

## WACOG Pool Expense screen elements

| Icon | Icon Name | Description |
|------|-----------|-------------|
| ![add_record](../getting_started/images/icons/add_record_icon.png) | Add New Expense | Creates a new WACOG pool expense record. |
| ![edit_record](../getting_started/images/icons/edit_record_icon.png) | Edit Selected Expense | Opens the selected WACOG pool expense record for modification. |
| ![Delete](../getting_started/images/icons/delete_icon.png) | Delete Selected Expense | Permanently removes the selected WACOG pool expense record. |

These controls are available directly within the **WACOG Pool Expense** screen.

---

## Key points

* WACOG pool expenses represent additional costs associated with weighted average gas cost calculations.
* Expenses can include transportation charges, storage fees, supplier costs, operational adjustments, or GL-related expenses.
* The allocation method determines how expenses are distributed across WACOG pools.
* The **Prorate Based on Volume WACOG Pool** option distributes expenses automatically across pools using volume proportions.
* The **Apply to Specific WACOG Pool** option applies the expense only to the selected pool.
* The **Export as PO to Supplier** option supports supplier purchase-order generation using configured counterparties.
* Expense records can be marked as exported to the general ledger for reconciliation tracking.
* Accurate expense configuration improves WACOG calculations, billing accuracy, and financial reporting.

---

## Summary

WACOG pool expense configuration helps organizations capture and manage all financial adjustments that impact weighted average gas cost calculations.

By recording transportation charges, storage fees, supplier expenses, and other operational costs against the correct WACOG pools, nGenue helps maintain accurate cost allocation, improve financial visibility, support GL reconciliation, and ensure accurate downstream billing and settlement calculations.

---