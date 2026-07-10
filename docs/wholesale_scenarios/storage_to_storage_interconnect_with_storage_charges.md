# Wholesale scenario: Storage to storage via interconnect with storage charges

This scenario demonstrates how gas is transferred from one storage location to another storage location through an interconnect between two pipelines. During the transfer, pipeline charges and storage charges are applied based on the configured charge definitions, rate schedules, transport contracts, and storage contracts.

The scenario covers the complete transaction lifecycle, including internal book structure configuration, counterparty setup, counterparty contract creation, supply region setup, pipeline configuration, zone and location setup, interconnect configuration, charge definition setup, rate schedule setup, fuel and rate configuration, storage type setup, transport contract setup, storage contract setup, nomination processing, pipeline activity settlement, mark to market analysis, transportation capacity planning, and physical position projection.

By completing this scenario, users can understand how storage-to-storage gas movement through an interconnect is configured, nominated, settled, and reviewed within the **nGenue** application.

---

## Business process flow

```puml
@startuml

|Configuration|

start

:Configure Internal Book Structure;

:Configure Supply Regions;

:Configure Pipeline Alpha;

:Configure Pipeline Beta;

:Configure Pipeline Zones;

:Configure Pipeline Locations;

:Configure Interconnect;

:Configure Counterparties;

:Configure Counterparty Contracts;

:Configure Charge Definitions;

:Configure Rate Schedules;

:Configure Fuel & Rates;

:Configure Storage Types;

|Contracts|

:Create Alpha Transport Contract;

:Create Beta Transport Contract;

:Create Alpha Storage Contract;

:Create Beta Storage Contract;

|Scheduling|

:Create Alpha Nomination;
note right
Withdraw 100
from storage
end note

:Move Gas to Interconnect;

:Create Beta Nomination;
note right
Receive 100
from interconnect
end note

:Inject Gas into Storage;

|Settlements|

:Generate Pipeline Alpha Activity Settlement;

:Generate Pipeline Beta Activity Settlement;

|Risk Management|

:Review Mark to Market;

:Review Transportation Capacity Planning;

:Review Physical Position Projection;

stop

@enduml
```

---

## Scenario configuration

### Step 1: Configure internal book structure

Configure the internal book structure before creating counterparties, contracts, nominations, and settlements. The legal entity, business unit, portfolio, and strategy are required when creating buyer or seller counterparties and are later referenced throughout transaction processing, reporting, settlement, and risk management activities in this scenario.

Screen name: **Internal Book Structure**

| Field         | Value                |
| ------------- | -------------------- |
| Legal Entity  | `TW-Legal Entity`  |
| Business Unit | `TW-Business Unit` |
| Portfolio     | `TW-Portfolio`     |
| Strategy      | `TW-Strategy`      |

For additional information, see: [Internal book structure](../getting_started/configure_book_structure.md)

---

### Step 2: Configure supply regions

Configure the supply region before creating the pipeline. The supply region is required during pipeline configuration and is later associated with pipeline locations and physical transactions created in this scenario.

Screen name: **Supply Region**

#### Alpha supply region

| Field              | Value                  |
| ------------------ | ---------------------- |
| Code               | `Alpha-AR`           |
| Supply Region Name | `Region Alpha`              |
| Business Unit      | `Snyder Brothers Inc.` |

![alpha_supply_region](../wholesale_scenarios/images/storage_to_storage_alpha_supply_region.png)

#### Beta supply region

| Field              | Value                  |
| ------------------ | ---------------------- |
| Code               | `Beta-BR`                 |
| Supply Region Name | `Region Beta`     |
| Business Unit      | `Snyder Brothers Inc.` |

![beta_supply_region](../wholesale_scenarios/images/storage_to_storage_beta_supply_region.png)

For additional information, see: [Supply region](../getting_started/configure_supply_region.md)

---

### Step 3: Configure pipelines

Configure both pipelines before creating zones, locations, interconnects, contracts, and nominations. The pipeline serves as the primary transaction path and is required when creating zones, locations, charge definitions, rate schedules, transport contracts, storage contracts, nominations, settlements, and reporting records.

