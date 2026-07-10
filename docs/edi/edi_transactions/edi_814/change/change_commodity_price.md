# Configure a commodity price

A commodity price represents the unit cost of natural gas supplied to an end user under a specific pricing agreement. Commodity prices are used to calculate customer charges, determine billing amounts, and establish the supply cost applied throughout the contract period. Accurate commodity pricing is essential for maintaining billing accuracy, contract compliance, and customer profitability.

The commodity price configuration process allows users to update pricing agreements and submit an Electronic Data Interchange (EDI) 814 transaction to communicate the change to the Local Distribution Company (LDC). The utility reviews the request and determines whether the requested commodity price change can be applied to the customer account.

Commodity price changes directly impact billing calculations, customer invoices, settlement activities, and financial reporting. Maintaining accurate commodity prices helps ensure that customers are billed according to approved contract terms and utility requirements.

---

## Business benefits

Configuring commodity prices helps organizations:

- Maintain accurate customer pricing throughout the contract lifecycle.
- Support accurate billing and settlement calculations.
- Ensure customer invoices reflect approved contract pricing.
- Automate commodity price change requests through EDI transactions.
- Reduce manual communication with utilities.
- Improve visibility into pricing changes and utility approvals.
- Support contract compliance and regulatory requirements.

---

## Prerequisites

Before configuring a commodity price, ensure that:

- You have permission to add or modify records in the **End User**, **Price Agreement**, and **Facility** screens.
- Required [security configurations](../../../../system_configuration/security_group/security_user_configuration.md), including [user type](../../../../system_configuration/security_group/user_types.md), [security user](../../../../system_configuration/security_group/security_user_configuration.md), [security group](../../../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../../../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- [End user](../../../../getting_started/end_users/overview.md) records are configured.
- [Price agreement](../../../../prospect_quote_engine/ldc_pricing_product_configuration.md) records are configured.
- [Facility](../../../../facility_management/overview.md) records are configured.
- A valid utility account number is available.
- EDI communication services are configured and operational.
- Utility communication settings are configured.

---

## Procedure to configure a commodity price

### Step 1: Update the commodity price

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *End User* in the search bar.
4. Select `End User` from the results.

      ![end_user](../../../images/enduser_search.png)

5. Click the `Price Agreement` icon.

      ![price_agreement](../../../images/price_agreement_1.png)

6. The [**Price Agreement**](../../../../prospect_quote_engine/ldc_pricing_product_configuration.md) screen opens.
7. Select the required price agreement record.
8. Go the `Price Tiers` tab.
9. Click `Edit`.
10. Enter the required commodity price in `All-in Price`.

      ![price_tiers](../../../images/price_tier.png)

11. Click `Save` to apply the changes.

---

### Step 2: Access the Facility screen

1. Navigate to the [**End User**](../../../../getting_started/end_users/overview.md) screen.
2. Select the required facility.
3. Click the `Facility` icon.

      ![facility_icon](../../../images/facility_icon.png)

4. The [**Facility**](../../../../facility_management/overview.md) screen opens.

5. Review the following sections:

      - **Facility Selection**: Displays available facility records.
      - **Facility Details**: Allows users to create EDI transactions and review transaction status information.

           ![facility_screen](../../../images/facility_screen.png)

---

### Step 3: Create a commodity price change request

1. In the **Facility Details** section, locate **Pending EDI Actions**.
2. Right-click and select `Add New EDI Action for This Facility`.

      ![pending_edi](../../../images/pending_edi_action.png)

3. Select `Change Commodity Price`.
4. In the **Scheduled Action Date** option, select the date on which the commodity price change request should be submitted to the utility for processing.

      ![change_commodity_price](../../../images/change_commodity_price.png)

5. Click `Accept` to save the request.
6. Verify that the request appears in **Pending EDI Actions**.
7. The system generates an outbound EDI file and transmits it to the utility for verification.
8. Verify that the EDI status displays **Awaiting Response**.

---

### Step 4: Review commodity price change status

1. Review the submitted request in the **Pending EDI Actions** section.
2. Monitor the EDI transaction status after utility processing.
3. Verify that the utility response confirms the commodity price update.
4. Review transaction history in the **Activity Log** when applicable.

---

## Key points

- Commodity prices determine the gas supply charges applied to customer accounts.
- Commodity price changes require validation through an EDI 814 transaction.
- Commodity price updates are configured through the **Price Agreement** screen.
- Commodity price change requests are initiated from the **Facility** screen.
- Outbound EDI transactions transmit the requested commodity price changes to the utility.
- Utility responses are processed automatically through inbound EDI transactions.
- Utility approval is required before the commodity price change becomes effective.
- Transaction status updates can be monitored through the **Activity Log** and **Pending EDI Actions** sections.
- Accurate commodity pricing helps ensure correct billing and settlement calculations.

---

## Summary

The commodity price configuration process enables users to update customer pricing agreements and submit commodity price change requests within **nGenue**. By updating the commodity price and initiating an EDI 814 transaction, users can maintain accurate billing configurations, support utility compliance requirements, and ensure that customer pricing reflects approved contract terms. The automated EDI process provides visibility into request processing, utility responses, and transaction status updates throughout the commodity price change lifecycle.

---