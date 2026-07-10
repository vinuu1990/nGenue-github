# Post change request configuration

Change requests are used to update customer account information that has already been established with a utility. Common change requests include bill type changes, rate code changes, commodity price changes, customer tax rate changes, and account number updates. After a change request is submitted, the system must communicate the requested changes to the utility and wait for a response before the changes can be considered complete.

The post change request process consists of outbound and inbound EDI communication between the supplier and the utility. During this process, the system tracks the request status, validates utility responses, records transaction activity, and updates the facility status accordingly.

This process ensures that customer account changes are reviewed, approved, and applied according to utility requirements while maintaining accurate billing, settlement, and regulatory records.

---

## Business benefits

Processing change requests through EDI helps organizations:

- Automate communication between suppliers and utilities.
- Reduce manual processing of customer account changes.
- Improve visibility into transaction status and utility responses.
- Maintain accurate customer account information.
- Support billing and settlement accuracy.
- Ensure compliance with utility requirements and EDI standards.
- Provide audit trails for account change activities.

---

## Prerequisites

Before processing a change request, ensure that:

- The applicable change request has been submitted successfully.
- You have permission to review EDI transactions, activity logs, and tasks.
- Required [security configurations](../../../../system_configuration/security_group/security_user_configuration.md), including [user type](../../../../system_configuration/security_group/user_types.md), [security user](../../../../system_configuration/security_group/security_user_configuration.md), [security group](../../../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../../../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- The applicable [end user](../../../../getting_started/end_users/overview.md) record is configured.
- The associated [facility](../../../../facility_management/overview.md) record is configured.
- EDI communication services are configured and operational.
- Utility communication settings are configured.

---

## Procedure to review post change request processing

### Step 1: Review the outbound process (supplier to utility)

1. Verify that the submitted change request is added to the **EDI Schedule**.
2. Verify that the request is queued for processing according to the utility-specific service schedule.
3. Verify that the EDI service retrieves the pending request during the scheduled service run.
4. Verify that the system validates the request and confirms that all required information is available.
5. Verify that the system generates an outbound EDI transaction file.
6. Review the outbound processing activities:

     - The system creates an outbound EDI 814 change request transaction.
     - The transaction file is encrypted before transmission.
     - The file is transmitted to the utility using the configured communication protocol, such as SFTP or AS2.
     - The transaction is recorded for auditing and tracking purposes.

7. Verify that the [**Facility**](../../../../facility_management/overview.md) screen updates the EDI status to **Awaiting Response**.
8. Verify that the request appears in the appropriate EDI monitoring and tracking screens.

---

### Step 2: Review the inbound process (utility to supplier)

1. Verify that the utility sends an inbound EDI response file after processing the change request.
2. Verify that the EDI service retrieves the inbound response file.
3. Verify that the inbound file is decrypted and processed successfully.
4. Verify that the system matches the response to the original change request using the transaction identifier.
5. If the response is accepted:

     - Verify that the **Activity Log** records the successful transaction.
     - Verify that the utility reference number and processing timestamp are recorded.
     - Verify that the [**Facility**](../../../../facility_management/overview.md) screen updates the EDI status to **Accepted**.
     - Verify that the requested changes are applied successfully.

6. If the response is rejected:

     - Verify that the rejection code and rejection reason are recorded in the **Activity Log**.
     - Verify that the system creates a review task for investigation and corrective action.
     - Verify that the rejected transaction file is archived for auditing purposes.

---

### Step 3: Review transaction status and activity

1. Open the **Activity Log**.
2. Review the transaction details associated with the submitted change request.
3. Verify that the processing history reflects the outbound and inbound transaction activities.
4. Review any tasks created as part of rejection processing.
5. Verify that the final EDI status reflects the outcome of the utility response.
6. Confirm that all transaction records are available for audit and historical review.

---

## Key points

- Change requests are transmitted to utilities through outbound EDI 814 transactions.
- All change requests are processed through the EDI schedule and service framework.
- The **Facility** screen displays the current EDI transaction status.
- The EDI status changes to **Awaiting Response** after the request is transmitted.
- Utility responses are processed through inbound EDI transactions.
- Accepted responses update the transaction status to **Accepted**.
- Rejected responses create review tasks and record rejection details in the **Activity Log**.
- Transaction files are archived to support auditing and compliance requirements.
- Activity logs provide complete visibility into request processing and utility responses.

---

## Summary

The post change request process enables **nGenue** to manage the complete lifecycle of customer account changes after submission. Through outbound and inbound EDI processing, the system transmits requests to utilities, receives utility responses, updates transaction statuses, and records all processing activities. This automated workflow helps maintain accurate customer information, supports billing and settlement accuracy, and provides complete visibility into utility communication and transaction outcomes.

---