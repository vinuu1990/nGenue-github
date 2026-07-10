# Wholesale scenario: Buy and sell with fuel loss

This scenario demonstrates how a marketer purchases natural gas from a supplier, transports the gas from a receipt location to a delivery location, and sells the delivered quantity to another counterparty.

The scenario covers the complete transaction lifecycle, including pipeline configuration, charge setup, deal creation, transport contract setup, nomination, fuel loss calculation, settlement generation, and invoice validation. During nomination, the system applies the configured fuel loss percentage and transportation charges to the scheduled volume. The resulting transactions are then processed through Wholesale Settlements to generate physical and pipeline activity invoices.

<!-- By completing this scenario, users can understand how fuel loss and transportation charges affect nominations, delivered volumes, settlements, and overall transaction profitability within the nGenue application. -->

---

## Business process flow

```puml

@startuml

|Trading|

start

:Create Buy Deal;
note right
1,000 Dth/day
$2.00
end note

:Create Sell Deal;
note right
900 Dth/day
$3.00
end note

|Transportation|

:Create Transport Contract;

:Create Nomination;

:Schedule Receipt Volume;
note right
1,000 Dth
end note

:Apply Fuel Loss;
note right
10%
Loss = 100 Dth
end note

:Apply Pipeline Charges;
note right
$0.02
end note

:Deliver Volume;
note right
900 Dth
end note

|Settlements|

:Generate Buy Settlement;
note right
$56,000
end note

:Generate Sell Settlement;
note right
$75,600
end note

:Generate Pipeline Settlement;

|Reporting|

:Review Nomination Details;

:Review Settlement Invoices;

stop

@enduml
```

---


## Scenario configuration

The following configuration is used throughout this scenario.

### Step 1: Configure internal book structure

Configure the internal book structure before creating counterparties and deals. The legal entity, business unit, portfolio, and strategy configured in this step are required when creating the buyer and seller counterparties and are later associated with the buy and sell deals in this scenario.

Screen name: **Internal Book Structure**

| Field | Value |
|-----------|-----------|
| Legal Entity | `TW Legal Entity` |
| Business Unit | `TW Business Unit` |
| Portfolio | `TW Portfolio` |
| Strategy | `TW Strategy` |

![](../wholesale/images/internal_book_structure_screen.png)

---

### Step 2: Configure supply region

Configure the supply region before creating the pipeline. The supply region is required during pipeline configuration and is later associated with pipeline locations and physical deals created in this scenario.

Screen name: **Supply Regions**

| Field | Value |
|-----------|-----------|
| Supply Region | `TW SR-Arizona` |

![](../wholesale/images/supply_region.png)

---

### Step 3: Configure pipeline

Configure the pipeline before creating counterparties, locations, charge definitions, and transport contracts. The pipeline created in this step is referenced throughout the scenario and is used during deal creation, nomination, and settlement processing.

Screen name: **Pipeline**

| Field | Value |
|-----------|-----------|
| Pipeline | `TW Pipeline` |
| Code | `DP` |
| Supply region | `TW SR-Arizona` |
| Nom Pathing Model | `Pathed` |
| Decimal Places | `2` |
| Start Date | `01/01/2025` |
| End Date | `01/31/2099` |
| Active | Select the `Active` checkbox |
| Is Enable Zones | Select the `Is Enable Zones` checkbox |
| Commodity | `Natural Gas` |
| Peak Start MO | `OCT` |
| Peak End MO | `Feb` |
| UOM (Unit of Measurement) | `CG TH` |
| Currency | `USD` |
| Rounding Decimals | `2` |

![](../wholesale/images/pipeline_screen_1.png)

![](../wholesale/images/pipeline_screen_2.png)

---

### Step 4: Configure counterparties

Two counterparties are required to complete this scenario:

- A seller counterparty from whom natural gas is purchased.
- A buyer counterparty to whom natural gas is sold.

These counterparties are later selected in the buy and sell deals used during nomination and settlement generation.

---

#### Buyer counterparty

Screen name: **Counterparty**

Configure the buyer counterparty using the following values:

