# Configure LDC pricing product

An LDC pricing product defines how pricing is structured for a specific LDC, pool, and rate class. It determines how different pricing components such as commodity cost, charges, and adders are combined to calculate the final price.

The pricing product is required to ensure that all pricing elements are applied consistently during quote generation, contract processing, and billing. It acts as a reference configuration that links rate class, charges, daily quantities, and pricing components.

---

## Prerequisites

Before you configure an LDC pricing product, ensure that:

- LDC is configured.  
- LDC pool is configured.  
- LDC meter type is configured. 
- LDC rate class is configured.  
- Daily quantity types (DQ) are configured.  
- LDC charge definition is configured.  
- LDC charges are assigned to the rate class.  
- Daily quantities are assigned to the rate class. 
- Purchase of Receivables (POR) is configured (if applicable). 

For detailed steps to complete the above configurations, refer to the **[Configure PQE prerequisites](./configuration_requirements.md)** topic.

---

## Procedure to configure LDC pricing product

### Step 1: Access the LDC pricing product screen

1. Log in to **nGenue**.  
2. Click the `Search` icon.  
3. Enter *LDC Pricing Products* in the search bar.  
4. Select `LDC Pricing Products`.

     ![ldc_pricing_product_1](./images/ldc_pricing_product_1.png)

---

### Step 2: Create LDC pricing product

1. In **Pricing Product Details**, click `Add`.  

