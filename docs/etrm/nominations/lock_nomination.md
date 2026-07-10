# Lock original nomination

Locked nominations represent approved or finalized nomination records that are protected from further modification. Locking nominations helps preserve the integrity of scheduled gas volumes after operational review, submission to the Local Distribution Company (LDC) or pipeline, and completion of contractual or balancing validations.

The **Lock LDC Nomination** screen allows you to lock or unlock nomination records for specific LDCs, pools, end users, facilities, and nomination periods. By controlling when nominations can be modified, the screen helps you maintain consistency between scheduled volumes, operational activities, billing processes, and contractual obligations.

Locking original nominations helps you improve auditability, support regulatory and contractual compliance, prevent unauthorized changes, and ensure that downstream allocation, balancing, settlement, and reporting processes are based on approved nomination data.

## Prerequisites

Before you lock original nominations, ensure that:

- You have permission to add or modify records in the **Lock LDC Nomination** screen.
- Required security configurations, including [user type](../../system_configuration/security_group/user_types.md), [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- [LDC](../../ldcs/ldcs_configure.md), [LDC pool](../../ldcs/pool_management/configure_pool_management.md), [end user](../../getting_started/end_users/create_end_user.md), [facility](../../facility_management/add_facility.md) and [contract (MDQ)](../../facility_management/add_mdq_values_to_facility.md) configurations are properly set up.
- [Daily nominations](../../etrm/nominations/generate_daily_nominations.md) have been generated and reviewed.
- Required nomination, facility, and contract relationships are configured.

---

## Procedure to lock original nominations

### Step 1: Access the Lock LDC Nomination screen

1. Log in to **nGenue**.
2. Click `Quick Access` in the upper-right corner of the application.

     ![quick_access](../../assets/images/icons/new_ui/quick_access.png)

3. Enter _Lock original_ in the search field.
4. Select `Lock Noms` from the results.

     ![lock_nominations_nav](../../etrm/nominations/new_ui/lock_nominations_search.png)

5. The **Lock LDC Nomination** screen opens.

     ![lock_nominations_nav](../../etrm/nominations/new_ui/lock_nominations_results.png)

6. The screen allows you to filter and apply **Lock** or **Unlock** actions to selected nominations.

---

### Step 2: Select nominations to lock or unlock

1. In the **Lock Original LDC Nomination** screen, configure the required filters.
2. Complete the fields listed in the table below:

    | Field              | Description                                                                                          |
    | ------------------ | ---------------------------------------------------------------------------------------------------- |
    | LDC                | Select the LDC for which nominations will be locked or unlocked.                                     |
    | Filter By Pool     | Select the pool associated with the LDC to limit nominations to a specific group.                    |
    | Filter By End User | Select the end user whose nominations should be locked or unlocked.                                  |
    | Filter By Facility | Select the facility associated with the nomination records.                                          |
    | Effective (To)     | Select the date or date range during which the selected action will apply.           |
    | Action             | Select the action to perform **Lock** or **Unlock**.                                                |
    | Type Of Nomination | Select the nomination type to update. Available options include: <br> - **Current Nomination** <br> - **First Of Month/Original** or <br> - **Both**. |

    ![lock_nominations_query](../../etrm/nominations/new_ui/lock_nominations_query.png)

2. Click `Save` to apply the selected action.
3. Click `Cancel` close the screen without saving changes.

    ![lock_nominations_save](../../etrm/nominations/new_ui/lock_nominations_save.png)

---

### Step 3: Verify the configuration

After applying the lock:

1. Confirm that nominations are no longer editable in the **Pipeline Scheduling** or **Add/Edit Nominations** screens.
2. Verify the correct **Effective (To)** date range has been applied.
3. Ensure the correct **Type Of Nomination** is selected.
4. Confirm that operational, billing, or allocation processes reflect the locked status.

---

## Key points

- Locking prevents further modification of finalized nomination records.
- Unlocking nominations should only be performed by authorized users.
- Locked nominations support billing accuracy, allocation processing, and settlement activities.
- Proper date selection ensures that only intended nomination periods are affected.
- Nomination locking improves auditability, operational control, and regulatory compliance.

## Summary

The **Lock LDC Nomination** screen enables users to secure finalized nomination records and prevent unauthorized modifications within **nGenue**.

By locking nominations after operational review and submission, users can maintain data integrity, support contractual compliance, improve audit traceability, and ensure consistency between scheduled volumes, billing activities, and downstream settlement processes.

---

