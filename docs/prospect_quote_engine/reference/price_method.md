# Configure price method

The price method defines the pricing logic, calculation rules, and formula structure used to calculate commodity prices across contracts, price agreements, billing, settlements, forecasting, reporting, and ETRM workflows in nGenue.

Price methods help organizations standardize how pricing components such as fixed prices, index-based prices, basis values, adders, margins, broker fees, fuel values, optional charges, and tier formulas are applied during pricing calculations. A properly configured price method ensures that pricing outcomes remain consistent with commercial terms, market standards, and operational requirements.

Once configured, price methods can be selected in price agreements, contracts, billing setups, and settlement workflows. The selected price method determines how quantities, rates, indexes, and adjustment components are combined to calculate final charges and settlement values.

The **Price Method Configuration** screen allows users to create, configure, validate, duplicate, and manage price methods used across pricing-related workflows.

---

## Business benefits

* Standardizes commodity-pricing calculation logic across contracts and agreements.
* Supports fixed, indexed, basis, adder, margin, broker-fee, fuel, and optional pricing components.
* Improves billing, settlement, forecasting, and reporting accuracy.
* Helps align pricing calculations with contractual and market-based terms.
* Reduces manual pricing corrections and configuration inconsistencies.
* Supports integration with Energy Trading and Risk Management (ETRM) workflows.
* Enables reusable pricing methods across multiple agreements and pricing structures.

---

## Prerequisites

Before configuring a price method, ensure that:

* You have permission to access and modify the **Price Method Configuration** screen.
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* Required [index curve definition](../../etrm/configure_indices_and_curves.md) configurations are completed.
* Required [Pricing Tiers](../../getting_started/end_users/add_price_agreement.md) configurations are completed.
* Required [rate Schedules](../../ldcs/ldcs_rider/configure_ldcs_riders.md) configurations are completed.
* Required [basis Definition](../reference/price_method.md) configurations are completed.

---

## Procedure to configure price method

### Step 1: Access the Price Method Configuration screen

1. Log in to the **nGenue** application.

2. Click the `Search` icon and enter `Price Method Configuration` in the search bar.

3. Select `Price Method Configuration` from the search results.

	 ![price_method_nav](../images/price_method_config_nav.png)

4. The **Price Method Configuration** screen opens.

5. Review the available screen sections:

	 * **Method Selection**: Displays the list of existing price methods.
     * **Price Method Configuration**: Allows users to define pricing parameters, formulas, optional components, and workflow rules.

6. Review the available tabs in the **Price Method Configuration** section:

     * **General Configuration**: Allows users to define core settings that control how the price method behaves within pricing and settlement processes.
     * **Optional Price Components and Description Formulas**: Allows users to define additional pricing elements and calculation descriptions used to derive final prices.
     * **Allowable Price Locks and Workflow**: Allows users to define price-lock conversion rules and workflow behavior for price method changes.

		 ![price_method_screen](../images/price_method_screen.png)
---

### Step 2: Add a price method

1. In the **Price Method Configuration** section, click the `Add a Price Method Record` icon.

2. Open the **General Configuration** tab.

3. Complete the required fields in the **Price Method Name Definition** section.

    | Field | Description |
    |------|-------------|
    | ID | Displays the system-generated unique identifier assigned to the price method. |
    | Price Method Name | Enter the name or title used to identify the price method across contracts, trade capture, pricing workflows, and reporting. |
    | Tier Order | Specify the hierarchy or calculation order used when multiple pricing tiers are applied. |
    | Short Name | Enter an abbreviated name used for quick reference across pricing-related screens. |
    | Pricing Method Is Valid (To) | Specify the date until which the price method remains available for use in new agreements. |
    | Detailed Description | Enter a detailed explanation of the price method and how it should be applied. |
    | ETRM Price Type | Select the price category used to map the price method with Energy Trading and Risk Management workflows. |
    | Derive Volume From | Select the source used to determine calculation volume. Available options include **All Remaining Volume (Unlimited)**, **Input Defined Volume**, **Cycle Defined Volume**, **Percentage of Contract Quantity**, **Percentage of Actual Usage**, and **Un-Fixed Contract Quantity (Incl Swing)**. |
    | Require Include Swing | Enable this option to include swing volumes in pricing calculations. |
    | Disable All Validation | Enable this option to temporarily suspend validation checks during price method setup. |
    | Can Be Selected as a Lock Method | Enable this option to allow the price method to be used in price-lock workflows. |
    | Price Type Will Always Exist as the Last Tier for Every Agreement | Enable this option to automatically add this price type as the final tier in every agreement. |
    | Include Volume as Part of Contract Quantity (Auto Sum Disabled) | Enable this option to manually include the method volume in the total contract quantity when auto-sum must be disabled. |
    | Enable Flat Monthly Charge per Month | Enable this option to apply a constant monthly charge that is independent of commodity volume. |

