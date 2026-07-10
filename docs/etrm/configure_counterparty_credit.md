# Configure counterparty credit

Counterparty credit enables you to define credit limits for counterparties and monitor their financial exposure based on trading activities. It helps you manage credit risk by comparing approved credit limits with calculated exposure derived from active deals, pricing data, and mark-to-market (MTM) valuations.

The **Counterparty Credit** screen allows you to configure credit limits, review available credit, monitor utilization, and analyze counterparty exposure. Maintaining accurate credit information helps ensure that trading activities remain within approved financial limits and supports informed risk management decisions.

---

## Prerequisites

Before you configure counterparty credit, ensure that:

- You have permission to add or modify records in the **Counterparty Credit** screen.
- Required security configurations, including [user type](../../system_configuration/security_group/user_types.md), [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- The required counterparty records are configured and active.
- Deal management records are configured.
- Pricing, index, and curve configurations are completed.
- Mark-to-Market (MTM) is configured to calculate counterparty exposure.

---

## Procedure to configure counterparty credit

### Step 1: Access the Counterparty Credit screen

1. Log in to **nGenue**.
2. Click `Quick Access` in the upper-right corner of the application.

    ![quick_access](../../assets/images/icons/new_ui/quick_access.png)

3. Enter *Counterparty Credit* in the search field.
4. Select `Counterparty Credit` from the results.

    ![counterparty_credit_search](./images/counterparty_credit_search.png)

5. The **Counterparty Credit** screen opens.
6. The screen contains the following tabs:

    - **Credit Details**: Enables you to configure and maintain counterparty credit limits.
    - **Credit Exposure**: Enables you to review calculated credit exposure for counterparties.

    ![counterparty_credit_screen](./images/counterparty_credit_screen.png)

---

### Step 2: Configure credit limits

1. Click the **Credit Details** tab.
2. Use the available filters to locate the required counterparty.
3. Complete the fields listed in the table below.

    | Field | Description |
    | ------ | ----------- |
    | Entity ID | Select the entity whose counterparty credit records you want to review. |
    | Limit Type ID | Select the limit type used to filter configured credit limits. |
    | Value | Enter or select a value to filter the displayed credit limit records. |
    | Counterparty | Select the counterparty for which you want to configure or review credit limits. |
    | Limit Type | Select the type of credit limit to display or configure. |

4. Review the configured credit summary displayed in the grid.

    | Field | Description |
    | ------ | ----------- |
    | Counterparty | Displays the configured counterparty. |
    | Total Limit | Displays the total approved credit limit for the counterparty. |
    | Collateral | Displays the collateral amount applied to the counterparty. |
    | Letter of Credit | Displays the approved letter of credit amount. |
    | Open Credit Limit | Displays the remaining available credit limit. |
    | Parent Guarantee | Displays the parent guarantee amount associated with the counterparty. |
    | Prepayment | Displays the prepayment amount available for the counterparty. |

5. Click `Add` to create a new credit limit.
6. Complete the fields listed in the table below.

    | Field | Description |
    | ------ | ----------- |
    | Limit Type | Select the type of credit limit to assign. |
    | Amount | Enter the approved credit limit amount. |
    | Start Date | Select the effective start date for the credit limit. |
    | End Date | Select the expiration date for the credit limit. |
    | Notes | Enter any additional information related to the credit limit. |

7. Click `Save`.

    ![counterparty_credit_details](./images/counterparty_credit_details.png)

---

### Step 3: Review credit exposure

1. Click the **Credit Exposure** tab.
2. Select the required **End of Day (EOD)** date.
3. Optionally select **Show Unconfigured Limit** to include counterparties without configured credit limits.
4. Click `Load`.
5. The system retrieves the calculated credit exposure records.
6. Review the fields listed in the table below.

    | Field | Description |
    | ------ | ----------- |
    | Counterparty | Displays the counterparty associated with the calculated exposure. |
    | Total Limit | Displays the configured credit limit for the counterparty. |
    | Usage | Displays the amount of credit currently utilized. |
    | % Utilized | Displays the percentage of the total credit limit that has been used. |
    | Total Exposure | Displays the total calculated exposure based on active deals and pricing data. |
    | Outstanding | Displays the outstanding receivable amount. |
    | Delivered Not Invoiced | Displays the value of delivered quantities that have not yet been invoiced. |
    | MTM (Mark-to-Market) | Displays the mark-to-market valuation of open positions. |
    | Deal Number | Displays the reference number of the associated deal. |
    | Instrument Name | Displays the instrument associated with the deal. |

    ![counterparty_credit_exposure](./images/counterparty_credit_exposure.png)

    !!! note "Note"
        The system displays credit exposure only after you click `Load` and only for counterparties that have configured deals. Credit exposure is calculated using deal pricing, index values, curve values, and Mark-to-Market (MTM) configuration.

---

### Step 4: Verify the configuration

After configuring the counterparty credit information, verify that:

- The configured credit limit is displayed for the selected counterparty.
- The effective dates are correct.
- Credit exposure is calculated successfully.
- Usage and utilization percentages reflect the current trading activity.
- MTM values are calculated correctly.
- Counterparty exposure remains within the approved credit limits.

---

## Key points

- Configure credit limits before executing trading activities with a counterparty.
- Credit exposure is calculated dynamically using deal, pricing, and MTM data.
- Counterparties without configured deals do not display exposure information.
- Monitor utilization percentages regularly to identify potential credit limit breaches.
- Review expired credit limits periodically and update them as required.

---

## Summary

The **Counterparty Credit** screen enables you to configure counterparty credit limits and monitor calculated financial exposure within **nGenue**.

By maintaining credit limits and reviewing calculated exposure, you can proactively manage counterparty risk, monitor credit utilization, and support informed trading decisions while ensuring compliance with approved credit policies.