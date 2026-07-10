# Configure department

Departments are used to represent internal business units within **nGenue** such as sales, service, scheduling, operations, accounting, or workflow-management teams. Departments help organize employees, control workflow participation, manage operational access, and support functional segregation across the application.

The **Department** screen in **nGenue** is used to create, manage, update, and maintain department records associated with operational workflows, employee assignments, security permissions, commissions, and business-process routing activities.

Proper department configuration helps organizations maintain structured operational ownership, improve workflow control, and ensure users receive the appropriate functional access within the application. :contentReference[oaicite:0]{index=0}

---

## Business benefits

* Supports structured organizational and operational segmentation.  
* Improves employee assignment and workflow ownership management.  
* Controls department-level participation in operational workflows.  
* Supports department-specific security and access-control configuration.  
* Helps maintain operational consistency across business functions.  
* Improves reporting and departmental workflow traceability.  

---

## Prerequisites

Before configuring a department, ensure that:

* You have permission to add or modify records in the **Department** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* Organizational department structures and operational responsibilities are reviewed before configuration.  

---

## Procedure to configure department

### Step 1: Access the Department screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Department* in the search bar.  
3. Select `Department` from the results.  

     ![department](../../system_configuration/images/department_nav.png)

4. The **Department** screen opens.  

5. Review the available sections on the screen:

     * **Department Selection**: Displays configured department records available within the application. This section is used to search, review, and select departments for modification or review.  

     * **Department Configuration**: Displays detailed configuration information associated with the selected department and is used to create, update, or manage department records.  

         ![department](../../system_configuration/images/department_screen.png)

---

### Step 2: Add a department

1. In the **Department Configuration** section, click the `Add a Department Record` icon.  

2. In the **General** tab, complete the following fields:

     * **Department Name**: Enter the name associated with the department. This value becomes available for employee assignment, workflow participation, operational routing, and reporting activities.  

     * **Enable for Sales**: Select this checkbox to allow the department to participate in sales-related workflows such as pricing, deal management, commissions, and customer acquisition activities.  

     * **Enable for Service**: Select this checkbox to allow the department to participate in service-related workflows and operational service-management activities.  

     * **Login Comments**: Enter internal notes, comments, or operational details associated with the department record.  

         ![department](../../system_configuration/images/department_gen.png)

3. Open the **Security** tab and configure the required security permissions associated with the department.  

4. Review the available permissions:

     * **Read**: Allows users associated with the department to view operational records and related application data.  

     * **Edit**: Allows users associated with the department to modify operational records and related application data.  

     * **Delete**: Allows users associated with the department to remove operational records and related application data.  

         ![department](../../system_configuration/images/department_security.png)

5. Click the `Save Changes to Current Department` icon to store the configuration.  

6. The system creates and stores the new department record.  

---

### Step 3: Edit a department (optional)

1. In the **Department Selection** section, select the required department record.  

2. Click the `Edit Current Department` icon.  

3. Update the required fields such as:

     * Department name  
     * Sales or service participation settings  
     * Security permissions  
     * Internal comments and operational notes  

4. Click the `Save Changes to Current Department` icon to apply the updates.  

5. The system updates the selected department record.  

---

### Step 4: Delete a department (optional)

1. In the **Department Selection** section, select the required department record.  

2. Click the `Delete Current Department Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected department record.  

    !!!note "Note"
        Departments currently assigned to employees or referenced within operational workflows may not be eligible for deletion.

---

## Department screen elements

The **Department** screen includes toolbar icons used to manage department records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![Add Record](../../getting_started/images/icons/add_record_icon.png) | Add a Department Record | Creates a new department record within the application. |
| ![Edit Record](../../getting_started/images/icons/edit_record_icon.png) | Edit Current Department | Opens the selected department record for modification. |
| ![Save](../../getting_started/images/icons/save_icon.png) | Save Changes to Current Department | Saves newly created or modified department records. |
| ![Cancel](../../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to Current Department Record | Discards unsaved changes associated with the current department record. |
| ![Delete](../../getting_started/images/icons/delete_icon.png) | Delete Current Department Record | Permanently removes the selected department record from the application. |

These toolbar actions are available directly within the **Department** screen.

---

## Key points

* Departments help organize employees and operational responsibilities within the application.  
* Departments can participate in sales workflows, service workflows, or both.  
* Department-level permissions help control operational access to application functionality.  
* Security settings determine whether users can view, modify, or delete operational data.  
* Review department configurations regularly to maintain operational accuracy and security compliance.  
* Departments associated with active employees or workflows may not be eligible for deletion.  

---

## Summary

The **Department** screen is used to create, manage, and maintain internal department structures within **nGenue**.

By configuring departments with operational participation settings and security permissions, organizations can improve workflow ownership, control functional access, support employee assignment workflows, and maintain structured operational segmentation throughout the application.

---