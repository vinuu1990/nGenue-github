# Search within comments 

The **Search within Comments** screen allows to search and retrieve end users and facilities based on specific text or keywords available in their associated comments. This functionality helps quickly identify relevant records without manually reviewing individual end user or facility configurations.

This feature is particularly useful for locating accounts or facilities that contain important notes, billing remarks, operational references, or audit-related comments within the nGenue application.

---

## Prerequisites

Before working on the **Search within Comments (User Tools)** screen, ensure the following prerequisites are met: 

- Ensure the **nGenue** application is installed and use valid login credentials to log into the application.
- Configure the user permissions including [**User type**](../system_configuration/security_group/user_types.md), [**Security user**](../system_configuration/security_group/security_user_configuration.md), [**Security group**](../system_configuration/security_group/security_group_configuration.md), [**Security assign user**](../system_configuration/security_group/security_group_assign_users.md), and [**Security assign permissions**](../system_configuration/security_group/security_group_assign_permissions.md) in their respective screens to enable access to the **Search within Comments (User Tools)** screen.
- Ensure that [**LDC**](../ldcs/ldcs_configure.md), [**Pool**](../ldcs/pool_management/configure_pool_management.md), [**Rate rider**](../ldcs/ldcs_rider/configure_ldcs_riders.md) and [**End user**](../getting_started/end_users/create_end_user.md) account are properly configured.

---

## Procedure to search within comments

### Step 1: Navigate to the Search within Comments (User Tools) screen:

1. Log in to **nGenue** application.
2. Click the **Search** icon and enter *Search within Comments* in the search bar.
3. Double-click **Search within Comments** to open the respective screen. 

    ![search_comments](../user_tools/images/search_comments_nav1.png)

4. In **Search within Comments (User Tools)** screen allows to search for End users and Facilities using comment text.

    ![search_comments](../user_tools/images/search_comments_screen.png)

### Step 2: Search in comments

1. Complete the fields available in the **Search in Comments** section to retrieve the list of end user and facility.

    | Fields | Description |
    |------------|------------|
    | LDC | Select the LDC for which the end user or facility data is to be reviewed. |
    | Pool | Select the pool associated with the chosen LDC. |
    | Rate/Rider | Select the applicable rate and rider. |
    | Group | Select the active end user group for which data is retrieved. |

**Search End User comments**

1. In the **End User comments** grid, enter text in the field **Search for the end users with comments Containing:**.
2. Click **Find End Users**.
3. The system displays a list of end users whose comments contain the entered text.

**Search facility comments**

1. In the **Facility Comments** grid, enter text in the field **Search for the facilities with comments containing:**.
2. Click **Find Facilities**.
3. The system displays a list of facilities whose comments contain the entered text.

    ![search_comments](../user_tools/images/search_comments.png)


---

## Summary

The **Search within Comments (User Tools)** screen provides an efficient way to locate end users and facilities by searching comment text associated with them. By applying relevant filters such as LDC, Pool, Rate/Rider, and Group, helps to narrow down results and quickly identify records containing specific comments. 

---