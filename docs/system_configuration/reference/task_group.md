# Configure task group

Task groups are used to organize related task types under a common operational grouping within **nGenue**. These groups help streamline workflow management by associating employees with specific task categories, enabling efficient task routing, assignment, and operational ownership across the organization.

The **Task Group** screen in **nGenue** is used to create, manage, update, and maintain task-group records and associated task assignments. Task groups support workflow organization by linking task types and employees within structured operational categories.

Proper task-group configuration helps organizations improve workflow coordination, increase operational efficiency, and maintain better visibility into task-management responsibilities.

---

## Business benefits

* Supports structured workflow and task-management organization.  
* Improves task routing and assignment efficiency.  
* Helps organize operational responsibilities by task category.  
* Supports employee-based task ownership and accountability.  
* Improves workflow visibility and operational coordination.  
* Simplifies management of recurring operational tasks and assignments.  

---

## Prerequisites

Before configuring a task group, ensure that:

* You have permission to add or modify records in the **Task Group** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* Required employee records and task types are configured before assigning task-group details.  
* Organizational workflow and task-assignment requirements are reviewed before configuration.  

---

## Procedure to configure task group

### Step 1: Access the Task Group screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Task Group* in the search bar.  
3. Select `Task Group` from the results.  

     ![task_group](../images/task_group_1.png)

4. The **Task Group** screen opens.  

5. Review the available sections on the screen:

     * **Task Group**: Used to search, filter, and load configured task groups within the application.  

     * **Task Group Details**: Displays detailed configuration information associated with the selected task group and is used to create, update, or manage task-group assignments.  

         ![task_group](../images/task_group_2.png)

---

### Step 2: Add a task group

1. In the **Task Group Details** section, click the `Add a Record` icon.  

     ![task_group](../images/task_group_3.png)

2. Complete the following fields:

     * **Group ID**: Displays the system-generated internal identifier associated with the task-group record.  

     * **Group Name**: Enter the descriptive name associated with the task group. This value is used throughout workflow-management and task-assignment activities.  

3. Click the `Save Changes to Current` icon to store the configuration.  

     ![task_group](../images/task_group_4.png)

4. The system creates and stores the new task-group record.  

---

### Step 3: Assign task types to a task group

1. In the **Task Group Details** section, click the `Add Task Group Details` icon.  

2. Complete the following fields:

     * **Task Type**: Select the task type associated with the task group. This determines the operational activity category assigned to the group.  

     * **Employee Name**: Select the employee responsible for handling the selected task type within the task group.  

3. Click the `Save Task Group Details` icon to finalize the configuration.  

4. The system associates the selected task type and employee with the configured task group.  

---

### Step 4: Edit a task group (optional)

1. In the **Task Group** section, select the required task-group record.  

2. Click the `Edit Current Task Group` icon.  

3. Update the required fields such as:

     * Task-group name  
     * Task assignments  
     * Employee associations  
     * Workflow-management details  

4. Click the `Save Changes to Current Task Group` icon to apply the updates.  

5. The system updates the selected task-group record.  

---

### Step 5: Delete a task group (optional)

1. In the **Task Group** section, select the required task-group record.  

2. Click the `Delete Current Task Group Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected task-group record.  

    !!!note "Note"
        Task groups currently associated with active workflows, operational tasks, or employee assignments may not be eligible for deletion.

---

## Task group screen elements

The **Task Group** screen includes toolbar icons used to manage task-group records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![alt text](../images/icons/add_record_icon.png) | Add a Task Group Record | Creates a new task-group record within the application. |
| ![alt text](../images/icons/edit_record_icon.png) | Edit Current Task Group | Opens the selected task-group record for modification. |
| ![alt text](../images/icons/save_icon.png) | Save Changes to Current Task Group | Saves newly created or modified task-group records. |
| ![alt text](../images/icons/edit_current_icon.png) | Cancel Changes to Task Group Record | Discards unsaved changes associated with the current task-group record. |
| ![alt text](../images/icons/delete_icon.png) | Delete Current Task Group Record | Permanently removes the selected task-group record from the application. |

These toolbar actions are available directly within the **Task Group** screen.

---

## Key points

* Task groups help organize related task types under structured operational categories.  
* Employees can be assigned to task groups based on workflow responsibilities.  
* Task-group configuration improves workflow coordination and operational accountability.  
* Task assignments help streamline routing and task-management activities.  
* Review task-group configurations regularly to maintain workflow accuracy and operational efficiency.  
* Avoid deleting task groups currently associated with active workflows or operational assignments.  

---

## Summary

The **Task Group** screen is used to create, manage, and maintain operational task-group structures within **nGenue**.

By configuring task groups and associating task types with employees, organizations can improve workflow organization, streamline task routing, support operational accountability, and maintain efficient task-management processes throughout the application.

---