# Configure manual balancing adjustments

A parameter-driven reconciliation component that enables authorized users to manually correct natural gas balance discrepancies for end users. This functionality supports accurate representation of scheduled, delivered, metered, and billed volumes within **nGenue**.

The **Manual Balancing Adjustments** screen define how operational discrepancies are corrected when automated balancing processes cannot fully resolve differences. Proper configuration ensures accurate imbalance calculations, reliable cashout pricing, and compliant billing reconciliation.

---

## Prerequisites

Before you configure manual balancing adjustments, ensure that:

- You have permission to add or modify records in the **Manual Balancing Adjustment** screen.
- The [LDC](../ldcs/ldcs_configure.md) and [end user](../getting_started/end_users/create_end_user.md) configurations are completed and active.
- Relevant volume, nomination, and balancing data exists for the selected periods.
- Ensure the required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), [security assign user](../system_configuration/security_group/security_group_assign_users.md) [security assign permissions](../system_configuration/security_group/security_group_assign_permissions.md), and [user type](../system_configuration/security_group/user_types.md) configurations are completed.

---

## Procedure to configure manual balancing adjustments

### Step 1: Access the Manual Balancing Adjustment screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Miscellaneous delivery_ in the search bar.
4. Select `Miscellaneous Delivery Adjustments` from the results.

    ![balance_adjustment](../volume_management/images/balance_adjustment_search.png)

5. The **Manual Balancing Adjustment** screen opens.
6. The screen contains two sections:
   
    - **Manual Balancing Adjustment Query**: Defines retrieval criteria
    - **Manual Balancing Adjustment Records**: Displays adjustment entries

        ![balance_adjustment](../volume_management/images/balance_adjustment_screen.png)

---

### Step 2: Configure adjustment query criteria

1. Use the **Manual Balancing Adjustment Query** section:

    - **End User**: Select the end user for balance adjustments.
    - **From**: Define start date range.                    
    - **To**: Define end date range.                      

2. Click `Load Balance Adjustments` to retrieve existing adjustment records.

    ![balance_adjustment](../volume_management/images/manual_bal_adjustment_query.png)

---

### Step 3: Add or delete adjustment records

1. Select a `Code Type` from the available drop-down options. 
2. Click the `Add (Insert Record)` icon available at the bottom of the screen to insert a new adjustment record.
3. Use the available actions:

    - **Post Edit**: Saves changes to the record.   
    - **Cancel Edit**: Discards unsaved changes.      
    - **Delete Record**: Removes the adjustment record. 

    ![balance_adjustment](../volume_management/images/add_adjustment_rec.png)

---

### Step 4: Calculate preliminary LDC charges

Use the **Manual Balancing Adjustment Records** section to calculate LDC charges.

1. Click `Look for Estimated Pricing on Balancing Service and Cashouts`.
2. Configure the recalculation criteria:
    
    - **LDC**: Select the Local Distribution Company. 
    - **Date Range to Recalculate**: Define recalculation period.           

3. Click `Preview Changes` to display estimated LDC charges.
4. Review records in the **LDC charges (Cashout and Balancing)** section.
5. Select the desired charge record and click `Calculate`.
6. The system recalculates, cashout charges, balancing service costs and preliminary imbalance pricing.

    ![balance_adjustment](../volume_management/images/calculate_ldc_charges.png)

---

### Step 5: Verify the configuration

1. Confirm that:

    - Adjustment records are accurate.
    - LDC charge calculations are valid.
    - Balance discrepancies are resolved correctly.

2. Manual balancing adjustments are ready for reconciliation and billing workflows.

---

## Key points

- Used to resolve operational volume discrepancies.
- Directly impacts imbalances, cashouts, and billing.
- Restricted to authorized users for audit control.
- Preliminary charge calculations support validation.
- Posted adjustments immediately affect downstream workflows.

---

## Summary

The **Manual Balancing Adjustment** screen enables you to correct gas balance discrepancies within **nGenue**.

By managing adjustment records and recalculating balancing charges, you ensure accurate reconciliation, reliable billing calculations, and improved operational integrity across settlement and cashout processes.

---