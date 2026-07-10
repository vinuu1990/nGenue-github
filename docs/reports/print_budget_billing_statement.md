# Print budget billing statement report

Budget billing helps smooth seasonal fluctuations in energy costs by spreading estimated annual charges evenly across billing cycles. Instead of charging customers strictly based on monthly usage, budget billing calculates an averaged billing amount to improve payment predictability and reduce seasonal billing fluctuations.

The **Print Budget Billing Statement** screen allows users to generate statements for customers enrolled in budget billing programs. Billing teams use this report to generate customer-facing statements and internal review documents based on Local Distribution Company (LDC), pool, rate class, and active end user filters.

---

## Prerequisites

Before you print budget billing statement report, ensure that:

- You have permission to add or modify records in the **Print Budget Billing Statement** screen.
- Budget billing is configured for the applicable end users.
- [Pricing agreements](../getting_started/end_users/add_price_agreement.md) and [rates](../getting_started/configure_rates_tariffs.md) are active for the selected reporting period.
- Cycle billing calculations are processed successfully.

---

## Procedure to print budget billing statement report

### Step 1: Access the Print Budget Billing Statement screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Budget Billing* in the search bar.
4. Select `Print Budget Billing Statement` from the results.

     ![budget_billing_1](./images/budget_billing_1.png)

5. The **Print Budget Billing Statement** screen opens.

---

### Step 2: Configure report filters

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | LDC | Select the Local Distribution Company used to generate budget billing statements. |
    | Pool | Select the pool used to restrict the report to a specific pool within the selected LDC. |
    | Rate | Select the rate class used to filter budget billing statements for the selected customer segment. |
    | End Users (Active Only) | Select this option to include active end users enrolled in budget billing. |

3. These filters help generate statements for a targeted customer segment.

     ![budget_billing_2](./images/budget_billing_2.png)

---

### Step 3: Preview and print the report

1. Review the selected report filters.
2. Use the available report actions:

     * `Print` - Send the report directly to the configured printer.
     * `Print Preview` - Open the report in preview mode before printing.
     * `Print Setup` - Open printer configuration settings.

          ![budget_billing_3](./images/budget_billing_3.png)

3. Confirm the report output before final distribution.

!!! note
    When `Print` or `Print Preview` is selected, the report opens in a new window for review and printing.

---

## Key points

* Budget billing statements display averaged billing amounts instead of actual monthly usage.
* LDC, Pool, and Rate filters help target specific customer segments.
* Active-only filtering helps prevent generating statements for inactive end users.
* Previewing the report helps validate statement accuracy before distribution.
* Budget billing statements support controlled customer communication workflows.

---

## Summary

The **Print Budget Billing Statement** screen enables users to generate budget billing statements within **nGenue**.

By applying targeted customer filters and reviewing statement details before distribution, users can support accurate customer communication, billing validation, and operational billing workflows.

---