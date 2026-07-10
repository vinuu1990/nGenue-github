# Configure prospect status

A prospect status defines the lifecycle stage of a prospect within nGenue. Prospect statuses help users track where a prospect stands in the sales or onboarding process, such as newly created, accepted, rejected, or moved to the next business stage.

The **Prospect Status** screen allows users to create, edit, save, and delete prospect status records used across prospect-related workflows.

!!!note
    Prospect statuses created in this configuration are available in the **Prospect Status** field on the [**Prospect Quote Engine (PQE)**](../prospect_creation.md) screen. This helps maintain consistent status tracking, improves visibility into prospect progress, and supports structured management of the prospect lifecycle.

---

## Business benefits

* Standardizes prospect lifecycle tracking across the application.
* Helps users identify the current stage of each prospect.
* Supports consistent status updates in the **Prospect Quote Engine (PQE)** screen.
* Improves visibility into prospect progress from creation to acceptance.
* Enables automatic status assignment when a prospect is created or accepted.
* Helps maintain an organized and controlled prospect-management workflow.

---

## Prerequisites

Before configuring a prospect status, ensure that:

* You have permission to add or modify records in the **Prospect Status** screen. 
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.

---

## Procedure to configure prospect status

### Step 1: Access the Prospect Status screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon and enter `Prospect Status` in the search bar.
3. Select `Prospect Status` from the search results.
       
      ![prospect_status_search](../images/prospect_status_1.png)

4. The **Prospect Status** screen opens.

5. Review the available screen sections:

      * **Status Selection**: Displays the list of existing prospect status records.
      * **Status Configuration**: Allows users to create, edit, save, and delete prospect status records.

           ![prospect_status](../images/prospect_status.png)

---

### Step 2: Create a prospect status

1. In the **Status Configuration** section, click the `Add a Prospect Status Record` icon.

2. Enter the required details:

      * **Prospect Status**: Enter a descriptive name for the prospect status.
      * **Flow Order**: Enter a numeric value to define the position of the prospect status in the prospect lifecycle sequence.

3. Configure the default behavior for the prospect status:

      * **Is Default on Create**: Enable this option to automatically assign the status when a new prospect is created.
      * **Is Default When Accepted**: Enable this option to automatically assign the status when a prospect is accepted.

           ![status_configuration](../images/prospect_status_2.png)

4. Click the `Save Changes to Current Prospect Status` icon to save the prospect status record.

---

### Step 3: Edit a prospect status

1. Select the prospect status from the **Status Selection** section.
2. Click the `Edit Current Prospect Status` icon.
3. Update the required details in the **Status Configuration** section.
4. Click the `Save Changes to Current Prospect Status` icon to apply the updates.

---

### Step 4: Delete a prospect status

1. Select the prospect status from the **Status Selection** section.
2. Click the `Delete Current Prospect Status Record` icon.
3. Confirm the deletion, if prompted.

---

## Prospect Status screen elements

| Icon | Icon Name | Description |
|------|-----------|-------------|
| ![Add Record](../../getting_started/images/icons/add_record_icon.png) | Add a Prospect Status Record | Creates a new prospect status record. |
| ![Edit Record](../../getting_started/images/icons/edit_record_icon.png) | Edit Current Prospect Status | Opens the selected prospect status record for modification. |
| ![Save](../../getting_started/images/icons/save_icon.png) | Save Changes to Current Prospect Status | Saves the new or updated prospect status record. |
| ![Cancel](../../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to Prospect Status Record | Discards unsaved changes made to the prospect status record. |
| ![Delete](../../getting_started/images/icons/delete_icon.png) | Delete Current Prospect Status Record | Permanently removes the selected prospect status record. |


---

## Key points

* Prospect statuses define the lifecycle stages used to track prospects in nGenue.
* Prospect statuses appear in the **Prospect Status** field on the **Prospect Quote Engine (PQE)** screen.
* **Flow Order** controls the sequence in which prospect statuses appear or progress.
* **Is Default on Create** determines the status assigned to newly created prospects.
* **Is Default When Accepted** determines the status assigned when a prospect is accepted.
* Delete prospect statuses carefully to avoid removing statuses that may be used in active prospect workflows.

---

## Summary

Prospect status configuration helps organizations define and manage the stages used to track prospects throughout the sales and onboarding lifecycle.

By configuring prospect statuses with flow order and default behavior, users can maintain consistent prospect tracking, support structured lifecycle management, and ensure the correct statuses are available in the **PQE** screen.

---