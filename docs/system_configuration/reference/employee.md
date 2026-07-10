# Configure employee

Employees represent the individuals who interact with operational, accounting, trading, scheduling, service, and workflow-management processes within **nGenue**. Employee records are used throughout the application to manage workflow ownership, reporting structures, permissions, approvals, risk controls, commissions, and operational accountability.

The **Employee** screen in **nGenue** is used to create, manage, update, and maintain employee records associated with operational workflows and system activities. Employee configuration includes identity details, accounting settings, risk limits, commission structures, authentication settings, and company-role assignments.

Proper employee configuration helps organizations maintain accurate operational ownership, improve workflow traceability, support security management, and ensure business activities are correctly attributed throughout the application lifecycle.

---

## Business benefits

* Supports structured employee and operational ownership management.  
* Improves workflow traceability and accountability across operational activities.  
* Supports commission-management and accounting workflows.  
* Enables role-based operational and security configuration.  
* Supports risk-limit assignment and operational exposure control.  
* Improves auditability and operational reporting accuracy.  

---

## Prerequisites

Before configuring an employee, ensure that:

* You have permission to add or modify records in the **Employee** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed. 
* [LDC](../../ldcs/ldcs_configure.md) configurations are completed and active.  
* [LDC rate/rider](../../ldcs/ldcs_rider/configure_ldcs_riders.md) configurations are completed and active.  
* Required departments and operational roles are configured.  
* Commission structures and operational rules are reviewed before employee setup.  
* SQL or Windows authentication settings are available if authentication integration is required.  
* Risk-limit structures and supply-region configurations are established before assigning exposure limits.  

---

## Procedure to configure employee

### Step 1: Access the Employee screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Employee* in the search bar.  
3. Select `Employee` from the results.  

     ![employee](../../system_configuration/images/employee_nav.png)

4. The **Employee** screen opens.  

5. Review the available sections on the screen:

     * **Employee Selection**: Displays employee records available within the application and provides filtering and sorting options to search and review employee information.  

     * **Employee Configuration**: Displays detailed employee information and is used to create, update, or manage employee records.  

6. Review the available options within the **Employee Selection** section:

     * **Include**: Filters employee records based on active, inactive, or all employee statuses.  

     * **List Only**: Displays filtered employee records based on selected criteria.  

     * **Sort By**: Allows sorting employee records by first name, last name, employee number, department, or security level.  

7. Review the available tabs within the **Employee Configuration** section:

     * **Name**: Used to configure employee identity and contact information.  

     * **Accounting**: Used to configure accounting settings, commissions, departments, authentication settings, and accounting-related permissions.  

     * **Risk Limits**: Used to assign operational or exposure limits based on supply region and operational activity.  

     * **Company Role**: Used to assign organizational or operational roles associated with the employee.  

         ![employee](../../system_configuration/images/employee_screen.png)

---

### Step 2: Add an employee

1. In the **Employee Configuration** section, click the `Add an Employee Record` icon.  

2. In the **Name** tab, complete the following fields:

    | Field | Description |
    |------|-------------|
    | **nGenue** ID | Displays the unique internal identifier associated with the employee record. |
    | First Name | Enter the employee’s legal first name. |
    | Last Name | Enter the employee’s legal last name. |
    | Nickname | Enter the preferred display name used within operational screens and reports. |
    | Title | Enter the employee’s organizational or operational job title. |
    | Telephone | Enter the employee’s contact number used for operational communication. |
    | Ext | Enter the telephone extension associated with the employee. |
    | Fax | Enter the fax number associated with the employee, if applicable. |
    | E-Mail Address | Enter the employee’s email address used for notifications, approvals, workflow communication, and operational alerts. |

     ![employee](../../system_configuration/images/employee_name.png)