4. Complete the required fields in the **Fixed Commodity Price Configuration** section.

    | Field | Description |
    |------|-------------|
    | Fixed Commodity Price Cannot Be 0.0000 | Enable this option to prevent users from entering a zero fixed commodity price. |
    | Requires a Fix Date Selection | Enable this option to require users to select a fixed price date. |
    | Requires Selection of Fixed Price Source | Enable this option to require users to select a fixed price source. |
    | Default Fixed Price Source | Select the default price source that the system should automatically populate for fixed pricing. |
    | Commodity Price Status | Select the current commodity price status, such as **Fixed**, **Floating**, or **Basis Status**. |

5. Complete the required fields in the **Index Commodity Configuration** section.

    * **Index Selection Is Required**: Enable this option to require users to select a market index when creating or editing the price method.
    * **Force Specific Index**: Enable this option to restrict users to a specific index type.

6. Complete the required fields in the **Adder Requirements** section.

    | Field | Description |
    |------|-------------|
    | Enable Adder | Enable this option to allow an adjustment value to be added to the base commodity price. |
    | Zero Allowed | Enable this option to allow an adder value of zero. |
    | Treat the Input Adder Value as a % of the Index | Enable this option to calculate the adder as a percentage of the selected index instead of a flat value. |
    | Adder Is Included in the Commodity Price/Index | Enable this option to include the adder in the total commodity price or index value. |

7. Complete the required fields in the **Basis Price Configuration** section.

    | Field | Description |
    |------|-------------|
    | Enable Basis Price | Enable this option to include a basis differential in the price calculation. |
    | Use Index | Enable this option to apply an index value when determining the basis price. |
    | Basis Status | Select the current basis status, such as **Floating**, **Fixed**, **Basis Status**, or **Not Used**. |
    | Basis Is Included in the Commodity Price/Index | Enable this option to include the basis differential in the total commodity price or index value. |

	 ![general_config_price_method](../images/general_config_price_method.png)

---

### Step 3: Configure optional price components and description formulas

1. Open the **Optional Price Components and Description Formulas** tab.

2. Complete the required fields in the **Other Charge(s) Configuration** section.

    | Field | Description |
    |------|-------------|
    | Enable Margin Value | Enable this option to add a margin field to the price method. |
    | Enable Broker Fee | Enable this option to include a broker-fee component in the price structure. |
    | Enable Fuel Value | Enable this option to include fuel-related costs or values associated with transportation, compression, or processing of natural gas. |
    | Enable Optional Value 1 and 2 | Enable this option to add two customizable pricing components for user-defined adjustments, surcharges, or credits. |
    | Margin Is Included in the Commodity Price/Index | Enable this option to include the margin component in the total commodity price or index value. |
    | Broker Fee Is Included in the Commodity Price/Index | Enable this option to include the broker fee in the total commodity price or index value. |
    | Fuel Is Included in the Commodity Price/Index | Enable this option to include the fuel component in the total commodity price or index value. |
    | Optional Value 1 Is Included in the Commodity Price/Index | Enable this option to include the first optional pricing component in the total commodity price or index value. |
    | Optional Value 2 Is Included in the Commodity Price/Index | Enable this option to include the second optional pricing component in the total commodity price or index value. |
    | Default Description | Enter the default label used to identify optional pricing components within the price method setup. |

3. Complete the required fields in the **Custom Lookups** section.

    * **Custom Lookup 1-3**: Specify optional references for linking to external data sources, lookup tables, or custom formulas. Leave the field blank if no external reference is required.

4. Complete the required fields in the **Tier Description Formula Builder** section.

    | Field | Description |
    |------|-------------|
    | Tier Description Builder | Enter tier-level formula details to define how tier names or descriptions appear in the price method or contract structure. |
    | Date Format | Specify the date pattern used within tier descriptions. |
    | Decimals | Specify the decimal precision used in tier values. |
    | Save | Click `Save` to commit the configured tier description formula. |
    | Push to Tiers | Click `Push to Tiers` to apply the defined formula to applicable pricing tiers. |

