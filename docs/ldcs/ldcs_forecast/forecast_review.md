# Review LDC forecast

LDC forecast review is used to review, analyze, and adjust forecasted gas volumes across pools, marketers, and months within a selected pipeline context.

The **Forecast Review** screen is used to perform this activity. It provides a consolidated, month-by-month view of forecasted demand based on the selected parameters.

This process allows users to review forecast trends, apply percentage-based adjustments, and validate forecasted demand at aggregation levels such as Local Distribution Company (LDC), pool, and marketer.

---

## Business benefits

- Enables detailed review of forecasted demand across LDC, pools, and marketers.  
- Supports validation of monthly and annual forecast values.  
- Allows adjustment of forecast values using percentage-based inputs.  
- Helps identify seasonal demand patterns across months.  
- Supports planning and scheduling based on forecasted volumes.  

---

## Prerequisites

Before using the **Forecast Review** screen, ensure that:

- You have permission to add or modify records in the **Forecast Review** screen.  
- [LDC](../ldcs_overview.md) is configured in the system.  
- Forecast data is generated or imported for the selected LDC.  
- [LDC pools](../pool_management/understand_pool_management.md) and marketers are mapped to the LDC.  
- Forecast periods (monthly buckets) exist for the selected year.  

---

## Procedure to review LDC forecast

### Step 1: Access the Forecast Review screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon.  
3. Enter *Forecast Review* in the search bar.  
4. Select `Forecast Review` from the results.  

    ![forecast_review_1](./images/forecast_review_1.png)

5. In the **Forecast Review** screen, review the available sections:

     - **Selection Criteria**: This section is used to define the parameters for loading forecast data such as LDC selection and adjustment percentage.  

     - **Forecast Review**: This section displays forecasted data in a structured grid format based on the selected criteria.  

        ![forecast_review_2](./images/forecast_review_2.png)

---

### Step 2: Load forecast data

1. In the **Selection Criteria** section, complete the following fields to define the scope of the forecast data to be loaded.

    | Field | Description |
    |------|-------------|
    | LDC | Select the LDC for which forecast data should be reviewed. This is a mandatory field. |
    | Adjust Forecast By | Enter a percentage value to adjust forecasted volumes. Positive values increase the forecast and negative values reduce the forecast. |

2. Click `Load Forecasts` to load forecast data based on the selected parameters into the **Forecast Review** grid.  

    ![forecast_review_3](./images/forecast_review_3.png)

3. Review the loaded data to ensure that the selected LDC and adjustment values are applied correctly.  

    !!!note
        The adjustment percentage is applied uniformly across all forecast values displayed in the grid.

---

### Step 3: Review forecast data

1. After loading the forecast data, review the results displayed in the **Forecast Review** section. This section presents forecast data in a pivot-style grid organized by LDC, pool, and marketer.

    ![forecast_review_4](./images/forecast_review_4.png)

2. The following fields are available in the grid:

    **Hierarchy and grouping fields**

    | Field | Description |
    |------|-------------|
    | LDC | Displays the selected Local Distribution Company. This acts as the top-level grouping. |
    | Pool Name | Displays the pool associated with the forecasted volumes under the LDC. |
    | Marketer Name | Displays the marketer contributing forecast volumes within the pool. |
    | Month | Indicates the monthly forecast period. |


    **Monthly forecast fields**

    | Field | Description |
    |------|-------------|
    | Jan – Dec | Displays forecasted gas volumes for each month. Values represent forecasted demand based on system configuration. |
    | Grand Total | Displays the total forecast volume aggregated across all months for the selected hierarchy level. |


    **Supporting filter and pivot fields**

    | Field | Description |
    |------|-------------|
    | City Gate Code | Filters or groups forecast data by city gate code. |
    | City Gate | Displays the city gate associated with the forecasted volumes. |
    | Pipeline | Displays the pipeline associated with forecasted volumes. |
    | Pipeline Code | Displays the identifier of the pipeline. |


3. Expand or collapse hierarchy levels such as **Pool Name** and **Marketer Name** to review data at different levels of detail.  
4. Review monthly values to identify patterns and validate forecast distribution.  
5. Verify the **Grand Total** values to confirm annual forecast totals.  

---

## Key points

- **LDC** selection is required to load forecast data.  
- The **Adjust Forecast By** field applies a uniform percentage across all forecast values.  
- Monthly values represent forecasted demand and not actual usage.  
- The grid supports hierarchical expansion for detailed analysis.  
- The **Grand Total** field represents the total forecast across all months.  
- This screen is used for review and does not modify the original forecast source data.  

---

## Summary

The **Forecast Review** screen is used to review and analyze forecasted gas demand for an LDC across pools and marketers. It allows users to apply adjustments, validate monthly and annual forecasts, and review demand distribution before using the data in downstream planning and operational processes.

---
