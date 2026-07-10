# Configure deal review lock

Deal review lock configuration is used to prevent modifications to finalized deal records for specific accounting periods. Organizations typically lock completed months after deal validation, settlement, invoicing, and financial reconciliation activities have been completed. Locking deal periods helps ensure that approved deal information remains unchanged and continues to support accurate operational and financial reporting.

The **Deal Review Lock Configuration** screen allows authorized users to lock or unlock deal records for selected months and years. Once a period is locked, users cannot modify deal records associated with that period through the deal management process. This helps maintain data consistency and prevents unauthorized or accidental updates to finalized deal information.

Deal review locking supports financial controls, auditing requirements, settlement accuracy, and reporting integrity by ensuring that completed periods remain protected from further changes.

---

## Business benefits

Configuring deal review locks helps organizations:

- Protect finalized deal records from unauthorized modifications.
- Maintain accurate settlement and invoicing data.
- Support financial reconciliation processes.
- Improve reporting consistency and reliability.
- Reduce the risk of accidental changes to historical deal records.
- Support auditing and compliance requirements.
- Provide visibility into lock and unlock activity history.

---

## Prerequisites

Before configuring a deal review lock, ensure that:

- You have permission to create and manage deal review lock configurations.
- Required [user type](../../system_configuration/security_group/user_types.md), [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../system_configuration/security_group/security_group_assign_permissions.md) are configured.
- Deal records exist for the selected review period.
- Settlement, invoicing, and reconciliation activities for the selected period have been reviewed, if applicable.
- The selected period is ready to be locked.

---

## Procedure to configure a deal review lock

### Step 1: Navigate to the Deal Review Lock Configuration screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *Deal Review Lock Configuration* in the search bar.
4. Double-click `Deal Review Lock Configuration` from the search results.

      ![deal_review_lock_configuration](../images/deal_review_lock_configuration_1.png)

5. The **Deal Review Lock Configuration** screen opens.

---

### Step 2: Load deal review periods

1. In the **Lock Configuration** section, select the month that you want to review.
2. Click `Load` to display available deal periods.

      ![deal_review_lock](../images/deal_review_lock_configuration_2.png)

3. Review the displayed periods before applying the lock.

---

### Step 3: Lock a deal review period

1. Select the required month from the grid.
2. Click `Lock`.

      ![lock](../images/deal_review_lock_configuration_3.png)

3. Verify that the selected month is locked successfully.
4. Verify that all previous months up to the selected month are locked automatically.
5. Review the updated lock status in the grid.

---

### Step 4: Unlock a deal review period

1. Select the locked month from the grid.
2. Click `Unlock`.
3. Verify that the selected period is unlocked successfully.
4. Confirm that authorized users can update deal records for the unlocked period.

---

### Step 5: Review lock history

1. Review the lock history displayed in the left-side grid.
2. Verify the following information for each lock or unlock action:

      - Status
      - Created By
      - Created On

      ![status](../images/deal_review_lock_configuration_4.png)

3. Use the history information to review lock activity and audit changes.

    !!! note "Note"
        When a month is locked in the **Deal Review Lock Configuration** screen, the system automatically locks all previous months. Users cannot modify deal records associated with locked periods through the **Deal Management** screen until the period is unlocked.

---

## Key points

- Deal review locks prevent modifications to finalized deal records.
- Locking a month automatically locks all previous months.
- Locked periods cannot be modified through the **Deal Management** screen.
- Authorized users can unlock previously locked periods when required.
- Lock history provides visibility into lock and unlock activities.
- Deal review locks support settlement, invoicing, reporting, and auditing processes.
- Locking completed periods helps maintain data integrity and financial accuracy.

---

## Summary

The **Deal Review Lock Configuration** screen enables authorized users to lock and unlock deal records for selected accounting periods. By protecting finalized deal information from further modification, organizations can maintain accurate settlement, invoicing, reporting, and reconciliation data. The lock history and automated period controls help ensure transparency, accountability, and data integrity across downstream business processes.

---