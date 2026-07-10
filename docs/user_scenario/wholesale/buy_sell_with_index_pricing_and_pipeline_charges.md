# Wholesale scenario: Buy and sell natural gas with index pricing and pipeline charges

This scenario demonstrates how a marketer purchases natural gas from a supplier using index pricing, transports the gas through a pipeline, applies pipeline transportation charges, and sells the delivered quantity to another counterparty.

The scenario covers the complete transaction lifecycle, including internal book structure configuration, counterparty setup, contract creation, pipeline configuration, rate schedule configuration, charge definition setup, fuel and rate configuration, physical deal creation, transport contract setup, nomination processing, settlement generation, Mark to Market analysis, Transportation Capacity Planning, and Physical Position Projection.

By completing this scenario, users can understand how index-based natural gas transactions move through the nGenue application from deal creation through scheduling, settlement processing, transportation charge calculation, and risk management reporting.

---

## Business process flow

```puml
@startuml

|Configuration|

start

:Configure Internal Book Structure;

:Configure Supply Region;

:Configure Pipeline;

:Configure Pipeline Zone;

:Configure Pipeline Locations;

:Configure Counterparties;

:Configure Counterparty Contracts;

:Configure Rate Schedule;

:Configure Charge Definition;

:Configure Fuel & Rates;

|Trading|

:Create Buy Deal;
note right
10,000 Dth
Index Price
NYMEX
end note

:Create Sell Deal;
note right
10,000 Dth
Index Price
NYMEX
end note

|Transportation|

:Create Transport Contract;

:Create Nomination;

:Schedule Receipt Volume;

:Apply Pipeline Charges;

:Deliver Volume;

|Settlements|

:Generate Buy Settlement;

:Generate Sell Settlement;

:Generate Pipeline Settlement;

|Risk Management|

:Execute Mark to Market;

:Review Transportation Capacity Planning;

:Review Physical Position Projection;

stop

@enduml
```

---

# Scenario configuration

## Step 1: Configure internal book structure

Configure the Internal Book Structure before creating counterparties and physical deals. The Legal Entity, Business Unit, Portfolio, and Strategy are required when creating transactions and are used throughout settlement, reporting, risk management, and accounting processes.

Screen name: **Internal Book Structure**

| Field         | Value             |
| ------------- | ----------------- |
| Legal Entity  | `TW Legal Entity`  |
| Business Unit | `TW Business Unit` |
| Portfolio     | `TW Portfolio`     |
| Strategy      | `TW Strategy`      |

For additional information, see: [Internal book structure](../../getting_started/configure_book_structure.md)

---

## Step 2: Configure supply region

Configure the supply region before creating the pipeline. The supply region is required during pipeline configuration and is later associated with pipeline locations and physical deals created in this scenario.

Screen name: **Supply Region**

| Field              | Value            |
| ------------------ | ---------------- |
| Code               | DCSR             |
| Supply Region Name | DC Supply Region |
| Business Unit      | Optional         |
| Supply WACOG Pool  | Optional         |

![supply_region](../wholesale/images/index_pricing_supply_region.png)

For additional information, see: [Supply region](../../getting_started/configure_supply_region.md)

---

## Step 3: Configure pipeline

Configure the pipeline before creating pipeline zones, locations, transport contracts, and nominations. The pipeline serves as the transportation network used throughout scheduling, settlement, transportation planning, and position reporting activities.

Screen name: **Pipeline**

| Field            | Value             |
| ---------------- | ----------------- |
| Pipeline         | `XYZ`      |
| Code             | `XYZ`              |
| Supply Region    | `DC Supply Region` |
| Nom Path Model   | `Pathed`          |
| Contact Details  | `Optional`          |
| Start Date       | `12/01/2025`      |
| End Date         | `12/31/2025`      |
| Active           | Enabled           |
| Is Enable Zones  | Enabled           |
| Commodity        | `Natural Gas`     |
| UOM              | `CG Dth`          |
| Currency         | `USD`             |
| Peak Start Month | `Oct`             |
| Peak End Month   | `Mar`             |
| Rounding Decimals | `2 (Optional)` |


