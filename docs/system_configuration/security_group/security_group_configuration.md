# Manage security groups

Security groups are used to organize users based on operational roles, responsibilities, or access-control requirements within the application. Grouping users into security groups simplifies permission management, standardizes access assignment, and supports role-based security administration across operational workflows.

The **Security Group - Configuration** screen in nGenue is used to create, manage, update, and maintain user groups associated with application security and access-control workflows. Each security group can contain multiple users and can later be associated with permissions, forms, and operational access configurations.

Maintaining structured security groups helps organizations improve access consistency, reduce administrative overhead, and support scalable user-management processes throughout the application.

---

## Business benefits

* Simplifies user-access and permission-management workflows.  
* Supports standardized role-based access-control processes.  
* Reduces repetitive permission assignment activities.  
* Improves consistency in operational security administration.  
* Supports scalable user and permission management across the application.  

---

## Prerequisites

Before configuring a security group, ensure that:

* You have permission to add or modify records in the **Security Group - Configuration** screen.  
* Required user-management and security configurations are already established.  
* Organizational role and access-control requirements are reviewed before creating security groups.  

---

## Procedure to configure a security group

### Step 1: Access the Security Group - Configuration screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon.  
3. Enter *Security Group* in the search bar.  
4. Select `Security Group - Configuration` from the results.  

       ![security_group](./images/security_group_1.png)

5. The **Security Group - Configuration** screen opens. 

6. This screen includes toolbar icons used to manage security group records.

      | Icon | Icon Name | Description |
      |------|-------------|-------------|
      | ![alt text](../../getting_started/images/icons/add_record_icon.png) | Add a User Group Record | Creates a new security group record within the application. |
      | ![alt text](../../getting_started/images/icons/edit_record_icon.png) | Edit Current Users Group | Opens the selected security group record for modification. |
      | ![alt text](../../getting_started/images/icons/save_icon.png) | Save Changes to Current Users Group | Saves newly created or modified security group records. |
      | ![alt text](../../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to User Group Record | Discards unsaved changes associated with the selected security group record. |
      | ![alt text](../../getting_started/images/icons/delete_icon.png) | Delete Current User Group Record | Permanently removes the selected security group record from the application. |

6. Review the available sections on the screen:

       * **User Group Selection**: Displays all configured security groups available within the application. This section is used to search, review, and select security group records for modification or review.  

       * **User Group Details**: Displays detailed configuration information associated with the selected security group and is used to create, modify, or manage group-level settings.
      ![security_group_screen](./images/security_group_2.png)

7. Review the available tabs in the **User Group Details** section:

       * **General**: Used to configure and maintain security group information such as group name and description.  

       * **Users**: Displays the users associated with the selected security group. This tab is read-only and is primarily used for verification and review purposes.  


---

### Step 2: Add a security group

1. In the **User Group Details** section, open the **General** tab.  

2. Click the `Add a User Group Record` icon.  

       ![user_group_details](./images/security_group_3.png)

3. Complete the following fields:

     * **Name**: Enter a unique and meaningful name used to identify the security group within the application.

     * **Description**: Enter a detailed description explaining the purpose, operational responsibility, or access-control function associated with the security group.  

4. Click the `Save Changes to Current Users Group` icon to save the security group record.  

       ![save_change_to_current_users_group](./images/security_group_4.png)

5. The system creates and stores the new security group.  

6. Open the **Users** tab to review users associated with the selected security group.  

       ![users_tab](./images/security_group_5.png)

The **Users** tab displays a read-only list of users assigned to the selected security group. This information helps administrators verify group membership and review user assignments associated with access-control workflows.

---

### Step 3: Edit a security group (optional)

1. In the **User Group Selection** section, select the required security group.  

2. Click the `Edit Current Users Group` icon.  

3. Update the following fields as required:

       * **Name**: Modify the security group name if organizational naming standards or operational requirements change.  

       * **Description**: Update the description associated with the security group to reflect revised operational responsibilities or access-control usage.  

4. Click the `Save Changes to Current Users Group` icon to apply the updates.  

     ![save_changes_to_current_users_group](./images/security_group_6.png)

5. The system updates the selected security group record.  

6. To discard unsaved updates, click the `Cancel Changes to User Group Record` icon.  

     ![cancel_changes_to_user_group_record](./images/security_group_7.png)

---

### Step 4: Delete a security group (optional)

1. In the **User Group Selection** section, select the required security group.  

2. Click the `Delete Current User Group Record` icon.  

3. In the confirmation window, click `Yes` to continue.  

     ![delete_current_user](./images/security_group_8.png)

4. The system permanently removes the selected security group record.  

    !!!note "Note"
        Avoid deleting security groups currently associated with active users, permissions, or operational access-control workflows. Review group assignments before deletion.

---

## Key points

* Security groups simplify user-access and permission-management workflows.  
* Group users based on operational roles, departments, or access requirements.  
* Use meaningful and standardized names for security groups.  
* The **Users** tab provides read-only visibility into assigned group members.  
* Review security groups regularly to maintain accurate access-control structures.  
* Avoid deleting groups currently associated with active users or operational permissions.  

---

## Summary

The **Security Group - Configuration** screen is used to create, manage, and maintain security groups within nGenue.

By organizing users into structured security groups, organizations can simplify access-control administration, improve security consistency, and support scalable role-based permission-management workflows throughout the application.

---