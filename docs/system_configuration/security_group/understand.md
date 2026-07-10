# Understand security

Security is used to control user access to application screens, functions, and data within the system. It ensures that users can perform only the actions permitted for their operational role while maintaining data integrity and controlled access across the application.

The security functionality in **nGenue** uses a layered access control model that combines **Security Groups**, **Security Users**, screen-level permissions, and form-level read/write access. These configurations are used to manage how users interact with application modules and data.

This functionality helps organizations maintain controlled access, support operational responsibilities, enforce permission boundaries, and manage access consistently across the application.

---

## Business benefits

* Centralizes user and permission management.
* Supports role-based access control across operational teams.
* Restricts unauthorized access to screens and data.
* Helps maintain data integrity and operational control.
* Supports audit and compliance requirements through structured permission management.

---

## Key concepts

### Security users

Security users represent individual application users who require access to the system.

Security users are used to:

* Authenticate access to the application.
* Associate users with security groups.
* Apply user-level permissions and restrictions.
* Control access to screens and operational functions.

Each user can belong to one or more security groups depending on operational responsibilities.

---

### Security groups

Security groups are used to organize users based on functional roles or operational responsibilities.

Security groups support the following functionality:

* Assign permissions collectively to multiple users.
* Simplify security administration and maintenance.
* Provide role-based access management.
* Control access to screens and application functions.

Instead of assigning permissions individually to each user, administrators can assign permissions at the group level.

---

### Screen-level permissions

Screen-level permissions control which application screens are accessible to a security group.

The **Security Group - Assign Permission** screen is used to:

* Assign screens to security groups.
* Control which modules users can access.
* Restrict visibility of application functionality.
* Manage operational access boundaries.

When a screen is assigned to a security group, all users within that group receive access to the screen.

Members of the **Full Access** group automatically receive unrestricted access across application screens.

---

### Form-level security

Form-level security provides additional control over user actions within individual screens.

The **Form Security - Configuration** screen is used to assign:

* **Read** access
* **Write** access

This functionality supports the following:

* **Read access**: Allows users to view records without modifying data.
* **Write access**: Allows users to create, update, and delete records.
* User-level permission overrides within a security group.
* Fine-grained control over operational capabilities.

This layered approach allows organizations to control both screen access and user actions within the screen.

---

## Key features of security management

* **Centralized access control**: Manage users, groups, and permissions from centralized security screens.

* **Role-based security**: Assign users to groups based on operational functions and responsibilities.

* **Granular permissions**: Configure both screen-level and user-level permissions.

* **Read/write flexibility**: Restrict users to view-only access or provide full modification privileges.

* **Permission inheritance**: Allow users to inherit permissions from assigned security groups.

* **Full access control**: Provide designated users or groups unrestricted application access.

* **Audit support**: Maintain visibility into configured permissions and access structures.

* **Scalability**: Add new users, groups, and permissions without redesigning the security structure.

---

## Rules and precedence

The security model follows defined precedence rules when multiple permissions apply to the same user.

* **Full Access** and **System Admin** users always receive unrestricted access.

* **Read-only** permissions restrict users to viewing records without modification capability.

* **Write** permissions override **Read-only** permissions when both exist.

* When users belong to multiple groups, the higher permission level takes precedence.

* Group-level **Full Access** overrides user-level form restrictions.

These precedence rules help ensure consistent permission behavior across the application.

---

## How security works

The security workflow typically follows these steps:

1. Create security users.
2. Create security groups based on operational roles.
3. Assign users to security groups.
4. Configure screen-level permissions using the **Security Group - Assign Permission** screen.
5. Configure form-level read/write permissions using the **Form Security - Configuration** screen.
6. Validate user access and operational permissions.

This process helps ensure that users receive the appropriate level of access required for their responsibilities.

---

## Example scenario

Consider a scenario where an organization wants to configure access for accounting users.

1. Create a security group named **Accounting**.
2. Assign accounting users to the group.
3. Grant access to billing, invoices, GL transactions, and reconciliation screens.
4. Configure write access for senior accounting users.
5. Configure read-only access for audit users.

This configuration allows accounting users to access only the screens and actions required for their operational responsibilities.

---

## Key points

* Security controls user access to screens, functions, and data.
* Security groups simplify permission management for multiple users.
* Screen-level permissions control module access.
* Form-level permissions control user actions within screens.
* Read and write permissions support controlled operational access.
* Permission precedence rules determine how overlapping permissions are resolved.
* Full Access users receive unrestricted application access.
* Proper security configuration supports operational control and compliance requirements.

---

## Summary

Security is used to manage user access and operational permissions across the application.

The security functionality in **nGenue** supports this process through security users, security groups, screen-level permissions, and form-level read/write access controls.

This layered security model helps organizations maintain controlled access, operational flexibility, and consistent permission management throughout the application.

---
