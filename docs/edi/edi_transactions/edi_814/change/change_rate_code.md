# Configure a rate code

A rate code defines the pricing classification assigned to an end user by a utility or Local Distribution Company (LDC). Rate codes determine how delivery charges, service fees, transportation costs, taxes, and other billing components are calculated and applied to a customer account. Utilities use rate codes to group customers into specific billing categories based on service type, customer classification, usage characteristics, and regulatory requirements.

The rate code configuration process allows users to update the pricing classification associated with an end user and submit an Electronic Data Interchange (EDI) 814 transaction to communicate the change to the LDC. The utility reviews the request and determines whether the requested rate code change can be applied to the customer account.

Rate code changes directly impact billing calculations, pricing structures, settlement activities, and regulatory reporting. Maintaining accurate rate codes helps ensure that customers are billed correctly according to utility requirements and applicable tariff schedules.

---

## Business benefits

Configuring rate codes helps organizations:

- Ensure customers are assigned to the correct utility pricing classification.
- Support accurate billing and settlement calculations.
- Maintain compliance with utility tariff requirements.
- Automate rate code change requests through EDI transactions.
- Reduce manual communication with utilities.
- Improve visibility into utility account changes and approvals.
- Support customer account maintenance and pricing updates.

---

## Prerequisites

Before configuring a rate code, ensure that:

- You have permission to add or modify records in the **End User**, **Price Agreement**, and **Facility** screens.
- Required [security configurations](../../../../system_configuration/security_group/security_user_configuration.md), including [user type](../../../../system_configuration/security_group/user_types.md), [security user](../../../../system_configuration/security_group/security_user_configuration.md), [security group](../../../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../../../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- [End user](../../../../getting_started/end_users/overview.md) records are configured.
- [Facility](../../../../facility_management/overview.md) records are configured.
- [Price agreement](../../../../prospect_quote_engine/ldc_pricing_product_configuration.md) records are configured.
- A valid utility account number is available.
- EDI communication services are configured and operational.
- Utility communication settings are configured.

---

## Procedure to configure a rate code

### Step 1: Update the rate code

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *End User* in the search bar.
4. Select `End User` from the results.

      ![end_user](../../../images/enduser_search.png)

5. Click the `Price Agreement` icon.

      ![price_agreement](../../../images/price_agreement_1.png)

6. The **Price Agreement** screen opens.
7. Select the required price agreement record.

      ![price_agreement_screen](../../../images/price_agreement_screen.png)

8. Click `Edit`.
9. Select the utility rate code that should be applied to the selected end user and price agreement.

      ![rate_code](../../../images/rate_code.png)

10. Click `Accept` to save the changes.

---

### Step 2: Access the Facility screen

1. In the **End User** screen, select the required facility.
5. Click the `Facility` icon.

      ![facility_icon](../../../images/facility_icon.png)

6. The **Facility** screen opens.

7. Review the following sections:

      - **Facility Selection**: Displays available facility records.
      - **Facility Details**: Allows users to create EDI transactions and review transaction status information.

           ![facility_screen](../../../images/facility_screen.png)

---

### Step 3: Create a rate code change request

1. In the **Facility Details** section, locate **Pending EDI Actions**.
2. Right-click and select `Add New EDI Action for This Facility`.

    ![pending_edi](../../../images/pending_edi_action.png)

3. Select `Rate Code Change`.

4. In the **Scheduled Action Date** option, select the date on which the rate code change request should be submitted to the utility for processing. |

      ![rate_code](../../../images/rate_code.png)

5. Click `Accept` to save the request.
6. Verify that the request appears in **Pending EDI Actions**.
7. The system generates an outbound EDI file and transmits it to the utility for verification.
8. Verify that the EDI status displays **Awaiting Response**.

---

### Step 4: Review rate code change status

1. Review the submitted request in the **Pending EDI Actions** section.
2. Monitor the EDI transaction status after utility processing.
3. Verify that the utility response confirms the rate code update.
4. Review transaction history in the **Activity Log** when applicable.

---

## Key points

- Rate codes determine how utility pricing structures and delivery charges are applied to customer accounts.
- Rate code changes require validation through an EDI 814 transaction.
- Rate code change requests are initiated from the **Facility** screen.
- Outbound EDI transactions transmit the requested rate code changes to the utility.
- Utility responses are processed automatically through inbound EDI transactions.
- Utility approval is required before the rate code change becomes effective.
- Transaction status updates can be monitored through the **Activity Log** and **Pending EDI Actions** sections.
- Accurate rate code assignments help ensure correct billing and settlement calculations.

---

## Summary

The rate code configuration process enables users to update utility pricing classifications and submit rate code change requests within **nGenue**. By updating the appropriate rate code and initiating an EDI 814 transaction, users can maintain accurate billing configurations, support utility compliance requirements, and ensure proper pricing assignment for end users. The automated EDI process provides visibility into request processing, utility responses, and transaction status updates throughout the rate code change lifecycle.

---