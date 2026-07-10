# Configure Reinstatement transactions (814)

A reinstatement transaction is used to cancel a pending drop request and prevent the termination of an active customer service. Reinstatement requests are typically initiated when a customer decides to continue service after requesting cancellation, renews an agreement, resolves account issues, or when a drop request was submitted in error. The reinstatement transaction communicates the request to cancel the pending drop through an Electronic Data Interchange (EDI) 814 transaction.

The reinstatement process allows users to submit a **Cancel Pending Drop Request** to the utility before the scheduled drop becomes effective. Once submitted, the request is transmitted to the utility for review and approval. If approved, the pending drop is cancelled and service remains active under the existing agreement.

Properly managing reinstatement transactions helps prevent unintended service interruptions, maintain customer continuity, support customer retention efforts, and ensure accurate account management throughout the service lifecycle.

---

## Business benefits

Configuring reinstatement transactions helps organizations:

- Prevent unintended customer service terminations.
- Support customer retention and account management activities.
- Reduce manual communication with utilities.
- Improve visibility into reinstatement transaction processing.
- Maintain accurate customer account information.
- Ensure continuity of service for active customers.
- Support auditing and regulatory compliance requirements.

---

## Prerequisites

Before configuring a reinstatement transaction, ensure that:

- You have permission to create and manage EDI transactions.
- Required [security configurations](../../../../system_configuration/security_group/security_user_configuration.md), including [user type](../../../../system_configuration/security_group/user_types.md), [security user](../../../../system_configuration/security_group/security_user_configuration.md), [security group](../../../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../../../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- The applicable [end user](../../../../getting_started/end_users/overview.md) record is configured.
- The associated [facility](../../../../facility_management/overview.md) record is configured.
- A valid account number is available.
- The applicable price agreement is configured.
- The applicable rate code is configured.
- The drop request is still pending and has not yet been executed by the utility.
- EDI communication services are configured and operational.
- Utility communication settings are configured.

---

## Procedure to configure reinstatement transactions (814)

### Step 1: Access the Facility screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *End User* in the search bar.
4. Select `End User` from the results.

     ![end_user_navigation](../../../images/enduser_search.png)

5. In the [**End User**](../../../../getting_started/end_users/overview.md) screen, select the required **LDC**.
6. Click `Load End Users`.
7. Select the required facility.
8. Click the `Facility` icon.

     ![facility_navigation](../../../images/reinstatement_img2.png)

9. The [**Facility**](../../../../facility_management/overview.md) screen opens.

10. Review the following sections:

     - **Facility Selection**: Displays available facility records.
     - **Facility Details**: Allows users to create EDI transactions and review transaction status information.

---

### Step 2: Create a cancel pending drop request

1. In the **Facility Details** section, locate **Pending EDI Actions**.
2. Right-click and select `Add New EDI Action for This Facility`.
3. Select `Cancel Pending Drop Request`.

4. Complete the required information:

     - Select the applicable **Price Agreement**.
     - Select the appropriate **Cancellation Reason**.
     - Select the **Scheduled Action Date**, if applicable.

5. Click `Accept` to save the request.
6. Verify that the request appears in **Pending EDI Actions**.

---

### Step 3: Review the outbound reinstatement process (supplier to utility)

1. Verify that the reinstatement request is added to the **EDI Schedule**.
2. Verify that the EDI service processes the request on the scheduled processing date.
3. Verify that the system generates an outbound EDI 814 reinstatement transaction file.
4. Verify that the outbound file is transmitted to the utility.

5. Review the outbound processing activities:

     - The request is logged in the **EDI Schedule**.
     - The EDI service executes the request during the scheduled service run.
     - An outbound file containing customer and reinstatement information is generated.
     - Files are processed by **15:00** and transmitted to the utility by **16:00** through FTP or utility web portal.
     - Processing activity can be tracked through the **Activity Log**.

6. Verify that the transaction appears in the following locations:

     - **Pending EDI Actions**.
     - **Activity Log**.

7. Verify that the **Facility** screen updates the EDI status to **Awaiting Response**.

---

### Step 4: Review the inbound reinstatement response process (utility to supplier)

1. Verify that the utility sends a response file for the reinstatement request.
2. Verify that the EDI service retrieves the response file from the FTP location.
3. Verify that the inbound file is decrypted and processed.
4. Verify that the system validates the response file and updates the drop status.

5. If the response is accepted:

     - Verify that the cancellation is recorded in the **Activity Log**.
     - Verify that the cancellation date is recorded and displayed.
     - Verify that the **Facility** screen updates the EDI status to **Cancel Pending Drop Accepted**.

6. If the response is rejected:

     - Verify that the rejection details are recorded in the **Activity Log**.
     - Verify that the system creates a review task.
     - Verify that the processed file is archived for audit and record keeping purposes.

---

## Key points

- Reinstatement transactions are used to cancel pending drop requests before service termination occurs.
- A pending drop request must exist before a reinstatement request can be submitted.
- Valid account numbers, price agreements, and rate codes are required before submitting a reinstatement request.
- Reinstatement requests are transmitted through outbound EDI 814 transactions.
- Utility responses are processed through inbound EDI transactions.
- Accepted requests update the facility status to **Cancel Pending Drop Accepted**.
- Rejected requests create review tasks and record rejection details in the **Activity Log**.
- Transaction status can be monitored through **Pending EDI Actions** and the **Activity Log**.
- Processed files are archived to support auditing and compliance requirements.

---

## Summary

The reinstatement transaction process enables users to cancel pending drop requests and maintain active customer services through EDI 814 transactions. By creating reinstatement requests, monitoring outbound and inbound processing activities, and reviewing transaction status updates, organizations can prevent unintended service terminations, maintain customer continuity, and support accurate account management throughout the service lifecycle.

---