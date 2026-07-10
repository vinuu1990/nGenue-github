# Extend quote term request

An extended quote term request is triggered when a quote term exceeds the standard allowed duration. In nGenue, quote terms greater than **36 months** require additional review because long-term quotes can affect pricing validity, contract exposure, approval controls, and downstream agreement processing.

When a quote exceeds the configured term threshold, the system treats it as an extended term request and initiates an approval workflow. This workflow creates a task in the **Task Manager** screen and sends email notifications to the configured approvers.

The extended term request process helps ensure that long-duration quotes are reviewed before they are approved, converted, or pushed to a price agreement.

---

## Business benefits

* Ensures long-term quotes are reviewed before further processing.
* Helps control pricing and contractual exposure for quote terms greater than **36 months**.
* Supports approval governance for non-standard quote durations.
* Automatically creates review tasks for approvers.
* Sends email notifications to configured users for timely review.
* Prevents quotes from being pushed to price agreements until approval is completed.
* Improves auditability and control over extended quote-term decisions.

---

## Prerequisites

Before working with extended quote term requests, ensure that:

* You have permission to access and manage quotes in the **Quote Engine** screen.
* You have permission to access and review tasks in the **Task Manager** screen, if you are part of the approval process.
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* Required approval workflow settings for long-term quotes are configured.
* Required approver users are configured to receive task and email notifications.
* The prospect or converted end user is available for quote creation.

---

## Procedure to extend quote term request

### Step 1: Access the Quote Engine screen

1. Log in to the **nGenue** application.
2. Navigate to the **Quote Engine** screen.
3. Select the required **Prospect/Converted End User**.
4. Create or update the quote details.
5. Enter a quote term greater than **36 months**.

     ![extend_term_request](../images/extend_term_request_1.png)

6. The system identifies the quote as an extended term request.

---

### Step 2: Generate an extended term quote

1. Create a new quote for the selected **Prospect/Converted End User** with a term greater than **36 months**.

2. Save or submit the quote.

3. The system automatically creates a review task in the **Task Manager** screen.

    ![generate_new_quote](../images/extend_term_request_2.png)

4. The task remains open until an authorized approver reviews and approves or rejects the request.

---

### Step 3: Review email notification trigger

1. The system sends an email notification to the configured approvers when the following condition is met:

    ```text
    (Current month - Estimated flow month) + Contract terms > 35
    ```

2. Review the generated email notification.

    ![email_notification](../images/extend_term_request_3.png)

3. Approvers receive the notification based on the configured approval workflow settings for long-term quotes.

---

### Step 4: Complete approval review

1. Open the **Task Manager** screen.

2. Locate the extended quote term request task.

3. Review the quote details and requested term.

4. Approve or reject the request based on the internal approval process.

5. After the task is resolved, the quote becomes available for further processing based on the approval outcome.

---

## Key points

* A quote term greater than **36 months** is treated as an extended term request.
* The system automatically creates a task in the **Task Manager** screen for approval review.
* Email notifications are sent to users configured in the approval workflow.
* The task remains open until it is approved or rejected.
* No further processing, such as pushing the quote to a price agreement, is allowed until the task is resolved.
* The email notification is triggered when `(Current month - Estimated flow month) + Contract terms > 35`.
* Approval workflow settings determine which users receive the email notification.

---

## Summary

The extended quote term request process helps organizations control and review quotes with terms greater than **36 months**.

By automatically creating approval tasks and sending email notifications, nGenue ensures that long-term quotes are reviewed before they move forward in the quote-to-agreement workflow. This process improves approval control, reduces pricing risk, and prevents extended-term quotes from being processed without proper review.

---