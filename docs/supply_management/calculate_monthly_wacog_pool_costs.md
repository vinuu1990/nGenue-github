# Calculate monthly WACOG pool costs

Monthly WACOG calculation helps organizations determine the **Weighted Average Cost of Gas (WACOG)** for a selected Local Distribution Company (LDC) pool for a specific calculation period. The process combines supply, transportation, storage, normalized volume, and delivery costs to calculate the final average gas cost that is later applied to end user deliveries, pricing workflows, settlements, and billing processes.

Accurate WACOG calculation is critical because the calculated pool cost directly affects downstream pricing, end user tier costs, invoice generation, and financial reconciliation. The calculation process also validates pricing indexes, verifies supply deal configurations, recalculates supply and MDQ costs, and applies the final cost structure to associated end user deliveries.

In **nGenue**, the **Calculating Monthly WACOG Pool Costs** screen allows users to execute validation, recalculation, cost posting, and final WACOG processing activities for a selected LDC pool and calculation period.

---

## Business benefits

* Calculates the weighted average cost of gas for the selected LDC pool.
* Helps maintain accurate gas pricing and billing calculations.
* Supports monthly reconciliation of supply and delivery costs.
* Validates required monthly pricing indexes before calculation.
* Recalculates supply costs and MDQ costs for the selected period.
* Applies calculated supply costs to associated end user deliveries.
* Helps maintain consistency between supply costs, price agreements, and billing.
* Generates calculation logs and audit information for operational tracking.
* Supports financial accuracy and regulatory compliance across LDC pools.

---

## Prerequisites

Before calculating monthly WACOG pool costs, ensure that:

* You have permission to add or modify records in the **Calculating Monthly WACOG Pool Costs** screen.
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* Required [LDC](../ldcs/ldcs_configure.md) configurations are completed.
* Required [LDC pool](../ldcs/pool_management/configure_pool_management.md) configurations are completed.
* Required [end user](../getting_started/end_users/create_end_user.md) configurations are completed.
* Required [facility](../facility_management/add_facility.md) configurations are completed.
* Required [price agreement](../getting_started/end_users/add_price_agreement.md) configurations are completed.
* Required supply deals, monthly indexes, and volume data are available for the selected calculation period.

---

## Procedure to calculate monthly WACOG pool costs

### Step 1: Access the Calculating Monthly WACOG Pool Costs screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *Calculating Monthly WACOG Pool Costs* in the search bar.
4. Select `Calculating Monthly WACOG Pool Costs` from the search results.

      ![Calculating_monthly_wacog_pool_costs](./images/calculate_monthly_wacog_pool_costs_1.png)

5. The **Calculating Monthly WACOG Pool Costs** screen opens.

6. Review the available screen sections:

      * **Calculation Setting**: Allows users to define the calculation period and execute WACOG processing activities for the selected pool.
      * **Calculation Notes**: Displays validation messages, calculation summaries, audit remarks, and processing information related to the monthly WACOG calculation.
            
        ![Calculating_monthly_wacog_pool_costs](./images/calculate_monthly_wacog_pool_costs_2.png)

---

### Step 2: Configure WACOG calculation settings

1. In the **Calculation Setting** section, enter the required details.

    | Field | Description |
    |------|-------------|
    | Start Date | Select the start date for the WACOG calculation period. |
    | End Date | Select the end date for the WACOG calculation period. |
    | Validate Monthly Indexes | Enable this option to validate that all required monthly pricing indexes are available and valid for the selected period. |
    | Post Actual End User Tier Volumes Used | Enable this option to post actual gas consumption volumes for end user tiers within the selected pool. |
    | Post Actual and FOM Norm Volumes | Enable this option to post actual and First-of-Month (FOM) normalized volumes used for supply cost calculations. |
    | Validate and Calc Supply Deal Setups | Enable this option to validate supply deal configurations and recalculate supply cost information. |
    | Recalculate All Supply Costs/MDQ Costs | Enable this option to recalculate supply costs and Maximum Daily Quantity (MDQ) charges for the selected period. |
    | Update Final Supply Tier Costs | Enable this option to update final supply tier costs after validation and recalculation processing. |
    | Calculate WACOG Pool COG | Enable this option to calculate the Weighted Average Cost of Gas for the selected LDC pool and calculation period. |
    | Calculate Final End User Tier Costs | Enable this option to calculate final tier costs for end users after WACOG processing is completed. |
    | Apply Supply Costs to End User Deliveries | Enable this option to apply calculated supply and WACOG costs to associated end user deliveries. |
    | This Reflects Final and Actual Prices Log File | Enable this option to generate a detailed log file containing pricing updates, calculation activities, and validation results. |
    | Log File | Click the `Book` icon to select the folder location where the calculation log file will be stored. |

---

### Step 3: Execute the WACOG calculation

1. Review the selected calculation options.

2. Click `Calculate All` to execute the monthly WACOG calculation for the selected LDC pool and calculation period.

    ![Calculating_monthly_wacog_pool_costs](./images/calculate_monthly_wacog_pool_costs_3.png)

3. Wait for the calculation process to complete.

---

### Step 4: Review calculation results

1. Review the **Calculation Notes** section.

2. Verify the validation results, calculation summaries, and processing messages.

3. Review any generated audit remarks or warning messages.

4. Verify that the generated reports and calculation logs are saved in the selected folder location.

    ![Calculating_monthly_wacog_pool_costs](./images/calculate_monthly_wacog_pool_costs_4.png)

---

## Key points

* WACOG calculation determines the weighted average gas cost for the selected LDC pool.
* Monthly indexes must be validated before final cost calculations are completed.
* Supply deal configurations, normalized volumes, and MDQ costs are recalculated during processing.
* Final supply costs are applied to associated end user deliveries.
* Calculation logs can be generated for audit and tracking purposes.
* Validation messages and calculation summaries appear in the **Calculation Notes** section.
* The final WACOG value affects downstream pricing, settlements, billing, and financial reconciliation workflows.

---

## Summary

The monthly WACOG calculation process helps organizations calculate and apply accurate weighted gas costs across selected LDC pools.

By validating monthly indexes, recalculating supply and MDQ costs, processing normalized volumes, and applying final supply costs to end user deliveries, nGenue helps maintain pricing accuracy, billing consistency, operational transparency, and financial reconciliation across gas supply workflows.

---