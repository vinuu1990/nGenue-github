# Configure form security

Form security is used to control how users interact with application screens and operational functionality within nGenue. By assigning permission levels at the form level, organizations can ensure that users only access the functionality required for their operational responsibilities.

The **Form Security - Configuration** screen in nGenue is used to assign **Read** or **Write** permissions to users associated with configured security groups. These permissions determine whether users can only view information or perform operational actions such as creating, updating, and deleting records.

Proper form security configuration helps organizations maintain operational control, enforce role-based access policies, and improve application security across operational workflows.

---

## Permission types

The following permission types are available within form security configuration:

* **Read**: Allows users to view application screens and records without modification access.  

* **Write**: Allows users to view, create, update, and delete records within the assigned application screens.  

---

## Business benefits

* Supports controlled access to operational screens and workflows.  
* Helps enforce role-based security and permission-management policies.  
* Reduces unauthorized access to operational functionality.  
* Improves consistency in application-level security management.  
* Helps organizations maintain secure and auditable operational access.  

---

## Prerequisites

Before configuring form security, ensure that:

* You have permission to access the **Form Security - Configuration** screen.  
* [Security users](./security_user_configuration.md) are configured.  
* [Security groups](./security_group_configuration.md) are configured and assigned.  
* Organizational access-control requirements are reviewed before assigning form-level permissions.  

---

## Procedure to configure form security

### Step 1: Access the Form Security - Configuration screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon.  
3. Enter *Form Security* in the search bar.  
4. Select `Form Security - Configuration` from the results.  

     ![form_security](./images/form_security.png)

5. The **Form Security - Configuration** screen opens.  

6. Review the available sections on the screen:

     * **Form Permission Assignment**: Used to search, select, and manage security groups associated with form-level permissions.  

     * **Assigned Users**: Displays users associated with the selected security group.  

     * **Assigned Permissions**: Displays application screens and configured permission levels associated with the selected security group.  
         
         ![form_permission_assignment](./images/form_security_1.png)

---

### Step 2: Configure form-level permissions

1. In the **Form Permission Assignment** section, select the required [security group](./security_group_configuration.md) from the dropdown list.  

     ![security_group_drop_down](./images/form_security_2.png)

2. Review the users displayed in the **Assigned Users** section.  

3. In the **Assigned Permissions** section, locate the required application screen or operational form.  

4. Assign one of the following permission levels:

     * **Read**: Allows users to view the screen without modification privileges.  

     * **Write**: Allows users to view, create, update, and delete records associated with the screen.  

5. Click the `Save Permissions` icon to apply the permission changes.  

     ![save_permissions](./images/form_security_3.png)

6. The system saves the updated form-level permissions for the selected security group.  

     !!!note "Note"
          Form-level permissions help ensure that users only receive the access required to perform their operational responsibilities while maintaining application security and operational control.

---

## Key points

* Form security controls user interaction with application screens and operational workflows.  
* Assign permissions based on operational roles and responsibilities.  
* Use **read** access for view-only operational users.  
* Assign **write** access only when modification privileges are required.  
* Review form-level permissions regularly to maintain secure access-control structures.  
* Avoid granting unnecessary modification access to operational users.  

---

## Summary

The **Form Security - Configuration** screen is used to manage form-level access permissions for users associated with configured security groups within nGenue.

By assigning **read** and **write** permissions to operational screens, organizations can maintain secure and controlled access to application functionality while supporting role-based operational workflows and security management processes.

---