| Field | Value | Description |
|-----------|-----------|-----------|
| Counterparty type | `Trading, Pipeline` | Allows the counterparty to participate in physical trading transactions and pipeline activities. |
| Counterparty name | `TW Buyer CP1` | Counterparty purchasing the natural gas. |
| Pipeline | `TW Pipeline` | Associated transportation pipeline. |
| Status | `Approved` | Enables the counterparty for transactional use. |

![buyer_counterparty](../wholesale/images/buyer_counterparty.png)

---

#### Seller counterparty

Screen name: **Counterparty**

Configure the seller counterparty using the following values:

| Field | Value | Description |
|-----------|-----------|-----------|
| Counterparty type | `Trading, Pipeline` | Allows the counterparty to participate in physical trading transactions and pipeline activities. |
| Counterparty name | `TW Seller CP1` | Counterparty supplying the natural gas. |
| Pipeline | `TW Pipeline` | Associated transportation pipeline. |
| Status | `Approved` | Enables the counterparty for transactional use. |

![seller_counterparty](../wholesale/images/seller_counterparty.png)


!!! note "Note"
    Only counterparties configured with the **Trading** counterparty type are available for selection during deal creation.

---

### Step 5: Configure counterparty contracts

Configure counterparty contracts before creating physical deals. The contracts created in this step are associated with the buy and sell deals and establish the commercial relationship between the trading parties.

---

#### Buy contract

Screen name: **Counterparty K**

| Field | Value |
|-----------|-----------|
| Contract name | `TW Buyer Contract 1` |
| Counterparty | `TW Buyer CP1` |
| Netting agreement for contract | `Yes` |
| Start date | `01-Jan-2025` |
| End date | `31-Jan-2099` |

![buyer_counterparty_contracts](../wholesale/images/buyer_counterparty_contracts.png)

---

#### Sell contract

Screen name: **Counterparty K**

| Field | Value |
|-----------|-----------|
| Contract name | `TW Seller Contract 1` |
| Counterparty | `TW Seller CP1` |
| Netting agreement for contract | `Yes` |
| Start date | `01-Jan-2025` |
| End date | `31-Jan-2099` |

The counterparty contracts are later associated with the buy and sell deals used throughout this scenario.

![seller_counterparty_contracts](../wholesale/images/seller_counterparty_contracts.png)

---

### Step 6: Configure pipeline zone

Configure a pipeline zone before creating pipeline locations. The pipeline locations created later in this scenario are assigned to this zone and are used as receipt and delivery points during nominations.

Screen name: **Pipeline Zones**

| Field | Value |
|-----------|-----------|
| Pipeline | `TW Pipeline` |
| Name | `TW Pipeline Zone` |
| Code | `TWPZ`|

![pipeline_zone](../wholesale/images/pipeline_zone.png)

---


### Step 7: Configure pipeline locations

Configure pipeline locations before creating physical deals and transport contracts. In this scenario, **Pipeline Location 1** is used as the receipt location for the buy deal, and **Pipeline Location 2** is used as the delivery location for the sell deal.

---

#### Pipeline location 1

Screen name: **Pipeline Location**

Configure the receipt location using the following values:

| Field | Value | Description |
|-----------|-----------|-----------|
| Name | `TW Pipeline Location1` | Location name displayed throughout the application. |
| Abbreviation | `TWPL1` | Short identifier used for the location. |
| Meter # | `1` | Unique meter identifier associated with the location. |
| Pipeline | `TW Pipeline` | Pipeline associated with the location. |
| Pipeline Zone | `TW Pipeline Zone` | Zone to which the location belongs. |
| State | `AL` | State associated with the location. |
| Start date | `01-Jan-2025` | Date from which the location becomes active. |
| End date | `31-Jan-2099` | Date until which the location remains active. |
| Supply region | `TW SR-Arizona` | Supply region associated with the location. |
| Active | Enabled | Makes the location available for transactions. |
| Allow delivery | `Enabled` | Allows the location to be used as a delivery point. |
| Allow receipt | `Enabled` | Allows the location to be used as a receipt point. |
| Traded | `Enabled` | Allows the location to participate in trading activities. |

![pipeline_location](../wholesale/images/pipeline_location_1.png)

---

