# Generate LDC pool forecasts

LDC pool forecasts represent projected gas demand for a specific LDC pool over a defined period. They are used to support planning, supply balancing, and nomination processes before actual usage is available.

Forecasts are typically generated using historical consumption patterns and optional weather variables, allowing supply managers to anticipate demand, align purchases, and manage risk before actual volumes are finalized.

---

## Business benefits

- Enables accurate demand forecasting for LDC pools.  
- Supports supply planning and nomination preparation.  
- Improves alignment between forecasted and actual consumption.  
- Helps manage imbalance and exposure risk.  
- Supports downstream settlement and operational workflows. 

---

## Prerequisites

Before generating LDC pool forecasts, ensure that:

- You have permission to add or modify records in the **Generate LDC Pool Forecasts** screen.
- Ensure the [rate schedules](../ldcs_rider/configure_ldcs_riders.md), [LDC](../ldcs_configure.md), and [LDC pools](../pool_management/configure_pool_management.md) are configured properly.  

---

## Procedure to generate LDC pool forecasts

### Step 1: Access the Generate LDC Pool Forecasts screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *Generate LDC pool forecasts* in the search bar.
4. Select `Generate LDC pool forecasts` from the results.

    ![generate_LDC_pool_forecasts_nav](../pool_management/images/generate_ldc_pool_forecast_nav.png)

5. In the **Generate LDC Pool Forecasts** screen, review the available sections:

     - **Forecast Query**: This section is used to define the forecasting parameters such as date range, LDC, pool, and forecasting logic. The selections made in this section determine how forecast values are calculated.  

     - **Forecast Results**: This section displays the forecasted pool volumes generated based on the selected query criteria.  

        ![generate_LDC_pool_forecasts_screen](../pool_management/images/generate_ldc_pool_forecast_screen.png)

---

### Step 2: Generate forecasts

1. In the **Forecast Query** section, complete the following fields to define the scope and parameters of the forecast. Each field determines how the system calculates projected pool demand.

    | Field | Description |
    |------|-------------|
    | Forecast From (To) | Specify the date range for which pool demand should be forecasted. The system generates forecast values for each period within this range. |
    | LDC | Select the LDC to limit the calculations to pools associated with the selected LDC. |
    | Pool | Select the pool for which demand forecasts are required. Only results for the selected pool are included. |
    | Use Weather Variables | Select this checkbox to include weather-based adjustments when calculating forecast demand. |
    | Base Forecast on Historical Data In | Specify the historical time window that the system uses to calculate forecast trends and determine baseline consumption patterns. |
    | Last month with ACTUAL Weather and Pool Data | Specify the month and year that represent the last period with finalized actual data. This value is used to transition from actual data to forecasted values. |

2. Click `Preview Forecasts` to review the calculated forecast values before generating the final forecast.  
3. Review the previewed forecast data to ensure that the selected parameters produce the expected results.  
4. Click `Generate Forecasts` to create and store the forecast values based on the selected parameters.  

---

### Step 3: Review forecasts

1. After generating the forecast, review the results displayed in the **Forecast Results** section. This section presents forecasted pool volumes based on the selected parameters.

2. The following fields are available in the results grid:

    | Field | Description |
    |------|-------------|
    | LDC Pool Name | Displays the name of the LDC pool for which the forecast has been generated. |
    | LDC Pool Account | Displays the account identifier associated with the LDC pool. |
    | LDC | Displays the short code of the LDC. |
    | LDC Name | Displays the full name of the LDC. |
    | Forecast | Displays the calculated forecasted volume for the selected pool and time period. |
    | Pool Year | Indicates the year to which the forecasted pool volume applies. |
    | Pool Qtr | Indicates the quarter associated with the forecasted value. |
    | Pool Month | Indicates the specific month for which the forecasted demand is calculated. |
    | Grand Total | Displays the aggregated forecasted volume across the selected period. |

3. Select a specific record to view additional details related to the forecast.  
4. Adjust the column layout if required to organize the forecast data for analysis.  

---

## Key points

- Forecast values are generated based on historical data and optional weather inputs.  
- The **Forecast Query** section controls how forecast values are calculated.  
- The **Forecast Results** section displays generated forecast data for review.  
- Previewing forecasts allows validation before final generation.  
- Generated forecasts are used in planning, balancing, and nomination processes.  

---

## Summary

Generating LDC pool forecasts is used to estimate future gas demand for a specific pool based on historical consumption patterns and optional weather adjustments. The process allows users to define forecasting parameters, review calculated values, and generate forecast data that is used in downstream operational processes.

---