2. Configure the following fields:

    | Fields | Description |
    |--------|-------------|
    | LDC | Select the LDC for which the pricing product is created. |
    | LDC Pooling (Required) | Select the LDC Pool associated with the pricing product. |
    | Rate Rider (Required) | Select the rate class configured earlier. |
    | Product Name/Code | Enter a unique identifier for the pricing product. |
    | Public Display Name | Enter the display name used in the application. |
    | Detailed Description | Enter details describing the pricing product. |
    | UOM | Select the unit of measure used for pricing calculations. |
    | Start Date | Enter the effective start date. |
    | End Date | Enter the effective end date. |
    | Price Method | Select the pricing method you configured in the ***[Price Method Configuration](../prospect_quote_engine/reference/price_method.md#procedure-to-configure-price-method)** screen. When you click **View Price Configuration**, the system opens the **Price Method Configuration** screen and allows detailed configuration of the selected price method. |
    | Post-Term Rollover Price Product | Select a pricing product that will be automatically applied after the current contract term expires. This is used to define how pricing continues beyond the contract end date. For example, if a 12-month fixed pricing product expires, the selected rollover product (such as a variable or default rate product) will be applied to the customer until a new contract is created. This is an optional field. |

     ![ldc_pricing_product_2](./images/ldc_pricing_product_2.png)

3. Click `Save`.  

---

### Step 3: Configure pricing components

The **Components** tab defines the pricing elements that are used to calculate the total price. Each component represents a specific part of the pricing structure.

To add pricing components:

1. Navigate to the **Components** tab.  
2. Click `Add`.
     
      ![ldc_pricing_product_3](./images/ldc_pricing_product_3.png)

3. Select `Pricing Component Type`.  
4. Configure components related fields and click `Save and Close` to add the component or click `Save and New` to further add new component.

Repeat these steps to add all required components.

---

#### Available pricing component types

| Fields | Description |
|--------|-------------|
| Defined Tier Adder | Used to apply pricing adders based on defined usage tiers. |
| Fixed Fee | Used to apply a fixed charge independent of consumption. |
| LDC Distribution Charge | Represents distribution charges defined by the LDC. |
| Margin | Used to add markup to the base price. |
| Pipeline Transport Fee | Represents charges for transporting gas through pipelines. |
| Storage Charge | Represents charges for gas storage. |
| Tier 1 / Contract Volume Basis | Represents the base pricing reference linked to contract volume. |
| Tier 1 / Contract Volume Commodity | Represents the commodity cost linked to contract volume. |

---

##### Defined Tier Adder

The **Defined Tier Adder** component is used to apply additional charges based on predefined tiers or fixed values. It is commonly used for broker fees, adders, or incremental pricing adjustments.

1. Configure the following fields:

     - Enter `Description`.  
     - Enable `Applies to Peak` if the adder is applicable during peak period ("Peak (Nov to Mar)").  
     - Enable `Applies to OFF peak` if applicable during off-peak period ("OFF Peak (Apr to Oct)").  
     - Enable `Allow Override` to allow modification of the adder value during quote creation.  
     - Enable `Include as part of Wacog` if the adder should be included in weighted average cost of gas calculations.  

2. Under **Adders**:

     - Select `Adder Type` (for example, Broker Fee).  
     - Enter `Adder Value`.  
     - Select `Derived from Index (Optional)` if the value should be linked to an index.  
     - Enter `Description`.  

3. The following fields are system-generated and populated automatically after saving:

     - `Date/Time Created`  
     - `Created By`  
     - `Date/Time Updated`  
     - `Updated By`  

4. Click `Save and Close` to add the component or click `Save and New` to further add new component.
     
      ![ldc_pricing_product_4](./images/ldc_pricing_product_4.png)

---

##### Fixed Fee

The **Fixed Fee** component is used to apply a constant charge that does not vary based on consumption or usage. It is typically used for service fees, administrative charges, or any fixed cost applied to all customers.

1. Configure the following fields:

     - Enter `Description`.  
     - Enable `Applies to Peak` if the fee is applicable during peak period ("Peak (Nov to Mar)").  
     - Enable `Applies to OFF peak` if applicable during off-peak period ("OFF Peak (Apr to Oct)").  
     - Enable `Allow Override` to allow modification of the fee during quote creation.  
     - Enable `Include as part of Wacog` if the fee should be included in weighted average cost of gas calculations.  

2. Under **Flat fee**:

     - Enter `Flat Charges`.  

3. The following fields are system-generated and populated automatically after saving:

     - `Date/Time Created`  
     - `Created By`  
     - `Date/Time Updated`  
     - `Updated By`  

4. Click `Save and Close` to add the component or click `Save and New` to further add new component.

      ![ldc_pricing_product_5](./images/ldc_pricing_product_5.png)

---

##### LDC Distribution Charge

The **LDC Distribution Charge** component is used to apply distribution charges defined at the LDC level. These charges are typically configured as part of LDC charge definitions and are applied as part of the pricing structure.

1. Configure the following fields:

     - Enter `Description`.  
     - Enable `Applies to Peak` if the charge is applicable during peak period ("Peak (Nov to Mar)").  
     - Enable `Applies to OFF peak` if applicable during off-peak period ("OFF Peak (Apr to Oct)").  
     - Enable `Include as part of Wacog` if the charge should be included in weighted average cost of gas calculations.  

2. Under **LDC Charges**:

     - Select `LDC Charge` (for example, TW-LDC Charge Definition).  
     - Verify `LDC Charge as of today` is populated based on the selected charge.  
     - Click `Edit LDC Charge` if updates to the charge configuration are required.  

3. The following fields are system-generated and populated automatically after saving:

     - `Date/Time Created`  
     - `Created By`  
     - `Date/Time Updated`  
     - `Updated By`  

4. Click `Save and Close` to add the component or click `Save and New` to further add new component.

      ![ldc_pricing_product_6](./images/ldc_pricing_product_6.png)

---

##### Margin

The **Margin** component is used to apply a markup on top of the base cost. It ensures that the final price includes a controlled markup over the base commodity and other charges.

1. Configure the following fields:

     - Enter `Description`.  
     - Enable `Applies to Peak` if the margin is applicable during peak period ("Peak (Nov to Mar)").  
     - Enable `Applies to OFF peak` if applicable during off-peak period ("OFF Peak (Apr to Oct)").  
     - Enable `Allow Override` to allow modification of the margin during quote creation.  
     - Enable `Include as part of Wacog` if the margin should be included in weighted average cost of gas calculations.  

2. Enter `Margin`.

3. The following fields are system-generated and populated automatically after saving:

     - `Date/Time Created`  
     - `Created By`  
     - `Date/Time Updated`  
     - `Updated By`  

4. Click `Save and Close` to add the component or click `Save and New` to further add new component.

      ![ldc_pricing_product_7](./images/ldc_pricing_product_7.png)


---

##### Pipeline Transport Fee

The **Pipeline Transport Fee** component is used to apply charges associated with transporting gas through pipelines. These charges are typically based on the selected pipeline and applicable zones.

This component is required to account for transportation costs incurred while moving gas from supply points to delivery locations. Including this ensures that the final price reflects actual logistics and infrastructure costs.

1. Configure the following fields:

     - Enter `Description`.  
     - Enable `Applies to Peak` if the charge is applicable during peak period ("Peak (Nov to Mar)").  
     - Enable `Applies to OFF peak` if applicable during off-peak period ("OFF Peak (Apr to Oct)").  
     - Enable `Include as part of Wacog` if the charge should be included in weighted average cost of gas calculations.  

2. Under **Pipeline Charges**:

     - Select `Pipeline Name`.  
     - Select `Pipeline Charge`.  
     - Verify `Zone Name` based on the selected pipeline charge.  
     - Verify `Rate as of today` is populated.  
     - Click `Edit Pipeline Charge` if updates to the charge configuration are required. This takes you to the **PZL Configuration > Fuels and Rates** tab for charge configuration. 

3. The following fields are system-generated and populated automatically after saving:

     - `Date/Time Created`  
     - `Created By`  
     - `Date/Time Updated`  
     - `Updated By`  

4. Click `Save and Close` to add the component or click `Save and New` to further add new component.

      ![ldc_pricing_product_8](./images/ldc_pricing_product_8.png)

---

##### Storage Charge

The **Storage Charge** component is used to apply charges associated with storing gas. These charges are typically based on the selected pipeline and storage configuration.

This component is required to account for storage-related costs incurred when gas is held in storage facilities before delivery. Including this ensures that the final price reflects storage usage and associated operational costs.

1. Configure the following fields:

     - Enter `Description`.  
     - Enable `Applies to Peak` if the charge is applicable during peak period ("Peak (Nov to Mar)").  
     - Enable `Applies to OFF peak` if applicable during off-peak period ("OFF Peak (Apr to Oct)").  
     - Enable `Include as part of Wacog` if the charge should be included in weighted average cost of gas calculations.  

2. Under **Storage Charge**:

     - Select `Pipeline Name`.  
     - Select `Storage Charge`.  
     - Verify `Zone Name` based on the selected storage charge.  
     - Verify `Rate as of today` is populated.  
     - Click `Edit Storage Charge` to navigate to **PZL Configuration > Fuels and Rates** tab for further configuration.  

3. The following fields are system-generated and populated automatically after saving:

     - `Date/Time Created`  
     - `Created By`  
     - `Date/Time Updated`  
     - `Updated By`  

4. Click `Save and Close` to add the component or click `Save and New` to further add new component.

      ![ldc_pricing_product_9](./images/ldc_pricing_product_9.png)

---

##### Tier 1 / Contract Volume Basis

The **Tier 1 / Contract Volume Basis** component is used to define the base pricing reference for contract volume. It determines how the base rate is calculated, either as a fixed value or derived from an index.

This component is required to establish the foundation of pricing before applying adders, margins, or other charges. It ensures that pricing is aligned with either fixed rates or market-based indices.

1. Configure the following fields:

     - Enter `Description`.  
     - Enable `Applies to Peak` if applicable during peak period ("Peak (Nov to Mar)").  
     - Enable `Applies to OFF peak` if applicable during off-peak period ("OFF Peak (Apr to Oct)").  
     - Enable `Allow Override` to allow modification during quote creation.  
     - Enable `Include as part of Wacog` if the value should be included in weighted average cost of gas calculations.  

2. Under **Basis**:

     - Select `Type` as one of the following:

          - `Fixed` – Use when the base price is constant.  
          - `Floating` – Use when the price is derived from a market index.  
          - `Fixed from Todays Index` – Use when the price is fixed based on the current value of an index at the time of configuration.  

     - If `Type` is `Fixed`:

          - Enter `Basis`.  

     - If `Type` is `Floating`:

          - Select `Basis Index`.  
          - Select `Index Point` to define the specific pricing location or market reference associated with the selected index.  
          - Verify `Rate as of today` is populated based on the selected index and index point.  
          - Click `Edit Index value` to modify or view the underlying index configuration if required.  

     - If `Type` is `Fixed from Todays Index`:

          - Select `Basis Index`.  
          - Select `Index Point` to determine the exact market reference used for deriving the price.  
          - Verify `Rate as of today` is used to capture the current index value, which is then stored as a fixed price for the contract.  

3. The following fields are system-generated and populated automatically after saving:

     - `Date/Time Created`  
     - `Created By`  
     - `Date/Time Updated`  
     - `Updated By`  

4. Click `Save and Close` to add the component or click `Save and New` to further add new component.

      ![ldc_pricing_product_11](./images/ldc_pricing_product_11.png)

---

##### Tier 1 / Contract Volume Commodity

The **Tier 1 / Contract Volume Commodity** component is used to define the commodity portion of the gas price. It determines how the commodity cost is calculated, either as a fixed price or derived from a market index.

This component represents the actual gas cost and works together with the **Contract Volume Basis** component to form the complete pricing structure.

1. Configure the following fields:

     - Enter `Description`.  
     - Enable `Applies to Peak` if applicable during peak period ("Peak (Nov to Mar)").  
     - Enable `Applies to OFF peak` if applicable during off-peak period ("OFF Peak (Apr to Oct)").  
     - Enable `Allow Override` to allow modification during quote creation.  
     - Enable `Include as part of Wacog` if the value should be included in weighted average cost of gas calculations.  

2. Under **Commodity**:

     - Select `Type` as one of the following:

          - `Fixed` – Use when the commodity price is constant.  
          - `Floating` – Use when the commodity price is derived from a market index.  
          - `Fixed from Todays Index` – Use when the commodity price is fixed based on the current index value at the time of configuration.  

     - If `Type` is `Fixed`:

          - Enter `Fixed Price` to define the constant commodity rate applied to the contract.  

     - If `Type` is `Floating`:

          - Select `Index Definition` to define the market index used for pricing (for example, NYMEX or other configured indices).  
          - Select `Index Point` to specify the pricing location or delivery point associated with the selected index.  
          - Verify `Rate as of today` is populated based on the selected index and index point, representing the current market rate.  
          - Click `Edit Index value` to view or modify index-related configurations if required.  

     - If `Type` is `Fixed from Todays Index`:

          - Select `Index Definition` to identify the source index.  
          - Select `Index Point` to determine the exact market reference.  
          - Verify `Rate as of today` is used to capture the current index value, which is then stored as a fixed commodity price for the contract duration.  

3. The following fields are system-generated and populated automatically after saving:

     - `Date/Time Created`  
     - `Created By`  
     - `Date/Time Updated`  
     - `Updated By`  

4. Click `Save and Close` to add the component or click `Save and New` to further add new component.

      ![ldc_pricing_product_10](./images/ldc_pricing_product_10.png)

---

### Step 4: Configure retail cashouts

The **Retail Cashouts** tab is used to define how over-delivery (excess) and under-delivery (short) quantities are priced. This configuration is applied during settlement and impacts final pricing calculations.

For complete configuration details, refer to the **[Retail cashout definition](./reference/retail_cashout_definition.md)** topic.

1. Navigate to the **Retail Cashouts** tab.  
2. Click `Add`.
3. In the **Retail Cashout Configuration** screen, configure the following fields:

    | Fields | Description |
    |--------|-------------|
    | Entity type | Defines the level at which cashout is applied (for example, Price Agreement). |
    | Cashout Definition | Select the predefined cashout definition configured in the system. |
    | Formula | Defines the calculation logic for cashout pricing. |
    | Start Date | Enter the effective start date for the cashout rule. |
    | End Date | Enter the effective end date for the cashout rule. |
    | Tolerance | Defines the allowed deviation percentage before cashout is applied. |
    | Daily Calculation | Enable to apply cashout calculation on a daily basis instead of aggregated periods. |

4. Under **Tier 1 Pricing** or **OFO Pricing**, configure pricing for:

      - **Excess (Over-delivery)**: Define how surplus gas is priced when delivered quantity exceeds the expected value.  

      - **Short (Under-delivery)**: Define how shortage is priced when delivered quantity is less than the expected value.  

5. For each section:

      - Select `Price Formula`.  
      - Select `Index` if index-based pricing is used.  
      - Enter `Percent` if applicable.  
      - Enter `Fixed Price` if a fixed value is used.  
      - Enter `Adder` to adjust the final price.  

5. Click `Accept` to save the configuration.

      ![ldc_pricing_product_12](./images/ldc_pricing_product_12.png)

      ![ldc_pricing_product_13](./images/ldc_pricing_product_13.png)      

---

## Key points

- LDC pricing product defines how pricing is structured by combining pool, rate class, and pricing components.  
- It acts as a central configuration that ensures consistency in quote generation, contract processing, and billing.  
- All prerequisite configurations such as LDC, pool, rate class, daily quantities, and charges must be completed before creating a pricing product.  
- Pricing components define individual pricing elements such as commodity cost, margin, transport charges, and adders.  
- Both fixed and index-based pricing can be configured using component types such as Basis and Commodity.  
- System-generated fields such as **Date/Time Created** and **Created By** are automatically populated after saving each component.  
- Accurate configuration of pricing components directly impacts final pricing calculation during quote creation.  

---

## Summary

In this topic, you configured an LDC pricing product by selecting the required LDC, pool, and rate class, and defining pricing components under the **Components** tab.

Each pricing component represents a specific part of the pricing structure, such as base price, commodity cost, charges, and margins. Together, these components define how the final price is calculated.

By completing this configuration, you have established the pricing logic that will be used during quote creation and downstream processes such as contract setup and billing.

---

## What’s next

After configuring the LDC pricing product, the next step is to create a prospect and quote using the configured pricing setup.
 
- [Add a new prospect](./prospect_creation.md) using the configured LDC, pool, and rate class in the **Prospect Quote Engine** screen.  
- Verify that the pricing product and its components are applied correctly during quote generation.
- [Create a quote](./quote_process.md) for the prospect in the **Prospect Quote Engine** screen.

---