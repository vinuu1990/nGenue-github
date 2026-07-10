# Configure LDC Daily Quantity (DQ) types

The **LDC Daily Quantity (DQ) types** screen is used to define and manage daily quantity limits for a **Local Distribution Company (LDC)**.

The primary purpose of the LDC DQ configuration is to:

- Establish a standard method to calculate daily quantity limits.
- Define whether limits vary monthly or remain constant.
- Control how rounding is applied to daily values.
- Link configurations to **Maximum Daily Contract Quantity (MDCQ)**, **Maximum Daily Nomination (MDN)**, or cashout tolerances.
- Set an effective date range for applicability.


This guide explains how to create and manage daily quantity limits using the **LDC Daily Quantity Types** screen in **nGenue**.

The **LDC Daily Quantity Types** screen defines how daily quantity limits are calculated, applied, and controlled for a Local Distribution Company (LDC). These configurations are used across nominations, billing, and operational processes.

---

## Prerequisites

Before you configure LDC DQ types, ensure that:

- You have permission to add or modify records in the **LDC Daily Quantity (DQ) types** screen.
- The [LDC](./ldcs_configure.md) is configured and active.    
- Contractual values such as **MDCQ**, **MDN**, and tolerance limits are available.  
- Effective date ranges do not overlap with existing configurations.  
- [End users](../getting_started/end_users/overview.md) or [facilities](../facility_management/add_facility.md) are already configured.  

---

## Procedure to configure LDC DQ types

### Step 1: Access the LDC Daily Quantity Types screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *LDC Daily Quantity types* in the search bar.
4. Select `LDC Daily Quantity types (DQ)` from the results.

     ![ldc_configure_1](./images/ldc_daily_quantity_1.png)

5. The **LDC Daily Quantity types (DQ)** screen opens.
6. The screen contains two main sections:
    
    - **LDC Selection**: Displays available DQ configurations.
    - **LDC Daily Value Configuration**: Used to create or edit DQ settings.
<!-- 
6. Select the required `LDC` from the dropdown. -->

---

### Step 2: Create a DQ configuration

1. Click `Add`.
2. Enter the following basic details:

    | Field | Description |
    |--------|--------------|
    | Name | Enter a meaningful name for the LDC daily quantity configuration. This name helps identify the configuration when assigning it to LDCs or end users. Example: “Monthly Constant DQ” or “Facility Based DQ.” |
    | Abbreviation | Enter a short, unique code for the configuration. This abbreviation is used as a quick reference throughout the system. Example: “MC_DQ” or “FAC_DQ.” |
    | This Value | Select how the daily quantity value should behave. Choose **Changes Every Month** if the value will vary each month, or **Remains Constant** if the value stays the same for all months. |
    | This Value is | Select the level at which the value is determined. Choose **End User Based** if each end user has a specific daily quantity value, or **Facility Based** if the value is defined at the facility level. <br>1. When **End User Based** is selected, values are fetched in the [End user MDQ values screen](../getting_started/end_users/mdq_values.md) for the selected LDC. <br>2. When **Facility based** is selected, values are fetched in the [Facility MDQ values screen](../facility_management/add_mdq_values_to_facility.md) for the selected LDC. <br><br>**Point to note**: Ensure the daily factor is assigned to the LDC. To do this, navigate to the **[LDC Rate Configuration (Rate Rider/Rate Class)](../ldcs/ldcs_rider/configure_ldcs_riders.md)** screen and assign the daily factor using the assign daily factors to this tariff (![](./images/icons/assign_daily_factors_to_this_tariff.png)) icon. |
    | Rounding Method | Choose the method used to round the daily quantity value. Options include: <br> **None** (no rounding), <br> **Standard** (rounds to the nearest value), <br> **Round up** (always rounds to the next higher number), or <br> **Round down** (always rounds to the next lower number). |
    | Rounding Level | Select whether rounding should be applied at the **End User** level or **Facility** level. This determines where the rounding logic is executed. |
    | Use this Value as MDCQ | Check this box if the configured value should be treated as the **Maximum Daily Contract Quantity (MDCQ)**, which defines the highest daily contracted quantity allowed. |
    | Use this Value as MDN | Check this box if the configured value should be treated as the **Maximum Daily Nomination (MDN)**, which specifies the maximum quantity that can be nominated in a day. |
    | Value represents Cashout Tolerance % | Check this box if the configured **Value Represents Cashout Tolerance %**, used for determining acceptable usage variations during cashout calculations. |
    | Monthly Value | Check this box if the configured value should be interpreted as a **Monthly Value** rather than a daily one. This is useful when the system should treat the entered value as a total for the month. |
    | Effective Date Range | Enter the **Start Date** and **End Date** to define when this configuration should be active. The system applies this configuration only within the specified date range. |
    | Comments | Enter any additional notes, remarks, or clarifications about this configuration. This can include the purpose, business rules, or references to related setups. |

    The DQ configuration record is created successfully.

