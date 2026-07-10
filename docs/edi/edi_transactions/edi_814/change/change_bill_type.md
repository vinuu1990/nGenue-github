# Configure a bill type

A bill type determines how utility billing information is processed and delivered between the utility, marketer, and customer. It defines the billing relationship for an account and controls whether invoices are generated directly by the utility, by the marketer, or through a combination of both. Bill type configurations play a critical role in billing operations, customer account management, settlement activities, and regulatory compliance.

The **End User** and **Facility** screens allow users to configure billing preferences and submit bill type change requests. Bill type changes are processed through an Electronic Data Interchange (EDI) 814 transaction, which is sent to the Local Distribution Company (LDC) for validation and approval before the requested change becomes effective.

---

## Business benefits

Configuring bill types helps organizations:

- Establish the correct billing relationship between customers, marketers, and utilities.
- Ensure billing processes comply with utility and regulatory requirements.
- Support customer onboarding and account maintenance activities.
- Automate bill type change requests through EDI transactions.
- Improve billing accuracy and settlement processing.
- Maintain visibility into billing configuration changes and transaction statuses.
- Reduce manual communication with utilities.

---

## Prerequisites

Before configuring a bill type, ensure that:

- You have permission to add or modify records in the **End User** and **Facility** screens.
- Required [security configurations](../../../../system_configuration/security_group/security_user_configuration.md), including [user type](../../../../system_configuration/security_group/user_types.md), [security user](../../../../system_configuration/security_group/security_user_configuration.md), [security group](../../../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../../../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- [End user](../../../../getting_started/end_users/overview.md) records are configured.
- [Facility](../../../../facility_management/overview.md) records are configured.
- A valid utility account number is available.
- EDI communication services are configured and operational.
- Utility communication settings are configured.

---

## Procedure to configure a bill type

### Step 1: Configure the bill type

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *End User* in the search bar.
4. Select `End User` from the results.

      ![end_user](../../../images/enduser_search.png)

5. In the **End User Query** section, select the required **End User**.
6. Click `Edit` to modify the selected record.
7. Select the `General` tab.
8. In the **Retail Billing Method and Description** dropdown, select the bill type that determines how utility billing information is processed and delivered for the selected end user.

      ![rate_ready](../../../images/rate_ready.png)

9. Click `Save` to apply the changes.

---

### Step 2: Access the Facility screen

1. In the **End User** screen, select the required **LDC**.
2. Click `Load End Users (Includes Inactive)`.
3. Select the required facility.
4. Click the `Facility` icon.

      ![facility_icon](../../../images/facility_icon.png)

5. The **Facility** screen opens.
6. Review the following sections:

      - **Facility Selection**: Displays available facility records.
      - **Facility Details**: Allows users to manage facility transactions and review EDI transaction status.

           ![facility_screen](../../../images/facility_screen.png)

---

### Step 3: Create a switch bill type request

1. In the **Facility Details** section, locate **Pending EDI Actions**.
2. Right-click and select `Add New EDI Action for This Facility`.

      ![pending_edi](../../../images/pending_edi_action.png)

3. Select `Switch to Bill Type`.
4. In the **Scheduled Action Date** field, select the date on which the bill type change request should be submitted to the utility for processing.

      ![switch_bill_type](../../../images/switch_bill_type.png)

5. Click `Accept` to save the request.
6. The EDI service processes the request based on the scheduled date.
7. The system generates an outbound EDI file and transmits it to the utility for verification.
8. The **Facility** screen updates the EDI status to **Awaiting Response**.

---

### Step 4: Review bill type change status

1. Review the bill type change request in the **Pending EDI Actions** section.
2. Monitor the EDI transaction status after the utility processes the request.
3. Verify that the utility response updates the facility enrollment status appropriately.
4. Review transaction history in the **Activity Log** when applicable.

---

## Key points

- Bill types define how utility billing information is processed and delivered.
- Bill type changes require utility validation through an EDI 814 transaction.
- Switch bill type requests are initiated from the **Facility** screen.
- Outbound EDI transactions transmit bill type change requests to the utility.
- Utility responses are processed automatically through inbound EDI transactions.
- EDI processing updates the transaction status automatically.
- Utility approval is required before the bill type change becomes effective.
- Bill type change activity can be monitored through the **Activity Log** and **Pending EDI Actions** sections.

---

## Summary

The bill type configuration process enables users to update customer billing preferences and submit bill type change requests within **nGenue**. By configuring the appropriate bill type and initiating an EDI 814 switch request, users can ensure accurate billing setup, utility compliance, and successful customer account management workflows. The automated EDI process provides visibility into request processing, utility responses, and transaction status updates throughout the bill type change lifecycle.

---