#### Pipeline location 2

Screen name: **Pipeline Location**

Configure the delivery location using the following values:

| Field | Value | Description |
|-----------|-----------|-----------|
| Name | `TW Pipeline Location2` | Location name displayed throughout the application. |
| Abbreviation | `TWPL2` | Short identifier used for the location. |
| Meter # | `3` | Unique meter identifier associated with the location. |
| Pipeline | `TW Pipeline` | Pipeline associated with the location. |
| Pipeline Zone | `TW Pipeline Zone` | Zone to which the location belongs. |
| State | `AL` | State associated with the location. |
| Start Date | `01-Jan-2025` | Date from which the location becomes active. |
| End Date | `31-Jan-2099` | Date until which the location remains active. |
| Supply Region | `TW SR-Arizona` | Supply region associated with the location. |
| Active | `Enabled` | Makes the location available for transactions. |
| Allow Delivery | `Enabled` | Allows the location to be used as a delivery point. |
| Allow Receipt | `Enabled` | Allows the location to be used as a receipt point. |
| Traded | `Enabled` | Allows the location to participate in trading activities. |

![pipeline_location](../wholesale/images/pipeline_location_2.png)

---

### Step 8: Configure charge definition

Configure charge definitions before creating a rate schedule. The fuel loss and transportation charge definitions created in this step are assigned to the rate schedule and are applied automatically during nomination processing.

---

#### Fuel loss charge definition

Screen name: **Pipeline Charge Definition** (Access via **PZL** screen > **Charge Definition** tab)

Configure the fuel loss charge definition using the following values:

| Field | Value | Description |
|-----------|-----------|-----------|
| Charge Name | `TW Transport Charge Definition 1` | Name used to identify the fuel loss charge definition. |
| Code | `TWTCD1` | Unique code assigned to the charge definition. |
| Pipeline | `TW Pipeline` | Pipeline to which the charge definition applies. |
| Start Date | `01-Jan-2025` | Date from which the charge definition becomes effective. |
| End Date | `31-Jan-2099` | Date until which the charge definition remains active. |
| Calculate Rate X | `Receipt Volume` | Calculates fuel loss based on the nominated receipt volume. |
| Settlement Item Type | `Pipeline Charges` | Categorizes the charge definition as a pipeline-related charge. |
| Rate is a Fuel Loss | `Enabled` | Indicates that the charge represents fuel loss rather than a monetary charge. |
| Rate is a Percentage | `Enabled` | Applies the configured rate as a percentage of the nominated volume. |

![charge_definition_1](../wholesale/images/charge_definition_1.png)

---

#### Pipeline charge definition

Screen name: **Pipeline Charge Definition** (Access via **PZL** screen > **Charge Definition** tab)

Configure the transportation charge definition using the following values:

| Field | Value | Description |
|-----------|-----------|-----------|
| Charge name | `TW Transport Charge Definition 2` | Name used to identify the fuel loss charge definition. |
| Code | `TWTCD2` | Unique code assigned to the charge definition. |
| Pipeline | `TW Pipeline` | Pipeline to which the charge definition applies. |
| Start date | `01-Jan-2025` | Date from which the charge definition becomes effective. |
| End date | `31-Jan-2099` | Date until which the charge definition remains active. |
| Calculate Rate X | `Receipt Volume` | Calculates fuel loss based on the nominated receipt volume. |
| Settlement Item Type | `Pipeline Charges` | Categorizes the charge definition as a pipeline-related charge. |
| Common Transport Charge | `Enabled` | Indicates that the charge should be applied as a transportation charge. |

![charge_definition_2](../wholesale/images/charge_definition_2.png)

---

### Step 9: Configure rate schedule

Configure a rate schedule before defining fuel and transportation rates. The rate schedule acts as a container for the charge definitions and is later assigned to the transport contract used during nominations.

Screen name: **PZL Configuration** 

Configure the rate schedule using the following values:

