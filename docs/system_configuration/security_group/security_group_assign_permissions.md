# Assign permissions to a security group

Security group permissions are used to control access to application screens and operational functionality within nGenue. By assigning permissions at the group level, organizations can standardize access-control management and reduce the need to configure permissions individually for each user.

The **Security Group - Assign Permission** screen in nGenue is used to assign or remove screen-level access permissions for configured security groups. The screen provides a matrix-style interface that allows administrators to manage access across multiple screens and groups from a centralized location.

Proper permission assignment helps organizations maintain operational security, enforce role-based access control, and ensure users only access the functionality required for their responsibilities.

---

## Business benefits

* Simplifies permission management through group-level access assignment.  
* Supports role-based access-control workflows.  
* Reduces repetitive user-level permission configuration activities.  
* Improves consistency in operational security management.  
* Helps maintain controlled and auditable access across application screens.  

---

## Prerequisites

Before assigning permissions to a security group, ensure that:

* You have permission to access the **Security Group - Assign Permission** screen.  
* [Security users](./security_user_configuration.md) are configured.  
* [Security groups](./security_group_configuration.md) are configured.  
* Organizational access-control requirements are reviewed before assigning permissions to security groups.  

---

## Procedure to configure security group permissions

### Step 1: Access the Security Group - Assign Permission screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon.  
3. Enter *Security Group* in the search bar.  
4. Select `Security Group - Assign Permission` from the results.  

     ![security_group_assign_permission](./images/security_group_assign_permission_1.png)

5. The **Security Group - Assign Permission** screen opens.  

---

### Step 2: Assign screens to security groups

1. Review the permission matrix displayed on the screen.  

     * Rows represent application screens and operational modules such as **End User**, **Contract**, **LDC**, and **Billing**.  

     * Columns represent configured [security groups](./security_group_configuration.md).  

2. To assign screen access to a security group, select the corresponding `checkbox` where the application screen row and security group column intersect.  

3. To remove screen access from a security group, clear the corresponding `checkbox`.  

4. Click the `Save` icon to apply the **Save Group Permission** changes.  

     ![security_group_assign_permissions](./images/security_group_assign_permission_2.png)

5. The system updates the security group permission assignments.  

    !!!note "Note"
        Assigning a screen to the **Full Access** security group provides unrestricted permissions for that screen, including view, create, modify, and delete access.

---

## Key points

* Security group permissions control access to application screens and operational workflows.  
* Assign permissions at the group level to simplify access-control management.  
* Use the permission matrix to quickly review and manage screen-level access assignments.  
* Grant permissions carefully to avoid unauthorized operational access.  
* Users assigned to the **Full Access** security group receive unrestricted screen access.  
* Review security permissions regularly to maintain accurate and secure access-control structures.  

---

## Summary

The **Security Group - Assign Permission** screen is used to manage screen-level access permissions for configured security groups within nGenue.

By assigning permissions at the group level, organizations can simplify access-control administration, maintain operational security, and support scalable role-based permission-management workflows throughout the application.

---