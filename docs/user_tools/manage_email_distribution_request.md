# Manage email distribution requests

The **Manage Email Distribution Requests** screen provides centralized visibility into the delivery of operational and billing-related documents within **nGenue**. This screen helps users review, track, and manage document and email distribution requests associated with invoices, reports, statements, and customer communications.

The **Manage Email Distribution Requests** screen allows users to query distribution requests, review email delivery status, monitor document distribution activity, and maintain audit visibility for communications sent to end users and internal stakeholders.

---

## Prerequisites

Before you manage email distribution requests, ensure that:

- You have permission to add or modify records in the **Manage Email Distribution Requests** screen.
- Required security configurations, including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.
- [LDC](../ldcs/ldcs_configure.md), [pool](../ldcs/pool_management/configure_pool_management.md), [rate rider](../ldcs/ldcs_rider/configure_ldcs_riders.md), and [end user](../getting_started/end_users/create_end_user.md) records are configured.
- Required invoice, report, and distribution configurations are available in the system.

---

## Procedure to manage email distribution requests

### Step 1: Access the Manage Email Distribution Requests screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Manage Email Distribution Requests_ in the search bar.
4. Select `Manage Email Distribution Requests` from the results.

    ![manage_email_distribution_request](../user_tools/images/email_distribution_nav1.png)

5. The **Manage Email Distribution Requests** screen opens.
6. The screen contains two sections:

     - **Distribution Query**: Defines filter criteria used to retrieve distribution records.
     - **Distribution Records**: Displays document and email distribution records.

        ![manage_email_distribution_request](../user_tools/images/email_distribution_scrn.png)

---

### Step 2: Execute the distribution query

1. In the **Distribution Query** section, enter the required filter criteria.

    | Field  | Description  |
    | -------- | ---------- |
    | Select Single LDC  | Select the LDC for which email and document distribution requests are queried.  |
    | Select a Single Pool  | Select the pool associated with the selected LDC to filter distribution requests.  |
    | Select a Single Rate | Select the rate or rider applicable to the selected end users and documents.    |
    | End Users (Active Only) | Select the active end user account for which distribution requests are retrieved.  |
    | Search by String for Email or End User Name | Enter a keyword to search by recipient email address or end user name.  |
    | Filter by Sender | Select the user or system process that initiated the email distribution request.   |
    | Filter by Document Type | Select the document type, such as invoice, report, or statement, used to filter the results. |
    | Filter by Invoice Numbers | Enter one or more invoice numbers used to retrieve related distribution records.    |
    | Send Status  | Select the distribution status, such as pending, sent, failed, or cancelled.    |
    | Date Filter  | Enter or select the date range based on the request, scheduled, or sent date.    |
    | Sort By  | Select the sorting order applied to the retrieved distribution records.      |


2. Click `Load` to retrieve distribution records based on the selected filters.

    ![manage_email_distribution_request](../user_tools/images/email_distribution_qry.png)

3. Distribution records matching the selected criteria are displayed successfully.

---

### Step 3: Review document distribution records

1. Open the **Document Distribution** tab in the **Distribution Records** section.
2. Review the displayed document distribution records.

3. Review the available document distribution details.

    | Field                       | Description                                                                      |
    | --------------------------- | -------------------------------------------------------------------------------- |
    | Doc_Distribution_Request_ID | Review the unique identifier associated with the document distribution request.  |
    | Request Dt                  | Review the date and time when the distribution request was created.              |
    | Requested By                | Review the user or system that initiated the document distribution request.      |
    | Scheduled Dt                | Review the scheduled date and time for the document distribution.                |
    | Sent By                     | Review the user or system that processed and sent the document.                  |
    | Is_Send_Print               | Review whether the document was marked for physical print delivery.              |
    | Is_Send_Email               | Review whether the document was marked for email distribution.                   |
    | Doc Type                    | Review the type of distributed document, such as invoice, report, or notice.     |
    | Recipient                   | Review the email recipient or customer associated with the distributed document. |
    | Document Description        | Review the descriptive name or summary associated with the distributed document. |
    | Cancelled                   | Review whether the document distribution request was cancelled.                  |
    | Cancelled By                | Review the user who cancelled the distribution request.                          |
    | Supply_Deal_ID              | Review the supply deal associated with the distributed document.                 |
    | Price_ID                    | Review the pricing agreement associated with the distributed document.           |
    | Counterparty_Contract_ID    | Review the counterparty contract associated with the distribution request.       |
    | EU_ID                       | Review the end user identifier associated with the distributed document.         |
    | Invoice Number              | Review the invoice number linked to the document distribution.                   |
    | Settlement ID               | Review the settlement record associated with the distributed document.           |
    | Report_Generated_Date       | Review the date on which the document or report was generated.                   |

    ![manage_email_distribution_request](../user_tools/images/email_distribution_rec.png)

4. The selected document distribution records are displayed successfully.

---

### Step 4: Review email job records

1. Open the **Email Jobs** tab in the **Distribution Records** section.
2. Review the displayed email distribution records.
3. Review the available email job details.

    | Field                   | Description                                                                              |
    | ----------------------- | ---------------------------------------------------------------------------------------- |
    | Status                  | Review the current status of the email job, such as pending, sent, failed, or cancelled. |
    | Scheduled Time to Send  | Review the scheduled date and time for sending the email.                                |
    | Date Actually Sent      | Review the actual date and time when the email was sent.                                 |
    | End User                | Review the end user associated with the email communication.                             |
    | Email To                | Review the primary recipient email address.                                              |
    | Email From              | Review the sender email address used for the distribution.                               |
    | Email CC                | Review the additional recipients included in the CC field.                               |
    | Email Body              | Review the content of the email message sent to the recipient.                           |
    | Sent                    | Review whether the email was successfully sent.                                          |
    | Document Sent           | Review the document attached to or included in the email.                                |
    | Doc Identifier          | Review the unique identifier associated with the attached document.                      |
    | Subject                 | Review the subject line associated with the email.                                       |
    | EU_ID                   | Review the end user identifier associated with the email job.                            |
    | File Attachment         | Review the file attached to the email.                                                   |
    | Facility_ID             | Review the facility associated with the email distribution.                              |
    | EmployeeID              | Review the employee associated with the email job.                                       |
    | Origin_Table            | Review the source table from which the email job was generated.                          |
    | Origin_ID               | Review the source record identifier that triggered the email distribution.               |
    | Distributed_Doc_Type_ID | Review the document type identifier associated with the distribution.                    |

    ![manage_email_distribution_request](../user_tools/images/email_jobs.png)

4. The selected email job records are displayed successfully.

---

## Key points

- Email distribution requests support operational and billing communication workflows.
- Distribution records provide audit visibility into document delivery activity.
- Email jobs track delivery status, recipients, and attached documents.
- Query filters help isolate distribution requests by LDC, invoice, or document type.
- Accurate distribution tracking supports compliance and customer communication processes.

---

## Summary

The **Manage Email Distribution Requests** screen enables users to review and manage document and email distribution activity within **nGenue**.

By reviewing distribution requests, email jobs, and delivery statuses, users can support operational communication, billing distribution, audit tracking, and customer notification workflows.

---