| Field | Value | Description |
|-----------|-----------|-----------|
| Name | `TW Rate Schedule` | Name used to identify the pipeline rate schedule. |
| Code | `TWRS` | Unique code assigned to the rate schedule. |
| Firm/IT | `Firm` | Indicates that transportation capacity is reserved under a firm commitment. |
| Start date | `01-Jan-2025` | Date from which the rate schedule becomes effective. |
| End date | `31-Jan-2099` | Date until which the rate schedule remains active. |
| Schedule type | `Pipeline` | Specifies that the rate schedule applies to pipeline transportation activities. |

![pipeline_zone](../wholesale/images/rate_schedule_1.png)

Assign the following charge definitions to the rate schedule:

| Charge definition | Code | Purpose |
|-----------|-----------|-----------|
| TW Transport Charge Definition 1 | `TWTCD1` | Calculates fuel loss based on nominated receipt volumes. |
| TW Transport Charge Definition 2 | `TWTCD2` | Calculates transportation charges applied during nominations and settlements. |

![pipeline_zone](../wholesale/images/rate_schedule_2.png)

![pipeline_zone](../wholesale/images/rate_schedule_3.png)

![pipeline_zone](../wholesale/images/rate_schedule_4.png)

!!! note "Note"

      Multiple charge definitions can be assigned to a single rate schedule. During nominations, the system evaluates the assigned charge definitions and applies the corresponding fuel loss and transportation charges based on the configured rates.

---

### Step 10: Fuel and rates configuration

Configure fuel loss and transportation rates before creating the transport contract. These rates are referenced through the rate schedule and are applied automatically when nominations are created.

---

#### Fuel loss rates

Screen name: **Create New Rate** (Access via **PZL** screen > **Fuels and Rates** tab)

Configure the fuel loss rate using the following values:

| Field | Value | Description |
|-----------|-----------|-----------|
| Rate Path Type | `Global` | Applies the rate across all applicable transportation paths. |
| Rate Type | `Standard` | Uses the standard rate calculation methodology. |
| Start Date | `01-Jan-2025` | Date from which the rate becomes effective. |
| End Date | `31-Jan-2099` | Date until which the rate remains active. |
| Peak Rate | `10%` | Fuel loss percentage applied during the peak season. |
| Off-Peak Rate | `5%` | Fuel loss percentage applied during the off-peak season. |
| Rate schedule | `TW Rate Schedule` | Rate schedule associated with the fuel loss calculation. |
| Charge type | `TW Transport Charge Definition 1` | Fuel loss charge definition assigned to the rate. |

![fuel_and_rates_tab_1](../wholesale/images/fuel_and_rates_tab_1.png)

---

#### Transportation charge rates

Screen name: **Create New Rate** (Access via **PZL** screen > **Fuels and Rates** tab)

Configure the transportation charge rate using the following values:

| Field | Value | Description |
|-----------|-----------|-----------|
| Rate Path Type | `Global` | Applies the rate across all applicable transportation paths. |
| Rate Type | `Standard` | Uses the standard rate calculation methodology. |
| Start Date | `01-Jan-2025` | Date from which the rate becomes effective. |
| End Date | `02-Feb-2099` | Date until which the rate remains active. |
| Peak Rate | `0.02` | Fuel loss percentage applied during the peak season. |
| Off-Peak Rate | `0.01` | Fuel loss percentage applied during the off-peak season. |
| Rate schedule | `TW Rate Schedule` | Rate schedule associated with the fuel loss calculation. |
| Charge type | `TW Transport Charge Definition 2` | Fuel loss charge definition assigned to the rate. |

![fuel_and_rates_tab_2](../wholesale/images/fuel_and_rates_tab_2.png)

![fuel_and_rates_tab_3](../wholesale/images/fuel_and_rates_tab_3.png)


---

### Step 11: Create a buy deal

Create a physical natural gas buy deal to represent the purchase of natural gas from the seller counterparty. This deal is later linked to the nomination as the receipt-side transaction.

Screen name: **Deal Management**

Configure the buy deal using the following values:

