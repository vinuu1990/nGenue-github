# View event history 

The **Event History (User Tools)** screen provides a centralized view of all event records associated with a specific end user. It enables to search, view, and manage historical events, as well as add new event entries to document important activities, updates, or notes. This screen helps maintain a clear audit trail and supports effective tracking of end user and facility related events within the nGenue application.

---

## Prerequisites

Before working on the **Event History (User Tools)** screen, ensure the following prerequisites are met: 

- Ensure the **nGenue** application is installed and use valid login credentials to log into the application.
- Configure the user permissions including [**User type**](../system_configuration/security_group/user_types.md), [**Security user**](../system_configuration/security_group/security_user_configuration.md), [**Security group**](../system_configuration/security_group/security_group_configuration.md), [**Security assign user**](../system_configuration/security_group/security_group_assign_users.md), and [**Security assign permissions**](../system_configuration/security_group/security_group_assign_permissions.md) in their respective screens to enable access to the **Event History (User Tools)** screen.
- Ensure that [**LDC**](../ldcs/ldcs_configure.md), [**Pool**](../ldcs/pool_management/configure_pool_management.md), [**Rate rider**](../ldcs/ldcs_rider/configure_ldcs_riders.md) and [**End user**](../getting_started/end_users/create_end_user.md) account are properly configured.

---

## Procedure to view event history

### Step 1: Navigate to the Event History (User Tools) screen:

1. Log in to **nGenue** application.
2. Click the **Search** icon and enter *Event History* in the search bar.
3. Double-click **Event History** to open the respective screen. 

    ![event_history](../user_tools/images/event_history_nav1.png)

4. In **Event History (User Tools)** screen consists of two sections:
   
    1. **Event History Query**: This section is used to view and track the existing event data.
    1. **Event History Records**: This section provides the information related to the new or existing event.

        ![event_history](../user_tools/images/event_history_scrn.png)

### Step 2: Execute the event history query

1. Complete the fields available in the **Event History Query** section to filter and retrieve event history records.

    | Field | Description |
    | ----------- | ----------- |
    | End user | Select the end user for which event history is to be viewed. |
    | Account number | Select the LDC account number associated with the end user. |
    | Employee | Select the employee associated with the event. |
    | Event type | Select the type of event to be retrieved. |
    | Date range | Specify the date range for which events should be displayed. |
    | Sort by | Select the sorting criteria for displaying results. |
   
2. Click **Load Event History** to display matching event history records in the **Event History Records** section.

    ![event_history](../user_tools/images/event_history_qry.png)

### Step 3: View and manage event history

After completing the query, the event history records for the selected criteria will be displayed in the **Event History Records** section with fields listed in the table below:

| Field | Description |
|  ----------- | ----------- |
| Event date and time | Specifies the date and time when the event occurred. |
| Event type | Specifies the type or category of the event. |
| Source | Specifies whether the event is related to an end user or facility. |
| Note | Specifies the description or notes associated with the event. |
| Detail records | Specifies whether detailed records exist for the event. |
| End user name | Specifies the name of the associated end user. |
| LDC account number | Specifies the LDC account number linked to the event. |
| EU_ID | Specifies the unique identifier of the end user. |

#### Step 3.1: Add new event 

1. In the **Event History Records** section, click the **Add new event** icon to create a new event.
2. The **End User Event** screen opens, then complete the available fields in the **Event information** section.
 
    | Field | Description |
    | ----------- | ----------- |
    | End user | Select the end user for whom the event is being created. |
    | Account number | Select the associated LDC account number. |
    | Customer (Optional) | Select the customer associated with the event, if applicable. |
    | Event date and time | Specify the date and time of the event. |
    | Created by | Specify the user who created the event. |
    | Event type | Select the event type. |
    | Facility (Optional) | Select the facility associated with the event, if applicable. |

3. Click **Accept** to save the event. 

    ![event_history](../user_tools/images/event_history_add.png)

#### Step 3.2: View event history details

1. In the **Event History Records** section, select an existing event and click the **View event details** icon.
2. The **End User Event** screen opens displaying the event details.
3. Review or update the information as required.
4. Click **Accept** to save changes or **Cancel** to close without saving.

    ![event_history](../user_tools/images/event_history_view.png)

---

## Summary

The **Event History (User Tools)** screen provides a centralized view of all events associated with an end user. Supports query event records using multiple criteria, review detailed event information, and create new events as needed. This functionality helps maintain a complete historical record of activities, supporting operational tracking, auditing, and effective account management within the nGenue application.

---