#### Pipeline Alpha

Screen name: **Pipeline**

| Field             | Value              |
| ----------------- | ------------------ |
| Pipeline          | `Pipeline Alpha` |
| Code              | `PAL`            |
| Supply Region     | `Region Alpha`          |
| Nom Path Model    | `Pathed`           |
| Start Date        | `01/01/2025`       |
| End Date          | `01/31/2099`       |
| Active            | Enabled            |
| Is Enable Zones   | Enabled            |
| UOM               | `MMBTU`            |
| Currency          | `USD`              |
| Peak Start Month  | `OCT`              |
| Peak End Month    | `APR`              |
| Commodity         | `Natural Gas`      |
| Rounding Decimals (Optional) | `2`                |

![alpha_pipeline](../wholesale_scenarios/images/storage_to_storage_alpha_pipeline_generalinfo.png)

![alpha_pipeline_details](../wholesale_scenarios/images/storage_to_storage_alpha_pipeline_details.png)

#### Pipeline Beta

Screen name: **Pipeline**

| Field             | Value                  |
| ----------------- | ---------------------- |
| Pipeline          | `Pipeline Beta` |
| Code              | `PBA`                  |
| Supply Region     | `Region Beta`     |
| Nom Path Model    | `Pathed`               |
| Start Date        | `01/01/2025`           |
| End Date          | `01/31/2099`           |
| Active            | Enabled                |
| Is Enable Zones   | Enabled                |
| UOM               | `CG Dth`               |
| Currency          | `USD`                  |
| Peak Start Month  | `OCT`                  |
| Peak End Month    | `APR`                  |
| Commodity         | `Natural Gas`          |
| Rounding Decimals | `2`                    |

![beta_pipeline_generalinfo](../wholesale_scenarios/images/storage_to_storage_beta_pipeline_generalinfo.png)

![beta_pipeline_details](../wholesale_scenarios/images/storage_to_storage_beta_pipeline_details.png)

!!! note "Note"
    The peak rate is applied when the nomination period falls within the configured peak months. Otherwise, the off-peak rate is applied.

