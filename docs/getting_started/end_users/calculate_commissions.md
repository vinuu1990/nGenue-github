# Calculate commissions

Commission calculations are an essential part of the energy sales lifecycle and ensure that sales representatives and consultants are compensated accurately for customer acquisitions, contract management activities, and energy sales transactions. Organizations rely on commission calculations to determine payable amounts based on configured commission agreements, customer consumption, billing activity, and meter read information.

Accurate commission processing supports financial accountability, improves transparency between sales teams and management, and ensures that compensation aligns with contractual commission structures. Commission calculations also provide the foundation for commission reporting, payment processing, accounting reconciliation, and audit activities.

The **Calculate Commissions** screen allows users to calculate commissions for sales representatives and retail consultants using billing, invoice, delivery, and meter read information. Users can define calculation criteria, include previously held commissions, generate commission records, and review the resulting commission details before payment processing.

---

## Business benefits

Using the **Calculate Commissions** screen helps organizations:

- Automate commission calculations using predefined commission rules.
- Improve accuracy of sales representative and consultant compensation.
- Reduce manual effort associated with commission processing.
- Support commission auditing and financial reconciliation activities.
- Provide visibility into commission liabilities before payment processing.
- Ensure consistent commission calculations across all customer accounts.
- Allow previously held commissions to be included in future commission cycles.

---

## Prerequisites

Before you calculate commissions, ensure that:

- You have permission to add or modify records in the **Calculate Commissions** screen.
- Required security configurations, including [user type](../../system_configuration/security_group/user_types.md), [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- [Local Distribution Company (LDC)](../../ldcs/ldcs_configure.md), [pool](../../ldcs/pool_management/configure_pool_management.md), [end user](../../getting_started/end_users/create_end_user.md), sales representative from the LDC configuration screen, and retail consultant records are configured.
- Relevant [billing](../../data_management/billing_generation/configure_billing_generation.md) and [invoices](../../data_management/invoice_generation/configure_invoice_generation.md) have been generated.
- [Sales commission](../../getting_started/end_users/create_sales_commission.md) configurations and commission rules are configured.

---

## Procedure to calculate commissions

### Step 1: Access the Calculate Commissions screen

1. Log in to **nGenue**.
2. Click `Quick Access` in the upper-right corner of the application.

    ![quick_access](../../assets/images/icons/new_ui/quick_access.png)

3. Enter _Calculate commissions_ in the search field.
4. Select `Calc Comm` from the results.

    ![review_commission_setups](../end_users/images/new_ui_enduser/calculate_commissions_search.png)

3. The **Calculate Commissions** screen opens.

    ![nav_cal_commission](../end_users/images/new_ui_enduser/calculate_commissions_result.png)

---

### Step 2: Configure commission parameters

1. In the **Calculate Commissions** screen, configure the required commission filters.
2. Complete the fields listed in the table below:

    | Field     | Description               |
    | --------- | ------------------------- |
    | Delivery Period or Meter Reads Ending Between | Select the start and end month/year used to define the period for commission calculations and reporting. |
    | LDC   | Select the LDC used to filter commissions associated with customers served by the selected LDC.   |
    | Pool  | Select the pool used to filter commissions associated with the selected pool.   |
    | End User (Active Only)    | Select the end user used to filter commissions for active customers only. |
    | Sales Representative  | Select the sales representative used to filter commissions associated with the selected representative.  |
    | Retail Consultant  | Select the retail consultant used to filter commissions associated with the selected consultant.   |

    ![calculate_commission](../end_users/images/new_ui_enduser/calculate_commissions_screen.png)

----

### Step 3: Manage on-hold commissions

1. Click `Mark Paid On-Hold Commissions for Inclusion This Month` to include previously held commission records in the current commission calculation.

    ![mark_on_hold_commissions](../end_users/images/new_ui_enduser/calculate_commissions_for_onhold_inclusion.png)


     * Click `Yes` to confirm inclusion of these on-hold commissions.

     * Click `No` in the confirmation dialog box to proceed.

         ![mark_on_hold_commissions_actions](../end_users/images/new_ui_enduser/calculate_commissions_for_onhold_inclusion_action.png)

---

### Step 4: Execute the commission calculation

1. Click `Calculate` to calculate commissions using the selected parameters.
2. The system processes eligible commission records and generates commission transactions.
3. Click `Abort` to discard the selected filters and stop the calculation.
4. Use the following actions as needed:

    ![calculate_commission](../end_users/images/new_ui_enduser/calculate_commissions_filters.png)

---

### Step 5: Review generated commission records

1. Click `View Generated Commission Records` to review the calculated commission details.
2. The system opens the **View Commission Details** screen and displays the generated commission records.
3. Review the calculated commissions to verify accuracy before settlement and reporting activities.

    ![calculate_commission](../end_users/images/new_ui_enduser/calculate_commissions_review_records.png)

---

## Key points

- Commission calculations determine compensation payable to sales representatives and retail consultants.
- Commission records are generated based on configured commission rules, billing data, and delivery information.
- On-hold commissions can be included in the current processing period when required.
- Query filters help isolate commission calculations by LDC, pool, end user, sales representative, and retail consultant.
- Generated commission records can be reviewed before settlement, reporting, and payment processing activities.

2. The system opens the **View Commission Details** screen.

3. Review the generated commission information to verify:

     - Commission recipients.
     - Commission amounts.
     - Billing periods.
     - Customer accounts.
     - Sales representative assignments.
     - Consultant assignments.
     - Commission eligibility.

4. Validate the generated commission records before payment processing or exporting the information to external financial systems.

---

## Key points

- Commission calculations use billing, invoice, meter read, and delivery information.
- Sales representatives and retail consultants can be included in the commission calculation process.
- Previously held commissions can be included in future commission cycles.
- Commission calculations are driven by configured commission rules and commission schedules.
- Generated commission records support reporting, reconciliation, auditing, and payment processing activities.
- Reviewing commission records before payment processing helps ensure accuracy and accountability.

---

## Summary

The **Calculate Commissions** screen enables you to accurately calculate commissions for sales representatives and retail consultants based on predefined commission rules, billing information, and delivery activity within **nGenue**.

By configuring commission parameters, managing on-hold commissions, and generating commission records, you ensure accurate compensation processing while maintaining consistency across billing, accounting, settlement, and reporting workflows.

---