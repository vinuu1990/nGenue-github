# Pipeline pricing workflow

Pipeline pricing defines how transportation and storage charges are calculated when natural gas moves through a pipeline network. In the nGenue application, pipeline pricing is configured through a structured sequence of configurations that determine:

- how gas moves through the pipeline network.
- how transportation or storage quantities are measured.
- which tariff rate applies to a transaction.
- how contracts influence the applied rate.
- how final settlement charges are calculated.

Pipeline pricing begins with configuring the pipeline infrastructure and ends with settlement calculations based on actual gas movement and contract terms.

---

## Pipeline pricing flow diagram

The following diagram illustrates how the pipeline pricing workflow progresses from pipeline configuration to settlement. Each stage contributes configuration data that the system uses to determine the final transportation charge.

```puml

@startuml
title Pipeline Pricing Decision Flow

skinparam backgroundColor #FAFAFA
skinparam shadowing false
skinparam ArrowColor #4A5A6A
skinparam defaultFontName Segoe UI

skinparam activity {
  BackgroundColor #F4F6F8
  BorderColor #5A6B7A
  FontSize 13
}

skinparam diamond {
  BackgroundColor #E8EEF5
  BorderColor #5A6B7A
}

start

:Configure Pipeline;
:Configure Pipeline Zones;
:Configure Pipeline Functions;

:Define Pipeline Charge Definition;

if (Charge calculation type?) then (Receipt Volume)
    :Apply Receipt Volume Charge;
elseif (Delivery Volume)
    :Apply Delivery Volume Charge;
elseif (Injection Volume)
    :Apply Injection Volume Charge;
elseif (Withdraw Volume)
    :Apply Withdraw Volume Charge;
elseif (MDQ / MDSQ)
    :Apply MDQ Based Charge;
elseif (MDIQ / MDWQ)
    :Apply Injection/Withdraw MDQ Charge;
else (Fuel Volume)
    :Apply Fuel Volume Charge;
endif

:Configure Pipeline Rate Path;

if (Rate path type?) then (Global)
    :Apply Global Rate;
elseif (Zone to Zone)
    :Apply Zone to Zone Rate;
elseif (Point to Point)
    :Apply Point to Point Rate;
elseif (Zone to Delivery Point)
    :Apply Zone to Delivery Point Rate;
elseif (Receipt to Delivery Zone)
    :Apply Receipt → Delivery Zone Rate;
else (Storage Pooling)
    :Apply Storage Pooling Rate;
endif

:Select Rate Type;

if (Rate type?) then (Standard)
    :Apply Standard Rate;
elseif (Discounted)
    :Apply Discounted Rate;
elseif (Negotiated)
    :Apply Negotiated Rate;
else (Override)
    :Apply Override Rate;
endif

:Create Transport / Storage Contract;

:Enter Nomination
(Receipt Location, Delivery Location, Quantity);

if (Matching Rate Path Found?) then (Yes)
    :Calculate Transportation Charges;
else (No)
    :Manual Rate Override Required;
endif

:Settlement Process;

:Generate Invoice;

stop
@enduml
```

---

## Pipeline pricing process steps

The pipeline pricing process follows a sequential workflow. Each configuration step builds on the previous configuration.

