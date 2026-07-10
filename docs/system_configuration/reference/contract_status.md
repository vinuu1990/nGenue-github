# Configure contract status

Contract statuses are used to define the lifecycle stages of customer contracts within **nGenue**. Each status represents a specific stage in the contract workflow, such as draft, pending approval, active, expired, or terminated. These statuses help determine how contracts are processed across sales, operations, billing, reporting, and downstream workflow activities.

The **Contract Status** screen in **nGenue** is used to create, manage, update, and maintain contract status records used throughout the application. Proper contract status configuration helps organizations control workflow progression, prevent premature operational processing, and maintain consistent contract lifecycle management.

Maintaining structured contract statuses improves operational visibility and ensures contracts move through the correct business and approval workflows.

---

## Business benefits

* Standardizes contract lifecycle management workflows.  
* Supports controlled contract progression across operational stages.  
* Prevents incorrect or premature billing and operational processing.  
* Improves visibility into contract workflow status.  
* Supports downstream sales, billing, reporting, and operational processes.  

---

## Prerequisites

Before configuring contract status, ensure that:

* You have permission to add or modify records in the **Contract Status** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed. 
* Organizational contract workflow and lifecycle requirements are reviewed before configuring contract statuses.  

---

## Procedure to configure contract status

### Step 1: Access the Contract Status screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Contract Status* in the search bar.  
3. Select `Contract Status` from the results.  

     ![contract_status](../../system_configuration/images/contract_status_nav.png)

4. The **Contract Status** screen opens.  

5. Review the available sections on the screen:

     * **Status Type Selection**: Displays all configured contract statuses available within the application. This section is used to search, review, and select contract statuses for modification or review.  

     * **Status Type Configuration**: Displays detailed configuration information associated with the selected contract status and is used to create, update, or manage contract status records.  

         ![contract_status](../../system_configuration/images/contract_status_screen.png)

---

### Step 2: Add a contract status

1. In the **Status Type Configuration** section, click the `Add a Contract Status Type Record` icon.  

2. Complete the following fields:

     * **Status ID**: Displays the system-generated internal identifier associated with the contract status record.  

     * **Sequence Order**: Specify the sequence in which the contract status appears within workflow progression and operational processing activities.  

     * **Status Name**: Enter the descriptive name associated with the contract lifecycle stage, such as *Draft*, *Pending Approval*, *Active*, *Expired*, or *Terminated*.  

3. Click the `Save Changes to Current Contract Status Type` icon to store the configuration.  

     ![contract_status](../../system_configuration/images/contract_status_config.png)

4. The system creates and stores the new contract status record.  

---

### Step 3: Edit a contract status (optional)

1. In the **Status Type Selection** section, select the required contract status record.  

2. Click the `Edit Current Contract Status Type` icon.  

3. Update the required fields such as:

     * Sequence order  
     * Status name  
     * Workflow progression details  

4. Click the `Save Changes to Current Contract Status Type` icon to apply the updates.  

5. The system updates the selected contract status record.  

---

### Step 4: Delete a contract status (optional)

1. In the **Status Type Selection** section, select the required contract status record.  

2. Click the `Delete Current Contract Status Type Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected contract status record.  

!!!note "Note"
    Contract statuses currently associated with active contracts or operational workflows should not be deleted until all dependent processes are completed.

---

## Contract status screen elements

The **Contract Status** screen includes toolbar icons used to manage contract status records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![Add Record](../../getting_started/images/icons/add_record_icon.png) | Add a Contract Status Type Record | Creates a new contract status record within the application. |
| ![Edit Record](../../getting_started/images/icons/edit_record_icon.png) | Edit Current Contract Status Type | Opens the selected contract status record for modification. |
| ![Save](../../getting_started/images/icons/save_icon.png) | Save Changes to Current Contract Status Type | Saves newly created or modified contract status records. |
| ![Cancel](../../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to Current Contract Status Type Record | Discards unsaved changes associated with the current contract status record. |
| ![Delete](../../getting_started/images/icons/delete_icon.png) | Delete Current Contract Status Type Record | Permanently removes the selected contract status record from the application. |

These toolbar actions are available directly within the **Contract Status** screen.

---

## Key points

* Contract statuses control workflow progression across contract lifecycle stages.  
* Sequence order determines how statuses appear and progress operationally.  
* Status names should clearly represent contract lifecycle stages.  
* Proper status configuration helps prevent incorrect operational processing.  
* Review contract statuses regularly to maintain workflow accuracy.  
* Avoid deleting statuses currently associated with active contracts or downstream workflows.  

---

## Summary

The **Contract Status** screen is used to create, manage, and maintain contract lifecycle statuses within **nGenue**.

By configuring structured contract statuses, organizations can control contract progression, improve operational workflow management, and support accurate billing, reporting, and downstream operational processing throughout the contract lifecycle.

---