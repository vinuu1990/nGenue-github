# Review bill messages

Bill messages are system-generated or utility-provided informational notes associated with customer billing activity. These messages are typically received through Electronic Data Interchange (EDI) transactions from the Local Distribution Company (LDC) and may contain important billing alerts, pricing updates, exceptions, adjustments, compliance notices, or customer-specific information that can affect billing calculations and invoice presentation.

The **Bill Messages** screen allows users to review, manage, and validate billing messages before invoices are generated or distributed. Messages are stored against the applicable LDC, end user, facility, or rate code and can be used to communicate important billing information to customers or to support billing exception management. 

Reviewing bill messages helps ensure billing accuracy, improves customer communication, and provides visibility into utility-supplied information that may require operational or billing-related follow-up actions.

---

## Business benefits

Reviewing bill messages helps organizations:

- Validate utility-provided billing information before invoice generation.
- Improve customer communication through billing messages and notifications.
- Identify billing exceptions and special handling requirements.
- Support compliance and audit requirements.
- Maintain visibility into utility-supplied billing updates.
- Track message history and billing-related communications.
- Reduce billing disputes by communicating important information proactively.

---

## Prerequisites

Before reviewing bill messages, ensure that:

- You have permission to access and review records in the **Bill Messages (EDI)** screen.
- Required [user type](../../system_configuration/security_group/user_types.md), [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../system_configuration/security_group/security_group_assign_permissions.md) are configured.
- The applicable [LDC](../../ldcs/ldcs_configure.md) is configured.
- The applicable [end user](../../getting_started/end_users/create_end_user.md) record is configured.
- The associated [facility](../../facility_management/add_facility.md) record is configured.
- EDI billing data has been imported for the selected LDC.
- Required billing and EDI processing activities have been completed.

---

## Procedure to review bill messages

### Step 1: Navigate to the Bill Messages screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *Bill Messages* in the search bar.
4. Double-click `Bill Messages` from the search results.

      ![bill_messages_nav](../images/bill_messages_nav.png)

5. The **Bill Messages (EDI)** screen opens.

6. Review the following sections:

      - **Message Selection**: Provides filtering options used to retrieve bill messages.
      - **Bill Messages**: Allows users to create custom messages and review active messages and message history associated with the selected LDC and message level.

           ![bill_messages](../images/bill_msg_screen.png)

---

### Step 2: Load bill messages

1. In the **Message Selection** section, specify the required filtering criteria.

2. Complete the following fields as applicable:

      | Field | Description |
      |---------|-------------|
      | LDC | Select the LDC whose bill messages should be reviewed. |
      | Message Level | Select the message category. Available options may include Customer, Rate Code, and Supplier. |
      | End Users (Active Only) | Select the active end user associated with the selected LDC. |
      | Facility (Active Only) | Select the facility associated with the selected end user. |
      | Rate Code | Select the applicable rate code associated with the selected LDC. |

3. Click `Load` to display bill messages that match the selected criteria.

      ![bill_messages_load](../images/load_bill_msgs.png)

---

### Step 3: Review and manage bill messages

1. Review the messages displayed in the **Active Messages** section.

2. In the **Custom Messages** section:

     1. Enter the custom message text.
     2. Enable the **Bold Text** option to display the message in bold.
     3. Specify the message duration in months.
     4. Click `Send` to save or update the message.
     5. Click `Close` to exit the screen.

3. Review the **Bill Message History** section.

4. The **Bill Message History** section displays historical bill messages and related transaction details.

5. Review the following fields:

      | Field | Description |
      |---------|-------------|
      | Bill Message ID | Displays the unique identifier assigned to the bill message. |
      | Name | Displays the name associated with the bill message record. |
      | Action Type ID | Displays the action type associated with the bill message transaction. |
      | Account Number | Displays the account number associated with the bill message. |
      | Message Description 1-4 | Displays the bill message text and related descriptions. |
      | Price Change Trans ID | Displays the identifier associated with a related price change transaction. |
      | Schedule Action ID | Displays the identifier associated with the scheduled action. |
      | Duration | Displays the duration for which the bill message remains active. |
      | Created Date | Displays the date on which the bill message was created. |
      | Created By | Displays the user who created the bill message. |
      | Highlight Method | Displays the highlighting method applied to the bill message. |
      | Transaction Status | Displays the processing status of the bill message transaction. |
      | Transaction Date | Displays the date associated with the bill message transaction. |
      | Message Effective Date | Displays the date on which the bill message becomes effective. |
      | Message Expiry Date | Displays the date on which the bill message expires. |

      ![bill_messages_sec](../images/bill_custom_msg.png)

---

## Key points

- Bill messages are imported through EDI transactions received from utilities.
- Messages may contain billing alerts, exceptions, compliance notices, and customer-specific information.
- Messages can be reviewed by LDC, customer, facility, supplier, or rate code.
- Custom messages can be created and scheduled for customer communication purposes.
- Active messages are displayed separately from historical messages.
- Bill message history provides visibility into previously created and processed messages.
- Bill messages support billing validation, customer communication, and compliance activities.
- Message records are retained for auditing and operational review purposes.

---

## Summary

The **Bill Messages** screen allows users to review, manage, and validate utility-provided billing messages received through EDI processing. By filtering messages, reviewing active notifications, creating custom communications, and analyzing message history, users can improve billing accuracy, support customer communications, and maintain visibility into utility-supplied billing information. The screen also supports compliance, audit, and exception management activities by providing a centralized location for reviewing billing-related messages.

---