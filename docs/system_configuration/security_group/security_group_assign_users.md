# Assign users to a security group

Assigning users to a security group are used to control which users can access specific screens, workflows, and operational functionality within the application. By associating users with security groups, organizations can standardize access management and enforce role-based security across operational processes.

The **Security Group - Assign Users** screen in nGenue is used to assign or remove users from configured security groups. The screen provides a matrix-style layout where users and groups can be managed through checkbox-based assignments.

Proper security group assignment helps organizations maintain controlled access, improve operational security, and simplify permission-management workflows.

---

## Business benefits

* Simplifies user-access administration using group-based assignments.  
* Supports role-based access-control workflows.  
* Improves consistency in operational security management.  
* Reduces manual permission-management activities.  
* Helps organizations maintain controlled and auditable user access.  

---

## Prerequisites

Before assigning users to a security group, ensure that:

* You have permission to access the **Security Group - Assign Users** screen.  
* [Security users](./security_user_configuration.md) are configured.  
* [Security groups](./security_group_configuration.md) are configured.  
* Organizational access-control requirements are reviewed before assigning users to security groups.  

---

## Procedure to assign users to a security group

### Step 1: Access the Security Group - Assign Users screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon.  
3. Enter *Security Group* in the search bar.  
4. Select `Security Group - Assign Users` from the results.  

     ![security_group_assign_users](./images/security_group_assign_users_1.png)

5. The **Security Group - Assign Users** screen opens.  

---

### Step 2: Assign users to a security group

1. Review the assignment matrix displayed on the screen.  

     * Rows represent configured security users.  
     * Columns represent configured security groups.  

2. To assign a user to a security group, select the corresponding `checkbox` where the user row and security group column intersect.  

3. To remove a user from a security group, clear the corresponding `checkbox`.  

4. Click the `Save` icon to apply the **Save Group Membership** changes.  

     ![security_group_assign_users_screen](./images/security_group_assign_users_2.png)

5. The system updates the user-group membership assignments.  

---

### Step 3: Verify assigned users (optional)

1. Navigate to the **Security Group - Configuration** screen.  

2. Select the required security group.  

3. Open the `Users` tab.  

4. Review the users associated with the selected [security group](./security_group_configuration.md).  

The **Users** tab displays all users currently assigned to the selected security group and helps administrators verify group-level membership assignments.

!!!note "Note"
    Users assigned to the **Full Access** security group have unrestricted access to all screens and operational functionality within the application.

---

## Key points

* Security group assignments control user access across operational workflows and screens.  
* Assign users only to the groups required for their operational responsibilities.  
* Review group memberships regularly to maintain accurate access-control structures.  
* Avoid assigning unnecessary security access to users.  
* Users assigned to the **Full Access** security group have unrestricted application access.  
* The assignment matrix simplifies group-level user-management workflows.  

---

## Summary

The **Security Group - Assign Users** screen is used to associate users with configured security groups within nGenue.

By assigning users to appropriate security groups, organizations can simplify access-control management, maintain operational security, and support role-based permission workflows throughout the application.

---