# Configure a customer tax rate

A customer tax rate determines the percentage of taxes applied to customer invoices and billing transactions. Tax rates are used to calculate applicable federal, state, local, and utility-related taxes that must be collected and reported as part of the billing process. Maintaining accurate tax rates helps ensure compliance with regulatory requirements and supports accurate customer billing.

The customer tax rate configuration process allows users to update tax rates within the **nGenue** application and submit an Electronic Data Interchange (EDI) 814 transaction to communicate the change to the Local Distribution Company (LDC). The utility reviews the request and determines whether the requested tax rate change can be applied to the customer account.

Customer tax rate changes directly impact invoice calculations, tax reporting, settlement activities, and regulatory compliance. Maintaining accurate tax rates helps ensure that customer invoices reflect current tax obligations and approved utility requirements.

---

## Business benefits

Configuring customer tax rates helps organizations:

- Ensure customer invoices reflect accurate tax calculations.
- Support compliance with utility and regulatory requirements.
- Automate customer tax rate change requests through EDI transactions.
- Reduce manual communication with utilities.
- Improve visibility into tax rate changes and utility approvals.
- Support accurate billing, settlement, and tax reporting activities.
- Maintain consistency between utility and marketer tax records.

---

## Prerequisites

Before configuring a customer tax rate, ensure that:

- You have permission to add or modify records in the **Sales Tax Definition**, **End User**, and **Facility** screens.
- Required [security configurations](../../../../system_configuration/security_group/security_user_configuration.md), including [user type](../../../../system_configuration/security_group/user_types.md), [security user](../../../../system_configuration/security_group/security_user_configuration.md), [security group](../../../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../../../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- [End user](../../../../getting_started/end_users/overview.md) records are configured.
- [Facility](../../../../facility_management/overview.md) records are configured.
- Applicable tax definitions are configured.
- A valid utility account number is available.
- EDI communication services are configured and operational.
- Utility communication settings are configured.

---

## Procedure to configure a customer tax rate

### Step 1: Update the customer tax rate

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Sales Tax Definition* in the search bar.
4. Select `Sales Tax Definition` from the results.

      ![sales_tax_definition](../../../images/sales_tax_definition.png)

2. Go to the **Tax Rate History** tab.

      ![tax_rate_history](../../../images/edit_rate.png)

3. Click `Edit`.
4. Enter the new tax rate percentage.
5. Click `Save` to apply the changes.

      ![save](../../../images/save.png)

---

### Step 2: Access the Facility screen

1. Navigate to the [**End user**](../../../../getting_started/end_users/overview.md) screen.
2. Select the required **LDC**.
3. Click `Load End Users (Includes Inactive)`.
4. Select the required facility.
5. Click the `Facility` icon.

      ![facility_icon](../../../images/facility_icon.png)

6. The [**Facility**](../../../../facility_management/overview.md) screen opens.

7. Review the following sections:
       
      - **Facility Selection**: Displays a list of existing facilities.
      - **Facility Details**: Allows users to create EDI transactions and review transaction status information.

        ![facility_screen](../../../images/facility_screen.png)

---

### Step 3: Create a customer tax rate change request

1. In the **Facility Details** section, locate **Pending EDI Actions**.
2. Right-click and select `Add New EDI Action for This Facility`.

      ![pending_edi](../../../images/pending_edi_action.png)

3. Select `Change Customer Tax Rate`.
4. In the **Scheduled Action Date** option, select the date on which the customer tax rate change request should be submitted to the utility for processing.

      ![change_customer_tax_rate](../../../images/change_custumer_tax_rate.png)

5. Click `Accept` to save the request.
6. Verify that the request appears in **Pending EDI Actions**.
7. The system generates an outbound EDI file and transmits it to the utility for verification.
8. Verify that the EDI status displays **Awaiting Response**.

---

### Step 4: Review customer tax rate change status

1. Review the submitted request in the **Pending EDI Actions** section.
2. Monitor the EDI transaction status after utility processing.
3. Verify that the utility response confirms the customer tax rate update.
4. Review transaction history in the **Activity Log** when applicable.

---

## Key points

- Customer tax rates determine the taxes applied to customer invoices and billing transactions.
- Customer tax rate changes require validation through an EDI 814 transaction.
- Tax rate updates are configured through the **Sales Tax Definition** screen.
- Customer tax rate change requests are initiated from the **Facility** screen.
- Outbound EDI transactions transmit the requested tax rate changes to the utility.
- Utility responses are processed automatically through inbound EDI transactions.
- Utility approval is required before the customer tax rate change becomes effective.
- Transaction status updates can be monitored through the **Activity Log** and **Pending EDI Actions** sections.
- Accurate tax rates help ensure correct billing, settlement, and tax reporting calculations.

---

## Summary

The customer tax rate configuration process enables users to update tax rates and submit customer tax rate change requests within **nGenue**. By updating the applicable tax rate and initiating an EDI 814 transaction, users can maintain accurate billing configurations, support regulatory compliance requirements, and ensure that customer invoices reflect current tax obligations. The automated EDI process provides visibility into request processing, utility responses, and transaction status updates throughout the customer tax rate change lifecycle.

---