5. Complete the required fields in the **ETRM Formula Builder** section.

    * **ETRM Formula Builder (Right-Click for Help)**: Define pricing formulas used for ETRM integration. Right-click to access syntax help and function references.
    * `Save`: Click `Save` to store the configured ETRM formula for data exchange or automated calculation processes.

     ![price_components_formulas](../images/price_components_formula.png)

---

### Step 4: Configure allowable price locks and workflow

Price locks define how price methods behave when certain market or operational conditions trigger conversion between pricing types.

1. Open the **Allowable Price Locks and Workflow** tab.

2. Configure the price-lock conversion settings.

    | Field | Description |
    |------|-------------|
    | Can Convert the Following Price Type | Select the source price type that can be converted. |
    | When Converted, It Will Convert To | Select the resulting price type that should apply after conversion. |
    | Precedence When Multiple Tiers Are Eligible | Specify the priority used when multiple tiers are eligible for conversion. |
    | Treatment of Original Basis Values During Conversions | Select how basis values should be retained, adjusted, or handled after conversion. |

3. Click `Add Lock to Valid Workflow` to register the lock rule.

4. Review the price-lock workflow details.

    | Field | Description |
    |------|-------------|
    | Price Lock Type | Select the method used to lock a specific price for a contract or agreement. |
    | Is Allowed to Convert Price Type | Indicate whether the price type is allowed to convert from one method to another. |
    | And Will Convert To | Select the target price type or method that will apply after conversion. |
    | Basis Treatment | Select how basis values should be handled during the conversion process. |
    | In the Following Order | Specify the sequence in which price-lock types, conversions, or basis treatments are applied. |

    ![price_locks_workflow](../images/price_locks_workflow.png)

---

### Step 5: Save the price method

1. Click the `Save Changes to Current Price Method` icon to save the configuration.

2. Click the `Cancel Changes to Current Price Method` icon to discard unsaved changes.

---

### Step 6: Edit a price method (Optional)

1. Select the price method from the **Method Selection** section.

2. Click the `Edit Current Price Method` icon.

3. Update the required details in the **Price Method Configuration** section.

4. Click the `Save Changes to Current Price Method` icon to apply the updates.

---

### Step 7: Delete a price method (Optional)

1. Select the price method from the **Method Selection** section.

2. Click the `Delete Current Price Method Record` icon.

3. Confirm the deletion, if prompted.

---

### Step 8: Duplicate a price method (Optional)

1. Select the price method from the **Method Selection** section.

2. Click the `Duplicate Current Price Method Record` icon.

3. Update the copied record as required.

4. Click the `Save Changes to Current Price Method` icon to save the duplicated price method.

---

## Price Method Configuration screen elements

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![Add Record](../../getting_started/images/icons/add_record_icon.png) | Add a Price Method Record | Creates a new price method record. |
| ![Edit Record](../../getting_started/images/icons/edit_record_icon.png) | Edit Current Price Method | Opens the selected price method for modification. |
| ![Save](../../getting_started/images/icons/save_icon.png) | Save Changes to Current Price Method | Saves changes made to the current price method record. |
| ![Cancel](../../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to Current Price Method | Discards unsaved changes made to the current price method record. |
| ![Delete](../../getting_started/images/icons/delete_icon.png) | Delete Current Price Method Record | Permanently removes the selected price method record. |
| ![Duplicate](../../getting_started/images/icons/copy_this_definition.png) | Duplicate Current Price Method Record | Creates a copy of the selected price method record. |

These controls are available directly within the **Price Method Configuration** screen.

---

## Key points

* Price methods define how commodity prices are calculated and validated.
* Price methods support fixed, index-based, basis, adder, margin, broker-fee, fuel, and optional pricing components.
* Price method configuration affects billing, settlements, forecasting, reporting, and ETRM integration workflows.
* Volume-derivation settings control how calculation quantities are determined.
* Price-lock workflow settings define how price types can be converted.
* Formula builders help standardize tier descriptions and ETRM pricing logic.
* Duplicate existing price methods when similar pricing logic must be reused.

---

## Summary

Price method configuration defines the rules, formulas, validation settings, and workflow behavior used to calculate commodity prices in nGenue.

By configuring price methods correctly, organizations can standardize pricing logic, support accurate billing and settlement calculations, align pricing with contractual terms, and maintain consistency across price agreements, contracts, reporting, and ETRM integration workflows.

---