3. Open the **Accounting** tab and complete the following fields:

    | Field | Description |
    |------|-------------|
    | **nGenue** ID | Displays the unique internal identifier associated with the employee record. |
    | Status | Select whether the employee is active or inactive within accounting and operational workflows. |
    | Manager | Select the manager associated with the employee. |
    | Department | Select the department associated with the employee. |
    | Enable Commissions | Select this checkbox to allow commission calculations and commission-processing workflows for the employee. |
    | Direct Commission % (Sales Details) | Enter the commission percentage applied to sales or operational activities directly owned by the employee. |
    | Indirect Commission % (Sales Details) | Enter the commission percentage applied to activities indirectly supported by the employee. |
    | Threshold Amount | Enter the minimum amount required before commission calculations become applicable. |
    | SQL Auth Login Name | Enter the SQL-based authentication login associated with the employee, if applicable. |
    | Windows Auth User Name | Enter the Windows-based authentication user name associated with the employee for integrated authentication workflows. |
    | This Employee Is Supervisor | Select this checkbox to identify the employee as a supervisor within approval and operational-management workflows. |
    | This Employee Is Allowed to Void Invoices | Select this checkbox to allow the employee to void invoices within accounting workflows. |

     ![employee](../../system_configuration/images/employee_acc.png)

4. Open the **Risk Limits** tab and review or configure the following fields:

    | Field | Description |
    |------|-------------|
    | ID # | Displays the internal identifier associated with the employee risk-limit record. |
    | Supply Region | Select the supply region associated with the assigned operational or exposure limit. |
    | Limit Name | Displays the name associated with the configured operational or risk limit. |
    | Value | Enter the operational exposure or risk-limit value associated with the employee. |
    | UOM | Displays the unit of measure associated with the assigned risk-limit value. |
    | Currency | Displays the currency associated with the assigned operational exposure limit. |
    | Start Date | Select the effective start date associated with the assigned risk limit. |
    | End Date | Select the effective end date associated with the assigned risk limit. |
    | Date Modified | Displays the date when the risk-limit record was last modified. |
    | Modified By | Displays the user who last modified the risk-limit record. |

5. Open the **Company Role** tab and complete the following fields:

     * **Employee**: Displays the employee associated with the selected company role assignment.  

     * **Role ID**: Displays the system-generated identifier associated with the assigned organizational role.  

     * **Role Name**: Displays the descriptive name associated with the assigned operational or organizational role.  

6. Click the `Save Changes to Current Employee` icon to store the configuration.  

7. The system creates and stores the new employee record.  

---

### Step 3: Edit an employee (optional)

1. In the **Employee Selection** section, select the required employee record.  

2. Click the `Edit Current Employee` icon.  

3. Update the required fields such as:

     * Employee contact information  
     * Department and manager assignments  
     * Commission and accounting settings  
     * Risk-limit configurations  
     * Authentication settings  
     * Company-role assignments  

4. Click the `Save Changes to Current Employee` icon to apply the updates.  

5. The system updates the selected employee record.  

---

### Step 4: Delete an employee (optional)

1. In the **Employee Selection** section, select the required employee record.  

2. Click the `Delete Current Employee Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected employee record.  

    !!!note "Note"
        Employee records currently associated with operational workflows, accounting activities, commissions, approvals, or reporting structures may not be eligible for deletion.

---

## Employee screen elements

The **Employee** screen includes toolbar icons used to manage employee records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![Add Record](../../getting_started/images/icons/add_record_icon.png) | Add an Employee Record | Creates a new employee record within the application. |
| ![Edit Record](../../getting_started/images/icons/edit_record_icon.png) | Edit Current Employee | Opens the selected employee record for modification. |
| ![Save](../../getting_started/images/icons/save_icon.png) | Save Changes to Current Employee | Saves newly created or modified employee records. |
| ![Cancel](../../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to Current Employee Record | Discards unsaved changes associated with the current employee record. |
| ![Delete](../../getting_started/images/icons/delete_icon.png) | Delete Current Employee Record | Permanently removes the selected employee record from the application. |

These toolbar actions are available directly within the **Employee** screen.

---

## Key points

* Employee records control operational ownership, workflow participation, and organizational accountability.  
* Accounting settings support commissions, approvals, invoice void permissions, and departmental assignments.  
* Risk limits help control operational exposure and workflow restrictions.  
* Authentication settings support SQL-based and Windows-based login workflows.  
* Company roles help define operational responsibilities and organizational structure.  
* Review employee configurations regularly to maintain operational accuracy and security compliance.  
* Employee records associated with active workflows or operational processes may not be eligible for deletion.  

---

## Summary

The **Employee** screen is used to create, manage, and maintain employee records within **nGenue**.

By configuring employee identity information, accounting settings, commissions, operational permissions, authentication details, risk limits, and organizational roles, organizations can improve workflow accountability, maintain operational control, and support secure and structured business operations throughout the application lifecycle.

---