| Field | Value | Description |
|-----------|-----------|-----------|
| Buy/Sell | `Buy` | Indicates that the deal represents a gas purchase transaction. |
| Start Date | `01-Feb-2025` | Start date of the transaction period. |
| End Date | `28-Feb-2025` | End date of the transaction period. |
| Initial Volume | `1000` | Maximum volume available for scheduling. |
| Volume Period | `Daily` | Defines the frequency at which volumes are tracked. |
| Pricing Period | `Daily` | Defines the pricing frequency and must match the volume period. |
| Supply Region | `TW SR-Arizona` | Supply region associated with the transaction. |
| Pipeline | `TW Pipeline` | Pipeline through which the gas is transported. |
| Location | `TW Pipeline Location1` | Receipt location where the gas is purchased. |

Complete all required fields in the **Counterparty Configuration** and **Reporting Groupings** sections.

![deal_management_1](../wholesale/images/deal_management_1.png)

---

#### Physical pricing

Configure the pricing information using the following values:

| Field | Value | Description |
|-----------|-----------|-----------|
| Volume Source | `Defined Period Quantity` | Uses a predefined quantity for pricing calculations. |
| Defined Tier Quantity | `1000` | Quantity available for pricing and scheduling. |
| Price Type | `Fixed` | Applies a fixed price to the transaction. |
| Fixed Price | `$2.00` | Fixed purchase price per unit of gas. |


![deal_management_2](../wholesale/images/deal_management_2.png)

!!! note "Note"
    The scheduled volume used during nomination determines the settlement amount. The **Initial Volume** and **Defined Tier Quantity** establish the available volume for scheduling but do not directly determine settlement values.

---    

#### Buy deal settlement calculation

The following example demonstrates how the settlement amount is calculated for the buy deal.

Assumptions:

| Item | Value |
|-----------|-----------|
| Scheduled Volume | `1,000` |
| Fixed Price | `$2.00` |
| Number of Days | `28` |

Calculation:

| Calculation step | Formula | Result |
|-----------|-----------|-----------|
| Daily settlement amount | `1,000 × 2.00` | `$2,000` |
| Monthly settlement amount | `$2,000 × 28` | `$56,000` |

The resulting buy-side settlement amount is `$56,000`.

!!! note "Note"
    Any volume that is not scheduled during nomination remains as unscheduled volume and is not included in settlement calculations.

---


### Step 12: Create a sell deal

Create a physical natural gas sell deal to represent the sale of natural gas to the buyer counterparty. This deal is later linked to the nomination as the delivery-side transaction.

Screen name: **Deal Management**

Configure the buy deal using the following values:

| Field | Value | Description |
|-----------|-----------|-----------|
| Buy/Sell | `Sell` | Indicates that the deal represents a gas purchase transaction. |
| Start Date | `01-Feb-2025` | Start date of the transaction period. |
| End Date | `28-Feb-2025` | End date of the transaction period. |
| Initial Volume | `1000` | Maximum volume available for scheduling. |
| Volume Period | `Daily` | Defines the frequency at which volumes are tracked. |
| Pricing Period | `Daily` | Defines the pricing frequency and must match the volume period. |
| Supply Region | `TW SR-Arizona` | Supply region associated with the transaction. |
| Pipeline | `TW Pipeline` | Pipeline through which the gas is transported. |
| Location | `TW Pipeline Location2` | Receipt location where the gas is purchased. |

Complete all required fields in the **Counterparty Configuration** and **Reporting Groupings** sections.

![deal_management_3](../wholesale/images/deal_management_3.png)

---

#### Physical pricing

Configure the pricing information using the following values:

| Field | Value | Description |
|-----------|-----------|-----------|
| Volume Source | `Defined Period Quantity` | Uses a predefined quantity for pricing calculations. |
| Defined Tier Quantity | `2000` | Quantity available for pricing and scheduling. |
| Price Type | `Fixed` | Applies a fixed price to the transaction. |
| Fixed Price | `$3.00` | Fixed purchase price per unit of gas. |


![deal_management_2](../wholesale/images/deal_management_4.png)

!!! note "Note"
    The scheduled volume used during nomination determines the settlement amount. The **Initial Volume** and **Defined Tier Quantity** establish the available volume for scheduling but do not directly determine settlement values.

---    

#### Sell deal settlement calculation

The following example demonstrates how the settlement amount is calculated for the sell deal.

In this scenario, a fuel loss percentage is applied during transportation. Although the receipt volume is 1,000 units, only 900 units are delivered and available for sale after fuel loss is deducted.

