# Review LDC pool forecast

LDC pool forecasting helps organizations estimate future natural gas demand, projected supply requirements, expected pool costs, and potential imbalances for each Local Distribution Company (LDC) pool. These forecasts support operational planning, purchasing decisions, scheduling activities, and supply management by providing forward-looking visibility into pool-level consumption and cost behavior.

Forecast calculations use historical delivery patterns, pool configurations, cost curves, supply regions, and projected usage trends to estimate future pool demand and associated supply costs. The forecast results help users evaluate projected unit costs, analyze supply exposure, identify possible imbalances, and optimize gas purchasing and transportation strategies.

In nGenue, the **LDC Pool Forecast** screen allows users to filter and load forecast data based on date range, LDC, supply region, LDC pool, and cost curve selections. The screen then displays projected pool volumes, supply values, costs, and imbalance information for forecasting and supply-planning analysis.

---

## Business benefits

* Helps forecast future natural gas demand for LDC pools.
* Supports supply-planning and purchasing decisions.
* Helps estimate projected supply costs and unit pricing.
* Identifies expected imbalances between supply and demand.
* Supports evaluation of cost exposure using configurable cost curves.
* Helps optimize transportation and scheduling decisions.
* Provides visibility into projected pool-level volumes and costs.
* Supports operational planning and supply-management activities.

---

## Prerequisites

Before reviewing an LDC pool forecast, ensure that:

* You have permission to view records in the **LDC Pool Forecast** screen.
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* Required [LDC](../ldcs/ldcs_configure.md) configurations are completed.
* Required [facility](../facility_management/add_facility.md) configurations are completed.
* Required [LDC pool](../ldcs/pool_management/configure_pool_management.md) configurations are completed.
* Required [LDC rate](../ldcs/ldcs_rider/configure_ldcs_riders.md) configurations are completed.
* Required [end user](../getting_started/end_users/create_end_user.md) configurations are completed.
* Required [deal management](../deal_management/types_of_deal/physical_deal.md) configurations are completed.
* Historical delivery and consumption data is available for forecast calculations.

---

## Procedure to review LDC pool forecast

### Step 1: Access the LDC Pool Forecast screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *LDC Pool Forecast* in the search bar.
4. Select `LDC Pool Forecast` from the search results.

     ![ldc_pool_forecast](../supply_management/images/ldc_pool_forecast_nav.png)

5. The **LDC Pool Forecast** screen opens.

6. Review the available screen sections:

    * **Forecast Query**: Allows users to define filters and load forecast data.
    * **Forecast Results**: Displays projected pool-level forecast information based on the selected query criteria.

         ![ldc_pool_forecast](../supply_management/images/ldc_pool_forecast_screen.png)

---

### Step 2: Configure forecast query filters

1. In the **Forecast Query** section, configure the required filters before loading the forecast data.

    | Field | Description |
    |------|-------------|
    | From and To | Select the date range used to retrieve forecast data for the specified period. |
    | LDC | Select one or more LDCs to load forecast data only for pools associated with the selected LDCs. |
    | Supply Region | Select one or more supply regions to filter forecast results based on regional supply associations. |
    | LDC Pool | Select one or more LDC pools to limit the forecast results to the selected pools. |
    | Cost Curve | Select the cost curve used to calculate projected unit costs and total supply costs. |
    | Adjust % | Enter the percentage adjustment value used to increase or decrease projected forecast volumes. |

---

### Step 3: Load forecast data

1. Review the selected forecast query filters.

2. Click `Load Forecast Data` to retrieve the forecast information.

     ![ldc_pool_forecast](../supply_management/images/ldc_pool_forecast_load.png)

3. The system loads the forecast records into the **Forecast Results** section.

---

### Step 4: Review forecast results

1. Review the forecast records displayed in the **Forecast Results** section.

2. Verify the projected pool volumes, supply values, costs, and imbalance information.

3. Rearrange columns as required for analysis or review.

4. Review the available forecast result fields.

    | Field | Description |
    |------|-------------|
    | LDC Pool Name | Displays the name of the LDC pool for which the forecast is generated. |
    | LDC Pool Account | Displays the account associated with the LDC pool. |
    | LDC | Displays the LDC associated with the selected pool. |
    | LDC Name | Displays the name of the Local Distribution Company. |
    | Cost Curve/Index | Displays the cost curve or pricing index used to calculate projected costs. |
    | Region | Displays the supply region associated with the selected pool. |
    | Unit Cost | Displays the projected unit cost calculated using the selected cost curve. |
    | $ Cost | Displays the projected total supply cost for the selected pool and period. |
    | Projected Volume | Displays the forecasted gas demand for the selected period. |
    | Supply Volume | Displays the projected upstream supply volume allocated to the pool. |
    | Imbalance | Displays the difference between projected supply volume and projected demand volume. |
    | Pool Year/Quarter/Month | Displays the forecast period associated with the forecast record. |

     ![ldc_pool_forecast](../supply_management/images/ldc_pool_forecast_results.png)

---

## Key points

* LDC pool forecasting helps estimate future supply demand and associated gas costs.
* Forecast calculations use historical usage patterns, cost curves, supply regions, and pool configurations.
* Cost curves affect projected unit cost and total cost calculations.
* The **Adjust %** field allows users to increase or decrease projected volumes.
* Forecast results display projected demand, supply volume, costs, and imbalance information.
* Imbalance values help users identify differences between projected supply and projected demand.
* Forecast data supports purchasing, scheduling, balancing, and operational planning decisions.

---

## Summary

LDC pool forecasting helps organizations estimate future natural gas demand, projected supply volumes, expected costs, and potential imbalances across LDC pools.

By filtering forecast data using LDCs, supply regions, cost curves, and pools, users can analyze projected operational requirements, evaluate cost exposure, optimize purchasing strategies, and improve supply-planning decisions within nGenue.

---