---

### Step 3: Save the configuration

1. Click `Save`.

   ![ldc_daily_quantity_2](./images/ldc_daily_quantity_2.png)

2. The configuration is saved and appears in the list.

---

### Step 4: Verify the configuration

1. Confirm that:

   - The configuration appears in the list. 
   - Effective dates do not overlap.  
   - MDCQ/MDN/tolerance settings are correct. 

    !!!note "Key points to remember"
        1. Ensure that effective date ranges do not overlap with existing configurations for the same LDC.
        2. If **Monthly Value** is selected, ensure proper mapping to monthly allocation logic.
        3. Use **Comments** to track rationale for configuration decisions.
        4. You can further edit, delete or update the daily value configuration as per the needs.

---        

## Summary

The **LDC Daily Quantity (DQ) types** configuration defines the core daily quantity logic used across nominations, billing, and operational processes.

By configuring DQ types correctly, you ensure accurate limits, consistent calculations, and proper integration with downstream modules in **nGenue**.

---

## What's next        

1. Once configured, these values are automatically pulled into dependent modules/screens such as:

    - [**LDC charge definition**](./charge_definition.md): For applying daily quantity-based charges.
    - **End user/ Facility DQ values**: For displaying calculated limits at end user or facility level.
    - [**Prospect Quote Engine**](../prospect_quote_engine/index.md): For accurate quoting based on contractual daily limits (under the **DQ values** tab in the **Prospect Quote Engine (End user configuration)**) screen.

2. Refer to the following screenshots for visual reference of how the configured values appear in each screen:

    * **LDC charge definition** screen.

    ![ldc_daily_quantity_3](./images/ldc_daily_quantity_6.png) 

    * **[End user MDQ Values](../getting_started/end_users/mdq_values.md)** screen.

        For the level at which the value is determined is **End user based**:

    ![ldc_daily_quantity_3](./images/ldc_daily_quantity_3.png) 

    * **[Facility MDQ Values](../facility_management/add_mdq_values_to_facility.md)** screen.

        For the level at which the value is determined is **Facility based**:

        ![ldc_daily_quantity_4](./images/ldc_daily_quantity_4.png)

---

## Example scenarios

### Scenario 1: End user-based MDCQ configuration

In this scenario, the LDC **XYZ ENERGY OHIO** has configured the following:

* Configured daily quantity type so that the **MDCQ** changes every month and is determined at the **end user** level. This means each end user will have a distinct MDCQ value for each month. 
* The LDC has selected the **“Changes every month”** option under *This value*, and **“End user based”** under *This value is*. 
* The **rounding method** is set to **Round up**, ensuring that the system always rounds the MDCQ value to the next higher number to avoid underestimating the contractual quantity. 
* The **rounding level** is defined at the **End user** level, meaning rounding is applied individually for each end user’s value. 
* The option **Use this value as MDCQ** is enabled, indicating that the configured value will serve as the official MDCQ limit for usage calculations and validations.
* The configuration is valid for the **effective date range** from **`09/01/2025 to 09/30/2025`**, ensuring it applies only within this billing period.

This setup is useful when each end user has varying consumption patterns or contractual obligations month over month.

---

### Scenario 2: Facility-based MDN with cashout tolerance

In this configuration, the same LDC **XYZ ENERGY OHIO** defines: 

* A **MDN** value that remains **constant** throughout the configuration period. 
* The option **“Remains constant”** is selected under **This value**, and the value is set at the **facility based** level, meaning the same MDN value applies to each facility rather than to individual end users. 
* The **rounding method** is set to **Standard**, which rounds values to the nearest whole number, and the **rounding level** is set at the **Facility** level to apply rounding collectively for each facility’s total MDN. 
* The **Use this value as MDN** checkbox is enabled, indicating that the value represents the maximum daily nomination allowed per facility. 
* Additionally, the **Value represents cashout tolerance %** option is checked, signifying that the configured value also serves as a tolerance percentage used during cashout calculations to balance over- or under-nominations. 
* The configuration is valid from **`09/01/2025 to 09/30/2025`**.

This scenario is ideal when the LDC wants to maintain uniform MDN values across facilities while incorporating a tolerance limit to handle variations in daily nominations.

---

## Summary
The **LDC Daily Quantity (DQ) types** configuration defines the core daily quantity logic that drives several downstream processes across the system.  
Once configured, these values are automatically pulled into dependent modules/screens such as:

- [**LDC charge definition**](./charge_definition.md): For applying daily quantity-based charges.
- **End user/ Facility DQ values**: For displaying calculated limits at end user or facility level.
- [**Prospect Quote Engine (PQE)**](../prospect_quote_engine/index.md): For accurate quoting based on contractual daily limits.

These visuals help validate that your setup is functioning correctly and ensure alignment between configuration and operational use.

---