**Assumptions:**

| Item | Value |
|-----------|-----------|
| Receipt volume | `1,000` |
| Delivered volume | `900` |
| Fixed price | `$3.00` |
| Number of days | `28` |

**Calculation:**

| Calculation step | Formula | Result |
|-----------|-----------|-----------|
| Daily settlement amount | `900 × 3.00` | `$2,700 `|
| Monthly settlement amount | `$2,700 × 28` | `$75,600` |

The resulting buy-side settlement amount is `$75,000`.

!!! note "Note"
    Any volume that is not scheduled during nomination remains as unscheduled volume and is not included in settlement calculations.

---

### Step 13: Create a transport contract

Create a transport contract before creating a nomination. The transport contract references the pipeline, rate schedule, and transportation rules required to transport gas between the receipt and delivery locations.

Screen name: **Pipeline K**

Configure the transport contract using the following values:

| Field | Value | Description |
|-----------|-----------|-----------|
| Pipeline | `TW Pipeline` | Pipeline used for transporting natural gas. |
| Contract Type | `Transport` | Indicates that the contract is used for transportation activities. |
| Counterparty | `TW Buyer CP1` | Counterparty associated with the transport agreement. |
| Firm/IT | `Firm` | Indicates that transportation capacity is reserved under a firm commitment. |
| Nom Path Model | `Pathed` | Uses a predefined transportation path for nominations. |
| Contract Name | `TW Buyer Contract 1` | Name used to identify the transport contract. |
| Transportation Contract Type | `Firm Transport` | Transportation service type associated with the contract. |
| Contract ID | `11 Copy` | Unique identifier assigned to the transport contract. |
| Pipeline Rate Schedule | `TW Rate Schedule` | Rate schedule used to calculate transportation charges and fuel loss. |
| Primary City Gate Delivery Point | `TW Pipeline Location1` | Primary delivery point associated with the contract. |
| Master Counterparty Contract | `TW Buyer Contract 1` | Counterparty contract associated with the transportation agreement. |
| Default MDQ | `1,000` | Maximum daily quantity available for scheduling. |
| Nom Side | `Receipt` | Indicates that nominations originate from the receipt side of the transaction. |
| Start Date | `01-Jan-2025` | Date from which the transport contract becomes effective. |
| End Date | `31-Jan-2099` | Date until which the transport contract remains active. |

Complete all required fields in the **Reporting Groupings** section.

![pipeline_k_1](../wholesale/images/pipeline_k_1.png)


!!! note "Note"
    If gas is transported across multiple interconnected pipelines, a separate transport contract may be required for each pipeline involved in the transportation path.

---

### Step 14: Create a nomination

Create a nomination to link the buy deal, sell deal, and transport contract. During nomination, the system applies the configured fuel loss and transportation charges and calculates the final delivered quantity.

Screen name: **Pipeline Scheduling**

Configure the nomination using the following values:

| Field | Value | Description |
|-----------|-----------|-----------|
| Pipeline | `TW Pipeline` | Pipeline used for transporting natural gas. |
| Scheduling date | `13-Feb-2025` | Date on which the nomination is created. |
| Start date | `01-Feb-2025` | Beginning of the nomination period. |
| End date | `28-Feb-2025` | End of the nomination period. |
| Transport contract | `TW Pipeline K Contract` | Transport contract used for scheduling the gas movement. |
| Pricing model | `Pathed` | Uses the transportation path defined in the transport contract. |
| Nomination type | `Cur Bus` | Indicates the nomination processing type. |

Now, enter a receipt volume of **1,000**, and verify that the delivery-side volume is populated automatically.

![nomination_1](../wholesale/images/nomination_1.png)

---

#### Nomination results

Click `Create Nom` to create the nomination and to display in the **Nomination Listing** section.

![nomination_2](../wholesale/images/nomination_2.png)

Click nomination to view its details.

![nomination_3](../wholesale/images/nomination_3.png)

---

#### Fuel loss calculation

The fuel loss charge definition applies a percentage-based reduction to the nominated receipt volume.

**Assumptions:**