| Step | Description |
|-----|-------------|
| 1 | Configure [Pipeline](../getting_started/configure_pipeline.md), [Pipeline Locations](../getting_started/configure_pipeline.md#step-4-create-a-pipeline-location), and [Zones](../getting_started/configure_pipeline.md#step-3-create-a-pipeline-zone) |
| 2 | Configure [Pipeline Charge Definition](../getting_started/configure_rates_tariffs.md#step-2-define-the-charge-definitions) |
| 3 | Configure [Pipeline Rate Paths](../getting_started/configure_rates_tariffs.md#pipeline-charges-rate-data-tab) |
| 4 | Define [Rate Type](../getting_started/configure_rates_tariffs.md#pipeline-charges-rate-data-tab) |
| 5 | Create [Storage Contract](../etrm/pipeline_contracts.md) or [Transport Contract](../getting_started/configure_transport_contract.md) |
| 6 | Enter [Nominations](../etrm/nominations/add_edit_nominations.md) |
| 7 | Perform [Settlement](../etrm/settlements/wholesale_settlement.md) |

Each configuration stage determines how the system calculates pricing during settlement.

For example:

- pipeline configuration determines where gas can flow.
- rate configuration determines how pricing applies to those flows.
- contracts determine which shipper can use the pipeline.
- nominations determine how much gas flows.
- settlement determines how much the shipper must pay.

The system evaluates all of these configurations together during the settlement process.

---

### Step 1: Configure Pipeline, Locations, and Zones

Before defining pricing rules, the physical structure of the pipeline must exist in the system.

This configuration defines the operational pipeline network that gas flows through.

The pipeline structure acts as the foundation of the entire pricing framework. Every rate path, contract, nomination, and settlement transaction references these pipeline components.

!!!note
    If pipeline locations or zones are not configured correctly, the system will not be able to determine the transportation path for gas movement.


---

1. **Pipeline**

    A Pipeline represents the infrastructure used to transport natural gas between locations.

    Pipelines can span thousands of miles and connect production areas, storage facilities, and consumer markets.

    Example:

    | Field | Example Value |
    |------|---------------|
    | Pipeline | Gulf Transmission Pipeline |
    | Operator | Gulf Energy |

    In the system, the pipeline configuration enables the following capabilities:

     - grouping all pipeline locations under a single network
     - defining operational zones
     - associating contracts with the correct pipeline
     - configuring transportation tariffs
<br>

2. **Pipeline Locations**

    Pipeline Locations represent physical points where gas enters or exits the pipeline. Locations serve as the entry and exit points for natural gas movement.

    Locations are typically categorized as:

    | Location Type | Description |
    |---------------|-------------|
    | Receipt Location | A location where gas enters the pipeline system |
    | Delivery Location | A location where gas exits the pipeline system |
    | Storage Location | A location where gas is injected into or withdrawn from storage |

    Example configuration:

    | Location | Type |
    |--------|------|
    | Houston Hub | Receipt Location |
    | Chicago Market | Delivery Location |
    | Louisiana Storage | Storage Location |

    Receipt locations typically represent:

    - production wells
    - processing plants
    - interconnects with other pipelines

    Delivery locations typically represent:

    - local distribution companies
    - industrial customers
    - power generation plants
<br>

3. **Pipeline Zones**

    Pipelines typically divide their networks into zones to simplify tariff pricing.

    Zones group multiple pipeline locations into a geographic or operational region.

    Example:

    | Zone | Description |
    |----|-------------|
    | Zone 1 | Production Area |
    | Zone 2 | Midstream Transportation Region |
    | Zone 3 | Market Delivery Region |

    Gas can move between zones, and different zone combinations may have different transportation rates.

---

### Step 2: Configure pipeline charge definition

Pipeline charge definitions determine how the system calculates pipeline charges. This configuration defines the quantity used as the pricing basis during settlement.

This configuration is performed in the **[Pipeline Charge Definition](../getting_started/configure_rates_tariffs.md#step-2-define-the-charge-definitions)** screen.

For example:

- some pipelines charge based on the amount of gas **received**.
- some charge based on the amount of gas **delivered**.
- storage pipelines may charge based on **injected or withdrawn quantities**.

---

**Calculate Rate X**: This field defines which operational quantity the system uses to calculate the charge.

Available options include:

| Dropdown option | Description |
|------|-------------|
| Receipt Volume | Uses gas received into the pipeline as the pricing basis |
| Delivered Volume | Uses gas delivered from the pipeline |
| Fuel Volume | Uses fuel gas consumed by the pipeline |
| Injected Volume | Used for storage injection charges |
| Withdrawn Volume | Used for storage withdrawal charges |
| Maximum Daily Quantity | Uses contract capacity limits |
| Maximum Daily Storage Quantity | Uses storage capacity limits |
| Date Based Fuel Rate | Uses tariff-defined fuel rates that change by date |

The selected option determines the variable used in the charge calculation formula.

For example: **Charge** = `Pricing Quantity × Pipeline Rate`, where **Pricing Quantity** depends on the selected option.

#### Charge calculation examples

**Example 1: Receipt volume pricing**

If **Receipt Volume** is selected as the pricing variable:

| Parameter | Value |
|-----------|------|
| Receipt Volume | `10,000 MMBtu` |
| Rate | `$0.05/MMBtu` |

**Charge calculation**: `Receipt Volume * Rate` = `10,000 × 0.05 = $500`


**Example 2: Delivered Volume Pricing**

If **Delivered Volume** is used:

| Parameter | Value |
|-----------|------|
| Delivered Volume | `9,800 MMBtu` |
| Rate | `$0.05/MMBtu` |

**Charge calculation**: `Delivered Volume * Rate` = `9,800 × 0.05 = $490`

---

### Step 3: Configure pipeline rate paths

Pipeline rate paths define how gas moves through the pipeline network. Rate paths determine which transportation route the system uses to apply pricing.

This configuration is performed in the **[Pipeline Rate Configuration](../getting_started/configure_rates_tariffs.md#pipeline-charges-rate-data-tab)** screen.

Once a matching rate path is found, the corresponding rate is applied during settlement.

---

#### Different rate path types

The **Rate Path Type** field in the **Pipeline Rate Configuration** screen determines the structure of the pricing path.

| Rate Path Type | Description |
|---------------|-------------|
| Global | Applies the rate across the entire pipeline network |
| Zone to Zone | Applies the rate between specific pipeline zones |
| Receipt Zone to All Zones | Applies the rate from one receipt zone to all other zones |
| All Zones to Delivery Zone | Applies the rate from all zones to one delivery zone |
| Point to Point | Applies the rate between two specific locations |
| Receipt Point to All Points | Applies the rate from a receipt location to all delivery locations |
| All Points to One Delivery Point | Applies the rate from all receipt points to one delivery location |
| Zone to All Points | Applies the rate from a zone to all delivery locations |
| Zone to Delivery Point | Applies the rate from a zone to a specific delivery location |
| Receipt Point to Delivery Zone | Applies the rate from a receipt location to a delivery zone |
| All Storage Pooling Points | Applies to all storage pooling points |
| Single Storage Pooling Point | Applies to a specific storage pooling point |

---

#### Example rate path charge calculation

Example configuration:

| Field | Value |
|------|------|
| Rate Path Type | Point to Point |
| Receipt Location | Houston Hub |
| Delivery Location | Chicago Market |
| Rate | `$0.10/MMBtu` |

Shipment example:

| Parameter | Value |
|-----------|------|
| Transport Volume | `20,000 MMBtu` |

Charge calculation:

| Calculation | Result |
|-------------|-------|
| `20,000 × 0.10` | `$2,000` |

---

### Step 4: Configure rate type

Rate type defines the category of the pipeline rate. The system uses the rate type to determine how the rate interacts with contracts and tariffs.

Available rate types:

| Rate Type | Description |
|----------|-------------|
| Standard | Maximum tariff rate defined by the pipeline |
| Discounted | Rate lower than the standard tariff |
| Negotiated | Contract-specific negotiated rate |
| Override | Temporary rate applied for short periods |

These rate types allow pipelines to support different commercial pricing agreements.

For example:

- Standard rates apply to all shippers by default.
- Discounted rates encourage higher pipeline utilization.
- Negotiated rates support long-term contractual agreements.
- Override rates allow temporary tariff adjustments.

---

#### Rate type scenarios

**Scenario 1: Standard Rate**

| Parameter | Value |
|-----------|------|
| Volume | `10,000 MMBtu` |
| Standard Rate | `$0.10/MMBtu` |

Charge calculation:

| Calculation | Result |
|-------------|-------|
| `10,000 × 0.10` | `$1,000` |



**Scenario 2: Discounted Rate**

| Parameter | Value |
|-----------|------|
| Standard Rate | `$0.10/MMBtu` |
| Discounted Rate | `$0.08/MMBtu` |
| Volume | `10,000 MMBtu` |

Charge calculation:

| Calculation | Result |
|-------------|-------|
| `10,000 × 0.08` | `$800` |


**Scenario 3: Negotiated Rate**

| Parameter | Value |
|-----------|------|
| Contract | XYZ Energy |
| Negotiated Rate | `$0.06/MMBtu` |
| Volume | `10,000 MMBtu` |

Charge calculation:

| Calculation | Result |
|-------------|-------|
| `10,000 × 0.06` | `$600` |


**Scenario 4: Override Rate**

| Parameter | Value |
|-----------|------|
| Standard Rate | `$0.10/MMBtu` |
| Override Rate | `$0.05/MMBtu` |
| Duration | 5 Days |

During the override period, the system applies the override rate instead of other configured rates.

---

### Step 5: Create transport or storage contract

Contracts define the commercial agreement between the pipeline operator and the supplier.

1. **Transport contract**

    Used when gas moves between pipeline locations.

    Example:

    | Field | Value |
    |------|------|
    | Contract Type | Transport |
    | Shipper | ABC Gas Trading |
    | MDQ | `50,000 MMBtu` |

2. **Storage contract**
    
    Used when gas is injected or withdrawn from storage.

    Example:

    | Field | Value |
    |------|------|
    | Contract Type | Storage |
    | Storage Facility | Louisiana Storage |
    | Injection Capacity | `25,000 MMBtu` |

---

### Step 6: Create nominations

Nominations represent scheduled gas movement for a specific gas day. Each nomination specifies where gas enters and exits the pipeline.

Example nomination:

| Field | Value |
|------|------|
| Receipt Location | Houston Hub |
| Delivery Location | Chicago Market |
| Contract | ABC Gas Transport |
| Quantity | `15,000 MMBtu` |
| Gas Day | 02/01/2025 |

---

### Step 7: Settlement

Settlement calculates final pipeline charges using:

- pipeline pricing rules
- contract rates
- actual gas movement
- fuel deductions
- imbalance calculations

Settlement generates invoices based on the calculated charges.

Example settlement result:

| Charge Type | Amount |
|-------------|-------|
| Transport Charge | `$1,500` |
| Fuel Charge | `$120` |
| Imbalance Charge | `$50` |

Final invoice total:

| Total Settlement |
|----------------|
| `$1,670` |

---

## End-to-end pipeline pricing scenario

The following example demonstrates how all pipeline pricing steps work together.

*Example scenario:*

* **Pipeline operator**: Gulf Transmission Pipeline  
* **Supplier**: ABC Gas Trading


**Step 1 – Pipeline configuration**

Pipeline zones are configured as:

| Zone | Description |
|----|-------------|
| Zone 1 | Production Region |
| Zone 2 | Market Region |

Locations:

| Location | Type |
|--------|------|
| Houston Hub | Receipt Location |
| Chicago Market | Delivery Location |


**Step 2 – Pipeline charge definition**

Charge calculation variable: Calculate Rate X = Receipt Volume, 
meaning transportation charges will be calculated based on the volume received at the pipeline entry point.


**Step 3 – Pipeline rate configuration**

Rate path defined as:

| Rate Path Type | Receipt Zone | Delivery Zone | Rate |
|---------------|-------------|---------------|------|
| Zone to Zone | Zone 1 | Zone 2 | `$0.10/MMBtu` |



**Step 4 – Rate type**

Rate Type configured: Standard Rate = `$0.10/MMBtu`


**Step 5 – Transport contract**

| Field | Value |
|------|------|
| Contract Type | Transport |
| Shipper | ABC Gas Trading |
| MDQ | `50,000 MMBtu` |


**Step 6 – Nomination**

**ABC Gas Trading** submits a nomination:

| Field | Value |
|------|------|
| Receipt Location | Houston Hub |
| Delivery Location | Chicago Market |
| Quantity | `20,000 MMBtu` |

---

**Step 7 – Settlement calculation**

**Settlement calculation:**

Charge = Receipt Volume × Rate = `20,000 × $0.10 = $2,000`

**Settlement result:**

| Charge Type | Amount |
|-------------|-------|
| Transportation Charge | `$2,000` |

Final invoice generated for the shipper: `$2,000` (total settlement amount)

---

## Summary

Pipeline pricing in nGenue follows a structured configuration process.

| Step | Purpose |
|----|---------|
| Pipeline Configuration | Defines the pipeline network |
| Charge Definition | Defines calculation variables |
| Rate Configuration | Defines pricing routes |
| Rate Type | Defines tariff category |
| Contracts | Defines shipper agreements |
| Nominations | Defines gas movement |
| Settlement | Calculates final charges |

This structured workflow ensures accurate pipeline tariff application and reliable settlement calculations.

---



<!-- ```puml

@startuml
title Pipeline Pricing Flow

skinparam backgroundColor #FAFAFA
skinparam activity {
  BackgroundColor #F5F7FA
  BorderColor #5A6B7A
  FontSize 13
  FontColor #2E3A46
  DiamondBackgroundColor #E8EEF5
}

skinparam shadowing false
skinparam ArrowColor #4A5A6A
skinparam defaultFontName Segoe UI

start

:Pipeline Configuration;

:Define Pipeline Zones;

:Configure Pipeline Function;

:Configure Pipeline Charge Definition;

fork
:Receipt Volume;
fork again
:Delivery Volume;
fork again
:Injection Volume;
fork again
:Withdraw Volume;
fork again
:MDQ;
fork again
:MDSQ;
fork again
:MDIQ;
fork again
:MDWQ;
fork again
:Fuel Volume;
end fork

:Pipeline Rate Configuration;

fork
:Global;
fork again
:Zone → Zone;
fork again
:Receipt Zone → All Zones;
fork again
:All Zones → Delivery Zone;
fork again
:Point to Point;
fork again
:Receipt Point → All Points;
fork again
:All Points → One Delivery Point;
fork again
:Zone → All Points;
fork again
:Zone → Delivery Point;
fork again
:Receipt Point → Delivery Zone;
fork again
:All Storage Pooling Points;
fork again
:Single Storage Pooling Point;
end fork

:Select Rate Type;

fork
:Standard;
fork again
:Discounted;
fork again
:Negotiated;
fork again
:Override;
end fork

:Create Transport or Storage Contract;

:Enter Nomination;

:Settlement Process;

:Generate Invoice;

stop
@enduml
``` -->


