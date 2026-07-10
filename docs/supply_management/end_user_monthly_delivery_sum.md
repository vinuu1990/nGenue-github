# Review end user monthly delivery summary

Monthly delivery summary review helps organizations analyze and validate an end user’s gas delivery activity for a selected month. The summary provides a consolidated view of deliveries, nominations, demand, supply allocations, and imbalance values, allowing users to verify whether actual gas deliveries align with operational expectations and nominated quantities.

Reviewing monthly delivery data is important for validating usage trends, identifying operational discrepancies, reconciling billing differences, analyzing supply balances, and supporting forecasting and settlement activities. The summary also helps users monitor over-delivery or under-delivery situations that may impact balancing requirements, operational planning, or financial settlements.

In **nGenue**, the **End User Monthly Delivery Summary** screen allows users to filter and load delivery records based on LDC, pool, rate rider, legal entity, business unit, portfolio, strategy, and reporting month. The screen then displays day-by-day delivery, demand, supply, and imbalance information for the selected criteria.

---

## Business benefits

* Helps validate monthly gas delivery activity for end users.
* Supports reconciliation of deliveries, nominations, and supply balances.
* Helps identify over-delivery and under-delivery conditions.
* Improves visibility into demand, supply, and imbalance trends.
* Supports operational balancing and settlement activities.
* Helps validate billing accuracy using delivery and usage information.
* Supports forecasting and supply-planning analysis.
* Improves operational and financial reconciliation processes.

---

## Prerequisites

Before reviewing the end user monthly delivery summary, ensure that:

* You have permission to view records in the **End User Monthly Delivery Summary** screen.
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* Required [Local Distribution Company (LDC)](../ldcs/ldcs_configure.md) configurations are completed.
* Required [facility](../facility_management/add_facility.md) configurations are completed.
* Required [end user](../getting_started/end_users/create_end_user.md) configurations are completed.
* Required [LDC pool](../ldcs/pool_management/configure_pool_management.md) configurations are completed.
* Required [LDC rate](../ldcs/ldcs_rider/configure_ldcs_riders.md) configurations are completed.
* End user delivery data is imported or calculated for the selected reporting month.

---

## Procedure to review end user monthly delivery summary

### Step 1: Access the End User Monthly Delivery Summary screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *End User Monthly Delivery Summary* in the search bar.
4. Select `End User Monthly Delivery Summary` from the search results.

     ![end_user_monthly_delivery_sum](../supply_management/images/end_user_del_sum_nav.png)

5. The **End User Monthly Delivery Summary** screen opens.

6. Review the available screen sections:

     * **End User Monthly Delivery Query**: Allows users to define filters used to retrieve monthly delivery summary records.
     * **End User Monthly Delivery Records**: Displays delivery summary results based on the selected query criteria.

         ![end_user_monthly_delivery_sum](../supply_management/images/end_user_del_sum_screen.png)

---

### Step 2: Configure monthly delivery query filters

1. In the **End User Monthly Delivery Query** section, enter the required details.

    | Field | Description |
    |------|-------------|
    | LDC | Select the Local Distribution Company whose monthly delivery data should be reviewed. |
    | Pool | Select the supply or pricing pool associated with the end user deliveries. |
    | Rate Rider | Select the applicable rate rider used to filter delivery records tied to specific pricing structures. |
    | Legal Entity | Select the legal entity responsible for the supply or billing relationship. |
    | Business Unit | Select the business unit used to categorize or organize end user accounts. |
    | Portfolio | Select the portfolio grouping used to filter results based on marketer or supply strategy assignments. |
    | Strategy | Select the commercial or supply strategy associated with the end user deliveries. |
    | Month and Year | Select the reporting month and year for which the delivery summary should be retrieved. |

---

### Step 3: Load monthly delivery records

1. Review the selected query filters.

2. Click `Load End User Monthly Delivery Data` to retrieve the monthly delivery summary records.

     ![end_user_monthly_delivery_sum](../supply_management/images/end_user_del_sum_load.png)

3. The system loads the matching delivery summary records into the **End User Monthly Delivery Records** section.

---

### Step 4: Review delivery summary results

1. Review the daily delivery summary records displayed in the **End User Monthly Delivery Records** section.

2. Verify the delivery, nomination, demand, supply, and imbalance values for the selected month.

3. Review the available delivery summary fields.

    | Field | Description |
    |------|-------------|
    | Date | Displays the delivery date for the daily summary record. |
    | Sum_BAV | Displays the billed account volume (BAV) representing the delivered gas quantity recorded for the end user. |
    | BAV_NOM_Balance | Displays the difference between billed account volume and nominated volume to identify over-delivery or under-delivery conditions. |
    | Demand | Displays the calculated or metered gas demand for the selected date. |
    | Supply | Displays the quantity of gas supply delivered or allocated to the end user. |
    | Balance | Displays the net daily imbalance calculated using supply minus demand values. |

     ![end_user_monthly_delivery_sum](../supply_management/images/end_user_del_sum_rec.png)

---

## Key points

* The monthly delivery summary provides day-by-day delivery and supply information for end users.
* Delivery records can be filtered using LDC, pool, rate rider, legal entity, portfolio, strategy, and reporting month.
* The **BAV_NOM_Balance** field helps identify differences between billed and nominated volumes.
* The **Balance** field helps users analyze operational imbalances between supply and demand.
* Delivery summary data supports reconciliation, forecasting, settlement, and billing validation activities.
* Daily imbalance analysis helps identify operational or scheduling discrepancies.

---

## Summary

The end user monthly delivery summary helps organizations review and validate daily gas delivery activity for selected end users and reporting periods.

By analyzing delivery volumes, nominations, supply allocations, demand values, and imbalance calculations, users can improve operational reconciliation, validate billing accuracy, identify balancing issues, and support settlement and forecasting activities within nGenue.

---