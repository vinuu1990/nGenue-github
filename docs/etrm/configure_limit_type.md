# Configure limit type

A **Limit Type** defines the rules and thresholds used to manage credit and risk exposure for transactions, facilities, or accounts. It determines the allowed credit or exposure amount and categorizes risk levels for operational and financial control.

The **Limit Type** screen allows you to configure limit classifications and assign entities to ensure consistent enforcement of credit and risk controls across the system.


---

## Prerequisites

Before you configure a limit type, ensure that:

- You have permission to add or modify records in the **Limit Type** screen
* User access configuration is complete, including user type, security user, security group, [security assign user](../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../system_configuration/security_group/security_group_assign_permissions.md)

<!-- Before working on the **Limit type** screen, ensure the following prerequisites are met: 

- Ensure the **nGenue** application is installed and use valid login credentials to log into the application.
- **User permissions**: Configure the user permissions including **User type**, **Security user**, **Security group**, **Security assign user**, and **Security assign permissions** in their respective screens to enable access to the **Limit type** screen. -->

---

## Procedure to configure limit type

### Step 1: Access the Limit Type screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *limit type* in the search bar.
4. Select `Limit Type` from the results.
5. The **Limit Type (Credit and Risk)** screen opens.
 
     ![limit_type_nav](../etrm/images/limit_type_nav.png)

6. The screen contains two sections:
    - **Limit Type Listing** – Displays existing limit type records.
    - **Limit Type Settings** – Allows you to create or modify limit types and assign entities.

        ![limit_type](../etrm/images/limit_type_screen.png)

        The Limit Type screen is opened and ready for configuration.


### Step 2: Create a limit type

1. In the **Limit Type Settings** section, use the action toolbar and click `Add a new Limit Type record`.
   
     ![add_limit_type](../etrm/images/add_limit_type.png)

     The system opens a new record in the **Limit Type Definition** tab. 

2. Enter the required information.

    | Field |  Description |
    |  ----- | -------  |
    | Limit Type ID  | Displays the system-generated unique identifier assigned upon creation.  |
    | Code  |  Enter the reference code for the limit type. |
    | Limit Type Name | Enter the name of the limit type.  |
    | Limit Sub Group  | Specify the group classification for the limit type.  |
    | Data Caption  |  Specify the label displayed in reports or screens. |
    | Value Data Type  |  Specify the type of value allowed for the limit type. |
    |  Data Sensitive  |  Select this checkbox if the limit type contains sensitive data. |

3. Click `Save` to record your changes.

        The limit type is created and saved successfully.

### Step 3: Assign an entity to the limit type

1. Select the required limit type from the **Limit Type Listing** section.
2. Go to the `Limit Entity Type` tab.
3. Click `Add New Limit Entity`.
     
     ![add_entity_limit_type](../etrm/images/add_entity_limit_type.png)

4. Double-click the **Entity** field to open the dropdown. 
 
5. Select the required entity type from the list. The available options include, End User, Counterparty, Legal Entity and many more.

     ![add_entity_limit_type1](../etrm/images/add_entity_limit_type1.png)

6. Click `Save` to confirm the assignment.

    The entity is successfully assigned to the selected limit type.

### Step 4: Verify the configuration

1. Navigate to the **Limit Type Listing** section and confirm that the new limit type appears in the grid.
2. Select the limit type.
3. Open the **Limit Entity Type** tab.
4. Verify that the assigned entity is displayed correctly.

    Limit type configuration is verified and ready for use.

<!-- 1. Navigate to the **Limit Type Listing** section, confirm that the new limit type appears in the grid, and select it.
2. Open the **Limit Entity Type** tab and verify that the assigned entity is displayed correctly. -->


## Key points

- Limit types standardize credit and risk control categories across the system  
- Each limit type defines how exposure values are structured and categorized  
- Entity assignment ensures that limits are enforced at the appropriate operational level  
- Proper configuration supports consistent credit monitoring and regulatory compliance

## Summary

The **Limit Type** screen defines the structure used to control credit and risk exposure within the system. By configuring limit properties and assigning entities correctly, you ensure consistent enforcement of financial controls and operational compliance across nGenue.


<!-- 
3. Double-click **Limit type** to open the respective screen.

    ![limit_type_nav](../etrm/images/limit_type_nav.png)

4. In the **Limit type (credit and risk)** screen has two sections:
   
    1. **Limit type listing**: This section displays existing limit types.
    1. **Limit type settings**: This section allows you to create or modify limit types and assign entities. This section has two tabs:

        1. **Limit type definition**: This tab defines core properties of the limit type.
        1. **Limit entity type**: This tab allows you to assign entities to the selected limit type.

            ![limit_type](../etrm/images/limit_type_screen.png)

### Step 2: Adding a limit type

1. In the **Limit type settings**, click **Add a limit type record** icon to add the new limit type.

    ![add_limit_type](../etrm/images/add_limit_type.png)

2. Complete the required fields available in the **Limit type definition** tab as listed in the following table:

    | Fields | Description |
    |------------|------------|
    | Limit type ID | Specifies the unique identifier automatically assigned for the limit type upon creation.  |
    | Code | Specify the reference code for the limit type. |
    | Limit type name | Specify the name of the limit type.|
    | Limit sub group | Specify the group classification for the limit type. |
    | Data caption  | Specify the label used in reports or screens. |
    | Value data type | Specify the type of value allowed. |
    | Data sensitive | Select this checkbox to indicate whether the limit type contains sensitive data. |

3. Click the **Save changes to current limit type** icon to save the record or click **Cancel changes to limit type record** icon to discard the changes.

### Step 3: Adding limit entity type

1. Select the limit type from limit type listing section. 
2. Go to the **Limit entity type** tab and click **Add new limit entity** icon to assign entity to the limit type.

    ![add_entity_limit_type](../etrm/images/add_entity_limit_type.png)

3. Double-click on the entry field of entity to display dropdown and select the entity from the dropdown. 
4. Click the **Save** icon to confirm the changes.

---

## Summary

This process defines and assigns limit types to control credit and risk exposure. Proper configuration ensures limits are enforced consistently, supports operational reliability, and maintains compliance with financial and regulatory requirements.

--- -->