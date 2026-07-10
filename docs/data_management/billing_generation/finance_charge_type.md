# Configure finance charge type

A parameter-driven billing component that defines how interest or penalties are applied to overdue balances and late payments. It is implemented as a configurable rule within the billing engine to automatically calculate finance charges based on defined rates and effective dates in **nGenue**.

**Finance Charge Types** define interest rules, rate structures, and effective timelines applied to overdue invoices. Proper configuration ensures accurate penalty calculation, compliance, and automation in the billing process.

Each **finance charge group** can have multiple **effective rates** to reflect interest rate changes over time. For example, if a utility company updates its penalty rate from **`10%`** to **`12%`**, you can add a new effective date and rate rather than deleting or editing historical records.
    

---

## Prerequisites

Before you configure finance charge types, ensure that:

- You have permission to add or modify records in the **Finance Charge Type** screen.
- [Billing setup](../billing_generation/configure_billing_generation.md) must be completed in the system to associate finance charges with specific accounts.
- Ensure that customers or [rate classes](../../ldcs/ldcs_rider/configure_ldcs_riders.md) that will use finance charge calculations are defined.
- Applicable finance charge rates, compounding rules, and effective dates are determined.

---

## Procedure to configure finance charge type

### Step 1: Access the Finance charge type screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Finance charge type_ in the search bar.
4. Select `Finance Charge Type` from the results.

    ![Search Finance charge Type Screen](../images/finance_charge_type_1.png)

5. The **Finance Charge Type (Billing)** screen opens.
6. The screen contains two main sections:

    - **Finance Charge Groups** – Defines finance charge categories.
    - **Finance Charge Rates** – Defines interest rates and effective dates.

         ![Search Finance charge Type Screen](../images/finance_charge_type_2.png)

### Step 2: Create a finance charge group

1. In the **Finance Charge Groups** section, click the `Add (+)` icon.
2. Enter the required field:

    - _Name (Example: Late payment interest, penalty interest, credit card surcharge)_

3. Click the `Save (✓)` icon to store the record.
4. The finance charge group is created and available for rate configuration.

   

    <!-- The **Finance charge groups** section lists all available finance charge categories. Each entry represents a defined set of finance rules that can be associated with one or more rates. For example, *late payment charge*, *penalty interest*, *credit card surcharge*. Each group acts as a category to manage related rate structures. -->

    This section includes the following action icons:

    | Icons | Description |
    |---|---|
    | ![Add](../../assets/images/icons/plus_icon.png) | Add a new finance charge group. Opens a new row to enter the name of the finance charge group. |
    | ![Delete](../../assets/images/icons/minus_icon.png)| Delete a finance charge group. Permanently removes the selected group from the list. Deleting a group will also remove all related rate entries. |
    | ![Edit](../../assets/images/icons/edit_icon_in%20up_arrow.png) | Edit the selected group up. Edit the details of the selected finance charge group.|
    | ![Save](../../assets/images/icons/green_tick_icon.png)| Save the record. Stores newly added or modified finance charge group details.|
    | ![Cancel](../../assets/images/icons/cross_red_icon.png)| Cancel editing. Discards any unsaved changes made to the finance charge group. |

    ![Actions icons](../images/finance_charge_type_3.png) 

### Step 3: Configure finance charge rates

The **Finance charge rates** section defines the detailed rate configuration for the selected finance charge group. Multiple rate records can be created for a single group to reflect rate changes over time.

1. Select a `finance charge group`.
2. In the Finance charge rates section, click `Add (+)`.
3. Enter the required fields:

    | Field | Description |
    |---|---|
    | Active | Indicates whether the specific rate record is active. When checked, the rate is considered valid for billing calculations. You can deactivate older rates to prevent them from being used while still keeping them for reference. |
    | Effective Date | The start date from which the finance charge rate becomes applicable. This allows multiple rate records to exist for different timeframes, ensuring historical accuracy and forward compatibility.|
    | Annual Rate | Defines the yearly interest percentage applied to overdue invoices. For example, an annual rate of 12% translates to a 1% monthly charge if the system divides the rate by 12 months. |

4. Click `Save (✓)` to store the rate.

    This section includes the following action icons:

    | Icons | Description |
    |---|---|
    | ![Add](../../assets/images/icons/plus_icon.png) | Add a new rate. Opens a blank row for entering a new effective date and annual rate for the selected group. |
    | ![Delete](../../assets/images/icons/minus_icon.png) | Delete rate. Removes the selected rate entry from the table.                                                |
    | ![Edit](../../assets/images/icons/edit_icon_in%20up_arrow.png) | Reorder rate entries. Moves the selected rate up in the list for visual organization.                       |
    | ![Save](../../assets/images/icons/green_tick_icon.png) | Save the record. Commits the newly added or modified rate details.                                          |
    | ![Cancel](../../assets/images/icons/cross_red_icon.png) | Cancel editing. Reverts any unsaved modifications to rate details.                                          | 

     ![Actions icons](../images/finance_charge_type_4.png)

### Step 4: Manage finance charge records

1. To modify a record:

    - Select the `row`.
    - Update the values.
    - Click `Save (✓)`.

2. To delete a record:

    - Select the `record`.
    - Click `Delete (-)`.
    - Confirm deletion.

### Step 5: Verify the configuration

1. Confirm that:

    - Finance charge groups are created
    - Rates are assigned with correct effective dates
    - Active rates reflect current billing rules

2. The finance charge configuration is ready for operational use.

## Key points

- Finance charges automate penalty calculations for overdue balances.
- Multiple effective rates ensure historical accuracy.
- Active flags control which rates are applied.
- Proper configuration ensures compliance and audit readiness.
- Reduces manual intervention in billing processes.
<!-- 
### Step 2: Add a new finance charge group

1. In the **Finance charge groups** panel, click the **Add (+)** icon.
2. Enter a descriptive **name** for the new finance charge type (for example, *Late fee 2025*).
3. Click the **Save (✓)** icon to confirm and save the group.
    ![Save icons](../images/finance_charge_type_5.png)

The new group now appears in the list and can be associated with one or more rate records.

### Step 3: Add a finance charge rate

1. Select the finance charge group you want to assign rates to.
2. In the **Finance charge rates** section, click the **Add (+)** icon.

3. Enter the following details:
    1. **Effective date**: The start date for the rate.
    1. **Annual rate**: The percentage value to be applied annually.

4. Check the **Active** box if the rate should be applied immediately.
5. Click the **Save (✓)** icon to store the new rate record.
        ![Save icons](../images/finance_charge_type_6.png)

### Step 5: Modify or delete existing records

1. To **edit**, click on the row, make the changes, and click **Save (✓)**.
2. To **delete**, select the record and click the **Delete (-)** icon. A confirmation message appears before final deletion.

--- -->

!!!example "Example Scenario"

    **Scenario:**
    The company wants to define **Finance Charge Types** for late payments.

    1. Create a finance charge group named **Late payment interest**.
    2. Add multiple rate entries for it:
        * **Effective date:** 01/01/2025 | **Annual rate:** 12%
        * **Effective date:** 05/01/2025 | **Annual rate:** 10%
        * **Effective date:** 05/02/2025 | **Annual rate:** 15%
        * **Effective date:** 05/04/2025 | **Annual rate:** 25%

    During billing, the system applies the correct rate automatically based on the invoice date and the effective period.

---

## Summary

The **Finance Charge Type** configuration enables you to define structured interest rules and penalty rates within **nGenue**.

By organizing finance charge groups and assigning effective rates, you ensure accurate billing, automated penalty calculations, and compliance with financial policies.

---
