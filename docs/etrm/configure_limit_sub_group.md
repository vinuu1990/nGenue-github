#  Configure limit sub group

A **Limit Sub Group** categorizes records within a limit type to help organize and apply credit or risk thresholds to specific accounts, facilities, or transactions. Configuring limit sub groups provides finer control over credit and risk management by grouping related entities under a defined classification.

The **Limit Sub Group** screen allows you to create and manage subgroup classifications that support structured credit and risk control.

---

## Prerequisites

Before you configure a limit sub group, ensure that:

- You have permission to add or modify records in the **Limit Sub Group** screen 
* User access configuration is complete, including user type, [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), [security assign user](../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../system_configuration/security_group/security_group_assign_permissions.md)


<!-- Before working on the **Limit sub group** screen, ensure the following prerequisites are met: 

- Ensure the **nGenue** application is installed and use valid login credentials to log into the application.
- **User permissions**: Configure the user permissions including **User type**, **Security user**, **Security group**, **Security assign user**, and **Security assign permissions** in their respective screens to enable access to the **Limit sub group** screen. -->

---

## Procedure to configure limit sub group

### Step 1: Access the Limit Sub Group screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Limit sub group* in the search bar.
4. Select `Limit Sub Group` from the results.

    ![limit_subgroup_nav](../etrm/images/limit_sub_group_nav.png)

5. The **Limit Sub Group (Credit and Risk)** screen opens. 

6. The screen contains two sections:
    - **Limit Sub Group Listing** – Displays existing limit sub group records.
    - **Limit Sub Group Settings** – Allows you to create or modify limit sub group records. 
    
         ![limit_subgroup_nav](../etrm/images/limit_sub_group.png)

         The Limit Sub Group screen is opened and ready for configuration.

### Step 2: Create a limit sub group

1. In the **Limit Sub Group Settings** section, use the Action Toolbar and click `Add a Limit Sub Group Record`.
    
    The system creates a new record.
     
     ![limit_subgroup_nav](../etrm/images/add_limit_sub_group.png)
 
3. Enter the required information.

    | Field  |  Description |
    | ----- |   ------- |
    | Limit Sub Group ID | Displays the system-generated unique identifier assigned to the limit sub group. |
    | Code |  Enter the reference code for the limit sub group. |
    | Limit Sub Group Name | Enter the descriptive name for the limit sub group. |

4. Click `Save` to record your changes.

    The limit sub group is created and saved successfully.

    <!-- - `Save Changes to Current Limit Sub Group` to save the record.
    - `Cancel Changes to Limit Sub Group Record` to discard the changes. -->

### Step 3: Verify the configuration

1. Return to the Limit **Sub Group Listing** section.
2. Confirm that the new limit sub group appears in the listing grid.
3. Select the record to verify that the details display correctly.

    The limit sub group configuration is verified and ready for use.

## Key points

* Limit sub groups refine classification within a limit type.
* Sub groups improve control over how credit and risk limits apply to specific entities.
* Proper configuration supports structured exposure management and compliance with internal financial policies.

## Summary

The **Limit Sub Group** screen enables structured classification within limit types to support detailed credit and risk control. By configuring limit sub groups correctly, you enhance exposure management, improve operational consistency, and maintain compliance with financial control requirements.

---