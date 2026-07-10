# Price method configuration

The **Price Method Configuration** defines how the system calculates commodity charges for agreements, rate riders, and billing processes in natural gas pricing operations. The price method determines how the system values volumes and how pricing components interact, whether pricing is fixed, floating, indexed, basis-driven, or volume-based.

This screen allows administrators to define and control the pricing logic used across the system. Administrators configure how the system derives commodity prices, whether pricing uses actual usage or contract quantity, how indexes and adders apply, whether the system enables basis pricing, and how workflow and validation rules operate.

When you click **View Price Configuration** in the [**LDC Pricing Products**](./ldc_pricing_product_configuration.md) screen, the system opens the [Price Method Configuration](../prospect_quote_engine/reference/price_method.md#procedure-to-configure-price-method) screen and allows detailed configuration of the selected price method.

!!!info
    Incorrect or incomplete configuration can cause inaccurate billing, incorrect margin calculations, and downstream reconciliation issues.

---

## Prerequisites

Before configuring a price method, ensure that:

* You have add or modify permissions for the **Price Method Configuration** screen.
* Required [indexes](../etrm/configure_indices_and_curves.md#step-3-configure-index-tabs), basis definitions, and price sources are configured.
* Required [rate schedules](../getting_started/configure_rates_tariffs.md#step-3-setup-rate-schedules) and agreements that will use the price method are defined.
* Pricing governance and approval workflow requirements are clearly understood.

---

## Procedure to configure a price method

### Step 1: Access the price method configuration screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _LDC pricing products_ in the search bar.
4. Select `LDC pricing products` from the search results.
     ![ldc_pricing_product](./images/ldc_pricing_product_search.png)

5. Select a `price method` from the **LDC Selection** panel.
6. Navigate to the [General](../prospect_quote_engine/ldc_pricing_product_configuration.md) tab in the **Pricing Product Details** section.
7. Click `View Price Configuration`.
     ![pricing_method_config_2](./images/pricing_method_config_2.png)

6. The **Price Method Configuration** screen opens and contains two sections:
     * **Method Selection**: This section lists all configured price methods.
     * **Price Method Configuration**: Allows you to configure a new pricing method.
        
        ![pricing_method_config_1](./images/pricing_method_config_1.png)

### Step 2: Review existing price methods

The **Method Selection** section displays all [configured price methods](../prospect_quote_engine/reference/price_method.md#step-2-add-a-price-method).

| Fields | Description |
| ------------ | ----------------------------------------------------------------- |
| Priority | Determines processing order or display order of the price method. |
| Price Method | Full name of the pricing methodology. |
| Abbrev | Short identifier used internally in agreements and pricing logic. |
| ID | System-generated identifier for the price method. |

Select a method to load its configuration in the [Price Method Configuration](../prospect_quote_engine/reference/price_method.md#procedure-to-configure-price-method) section.

---

### Step 3: Configure a price method

The **Price Method Configuration** screen allows you to configure pricing logic used to calculate commodity prices. This screen contains three tabs:

1. [General Configuration](../prospect_quote_engine/price_method_configuration.md#general-configuration-tab)  <br>
2. [Optional Price Components and Description Formula](../prospect_quote_engine/price_method_configuration.md#optional-price-components-and-description-formulas-tab) <br>
3. [Allowable Price Locks and Workflow](../prospect_quote_engine/price_method_configuration.md#step-3-configure-a-price-method) 

---

#### General Configuration tab

1. Click `Add a Price Method Record`.
2. Enter the required information.
     ![pricing_method_config_3](./images/pricing_method_config_3.png)

     **Price Method Name and Definition** 

     | Field                         | Description                    |
     | ------------                  | -------------------------------- |
     | ID                            | Enter the unique identifier for the price method.             |
     | Price Method Name             | Enter the full name describing the pricing methodology.      |
     | Tier Order                    | Define the sequence when multiple price tiers apply.          |
     | Short Name                    | Enter the abbreviated name used in reporting and agreements.       |
     | Pricing Method is Valid       | Define the effective start and end dates for the price method.      |
     | Detailed Description          | Provide a detailed explanation of how the pricing method behaves, including the pricing structure and applicable scenarios. |
     | Disable all Validation        | Enable this option to bypass system validation rules.        |
     | Can be selected as a Lock Method    | Enable this option to allow this price method during price locking workflows.    |
     | Price Type will ALWAYS exist as the last tier for every agreement | Enable this option to enforce this price method as the final pricing tier.    |
     | Enable Flat Monthly Charge per month     | Enable this option to allow a recurring monthly charge under this price method.    |
     | Derive Volume From            | Select the base volume used for price calculation. </br> <br> **Input Defined Volume**: Uses a manually entered volume value as the base quantity for price calculations. </br> <br> **Cycle Defined Volume**: Uses the volume defined for the billing or pricing cycle as the base quantity for pricing.  <br> <br> **Percentage of Contract Qty**: Calculates the pricing volume as a percentage of the contractually agreed quantity. </br> <br> **Percentage of Actual Usage**: Calculates the pricing volume as a percentage of the customer’s measured or billed usage. </br> <br> **Un-Fixed Contract Qty (Incl Swing)**: Uses the remaining unfixed contract quantity, including swing adjustments, as the volume for pricing calculations. |
     | Require Include Swing         | Enable this option to include swing volumes in pricing calculations.     |

     **Fixed Commodity Price Configuration**

     | Field                                    | Description                                                     |
     | ---------------------------------------- | --------------------------------------------------------------- |
     | Fixed Commodity Price cannot be 0.0000   | Prevent users from entering zero as the fixed commodity price.  |
     | Requires a Fix Date Selection            | Require users to select the effective date for the fixed price. |
     | Requires Selection of Fixed Price Source | Require users to select a predefined fixed price source.        |
     | Default Fixed Price Source               | Select the default fixed price source.                          |
     | Commodity Price Status                   | Select whether pricing is **Fixed** or **Floating**. </br> <br> **Fixed**: Locks the commodity price at a defined value that does not change with market index movements. </br> <br> **Floating**: Sets the commodity price to automatically update based on the selected market index.           |

     **Index Commodity Configuration**

     | Field                       | Description                                    |
     | --------------------------- | ---------------------------------------------- |
     | Index Selection is Required | Require users to select a pricing index.       |
     | Force Specific Index        | Restrict the price method to a specific index. |

     **Adder Requirements**

     | Fields        | Description        |
     | -------       | -------------- |
     | Enable Adder  | If enabled, allows users to enter an adder (markup or margin component). If disabled, the system does not display the adder field in agreements using this method. |
     | Treat the input adder value as a % of the Index | If enabled, calculates the adder as a percentage of the selected index price. If disabled, treats the adder as a fixed numeric value added to the commodity price. |
     | Zero Allowed  | If enabled, allows users to enter an adder value of zero. If disabled, requires a non-zero adder value before saving.    |
     | Adder is included in the Commodity Price/Index  | If enabled, includes the adder directly in the commodity or index price calculation. If disabled, treats the adder as a separate pricing component.  |

     **Basis Price Configuration**

     | Fields           | Description         |
     | ----------       | ------------------- |
     | Enable Basis Price                     | If enabled, allows the pricing method to apply basis pricing and use location differentials. If disabled, the system does not allow a basis component in this pricing method.           |
     | Use Index                              | If enabled, links the basis value to an index price. If disabled, treats the basis as a fixed or standalone value.     |
     | Basis Status           | Select the basis pricing type: **Not Used**, **Floating**, or **Fixed**. |
     | Basis is included in the Commodity Price/Index | If enabled, includes the basis value directly in the commodity or index price calculation. If disabled, treats the basis as a separate component in pricing calculations and reporting. |
     | Zero Allowed                           | If enabled, allows the basis value to be zero. If disabled, requires a non-zero basis value before saving.  |
     | Requires Selection of Simple Basis Lock Index  | If enabled, requires users to select a specific index when locking basis pricing. If disabled, allows basis locking without restricting it to a specific index.      |

#### Optional Price Components and Description Formulas tab

This tab allows configuration of additional pricing elements beyond the base commodity structure. These components support margin controls, broker fees, fuel values, custom lookup tagging, and automated description logic used in contracts and reporting. 

Proper configuration ensures pricing transparency, reporting consistency, and accurate contract language generation.

1. **Other Charge(s) Configuration** section

     | Fields                  | Description              |
     | ------------------- --- | -------------------      |
     | Enable Margin Value     | If enabled, allows users to enter a margin component for the pricing method. If disabled, the system does not allow a margin value for agreements using this method.     |
     | Margin is included in the Commodity Price/Index    | If enabled, includes the margin directly in the commodity or index price calculation so the final price already contains the margin. If disabled, treats the margin as a separate pricing component in calculations and reporting.   |
     | Enable Broker Fee        | If enabled, allows users to enter a broker fee for agreements using this pricing method. If disabled, the system does not allow broker fees for this method.  |
     | Broker Fee is included in the Commodity Price/Index   | If enabled, includes the broker fee directly in the commodity price calculation. If disabled, treats the broker fee as a separate pricing component in calculations or reporting.   |
     | Enable Fuel Value        | If enabled, allows users to enter a fuel-related pricing value, typically used for transportation fuel retention or adjustments. If disabled, the system does not allow a fuel value for this method.     |
     | Fuel is included in the Commodity Price/Index    | If enabled, includes the fuel value directly in the commodity price calculation. If disabled, calculates or reports the fuel value as a separate pricing component.  |
     | Enable Optional Value 1  | If enabled, allows users to enter an additional customizable pricing field (Optional Value 1) for client-specific pricing needs. If disabled, this optional field is not available in agreements using this method.  |
     | Optional Value 1 is included in the Commodity Price/Index | If enabled, includes Optional Value 1 directly in the commodity price calculation. If disabled, treats Optional Value 1 as a separate pricing component.   |
     | Enable Optional Value 2  | If enabled, allows users to enter a second customizable pricing field (Optional Value 2). If disabled, this optional field is not available in agreements using this method.                                                                     |
     | Optional Value 2 is included in the Commodity Price/Index | If enabled, includes Optional Value 2 directly in the commodity price calculation. If disabled, treats Optional Value 2 as a separate pricing component.      |
     | Default Description      | Defines a predefined description for optional pricing values. If populated, the system automatically fills the description when the optional component is used. If left blank, users must enter the description manually at the agreement level. |

2. **Custom Lookups** section

     | Fields | Description |
     | --- | --- |
     | Custom Lookup 1 | Allows tagging of the price method with a custom identifier used for reporting, filtering, or business segmentation. If left blank, no additional classification is applied. |
     | Custom Lookup 2 | Provides an additional second level classification or grouping mechanism. If not populated, the price method will not be categorized under this lookup field. |
     | Custom Lookup 3 | Enables a third level of custom classification for reporting or integration logic. If left blank, no tagging occurs for this dimension.|

     Custom lookups are typically used for advanced reporting, integration mapping, or custom analytics grouping.

3. **Formulas** section

     <details>
     <summary>Tier Description Formula Builder</summary>

     | Field  | Description |
     | ----- | ----- |
     | Tier Description Builder | Allows construction of automated pricing descriptions using formula syntax. When you save the configuration, the system displays the generated description in agreements, tiers, and reports. If you do not configure it, you must enter pricing descriptions manually, which may lead to inconsistencies. |
     | Save | Click `Save` to store the configured description formula. If you do not save the changes, the system will not apply them to the pricing tiers. |
     | Date Format| Select the date format used in the generated descriptions. If you select an incorrect format, the descriptions may not match client-facing formatting standards. |
     | Decimals | Determines how many decimal places appear in calculated pricing values within the description. If you set this incorrectly, the system may display pricing values as rounded or overly precise. |
     | Push to Tiers| Applies the configured formula to existing pricing tiers using this method. If not used, existing tiers will retain prior description text. |

     </details>

     <details>
     <summary>ETRM Formula Builder</summary>

     | Fields   | Description |
     | -------    | -------     |
     | ETRM Formula Builder| Allows construction of advanced pricing formulas used in ETRM integrations. When configured, pricing calculations follow defined formula logic. If left blank, the system applies the default pricing calculation behavior. |
     | Right-Click to build ETRM Formula |  Right-click to open the formula builder assistant. If you do not use this option, enter and validate the formulas manually. |
     | Save| Saves the configured ETRM formula. If you do not save the configuration, the system will not update the pricing logic. |

     </details>

!!!note "Key impact considerations"
     1. Enabling components increases pricing complexity and flexibility.
     2. Including components in the commodity price embeds them in final calculation totals.
     3. Excluding components keeps them visible as separate elements.
     4. Formula builders automate consistency in contract descriptions.
     5. Improper configuration may cause discrepancies between pricing calculation and agreement language.

#### Allowable Price Locks and Workflow tab

This tab controls how price methods behave during price locking and defines how the system converts pricing tiers. It defines which price types can be converted, how basis values are treated, conversion precedence, and [how the lock integrates into workflow](../prospect_quote_engine/lock_liquidation.md#step-2-configure-lock) approval structures. 
Proper configuration ensures controlled price conversion, audit traceability, and pricing governance compliance.

**Lock configuration fields**

| Fields | Description |
| --- | --- |
| Can convert the following Price Type                  | Defines which existing price types are eligible for conversion when this lock method is executed. If a price type is not selected here, it cannot be converted during the lock process. If left unconfigured, no conversions will occur under this lock method.                                               |
| When converted, it will Convert to                    | Specifies the target price type after conversion. If selected, all eligible price types will convert into the defined pricing structure. If not configured properly, conversion behavior may be inconsistent or blocked.                                                                                      |
| Precedence When Multiple Tiers Are eligible           | Determines the order in which tiers are evaluated for conversion when multiple pricing tiers qualify. If configured (e.g., Oldest First – Fix Date), the system follows that hierarchy. If not configured clearly, conversion may not follow intended business priority rules.                                |
| Treatment of original basis values during conversions | Controls how existing basis values are handled when conversion occurs. For example, selecting “Add Basis to New Fixed Price” embeds the basis into the converted fixed price. If configured differently, basis may remain separate or be removed, impacting final pricing structure and revenue calculations. |
| Add Lock to Valid Workflow                            | When selected, this lock method becomes part of an approval workflow. It ensures price locking requires defined workflow steps (e.g., review, approval). If not added to workflow, locks may execute without formal approval routing.                                                                         |

**Price lock conversion grid**

The grid at the bottom of the tab defines actual conversion rules.

| Fields | Description |
| --- | --- |
| Price Lock Type                  | Displays the lock method being configured (e.g., Fixed Price, % of Actual). If not configured, this method will not participate in lock conversions.                  |
| Is allowed to Convert Price Type | Identifies which existing price types can be converted under this lock. If no price type is listed, conversion is not permitted.                                      |
| And Will Convert it to           | Defines the target price type after conversion. If misaligned, converted agreements may not reflect intended pricing structure.                                       |
| Basis Treatment                  | Specifies how basis is handled during conversion (e.g., add to new fixed price, keep separate, remove). Incorrect configuration may materially alter effective price. |
| In the following order           | Defines execution priority when multiple tiers exist. If not properly defined, tier conversion may not follow expected chronological or business order.               |

3. Click `Save changes to current price Method` to record your changes.

---

### Step 4: Verify the price conversion behavior

When a price lock is executed:

1. The system checks defined eligible price types.
2. It validates precedence rules if multiple tiers qualify.
3. It converts pricing tiers to the defined target type.
4. It applies basis treatment rules.
5. It enforces workflow approval (if configured).

If this tab is not configured properly:

* Price locking may fail.
* Incorrect tiers may convert.
* Basis may be duplicated or omitted.
* Audit trail integrity may weaken.

---

## Key points

* Price methods define how commodity pricing is calculated across agreements.
* Volume derivation directly impacts revenue and margin.
* Fixed and index pricing configurations depend on the selected pricing structure.
* Adders and basis significantly affect the final commodity value.
* Validation and workflow controls enforce pricing governance and control.

---

## Summary

The **Price Method Configuration** screen allows administrators to define and control pricing logic within nGenue. Administrators configure how the system derives commodity prices, how volume calculations occur, and how indexes, adders, and basis interact. Proper configuration ensures accurate pricing calculations, supports billing and settlement processes, and maintains pricing governance across all agreements.

<!-- The **Price Method Configuration** screen provides comprehensive control over pricing logic within nGenue. By defining how volume is derived, how commodity prices are structured, and how indexes, adders, and basis interact, this feature ensures accurate pricing calculations across billing, settlements, and financial reporting. Proper configuration is essential to maintain pricing integrity, compliance, and revenue accuracy across all agreements. -->

---