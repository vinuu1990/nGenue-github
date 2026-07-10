# Create a task

Tasks provide a structured mechanism for tracking operational issues, customer requests, system exceptions, investigations, approvals, and follow-up activities throughout the business process lifecycle. Tasks help ensure that important actions are assigned, monitored, documented, and completed within established timelines.

Tasks may be created automatically by the system when specific events, failures, or exceptions occur, or manually by users when additional investigation, review, or action is required. By maintaining task ownership, due dates, statuses, and historical updates, organizations can improve accountability, operational visibility, and audit readiness.

The **Create Task** screen allows users to create, assign, manage, and monitor tasks associated with end users and other business entities. Users can record task information, assign ownership, track progress, maintain supporting notes, and document detailed task-related information throughout the task lifecycle.

---

## Business benefits

Using the **Create Task** screen helps organizations:

- Track operational issues and business activities from creation through resolution.
- Establish clear ownership and accountability for assigned work.
- Monitor task status, due dates, and completion progress.
- Maintain a complete audit trail of task-related activities.
- Improve communication between departments and users.
- Support issue investigation and resolution processes.
- Provide historical records for reporting, compliance, and auditing purposes.

---

## Prerequisites

Before working on the **Create Task** screen, ensure that:

- You have permission to add or modify records in the **Create Task** screen.
- Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
- The required [End User](../../getting_started/end_users/create_end_user.md) records are configured.
- Users who will be assigned tasks have been configured in the system.
- Any related entities such as facilities, suppliers, price agreements, or contracts have been configured if task linkage is required.

---

## Procedure to create a task

### Step 1: Access the Create Task screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *end user configuration* in the search bar.
4. Double-click `End User Configuration` from the search results to open the screen.

      ![create_end_user_1](../images/create_end_user_1.png)

5. Select the end user for which you want to create a task.
6. Click the `Create Task Related To This End User` icon.

     ![navigate_create_task](../end_users/images/create_task_icon.png)

7. The **Create Task** screen contains the following sections:

     - **Task Information**: Allows users to define task ownership, status, priority, linked entities, and other task attributes.
     - **Task Details**: Allows users to record supporting notes, task details, contact information, and additional task-related information.

          ![create_task](../end_users/images/create_task.png)

---

### Step 2: Configure task information

1. In the **Task Information** section, configure the following fields:

     | Field | Description |
     | --- | --- |
     | Task Assigned To (Mandatory) | Select the user responsible for resolving or managing the task. This field establishes ownership and accountability for the task. |
     | Due Date | Select the date by which the task should be completed. Overdue tasks may appear in task monitoring and escalation reports. |
     | Original Owner | Displays the user who originally created the task. This information helps maintain an audit trail and provides a point of reference for follow-up questions. |
     | Date Created | Displays the date and time when the task was created. |
     | Task Type (Mandatory) | Select the type of task being created. Options may include:<br><br> **Activity File Issue**: Used when activity file processing encounters errors.<br> **Drop Issue**: Used when customer enrollment or drop processing requires investigation.<br> **Meter Reads Error**: Used when meter read information is missing, invalid, or inconsistent.<br> **Credit Limit Issue**: Used when customer credit thresholds require review.<br> **Historic Usage Accepted**: Used to document accepted historical usage processing activities.<br> **Historic Usage Issue**: Used when historical usage data requires investigation.<br> **Invoice Inbound Issue**: Used when inbound invoice processing encounters errors.<br> Additional task types may be available depending on system configuration. |
     | Urgency | Select the priority assigned to the task. Options include:<br><br> **Low**: Indicates a non-critical task that can be completed during normal operations.<br> **Medium**: Indicates a task that requires attention but has limited operational impact.<br> **High**: Indicates a task that may affect business operations and should be prioritized.<br> **Immediate**: Indicates a critical issue requiring urgent attention and possible escalation. |
     | Date Closed | Displays or specifies the date on which the task was completed and closed. |
     | Feedback Request | Select this option to request feedback upon task completion. This may trigger follow-up notifications depending on system configuration. |
     | Task Summary | Enter a concise summary describing the purpose, issue, or activity associated with the task. |
     | Task Status | Select the current status of the task. Options include:<br><br> **No Status**: The task has not yet been reviewed or updated.<br> **Approved**: The task has been reviewed and approved.<br> **Rejected**: The task has been reviewed and rejected. |
     | Deal ID | Enter the identifier of the associated deal or transaction, if applicable. |
     | File Name | Select or browse to a file associated with the task. Supporting files provide additional information and documentation for task processing. |
     | This Task Is Closed | Select this option to indicate that the task has been completed and no further action is required. |
     | This Task Is On Hold | Select this option to temporarily suspend task processing while awaiting additional information or actions. |
     | This Task Has Been Linked To A | Select the entity type associated with the task. Options may include:<br><br> **None**: No entity association exists.<br> **End User**: Links the task to an end user record.<br> **Facility**: Links the task to a facility record.<br> **Supplier**: Links the task to a supplier record.<br> **Price Agreement**: Links the task to a price agreement record.<br> Additional entity types may be available based on system configuration. |
     | Lookup End User | Click the lookup option to search for and select the associated entity. The search results displayed depend on the selected linked entity type. |
     | Open End User | Opens the selected linked entity record in its corresponding screen for review. |

      ![task_information](../end_users/images/task_information.png)