For additional information, see: [Configure pipelines](../getting_started/configure_pipeline.md#step-2-create-a-pipeline-record)

---

### Step 4: Configure pipeline zones

Configure pipeline zones before creating pipeline locations. Each pipeline location must belong to a pipeline zone, and the zone is later used when defining transportation paths and nomination routes.

Screen name: **Pipeline Zone**

#### Pipeline Alpha zone

| Field    | Value                 |
| -------- | --------------------- |
| Pipeline | `Pipeline Alpha`    |
| Name     | `Zone Alpha` |
| Code     | `ZAP`                  |

![pipeline_alpha_zone](../wholesale_scenarios/images/storage_to_storage_pipeline_alpha_zone.png)

#### Pipeline Beta zone

| Field    | Value                  |
| -------- | ---------------------- |
| Pipeline | `Pipeline Beta` |
| Name     | `Zone Beta`            |
| Code     | `ZBA`                  |

![pipeline_beta_zone](../wholesale_scenarios/images/storage_to_storage_pipeline_beta_zone.png)

For additional information, see: [Pipeline zone](../getting_started/configure_pipeline.md#step-3-create-a-pipeline-zone)

---

### Step 5: Configure pipeline locations

Configure pipeline locations before creating interconnects, transport contracts, storage contracts, and nominations. These locations represent the receipt, delivery, storage, and interconnect points used during gas movement.

#### Pipeline Alpha location

Screen name: **Pipeline Location**

| Field                  | Value                 |
| ---------------------- | --------------------- |
| Pipeline               | `Pipeline Alpha`    |
| Nick Name              | `Location Alpha`  |
| Abbreviation           | `LOC-LA`           |
| Meter ID               | `1`                   |
| Pipeline Zone          | `Zone Alpha` |
| Pipeline Location Type | `City Gate`           |
| State                  | `AL`                  |
| Start Date             | `01/01/2025`          |
| End Date               | `01/31/2099`          |
| Supply Region          | `Region Alpha`             |
| Active                 | Enabled               |
| Allow Delivery         | Enabled               |
| Allow Receipt          | Enabled               |
| Traded                 | Enabled               |

![location_alpha](../wholesale_scenarios/images/storage_to_storage_location_alpha.png)

#### Pipeline Beta location

Screen name: **Pipeline Location**

| Field                  | Value                  |
| ---------------------- | ---------------------- |
| Pipeline               | `Pipeline Beta` |
| Nick Name              | `Location Beta`       |
| Abbreviation           | `LOC-LB`                   |
| Meter ID               | `2`                    |
| Pipeline Zone          | `Zone Beta`              |
| Pipeline Location Type | `Interconnect`         |
| State                  | `AL`                   |
| Start Date             | `01/01/2025`           |
| End Date               | `01/31/2099`           |
| Supply Region          | `Region Beta`     |
| Active                 | Enabled                |
| Allow Delivery         | Enabled                |
| Allow Receipt          | Enabled                |
| Traded                 | Enabled                |

![location_beta](../wholesale_scenarios/images/storage_to_storage_location_beta.png)

!!! note "Note"
    The **Primary City Gate Delivery Point** field is available during transport contract creation only when the pipeline location type is configured as **City Gate** or **Pool**.

For additional information, see: [Pipeline location](../getting_started/configure_pipeline.md#step-4-create-a-pipeline-location)

---

### Step 6: Configure interconnect

Configure the interconnect before creating nominations between the two pipelines. The interconnect links locations from different pipelines and enables gas nominated on one pipeline to become available on the connected pipeline.

Screen name: **PZL > Interconnects**

| Field               | Value                  |
| ------------------- | ---------------------- |
| Name                | `Interconnect 1`       |
| Location 1 Pipeline | `Pipeline Alpha`       |
| Location 1          | `Location Alpha`       |
| Location 2 Pipeline | `Pipeline Beta`        |
| Location 2          | `Location Beta`        |
| Required checkboxes | Enabled                |

![interconnects](../wholesale_scenarios/images/storage_to_storage_interconnects.png)

![interconnects_details](../wholesale_scenarios/images/storage_to_storage_interconnects_details.png)

For additional information, see: [Interconnects ](../getting_started/configure_pipeline.md#step-5-interconnects)

---

### Step 7: Configure counterparties

Configure counterparties before creating counterparty contracts and pipeline contracts. Counterparties represent the external entities that enter into transportation and storage agreements with the pipelines used in this scenario.

#### Pipeline Alpha counterparty

Screen name: **Counterparty**

| Field             | Value                |
| ----------------- | -------------------- |
| Counterparty Type | `Producer, Pipeline` |
| Counterparty Name | `Counterparty Alpha` |
| Pipeline          | `Pipeline Alpha`     |
| Abbreviation      | `Counterparty Alpha` |
| Status            | `Approved`           |

![counterparty_alpha](../wholesale_scenarios/images/storage_to_storage_counterparty_alpha.png)

#### Pipeline Beta counterparty

Screen name: **Counterparty**

| Field             | Value                  |
| ----------------- | ---------------------- |
| Counterparty Type | `Producer, Pipeline`   |
| Counterparty Name | `Counterparty Beta`    |
| Pipeline          | `Pipeline Beta`        |
| Abbreviation      | `Counterparty Beta`    |
| Status            | `Approved`             |

![counterparty_beta](../wholesale_scenarios/images/storage_to_storage_counterparty_beta.png)

For additional information, see: [Configure counterparty](../getting_started/counterparty/create_counterparty.md)

---

### Step 8: Configure counterparty contracts

Configure counterparty contracts before creating transport contracts. The counterparty contract acts as the master agreement and is required when assigning the Master Counterparty Contract field during transport contract creation.

#### Pipeline Alpha counterparty contract

Screen name: **Counterparty K**

| Field         | Value                  |
| ------------- | ---------------------- |
| Contract Name | `Counterparty Alpha Contract 1` |
| Counterparty  | `Counterparty Alpha`            |
| Start Date    | `01/01/2025`           |
| End Date      | `01/31/2099`           |

![alpha_counterparty contract](../wholesale_scenarios/images/storage_to_storage_alpha_counterparty_contract.png)

#### Pipeline Beta counterparty contract

Screen name: **Counterparty K**

| Field         | Value                   |
| ------------- | ----------------------- |
| Contract Name | `Counterparty Beta Contract 1` |
| Counterparty  | `Counterparty Beta`            |
| Start Date    | `01/01/2025`            |
| End Date      | `01/31/2099`            |

![beta_counterparty contract](../wholesale_scenarios/images/storage_to_storage_beta_counterparty_contract.png)

For additional information, see: [Configure counterparty contract](../counterparty_contract/configure_counterparty_contract.md)

---

### Step 9: Configure charge definitions

Configure charge definitions before creating rate schedules. Charge definitions determine how transportation and storage charges are calculated and are assigned to rate schedules that are later referenced by transport and storage contracts.

#### Pipeline Alpha charge definition

Screen name: **PZL > Charge Definition**

| Field                        | Value                    |
| ---------------------------- | ------------------------ |
| Charge Name                  | `Transport Charge Def 1` |
| Code                         | `TCD1`                   |
| Pipeline                     | `Pipeline Alpha`         |
| Start Date                   | `01/01/2025`             |
| End Date                     | `01/31/2099`             |
| Calculate Rate X             | `Withdraw Volumes`       |
| Settlement Item Type         | `Pipeline Charges`       |
| Common Transport Charge      | Enabled                  |

![alpha_pipeline_charge_definition](../wholesale_scenarios/images/storage_to_storage_alpha_pipeline_charge_definition.png)

#### Pipeline Beta charge definition

Screen name: **PZL > Charge Definition**

| Field                        | Value                             |
| ---------------------------- | --------------------------------- |
| Charge Name                  | `Beta Charge Definition 1` |
| Code                         | `  `                           |
| Pipeline                     | `Pipeline Beta`            |
| Start Date                   | `01/01/2025`                      |
| End Date                     | `01/31/2099`                      |
| Calculate Rate X             | `Injection Volumes`                 |
| Settlement Item Type         | `Pipeline Charges`                |
| Common Transport Charge | Enabled                           |
| Common Storage Charge        | Enabled                           |

![beta_pipeline_charge_definition](../wholesale_scenarios/images/storage_to_storage_beta_pipeline_charge_definition.png)

For additional information, see: [Configure charge definition](../getting_started/configure_rates_tariffs.md#step-2-define-the-charge-definitions)

---

### Step 10: Configure rate schedules

Configure rate schedules before creating transport and storage contracts. Rate schedules group one or more charge definitions and are required when assigning transportation and storage pricing to contracts.

#### Pipeline Alpha transport rate schedule

Screen name: **PZL > Rate Schedule**

| Field         | Value                      |
| ------------- | -------------------------- |
| Name          | `Alpha Transport Rate 1` |
| Code          | `ATR`                     |
| Firm/IT       | `Firm`                     |
| Start Date    | `01/01/2025`               |
| End Date      | `01/31/2099`               |
| Schedule Type | `Pipeline`                 |

Assign `Transport Charge Def 1` to this rate schedule.

![alpha_transport_rate_schedule](../wholesale_scenarios/images/storage_to_storage_alpha_transport_rate_schedule.png)

#### Pipeline Beta transport rate schedule

| Field         | Value                |
| ------------- | -------------------- |
| Name          | `Beta Transport Rate 1` |
| Code          | `BTR`               |
| Firm/IT       | `Firm`               |
| Start Date    | `01/01/2025`         |
| End Date      | `01/31/2099`         |
| Schedule Type | `Pipeline`           |

Assign `Beta Charge Definition 1` to this rate schedule.

![beta_transport_rate_schedule](../wholesale_scenarios/images/storage_to_storage_beta_transport_rate_schedule.png)

#### Pipeline Alpha storage rate schedule

Screen name: **PZL > Rate Schedule**

| Field         | Value                |
| ------------- | -------------------- |
| Name          | `Alpha Str Rate 1` |
| Code          | `ASR1`               |
| Firm/IT       | `Firm`               |
| Start Date    | `01/01/2025`         |
| End Date      | `01/31/2099`         |
| Schedule Type | `Storage`            |

![alpha_storage_rate_schedule](../wholesale_scenarios/images/storage_to_storage_alpha_storage_rate_schedule.png)

#### Pipeline Beta storage rate schedule

| Field         | Value                    |
| ------------- | ------------------------ |
| Name          | `Beta Str Rate 1` |
| Code          | `BSR1`                  |
| Firm/IT       | `Firm`                   |
| Start Date    | `01/01/2025`             |
| End Date      | `01/31/2099`             |
| Schedule Type | `Storage`                |

![beta_storage_rate_schedule](../wholesale_scenarios/images/storage_to_storage_beta_storage_rate_schedule.png)

For additional information, see: [Configure rate schedules](../getting_started/configure_rates_tariffs.md#step-3-setup-rate-schedules)

---

### Step 11: Configure fuel and rates

Configure fuel and rates after creating charge definitions and rate schedules. The fuel and rate records are required to assign transportation and storage rates to the charge definitions configured for each pipeline. During nomination and settlement processing, the system references these rates to calculate pipeline charges, storage charges, and fuel loss amounts based on the applicable rate schedule and charge definition.

#### Pipeline Alpha fuel and rates

Screen name: **PZL > Fuel & Rates**

| Field          | Value                      |
| -------------- | -------------------------- |
| Rate Path Type | `Global`                   |
| Rate Type      | `Standard`                 |
| Start Date     | `01/01/2025`               |
| End Date       | `01/31/2099`               |
| Peak Rate      | `10`                       |
| Off-Peak Rate  | `5`                        |
| Rate Schedule  | `Alpha Transport Rate 1` |
| Charge Type    | `Transport Charge Def 1`   |

![fuel_rates](../wholesale_scenarios/images/storage_to_storage_fuel_rates.png)

![alpha_fuel_rates](../wholesale_scenarios/images/storage_to_storage_alpha_fuel_rates.png)

#### Pipeline Beta fuel and rates

Screen name: **PZL > Fuel & Rates**

| Field          | Value                             |
| -------------- | --------------------------------- |
| Rate Path Type | `Global`                          |
| Rate Type      | `Standard`                        |
| Start Date     | `01/01/2025`                      |
| End Date       | `01/31/2099`                      |
| Peak Rate      | `8`                               |
| Off-Peak Rate  | `3`                               |
| Rate Schedule  | `Beta Transport Rate 1`           |
| Charge Type    | `Beta Charge Definition 1`        |

![beta_fuel_rates](../wholesale_scenarios/images/storage_to_storage_beta_fuel_rates.png)

!!! note "Note"
    The peak rate and off-peak rate behave differently based on the options selected in the charge definition. For example, if **Rate Is a Fuel Loss** and **Rate Is a Percentage** are enabled, the system applies the rate as a percentage of nominated volume to calculate fuel loss instead of calculating a charge amount.

For additional information, see: [Configure fuel and rates](../getting_started/configure_rates_tariffs.md#step-4-setup-fuels-and-rates)

---

### Step 12: Configure storage types

Configure storage types before creating storage contracts. The storage type is required during storage contract creation and determines the storage contract classification, firm or interruptible designation, and the calculation methods used to determine maximum withdrawal and injection quantities. The storage contract created later in this scenario references the configured storage type.

#### Pipeline Alpha storage type

Screen name: **PZL > Master Data > Storage Types**

| Field               | Value          |
| ------------------- | -------------- |
| Storage Type Name   | `Alpha ST`     |
| Abbreviation        | `AST`          |
| Parent Storage Type | `Firm Storage` |
| Max Wtd Calc Method | `Withd Max`    |
| Max Inj Calc Method | `Inj Max`      |
| Firm or Int         | `Firm`         |

![alpha_storage type](../wholesale_scenarios/images/storage_to_storage_alpha_storage_type.png)

#### Pipeline Beta storage type

Screen name: **PZL > Master Data > Storage Types**

| Field               | Value            |
| ------------------- | ---------------- |
| Storage Type Name   | `Beta ST`        |
| Abbreviation        | `BST`            |
| Parent Storage Type | `Firm Storage`   |
| Max Wtd Calc Method | `Withd Max`      |
| Max Inj Calc Method | `Inj Max`        |
| Firm or Int         | `Firm`           |

![beta_storage_type](../wholesale_scenarios/images/storage_to_storage_beta_storage_type.png)

For additional information, see: [Configure storage type](../getting_started/configure_pipeline_storage_type.md)

---

## Transaction execution

### Step 13: Configure transport contracts

Configure transport contracts before creating nominations. The transport contract is required during nomination creation and defines the pipeline, transportation rights, rate schedule, delivery point, and counterparty agreement used to move gas through each pipeline. Since gas is transferred through an interconnect between two pipelines in this scenario, a transport contract is required on both the Pipeline Alpha and Pipeline Beta.

#### Pipeline Alpha transport contract

Screen name: **Pipeline K**

| Field                            | Value                          |
| -------------------------------- | ------------------------------ |
| Pipeline                         | `Pipeline Alpha`             |
| Contract Type                    | `Transport`                    |
| Firm/IT                          | `Firm`                         |
| Nom Path Model                   | `Pathed`                       |
| Name                             | `Alpha Transport Contract` |
| Transportation Contract Type     | `Firm Transport`               |
| Contract ID                      | `1`                           |
| Pipeline Rate Schedule           | `Alpha Transport Rate 1`     |
| Primary City Gate Delivery Point | `Location Alpha`           |
| Master Counterparty Contract     | `Counterparty Alpha Contract 1`         |
| Default MDQ                      | `10000`                        |
| Nom Side                         | `Receipt`                      |
| Start Date                       | `01/01/2025`                   |
| End Date                         | `01/31/2099`                   |

![alpha_transport_contract](../wholesale_scenarios/images/storage_to_storage_alpha_transport_contract.png)

#### Pipeline Beta transport contract

Screen name: **Pipeline K**

| Field                            | Value                              |
| -------------------------------- | ---------------------------------- |
| Pipeline                         | `Pipeline Beta`                    |
| Contract Type                    | `Transport`                        |
| Firm/IT                          | `Firm`                             |
| Nom Path Model                   | `Pathed`                           |
| Name                             | `Beta Transport Contract`          |
| Transportation Contract Type     | `Firm Transport`                   |
| Contract ID                      | `111`                              |
| Pipeline Rate Schedule           | `Beta Transport Rate 1`            |
| Primary City Gate Delivery Point | `Location Beta 2`                    |
| Master Counterparty Contract     | `Counterparty Beta Contract 1`     |
| Default MDQ                      | `10000`                            |
| Nom Side                         | `Receipt`                          |
| Start Date                       | `01/01/2025`                       |
| End Date                         | `01/31/2099`                       |

![beta_transport_contract](../wholesale_scenarios/images/storage_to_storage_beta_transport_contract.png)

For additional information, see: [Configure transport contract](../getting_started/configure_transport_contract.md)

---

### Step 14: Configure storage contracts

Configure storage contracts before creating nominations. The storage contract is required to associate a storage location, storage type, and storage rate schedule with the pipeline. The planned storage events configured in the contract provide the withdrawal and injection activity that is referenced when gas is withdrawn from the Alpha storage location and injected into the Beta storage location during nomination processing.

#### Pipeline Alpha storage contract

Screen name: **Pipeline K**

| Field                  | Value                  |
| ---------------------- | ---------------------- |
| Pipeline               | `Pipeline Alpha`     |
| Contract Type          | `Storage`              |
| Storage Type           | `Alpha ST 1`         |
| Status                 | `Active`               |
| Storage Contract Name  | `Alpha Str Contract` |
| Pipeline Location      | `Location Alpha`   |
| Pipeline Rate Schedule | `Alpha Str Rate 1`   |
| Start Date             | `01/01/2025`           |
| End Date               | `01/31/2099`           |

##### Planned storage event

| Field      | Value                      |
| ---------- | -------------------------- |
| Date Range | `01/01/2025 to 01/31/2099` |
| Event Type | `Withdrawal`               |
| Withdrawal | `100`                      |

Select `Accept`.

#### Pipeline Beta storage contract

Screen name: **Pipeline K**

| Field                  | Value                      |
| ---------------------- | -------------------------- |
| Pipeline               | `Pipeline Beta`     |
| Contract Type          | `Storage`                  |
| Storage Type           | `Beta ST`           |
| Status                 | `Active`                   |
| Storage Contract Name  | `Beta Str Contract` |
| Pipeline Location      | `Location Beta`           |
| Pipeline Rate Schedule | `Beta Str Rate 1`   |
| Start Date             | `01/01/2025`               |
| End Date               | `01/31/2099`               |

##### Planned storage event

| Field      | Value                      |
| ---------- | -------------------------- |
| Date Range | `01/01/2025 to 01/31/2099` |
| Event Type | `Injection`                |
| Injection  | `100`                      |

Select `Accept`.

For additional information, see: [Configure storage contract](../getting_started/configure_pipeline_storage_type.md)

---

### Step 15: Create Pipeline Alpha nomination

Create the first nomination after the transport and storage contracts are configured. The nomination uses the Alpha transport contract and storage contract to withdraw gas from the Alpha storage location and move the nominated volume to the interconnect. This nomination creates the interconnect balance required for the receiving pipeline nomination.

Screen name: **Pipeline Scheduling**

| Field              | Value                          |
| ------------------ | ------------------------------ |
| Pipeline           | `Pipeline Alpha`             |
| Scheduling Date    | `01/01/2025`                   |
| Start Date         | `01/01/2025`                   |
| End Date           | `01/31/2025`                   |
| Transport Contract | `Alpha Transport Contract 1` |
| Pricing Model      | `Pathed`                       |
| Nomination Type    | `Cur Bus`                      |

1. Select `Load Records`. 

2. Enter the receipt volume.

    | Field          | Value |
    | -------------- | ----- |
    | Receipt Volume | `100` |

3. Select `Create Nom`.

4. After nomination creation:

    * The gas is withdrawn from the Alpha storage location.
    * The nominated volume is delivered to the interconnect.
    * The interconnect delivery volume becomes available for the Pipeline Beta nomination.

For additional information, see: [Pipeline Scheduling](../etrm/configure_pipeline_scheduling.md)

---

### Step 16: Create Pipeline Beta nomination

Create the second nomination after the Alpha nomination has created interconnect balance. This nomination uses the Beta transport contract to receive gas from the interconnect and uses the Beta storage contract to inject the gas into storage. The interconnect balance created by the Alpha nomination is required before this nomination can be completed.

Screen name: **Pipeline Scheduling**

| Field              | Value                              |
| ------------------ | ---------------------------------- |
| Pipeline           | `Pipeline Beta`             |
| Scheduling Date    | `01/01/2025`                       |
| Start Date         | `01/01/2025`                       |
| End Date           | `01/31/2025`                       |
| Transport Contract | `Beta Transport Contract 1` |
| Pricing Model      | `Pathed`                           |
| Nomination Type    | `Cur Bus`                          |

1. Select `Load Records`.

    The previously nominated interconnect volume appears on the receipt side in the **IC Bal** column.

    Complete the nomination by selecting:

    * Receipt side interconnect location
    * Delivery pool
    * Storage location on the delivery side

2. Select `Create Nom`.

    After nomination creation:

    * The interconnect receipt volume is moved through Pipeline Beta.
    * The nominated volume is injected into Beta storage.
    * Pipeline and storage charges become available for settlement processing.

    !!! note "Note"
        Ensure that the **Scheduling Date** falls within the nomination date range and the applicable contract date range.

For additional information, see: [Pipeline Scheduling](../etrm/configure_pipeline_scheduling.md#step-3-manage-nominations)

---

## Settlement processing

### Step 17: Generate Pipeline Alpha activity settlement

Generate Pipeline Alpha activity settlement after nomination processing is complete. Settlement processing is performed after nominations because the settlement records use the nominated transportation and storage activity to calculate applicable charges and generate invoice records for the Pipeline Alpha.

Screen name: **Wholesale Settlements**

| Field           | Value               |
| --------------- | ------------------- |
| Settlement Type | `Pipeline Activity` |
| Flow Month      | `January 2025`      |
| Pipeline        | `Pipeline Alpha`  |
| Counterparty    | Optional            |
| Deal ID         | Optional            |

Select `Load Settlement Records`.

After records are loaded, initialize the applicable settlement records and print the settlement invoice.

For additional information, see: [Wholesale_settlement](../etrm/settlements/wholesale_settlement.md#step-1-access-the-wholesale-settlements-screen)

---

### Step 18: Generate Pipeline Beta activity settlement

Generate Pipeline Beta activity settlement after the interconnect receipt and storage injection nomination is complete. The settlement process uses the transportation and storage activity created by the Beta nomination to calculate charges and generate invoice records for the Pipeline Beta.

Screen name: **Wholesale Settlements**

| Field           | Value                  |
| --------------- | ---------------------- |
| Settlement Type | `Pipeline Activity`    |
| Flow Month      | `January 2025`         |
| Pipeline        | `Pipeline Beta` |
| Counterparty    | Optional               |
| Deal ID         | Optional               |

Select `Load Settlement Records`.

After records are loaded, initialize the applicable settlement records and print the settlement invoice.

For additional information, see: [Wholesale_settlement](../etrm/settlements/wholesale_settlement.md#step-1-access-the-wholesale-settlements-screen)

---

## Risk management

### Step 19: Review mark to market

Review mark to market after nominations and settlements are created. The report uses the nominated physical volumes and associated pricing information to evaluate the financial impact and exposure of the transactions created in this scenario.

Screen name: **Mark to Market**

| Field              | Value                      |
| ------------------ | -------------------------- |
| Reporting Date     | Enter reporting date       |
| Physical-Wholesale | Selected                   |
| Pipeline           | Select applicable pipeline |
| Deal Number        | Optional                   |

Select `Execute Mark To Market Report`.

For additional information, see: [Mark to market](../etrm/configure_market_to_market.md)

---

### Step 20: Review transportation capacity planning

Review transportation capacity planning after nominations are created. The report uses the nominated transportation activity to evaluate pipeline utilization, allocated volumes, and available transportation capacity for future scheduling periods.

Screen name: **Transportation Capacity Planning**

| Field                 | Value                            |
| --------------------- | -------------------------------- |
| Pipeline              | Select applicable pipeline       |
| Definition Month/Year | Select applicable month and year |
| Projection Date       | Select projection date           |

Select `Load Projection`.

For additional information, see: [Transportation capacity](..//deal_management/transportation_capacity_planning.md)

---

### Step 21: Review physical position projection

Review physical position projection after nominations are created. The report uses the scheduled transportation and storage activity to project physical gas positions and validate the withdrawal and injection activity created in this scenario.

Screen name: **Physical Position Projection**

| Field                | Value    |
| -------------------- | -------- |
| Projected Scheduling | Selected |

Select `Load Position Data`.

For additional information, see: [Physical position projection](../etrm/physical_position_projections.md)

---

## Scenario outcome

After completing this scenario:

* Gas is withdrawn from the Pipeline Alpha storage location.
* Gas is transferred through the interconnect.
* Gas is received on the Pipeline Beta.
* Gas is injected into the Pipeline Beta storage location.
* Pipeline transportation charges are calculated.
* Storage charges are applied based on storage contract and rate schedule configuration.
* Pipeline activity settlements are generated for both pipelines.
* Mark to Market, Transportation Capacity Planning, and Physical Position Projection can be reviewed for validation and risk analysis.

---

## Summary

This scenario demonstrated how to move gas from one storage location to another storage location through an interconnect between two pipelines.

By completing this scenario, users can understand how to configure pipelines, storage locations, interconnects, transport contracts, storage contracts, nominations, settlement processing, and risk management reporting for a storage-to-storage transfer with pipeline and storage charges in the **nGenue** application.
