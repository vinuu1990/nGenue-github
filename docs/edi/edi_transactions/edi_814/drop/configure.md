# Configure EDI Drop transactions (814)

A drop transaction is used to terminate an active customer service relationship with a utility. Drop requests are typically initiated when a customer cancels service, switches energy suppliers, relocates to a new service location, or reaches the end of a contractual agreement. The drop transaction communicates the termination request to the utility through an Electronic Data Interchange (EDI) 814 transaction.

The EDI drop process allows users to create and submit drop requests manually or automatically based on predefined business rules and contractual conditions. Once submitted, the request is transmitted to the utility for review and approval before the service termination becomes effective.

Properly managing drop transactions helps ensure accurate customer account maintenance, prevents unnecessary billing activity, supports supplier switching processes, and maintains compliance with utility requirements.

---

## Business benefits

Configuring EDI drop transactions helps organizations:

- Automate customer service termination requests.
- Support customer moves and supplier switching activities.
- Reduce manual communication with utilities.
- Improve visibility into drop transaction processing.
- Maintain accurate customer account information.
- Prevent future billing activity for terminated services.
- Support auditing and regulatory compliance requirements.

---

## Prerequisites

Before configuring an EDI drop transaction, ensure that:

- You have permission to create and manage EDI transactions.
- Required [security configurations](../../../../system_configuration/security_group/security_user_configuration.md), including [user type](../../../../system_configuration/security_group/user_types.md), [security user](../../../../system_configuration/security_group/security_user_configuration.md), [security group](../../../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../../../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- The applicable [end user](../../../../getting_started/end_users/overview.md) record is configured.
- The associated [facility](../../../../facility_management/overview.md) record is configured.
- A valid account number is available.
- The applicable rate code is configured.
- The applicable price agreement is configured.
- EDI communication services are configured and operational.
- Utility communication settings are configured.

---

## Procedure to configure EDI drop transactions (814)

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

     ![facility_navigation](../../../images/drop_img2.png)

9. The [**Facility**](../../../../facility_management/overview.md) screen opens.

10. Review the following sections:

     - **Facility Selection**: Displays available facility records.
     - **Facility Details**: Allows users to create EDI transactions and review transaction status information.

---

### Step 2: Create an EDI drop request

1. In the **Facility Details** section, locate **Pending EDI Actions**.
2. Right-click and select `Add New EDI Action for This Facility`.

     ![pending_edi_action](../../../images/drop_img4.png)

3. In the **Create EDI Action** screen, select `Drop Request` from the **EDI Action** list.

     ![drop_request](../../../images/drop_img5.png)

4. Complete the required information:

     - Select the applicable **Price Agreement**.
     - Select the **Scheduled Action Date**.
     - Select the appropriate **Cancellation Reason**.

         ![drop_request_details](../../../images/drop_img6.png)

5. Click `Accept` to save the request.
6. Verify that the request appears in **Pending EDI Actions**.

---

### Step 3: Review the outbound drop request process (supplier to utility)

1. Verify that the drop request is added to the **EDI Schedule**.
2. Verify that the EDI service processes the request on the scheduled processing date.
3. Verify that the system generates an outbound EDI 814 drop transaction file.
4. Verify that the outbound file is transmitted to the utility.

5. Review the outbound processing activities:

      - The request is logged in the **EDI Schedule**.
      - The EDI service executes the request during the scheduled service run.
      - The outbound transaction file is generated in the required utility format.
      - Files are processed by **15:00** and transmitted to the utility by **16:00** when FTP transmission is configured.
      - The file can be transmitted through utility FTP or uploaded to the utility website.
      - Processing activity is recorded in the **Activity Log**.

6. Verify that the transaction appears in the following locations:

      - **Pending EDI Actions** in the **Facility** screen.
      - **Activity Log** after the request is initiated.

7. Verify that the **Facility** screen updates the EDI status to **Awaiting Response**.

---

### Step 4: Review the inbound drop response process (utility to supplier)

1. Verify that the utility sends a drop response file.
2. Verify that the EDI service retrieves the response file from the FTP location.
3. Verify that the inbound file is decrypted and processed.
4. Verify that the system validates the response file.

5. If the response is accepted:

      - Verify that the **Activity Log** records the successful drop transaction.
      - Verify that the effective drop date is recorded.
      - Verify that the **Facility** screen updates the EDI status to **Drop Accepted**.

6. If the response is rejected:

      - Verify that the rejection details are recorded in the **Activity Log**.
      - Verify that the system creates a review task.
      - Verify that the processed file is archived for audit and record keeping purposes.

---

## Key points

- EDI drop transactions are used to terminate active customer services.
- Drop requests can be initiated manually or automatically based on business rules.
- Valid account numbers, rate codes, and price agreements are required before submitting a drop request.
- Drop requests are transmitted through outbound EDI 814 transactions.
- Utility responses are processed through inbound EDI transactions.
- Accepted requests update the facility status to **Drop Accepted**.
- Rejected requests create review tasks and record rejection details in the **Activity Log**.
- Transaction status can be monitored through **Pending EDI Actions** and the **Activity Log**.
- Processed files are archived to support auditing and compliance requirements.

---

## Summary

The EDI drop transaction process enables users to terminate active customer services and communicate service cancellations to utilities through EDI 814 transactions. By creating drop requests, monitoring outbound and inbound processing activities, and reviewing transaction status updates, organizations can ensure accurate service termination, maintain compliance with utility requirements, and support customer account management throughout the service lifecycle.

---