# Configure Enrollment (814) transactions

Enrollment (814) transactions are Electronic Data Interchange (EDI) transactions used to enroll customers with a utility. In **nGenue**, enrollment requests can be initiated manually or automatically and are processed through outbound and inbound EDI workflows that communicate with utility providers.

The enrollment (814) transaction process allows users to create enrollment requests, transmit enrollment information to utilities, receive enrollment responses, and track enrollment status throughout the customer onboarding lifecycle. This process supports regulatory compliance, automated customer enrollment, EDI communication, and operational tracking workflows.

---

## Business benefits

Configuring enrollment (814) transactions helps organizations:

- Automate customer enrollment processes.
- Reduce manual communication with utilities.
- Improve customer onboarding efficiency.
- Track enrollment status throughout the enrollment lifecycle.
- Maintain compliance with utility enrollment requirements.
- Improve visibility into enrollment processing activities.
- Reduce enrollment processing errors.
- Maintain auditable enrollment transaction records.

---

## Prerequisites

Before configuring enrollment (814) transactions, ensure that:

- You have permission to create and manage enrollment (814) transactions.
- Required [security user](../../../../system_configuration/security_group/security_user_configuration.md), [security group](../../../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
- The applicable [LDC](../../../../ldcs/ldcs_overview.md) is configured.
- The [end user](../../../../getting_started/end_users/overview.md) record is configured.
- The associated [facility](../../../../facility_management/overview.md) record is configured.
- A valid account number is available for the enrollment request.
- The applicable price agreement is configured.
- The Meter Read Cycle (MRC) is configured for the selected LDC.
- EDI communication services are configured and operational.
- Utility communication settings and FTP configurations are available.

---

## Procedure to configure enrollment (814) transactions

### Step 1: Access the Facility screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *End user* in the search bar.
4. Select `End User` from the results.

      ![end_user](../../../images/enduser_search.png)

5. Select the required **LDC** and click `Load End Users (Includes Inactive)`.
6. Select the required facility.
7. Click the `Facility` icon.

      ![facility_icon](../../../images/facility_icon_copy.png)

8. The **Facility** screen opens.

9. Review the following sections:

    - **Facility Selection**: Displays available facility records.
    - **Facility Details**: Allows users to manage facility transactions and review EDI status information.

         ![facility_screen](../../../images/facility_screen.png)

---

### Step 2: Create an enrollment request

1. In the **Facility Details** section, locate **Pending EDI Actions**.
2. Right-click and select `Add New EDI Action for this Facility`.

      ![pending_edi](../../../images/pending_edi_action.png)

3. Select `Enrollment Request`.

      ![enrollment_request](../../../images/enrollment_request.png)

4. Select the price agreement associated with the enrollment request.

      ![price_agreement](../../../images/price_agreement_copy.png)

5. Select the date on which the enrollment request will be submitted to the utility.

5. Click `Accept` to save the enrollment request.
      
      ![scheduled_action_date](../../../images/scheduled_action.png)

6. Verify that the enrollment request appears in **Pending EDI Actions**.
7. Review the **Activity Log** to confirm that the enrollment request has been created successfully.
8. Verify that the EDI status displays **Awaiting Confirmation**.

      ![awaiting_enrollment_confirmation](../../../images/awaiting_confirmation.png)

---

### Step 3: Submit an auto-enrollment transaction request

1. Go to the [**Quote Engine**](../../../../prospect_quote_engine/index.md) screen.
2. In the **Quote** tab, accept the quote.

      ![accepts_quote](../../../images/accept_quotes.png)

3. Right-click the accepted quote.
4. Select `Convert to Active End User`.

      ![convert_to_active_end_user](../../../images/convert_to_active_user.png)

5. In the new customer wizard, enable `Requires Enrollment` to automatically generate an enrollment request when the prospect is converted to an active end user.

      ![requires_enrollment](../../../images/requires_enrollment.png)

6. Complete the remaining conversion steps.
7. Save the record.
8. Verify that the system automatically:

    - Creates the enrollment request.
    - Calculates the scheduled enrollment date based on the MRC.
    - Adds the enrollment request to the EDI schedule.
    - Initiates the enrollment workflow on the scheduled processing date.

---

### Step 4: Review the enrollment request outbound process

1. Verify that the enrollment request is added to the EDI schedule.
2. Verify that the EDI service processes the request at the scheduled time.
3. Review the outbound EDI enrollment file generated by the system.
4. Verify that the outbound file is transmitted to the utility through the configured communication method.
5. Review the **Activity Log** entry created for the outbound enrollment transaction.

      ![export_sessions](../../../images/export_sessions.png)

6. Verify that the enrollment request appears in the following locations:

      - **Pending EDI Actions**: Displays enrollment requests awaiting processing.
      - **Activity Log**: Displays enrollment request activity and processing history.

---

### Step 5: Review the enrollment response inbound process

1. Verify that the EDI service retrieves the inbound enrollment response file from the utility.
2. Verify that the system validates and decrypts the inbound file.
3. Review the enrollment response processing results.
4. Verify that the system updates the enrollment status automatically based on the utility response.

5. If the enrollment request is accepted:

      - Verify that the effective enrollment date is recorded in the **Activity Log**.
      - Verify that the **Facility** screen updates the EDI status to **Enrollment Accepted**.

6. If the enrollment request is rejected:

      - Review the rejection reason recorded in the **Activity Log**.
      - Review the task created for investigation and follow-up.
      - Verify that the processed file is archived for auditing purposes.

           ![import_sessions](../../../images/import_sessions.png)

---

## Key points

- Enrollment (814) transactions support customer onboarding and utility enrollment workflows.
- Enrollment requests can be submitted manually from the **Facility** screen.
- Enrollment requests can be generated automatically during prospect conversion.
- Outbound EDI files transmit enrollment information to utility providers.
- Inbound EDI responses update enrollment status automatically.
- Activity logs provide complete enrollment tracking and audit visibility.
- Rejected enrollment requests generate review tasks for corrective action.
- Enrollment status can be monitored through the **Facility** screen and **Activity Log**.
- Enrollment processing supports both manual and automated customer onboarding workflows.

---

## Summary

The enrollment (814) transaction process enables users to submit, monitor, and manage customer enrollment requests within **nGenue**. By supporting manual enrollment requests, automated enrollment workflows, outbound EDI processing, and inbound utility responses, the system streamlines customer onboarding while maintaining accurate enrollment tracking, utility communication, and audit visibility.

---