| Item | Value |
|-----------|-----------|
| Receipt volume | `1,000` |
| Fuel oss percentage | `10%` |
| Fuel loss quantity | `100` |
| Delivered volume | `900` |

**Calculation:**

| Calculation step | Formula | Result |
|-----------|-----------|-----------|
| Fuel loss quantity | `1,000 × 10%` | `100` |
| Delivered volume | `1,000 − 100` | `900` |

The system reduces the delivered quantity from **1,000** to **900** after applying fuel loss.

![nomination_4](../wholesale/images/nomination_4.png)

![nomination_4](../wholesale/images/nomination_5.png)

!!! note "Fuel loss settlement"

      Fuel loss does not generate a settlement invoice. The calculated fuel loss quantity is displayed only as part of the nomination details and is used to determine the delivered quantity.

---

### Step 15: Generate settlements

Generate settlements after the nomination has been created. Settlement processing uses the nominated volumes, deal pricing, and transportation charges to calculate invoice amounts for the buy deal, sell deal, and pipeline activity.

Screen name: **Wholesale Settlements**

Configure the settlement criteria using the following values:

| Field | Value | Description |
|-----------|-----------|-----------|
| Settlement Type | `Pipeline Activity` | Generates settlement records for physical buy and sell transactions. |
| Flow Month/Year | `February 2025` | Month and year for which settlements are generated. |
| Pipeline | `TW Pipeline` | Pipeline associated with the transactions. |

![settlement_1](../wholesale/images/settlement_1.png)

---


#### Print settlement invoices

Right-click the initialized settlement record, and select `Print Settlements`. The generated invoice contains the financial details associated with the nominated transaction, including transaction volumes, pricing information, and settlement amounts.

![settlement_2](../wholesale/images/settlement_2.png)

!!! note "Note"
    1. **Fuel loss settlement**: Fuel loss is used only to reduce the delivered quantity during nomination. Because fuel loss is configured as a percentage-based volume adjustment rather than a monetary charge, it does not generate settlement records or settlement invoices.

    2. **Pipeline activity settlements**: Transportation charges generated from the pipeline charge definition can be reviewed separately by selecting **Pipeline Activity** as the settlement type.

---


<!-- ### Settlement types

The settlement type determines the information displayed in the settlement results.

| Settlement type | Purpose |
|-----------|-----------|
| Physical Deal Activity | Displays settlement invoices for buy and sell deals. |
| Pipeline Activity | Displays settlement invoices for transportation charges applied during nominations. | -->

<!-- ### Settlement outcome

For this scenario:

| Settlement category | Expected result |
|-----------|-----------|
| Buy deal settlement | Settlement invoice generated for the gas purchase transaction. |
| Sell deal settlement | Settlement invoice generated for the gas sales transaction. |
| Pipeline activity settlement | Settlement invoice generated for transportation charges. |
| Fuel loss | No settlement invoice generated. | -->


## Summary

In this scenario, a marketer purchases natural gas from a seller counterparty through a fixed-price buy deal and transports the gas using a pipeline transport contract. During transportation, the system applies a fuel loss percentage and transportation charges based on the configured charge definitions and rate schedules.

A nomination is then created to schedule the movement of gas from the receipt location to the delivery location. The system automatically calculates the fuel loss quantity, reduces the delivered volume, and applies the configured transportation charges.

Using the **Wholesale Settlements** screen, users can generate settlement invoices for physical deal activity and pipeline activity. Fuel loss affects the delivered quantity but does not generate a settlement invoice because it is configured as a volume adjustment rather than a monetary charge.

---

### Scenario outcome

| Item | Value |
|--------|--------|
| Receipt volume | `1,000 Dth` |
| Fuel loss percentage | `10%` |
| Fuel loss quantity | `100 Dth` |
| Delivered volume | `900 Dth` |
| Buy price | `$2.00` |
| Sell price | `$3.00` |
| Buy settlement | `$56,000` |
| Sell settlement | `$75,600` |
| Pipeline charges | Generated through `Pipeline Activity` settlements |

By completing this scenario, users can understand how fuel loss and transportation charges impact nominations, delivered quantities, settlements, and overall transaction profitability within the nGenue Wholesale application.

---