![pipeline_generalinfo](../wholesale/images/index_pricing_pipeline_generalinfo.png)

![pipeline](../wholesale/images/index_pricing_pipeline_details.png)

For additional information, see: [Pipeline](../../getting_started/configure_pipeline.md#step-2-create-a-pipeline-record)

---

## Step 4: Configure counterparties

Configure counterparties before creating contracts and physical transactions. Counterparties represent the organizations with whom gas is purchased and sold and are required for deal creation, settlement processing, and invoicing.

Screen name: **Counterparty**

### Buyer counterparty

| Field             | Value            |
| ----------------- | ---------------- |
| Counterparty Type | `Pipeline,Trading`   |
| Counterparty Name | `Party A`       |
| Abbreviation      | `PA`            |
| Status            | `Approved`        |
| Pipeline          |  XYZ            |
| Contact Details    | Optional          |
| Accounting Details | Optional          |

![pipeline_buyer_counterparty](../wholesale/images/buyer_counterparty.png)

### Seller counterparty

| Field             | Value            |
| ----------------- | ---------------- |
| Counterparty Type | `Pipeline,Trading`        |
| Counterparty Name | `Party B` |
| Abbreviation      | `PB`            |
| Status            | `Approved`         |
| Pipeline           | `XYZ`               |
| Contact Details    | Optional          |
| Accounting Details | Optional          |

![pipeline_seller_counterparty](../wholesale/images/seller_counterparty.png)

For additional information, see: [Counterparty](../../getting_started/counterparty/create_counterparty.md)

---

## Step 5: Configure counterparty contracts

Configure counterparty contracts before creating physical deals. Contracts define the commercial relationship between the company and each counterparty and provide the contractual framework used during settlement and invoicing.

Screen name: **Counterparty K**

### Buy contract

| Field         | Value            |
| ------------- | ---------------- |
| Contract Name | `TW Contract A` |
| Counterparty  | `Party A`    |
| Start Date    | `12/01/2025`     |
| End Date      | `12/31/2025`     |
| Legal & Payment Terms | Optional   |

![pipeline_counterparty_contracts](../wholesale/images/index_pricing_pipeline_counterparty_contracts_1.png)

### Sell contract

| Field         | Value            |
| ------------- | ---------------- |
| Contract Name | `TW Contract B`     |
| Counterparty  | `Party B`        |
| Start Date    | `12/01/2025`     |
| End Date      | `12/31/2025`     |
| Legal & Payment Terms | Optional   |

![pipeline_counterparty_contracts](../wholesale/images/index_pricing_pipeline_counterparty_contracts_2.png)

For additional information, see: [Counterparty contracts](../../counterparty_contract/configure_counterparty_contract.md)

---

## Step 6: Configure pipeline zone

Configure pipeline zones before creating pipeline locations. Zones are used to organize locations within the pipeline network and support transportation routing, scheduling, and reporting activities.

Screen name: **Pipeline Zone**

| Field    | Value    |
| -------- | -------- |
| Pipeline | XYZ      |
| Name     | XYZ Zone |
| Code     | XYZZ     |

![pipeline_zone](../wholesale/images/index_pricing_pipeline_zone.png)

For additional information, see: [Pipeline zones](../../getting_started/configure_pipeline.md#step-3-create-a-pipeline-zone)

---

## Step 7: Configure pipeline locations

Configure pipeline locations before creating deals, transport contracts, and nominations. Locations identify receipt and delivery points on the pipeline and are used throughout scheduling, settlement, and position reporting processes.

Screen name: **Pipeline Location**

### Receipt location

1. Enter the following values.

    | Field                  | Value                   |
    | ---------------------- | ----------------------- |
    | Pipeline               | `XYZ`                     |
    | Name                   | `XYZ from KOT`            |
    | Abbreviation           | `XYZ KOT`           |
    | Meter ID               | `XYZ from KOT` (Optional) |
    | Pipeline Zone          | `XYZ Zone`                |
    | Pipeline Location Type | `Point`               |
    | State                  | `LA`                      |
    | Start Date             | `12/1/2024`                |
    | End Date               | `12/31/2025`              |
    | Supply Region          | `DC Supply Region `       |
    | Supply Valuation Pool  | `Val Pool 1`       |

2. Enable the following options:

    - Active
    - Allow Delivery
    - Allow Receipt
    - Traded

![pipeline_receipt_location](../wholesale/images/index_pricing_pipeline_receipt_location.png)

### Delivery location

1. Enter the following values.

    | Field                  | Value                   |
    | ---------------------- | ----------------------- |
    | Pipeline               | `XYZ`                     |
    | Name                   | `XYZ from TGT`            |
    | Abbreviation           | `XYZ TGT`                 |
    | Meter ID               | XYZ from TGT (Optional) |
    | Pipeline Zone          | `XYZ Zone`                |
    | Pipeline Location Type | `Point`               |
    | State                  | `LA`                      |
    | Start Date             | `12/1/2024`                |
    | End Date               | `12/31/2025`               |
    | Supply Region          | `DC Supply Region`        |
    | Supply Valuation Pool  | `Val Pool 1`       |

2. Enable the following options:

    - Active
    - Allow Delivery
    - Allow Receipt
    - Traded

![pipeline_delivery_location](../wholesale/images/index_pricing_pipeline_delivery_location.png)

For additional information, see: [Pipeline location](../../getting_started/configure_pipeline.md#step-4-create-a-pipeline-location)

---

## Step 8: Configure charge definition

Configure charge definitions before creating transportation rate schedules and transport contracts. Charge definitions determine how transportation fees and fuel losses are calculated and settled.

Screen name: **PZL** > **Charge Definition** tab

| Field                   | Value              |
| ----------------------- | ------------------ |
| Charge Name             | `Charge 1`         |
| Code                    | `C1`               |
| Pipeline                | `XYZ`              |
| Start Date              | 12/1/2025                |
| End Date                | 12/31/2025               |
| Calculate Rate X        | `Receipt Volume`   |
| Settlement Item Type    | `Pipeline Charges` |
| Common Transport Charge | Enabled            |
| Rate is Fuel Loss       | Enabled            |
| Rate is Percentage      | Enabled            |

![pipeline_charge_definition](../wholesale/images/index_pricing_pipeline_charge_definition.png)

For additional information, see: [Pipeline charge definition](../../getting_started/configure_pipeline.md#charge-definitions)

---

## Step 9: Configure rate schedule

Configure the rate schedule before creating transport contracts. Rate schedules define the transportation pricing structure that will be applied during nomination processing and settlement generation.

Screen name: **PZL** > **Rate Schedule** tab

| Field         | Value             |
| ------------- | ----------------- |
| Name          | `Rate Schedule 1` |
| Code          | `RS1`             |
| Firm/IT       | `Firm`            |
| Schedule Type | `Pipeline`        |
| Start Date    | `12/1/2024`       |
| End Date      | `12/31/2025`      |

![rate_schedule](../wholesale/images/index_pricing_rate_schedule.png)

For additional information, see: [PZL configuration](../../getting_started/configure_pipeline.md#procedure-to-configure-a-pzl)

---

## Step 10: Configure fuel and rates

Configure fuel and transportation rates before creating transport contracts and nominations. These rates determine the transportation charges and fuel retention calculations applied during settlement processing.

Screen name: **PZL** > **Fuel & Rates** tab

| Field          | Value      |
| -------------- | ---------- |
| Rate Type      | `Standard` |
| Start Date    | `12/1/2024`       |
| End Date      | `12/31/2025`      |
| Peak Rate      | `2`        |
| Off-Peak Rate  | `1`        |
| Rate Schedule  | `RS1`      |
| Charge Type    | `Charge 1` |
| Rate Path Type | `Global`   |

![fuel_rates](../wholesale/images/index_pricing_fuel_rates.png)

For additional information, see: [Create new rate](../../getting_started/configure_pipeline.md#fuel-and-rates)

---

## Step 11: Create buy deal

Create the buy deal after all required master data and contractual relationships have been configured. This transaction represents the purchase of natural gas from the supplier using index-based pricing.

Screen name: **Deal Management** > **Physical Natural Gas (NG) Deal**

| Field          | Value     |
| -------------- | --------- |
| Buy/Sell       | `Buy`     |
| Start Date     | `3/01/2025` |
| End Date       | `3/31/2025` |
| Counterparty   | `Party A`   |
| Initial Volume | `10,000`  |
| Volume Period  | `Monthly` |
| Pricing Period | `Monthly` |
| Supply Region |  `DC Supply Region` |
| Pipeline      |  `XYZ` |
| Location      | `XYZ from KOT`  |

![deal_capture](../wholesale/images/index_pricing_deal_capture.png)

### Physical pricing

| Field                 | Value                     |
| --------------------- | ------------------------- |
| Volume Source         | `Defined Period Quantity` |
| Defined Tier Quantity | `10,000`                  |
| Price Type            | `Index`                   |
| Index Price           | `NYMEX`                   |

![physical_deal_capture](../wholesale/images/index_pricing_physical_deal_capture.png)

![buy_physical_deal](../wholesale/images/buy_physical_deal_capture.png)

For additional information, see: [Deal management](../../deal_management/types_of_deal/physical_ng_option_deal.md)

---

## Step 12: Create sell deal

Create the sell deal after the purchase transaction has been established. This transaction represents the sale of natural gas to the downstream counterparty using index-based pricing.

Screen name: **Deal Management**

| Field          | Value     |
| -------------- | --------- |
| Buy/Sell       | `Sell`    |
| Start Date     | `3/1/2025` |
| End Date       | `3/31/2025`|
| Counterparty   | `Party B`   |
| Initial Volume | `10,000`  |
| Volume Period  | `Daily` |
| Pricing Period | `Monthly` |
| Supply Region | `DC Supply Region` |
| Pipeline      |  `XYZ` |
| Location      | `XYZ from TGT`  |

![sell deal](../wholesale/images/index_pricing_sell_deal_capture.png)

### Physical pricing

| Field                 | Value                     |
| --------------------- | ------------------------- |
| Volume Source         | `Defined Period Quantity` |
| Defined Tier Quantity | `10,000`                  |
| Price Type            | `Index`                   |
| Index Price           | `NYMEX`                   |

<!-- ![sell_physical_deal](./sell_physical_deal_capture.png) 

 check this file location -->

Click `Accept`

For additional information, see: [Deal management](../../deal_management/types_of_deal/physical_ng_option_deal.md)

---

## Step 13: Configure transport contract

Configure the transport contract before creating nominations. The transport contract defines the transportation rights, rate schedule, and capacity available for moving gas through the pipeline.

Screen name: **Pipeline K**

| Field                  | Value        |
| ---------------------- | ------------ |
| Pipeline               | `Pipeline I` |
| Contract Type          | `Transport`  |
| Name                   | `TC1`        |
| Firm/IT                | `Firm`       |
| Pipeline Rate Schedule | `Rate Schedule 1`   |
| Default MDQ            | `10,000`     |
| Nom Side               | `Receipt`  |
| Start Date  |  `3/1/2025`         |
| End Dates   |  `3/31/2025 `     |

| Field                            | Value                    |
| -------------------------------- | ------------------------ |
| Pipeline                         | `XYZ`                      |
| Contract Type                    | `Transport`                |
| Firm/IT                          | `Firm`                     |
| Nom Path Model                   | `Pathed`                   |
| Name                             | `Transport Contract 1` |
| Transportation Contract Type     | `Firm`                     |
| Pipeline Rate Schedule           | `Transport Rate 1`     |
| Master Counterparty Contract     | `Contract A`               |
| Default MDQ                      | `10000`                     |
| Nom Side                         | `Receipt`                  |
| Primary City Gate Delivery Point | `XYZ from KOT`             |
| Start Date                       | `3/1/2025`                |
| End Date                         | `3/31/2025`               |

![transport contract](../wholesale/images/index_pricing_transport_contract.png)

For additional information, see: [Pipeline contract](../../counterparty_contract/configure_counterparty_contract.md)

---

## Step 14: Create nomination

Create nominations after the transport contract has been configured. Nominations schedule the movement of gas through the pipeline and establish the quantities used for transportation settlement and position reporting.

Screen name: **Pipeline Scheduling**

| Field              | Value        |
| ------------------ | ------------ |
| Pipeline           | `XYZ` |
| Scheduling Date    | `03/01/2025` |
| Start Date         | `03/01/2025` |
| End Date           | `03/31/2025` |
| Transport Contract | `TC1`        |
| Pricing Model      | `Pathed`     |
| Nomination Type    | `Cur Bus`    |

For additional information, see: [Pipeline scheduling](../../etrm/configure_pipeline_scheduling.md)

Nomination Volume:

```text
10,000 Dth
```

---

## Step 15: Generate wholesale settlements

Generate wholesale settlements after deal activity and scheduling have been completed. This process calculates purchase and sale obligations and creates settlement records for invoicing and accounting purposes.

Screen name: **Wholesale Settlements**

| Field         | Value                    |
| ------------- | ------------------------ |
| Activity Type | `Physical Deal Activity` |
| Flow Month    | `March 2025`             |
| Pipeline      | `XYZ`             |

For additional information, see: [Wholesale settlements](../../etrm/settlements/wholesale_settlement.md)

Generate:

* Purchase Settlement
* Sale Settlement
* Daily Settlement Records

---

## Step 16: Generate pipeline settlements

Generate pipeline settlements after transportation activity has been processed. This step calculates transportation charges, fuel retention, and pipeline-related settlement obligations.

Screen name: **Wholesale Settlements**

| Field         | Value               |
| ------------- | ------------------- |
| Activity Type | `Pipeline Activity` |
| Flow Month    | `March 2025`        |
| Pipeline      | `XYZ`        |

Generate:

* Pipeline Charges
* Transportation Charges
* Pipeline Settlement Invoice

---

## Step 17: Review Mark to Market

Review Mark to Market results after settlements have been generated. This analysis provides visibility into current market exposure, unrealized gains and losses, and overall portfolio risk.

Screen name: **Mark to Market**

| Field              | Value        |
| ------------------ | ------------ |
| Reporting Date     | `03/15/2025` |
| Physical Wholesale | Enabled      |
| Pipeline           | `XYZ` |

For additional information, see: [Mark to Market](../../etrm/configure_mark_to_market.md)

---

## Step 18: Review transportation capacity planning

Review transportation capacity planning after nominations have been created. This analysis helps validate available capacity, future commitments, and transportation utilization.

Screen name: **Transportation Capacity Planning**

| Field            | Value        |
| ---------------- | ------------ |
| Pipeline         | `XYZ` |
| Definition Month | `March 2025` |
| Projection Date  | `03/01/2025` |

<!-- For additional information, see: [Pipeline scheduling](../etrm/configure_pipeline_scheduling.md) -->


---

## Step 19: Review physical position projection

Review physical position projections after nominations and settlements have been processed. This report provides visibility into expected physical supply and delivery obligations across the pipeline network.

Screen name: **Pipeline Position Projection**

| Field          | Value        |
| -------------- | ------------ |
| Pipeline       | `XYZ` |
| Location       | `XYZ from KOT` |
| Delivery Month | `March`      |
| Volume Type    | `Nominated`  |

For additional information, see: [Pipeline scheduling](../../etrm/configure_pipeline_scheduling.md)


---

# Summary

This scenario demonstrated how to purchase natural gas using index pricing, transport it through a pipeline with transportation charges, and sell the delivered quantity to another counterparty.

By completing this scenario, users can understand the complete lifecycle of an index-priced wholesale natural gas transaction within the nGenue application, including trading, transportation, settlements, and risk management processes.

---