---

### Step 3: Add notes to the task

1. In the **Task Details** section, open the **Note** tab.

     ![add_task_detail](../end_users/images/task_details.png)

2. Enter task-related notes, comments, updates, instructions, or investigation details.

3. Save the notes as part of the task record.

     The **Note** tab provides a centralized location for capturing free-form information associated with the task and maintaining an audit history of updates.

---

### Step 4: Configure task details

1. Open the **Task Detail** tab.

     ![task_details_tab](../end_users/images/task_detail.png)

2. Add, edit, or delete task detail records as required.

3. Configure the following fields:

     | Field | Description |
     | --- | --- |
     | Last Name | Enter the last name of the contact associated with the task. |
     | Date | Specify the date associated with the task detail record. |
     | Due Date | Specify the due date associated with the task detail record. |
     | Description | Enter additional information describing the task detail. |
     | Volume | Enter the volume associated with the task detail, if applicable. |
     | Volume Description | Enter descriptive information about the associated volume. |
     | Amount | Enter the monetary amount associated with the task detail. |
     | Amount Description | Enter descriptive information about the associated amount. |
     | Contact | Enter the contact name associated with the task detail. |
     | Address | Enter the address associated with the task detail. |
     | City | Enter the city associated with the task detail. |
     | State | Enter the state associated with the task detail. |
     | ZIP | Enter the postal ZIP code associated with the task detail. |
     | Phone | Enter the contact phone number associated with the task detail. |
     | Detail Completed | Specify the date on which the task detail was completed. |
     | Employee ID | Displays the identifier of the employee associated with the task detail. |
     | Task Event Detail ID | Displays the identifier assigned to the task detail event record. |
     | Parent ID | Displays the identifier of the parent record associated with the task detail. |
     | Task ID | Displays the identifier of the task associated with the detail record. |
     | Parent Source | Displays the originating source associated with the task detail. |
     | First Name | Enter the first name of the contact associated with the task detail. |

---

### Step 5: Save the task

1. Review the task information and task details.

2. Use one of the following options:

      - `Accept`: Saves the task and closes the screen.
      - `Save And Stay`: Saves the task and keeps the screen open for additional updates.
      - `Cancel`: Discards any unsaved changes and closes the screen.

           ![task_accept](../end_users/images/task_accept.png)

3. After the task is saved, the system records the task and makes it available in the appropriate task management and activity tracking areas.

4. The task appears in:

     - **Activity Log**
     - **Task** tab

     These locations provide ongoing visibility into task status, ownership, and completion history.

---

## Key points

- Tasks provide a structured mechanism for tracking operational activities, issues, and investigations.
- Tasks can be associated with end users and other business entities.
- Ownership, due dates, and statuses help ensure accountability and timely resolution.
- Notes and task details provide supporting information and historical context.
- Task activity is automatically recorded for auditing and reporting purposes.
- Saved tasks appear in the **Activity Log** and **Task** tab for ongoing monitoring.

---

## Summary

The **Create Task** screen enables users to create, assign, track, and manage operational tasks throughout their lifecycle. By maintaining task ownership, priorities, statuses, notes, and detailed supporting information, organizations can improve accountability, streamline issue resolution, support auditing requirements, and ensure important business activities are properly documented and monitored.

---