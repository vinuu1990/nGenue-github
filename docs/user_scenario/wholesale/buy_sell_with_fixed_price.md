# Buy and sell natural gas with fixed prices and pipeline charges

This scenario demonstrates how to purchase a specific volume of natural gas from one counterparty at a fixed price and sell the gas to another counterparty at a higher fixed price for a specific month.

During transportation, the pipeline applies transportation charges for moving the gas from one location to another. These charges are referred to as pipeline charges.

After completing this scenario, you will be able to:

- Configure internal book structures.
- Configure counterparties and counterparty contracts.
- Configure supply regions.
- Configure pipelines, zones, and locations.
- Configure charge definitions.
- Configure rate schedules.
- Configure fuel and rates.
- Create buy deals with fixed pricing.
- Create sell deals with fixed pricing.
- Create transport contracts.
- Create nominations.
- Generate settlement invoices.
- Review pipeline charge settlements.
- Analyze transactions using MTM.
- Review Transportation Capacity Planning.

## Business objective

A trading company purchases natural gas from **Party A** at a fixed price and sells the gas to **Party B** at a higher fixed price.

The gas is transported through the **XYZ** pipeline from **XYZ from KOT** to **XYZ from TGT**.

During transportation, the pipeline applies transportation charges based on the configured transportation rate schedule. Settlement invoices are generated for both buy and sell transactions.

## Internal book structure

1. The Internal Book Structure contains the organizational hierarchy required for transaction processing and reporting.

2. Configure the following values.

    | Field         | Value              |
    | ------------- | ------------------ |
    | Legal Entity  | Test Legal Entity  |
    | Business Unit | Test Business Unit |
    | Portfolio     | Test Portfolio     |
    | Strategy      | Test Strategy      |

### Validation

Verify that:

* The Legal Entity is active.
* The Business Unit is active.
* The Portfolio is active.
* The Strategy is active.
* All values are available during transaction creation.

<!-- ## WHOLESALE END-END FLOW

```
@startuml
title WHOLESALE END-END FLOW

left to right direction
skinparam shadowing false
skinparam packageStyle rectangle
skinparam linetype ortho

rectangle "Internal Book Structure" as IBS
rectangle "Supply Region" as SR
rectangle "PZL Configuration" as PZL
rectangle "COUNTERPARTY\nConfigure Counterparties\nConfigure Counterparty Contracts" as CP
rectangle "Configure Buy Deal" as BUY
rectangle "Configure Sell Deal" as SELL
rectangle "CONTRACTS\nConfigure Pipeline Contract" as CON
rectangle "Nominations/Scheduling" as NOM
rectangle "Wholesale Settlements" as WS
rectangle "Generate Reports from\nWholesale Settlements Screen" as REP

IBS --> SR
SR --> PZL
PZL --> CP
CP --> BUY
BUY --> SELL
SELL --> CON
CON --> NOM
NOM --> WS
WS --> REP

rectangle "Legal Entity\nBusiness Unit\nPortfolio\nStrategy" as IBS_INFO
rectangle "Pipeline(s)\nZones & Locations\nCharge Definition\nRate Schedule\nFuel & Rates" as PZL_INFO

rectangle "Book Structure\nCounterparty & Contract\nSupply Region\nPipeline & Location\nVolume\nPhysical Pricing" as BUY_INFO

rectangle "Book Structure\nNew Counterparty & Contract\nSupply Region\nPipeline & Location\nVolume\nPhysical Pricing" as SELL_INFO

rectangle "Rate Schedule\nLocation\nCounterparty Contract" as CON_INFO

rectangle "Pipeline Contract\nBuy Deal & Sell Deal\nScheduling Date\n(Dates given while creating both deals)\nVolume\nNom Type" as NOM_INFO

IBS_INFO --> IBS
PZL_INFO --> PZL
BUY_INFO --> BUY
SELL_INFO --> SELL
CON_INFO --> CON
NOM_INFO --> NOM

IBS_INFO -[hidden]-> PZL_INFO
PZL_INFO -[hidden]-> BUY_INFO
BUY_INFO -[hidden]-> SELL_INFO
SELL_INFO -[hidden]-> CON_INFO
CON_INFO -[hidden]-> NOM_INFO

package "RISK MANAGEMENT" {
    rectangle "MTM\n(Mark To Market)" as MTM
    rectangle "Transportation Capacity\nPlanning" as TCP
    rectangle "Physical Position\nProjections" as PPP

    MTM -[hidden]-> TCP
    MTM -[hidden]down-> PPP
}

REP --> MTM

@enduml
``` -->

## Business workflow

Complete the following workflow to reproduce this scenario.

```text
Configure Internal Book Structure
        ↓
Configure Counterparties
        ↓
Configure Counterparty Contracts
        ↓
Configure Supply Region
        ↓
Configure Pipeline
        ↓
Configure Zones
        ↓
Configure Locations
        ↓
Configure Charge Definition
        ↓
Configure Rate Schedule
        ↓
Configure Fuel & Rates
        ↓
Create Buy Deal
        ↓
Create Sell Deal
        ↓
Create Transport Contract
        ↓
Create Nomination
        ↓
Generate Settlements
        ↓
Review MTM
        ↓
Review Transportation Capacity Planning
```

---

## Step 1: Configure counterparties

1. Counterparties represent the entities involved in the transaction.

2. You must define:

    - **Buyer Counterparty**
    - **Seller Counterparty**

### Buyer Counterparty

Enter the following values.

| Field              | Value             |
| ------------------ | ----------------- |
| Counterparty Type  | Trading, Pipeline |
| Counterparty Name  | Party A           |
| Pipeline           | XYZ               |
| Abbreviation       | PA                |
| Status             | Approved          |
| Contact Details    | Optional          |
| Accounting Details | Optional          |

![buy_sell_counterparty_pa](./images/buy_sell_fixed_charges_counterparty_pa.png)

### Seller Counterparty

Enter the following values.

| Field              | Value             |
| ------------------ | ----------------- |
| Counterparty Type  | Trading, Pipeline |
| Counterparty Name  | Party B           |
| Pipeline           | XYZ               |
| Abbreviation       | PB                |
| Status             | Approved          |
| Contact Details    | Optional          |
| Accounting Details | Optional          |

![buy_sell_counterparty_pb](./images/buy_sell_fixed_charges_counterparty_pb.png)

!!! note "Note"
    1. To create a counterparty with a **Counterparty Type** of **Pipeline**, configure the pipeline first.
    2. If the **Counterparty Type** is set to **Trading**, the counterparty becomes available in the Counterparty section during deal creation.

### Validation

Verify that:

* Both counterparties display a status of **Approved**.
* Both counterparties are available during contract creation.
* Both counterparties are available during deal creation.

---

## Step 2: Configure counterparty contracts

1. Counterparty contracts are required to execute transactions.

2. Create:

    - A Buy Contract for purchasing gas.
    - A Sell Contract for selling gas.

3. Counterparty contracts can be created using:

    - **Counterparty K** screen.
    - **PZL** screen.

### Buy Contract

Enter the following values.

| Field                          | Value      |
| ------------------------------ | ---------- |
| Contract Name                  | Contract A |
| Counterparty                   | Party A    |
| Netting Agreement for Contract | Yes        |
| Start Date                     | 1/1/2025   |
| End Date                       | 1/31/2099  |
| Legal & Payment Terms          | Optional   |

![buy_sell_counterparty_contract_ca](./images/buy_sell_fixed_charges_counterparty_contract_ca.png)

### Sell Contract

Enter the following values.

| Field                          | Value      |
| ------------------------------ | ---------- |
| Contract Name                  | Contract B |
| Counterparty                   | Party B    |
| Netting Agreement for Contract | Yes        |
| Start Date                     | 1/1/2025   |
| End Date                       | 1/31/2099  |
| Legal & Payment Terms          | Optional   |

![buy_sell_counterparty_contract_cb](./images/buy_sell_fixed_charges_counterparty_contract_cb.png)

### Validation

Verify that:

- Both contracts are active.
- Both contracts are available during deal creation.
- Netting Agreement for Contract is enabled.

---

## Step 3: Configure a supply region

1. Supply Regions are used to group pipelines and locations for transaction processing.

2. Enter the following values.

    | Field              | Value            |
    | ------------------ | ---------------- |
    | Code               | DCSR             |
    | Supply Region Name | DC Supply Region |
    | Business Unit      | Optional         |
    | Supply WACOG Pool  | Optional         |

    ![buy_sell_supply_region_dc](./images/buy_sell_fixed_charges_supply_region_dc.png)

### Validation

Verify that:

* The Supply Region is active.
* The Supply Region is available during Pipeline configuration.
* The Supply Region is available during Pipeline Location configuration.

---

## Step 4: Configure a pipeline

Pipelines can be configured using either of the following methods:

- **Pipeline** screen.
- **PZL** screen.

### Configure a pipeline using the Pipeline screen

Open the **Pipeline** screen.

#### General Info tab

Enter the following values.

| Field           | Value            |
| --------------- | ---------------- |
| Name            | XYZ              |
| Code            | XYZ              |
| Supply Region   | DC Supply Region |
| Nom Path Model  | Pathed           |
| Contact Details | Optional         |

#### Details tab

Enter the following values.

| Field             | Value        |
| ----------------- | ------------ |
| Start Date        | 1/1/2025     |
| End Date          | 1/31/2099    |
| Active            | Enabled      |
| Enable Zones      | Enabled      |
| UOM               | CG Dth       |
| Currency          | USD          |
| Peak Start Month  | OCT          |
| Peak End Month    | APR          |
| Commodity         | Natural Gas  |
| Rounding Decimals | 2 (Optional) |

### Configure a pipeline using the PZL screen

1. Open the **PZL** screen.

2. Enter the same values listed above.

    !!! note "Note"
    1. The Peak Rate (High Price) is applied based on the settings configured in the **Fuel & Rates** tab when the nomination Start Month and End Month fall within the configured Peak Start Month and Peak End Month.
    2. Otherwise, the Off-Peak Rate (Low Price) is applied.

### Validation

Verify that:

* The pipeline is active.
* Zones are enabled.
* The pipeline is available during downstream configuration.

---

## Step 5: Configure pipeline zones

Zones can be configured using:

- **Pipeline Zones** screen.
- **PZL** screen.

### Configure a zone using the Pipeline Zones screen

Enter the following values.

| Field    | Value    |
| -------- | -------- |
| Pipeline | XYZ      |
| Name     | XYZ Zone |
| Code     | XYZZ     |

### Configure a zone using the PZL screen

Enter the same values listed above.

### Validation

Verify that:

- The zone is active.
- The zone is available during Pipeline Location creation.

---

## Step 6: Configure pipeline locations

Pipeline Locations can be created using:

- **Pipeline Locations** screen.
- **PZL** screen.

### Receipt location

1. Enter the following values.

    | Field                  | Value                   |
    | ---------------------- | ----------------------- |
    | Pipeline               | XYZ                     |
    | Nick Name              | XYZ from KOT            |
    | Abbreviation           | XYZ from KOT            |
    | Meter ID               | XYZ from KOT (Optional) |
    | Pipeline Zone          | XYZ Zone                |
    | Pipeline Location Type | City Gate               |
    | State                  | OH                      |
    | Start Date             | 1/1/2025                |
    | End Date               | 1/31/2099               |
    | Supply Region          | DC Supply Region        |

2. Enable the following options:

    - Active
    - Allow Delivery
    - Allow Receipt
    - Traded

### Delivery location

1. Enter the following values.

    | Field                  | Value                   |
    | ---------------------- | ----------------------- |
    | Pipeline               | XYZ                     |
    | Nick Name              | XYZ from TGT            |
    | Abbreviation           | XYZ TGT                 |
    | Meter ID               | XYZ from TGT (Optional) |
    | Pipeline Zone          | XYZ Zone                |
    | Pipeline Location Type | City Gate               |
    | State                  | OH                      |
    | Start Date             | 1/1/2025                |
    | End Date               | 1/31/2099               |
    | Supply Region          | DC Supply Region        |

2. Enable the following options:

    - Active
    - Allow Delivery
    - Allow Receipt
    - Traded

3. When configuring locations using the **PZL** screen, use the same values listed above.

    !!! note "Note"
        If the Pipeline Location Type is configured as **City Gate** or **Pool**, the location becomes available in the **Primary City Gate Delivery Point** field during Transport Contract creation.

### Validation

Verify that:

* Both locations are active.
* Both locations are available during deal creation.
* Both locations are available during Transport Contract creation.

---

## Step 7: Configure a charge definition

1. Navigate to the **Charge Definition** tab in the **PZL** screen.

2. Ensure that the correct pipeline is selected before creating the Charge Definition.

3. This screen is used to define the types of charges that are applied to gas volumes, such as:

    - Fuel Loss Charges
    - Storage Charges
    - Transport Charges

4. Enter the following values.

    | Field                | Value                   |
    | -------------------- | ----------------------- |
    | Charge Name          | XYZ Charge Definition 1 |
    | Code                 | DECD1                   |
    | Pipeline             | XYZ                     |
    | Start Date           | 1/1/2025                |
    | End Date             | 1/31/2099               |
    | Calculate Rate X     | Receipt Volume          |
    | Settlement Item Type | Pipeline Charges        |

5. Enable the following options:

    - Common Transport Charge
    - Rate Is Fuel Loss
    - Rate Is Percentage

6. Save the **Charge Definition**.

### Validation

Verify that:

* The Charge Definition is saved successfully.
* The Charge Definition is available for assignment to a Rate Schedule.
* The Charge Definition is active.

---

## Step 8: Configure a rate schedule

1. Navigate to the **Rate Schedule** tab in the **PZL** screen.

2. The Rate Schedule section is used to define Transport and Storage rate schedules.

3. Enter the following values.

    | Field         | Value                |
    | ------------- | -------------------- |
    | Name          | XYZ Transport Rate 1 |
    | Code          | XYZTR1               |
    | Firm/IT       | Firm                 |
    | Start Date    | 1/1/2025             |
    | End Date      | 1/31/2099            |
    | Schedule Type | Pipeline             |

4. Save the Rate Schedule.

5. Assign the previously created Charge Definition to this Rate Schedule.

6. This assignment ensures that the Charge Definition is applied whenever this Rate Schedule is assigned to a Pipeline Contract or Storage Contract.

### Validation

Verify that:

* The Rate Schedule is saved successfully.
* The Charge Definition is assigned successfully.
* The Rate Schedule is available during Transport Contract creation.

---

## Step 9: Configure fuel and rates

1. Navigate to the **Fuel & Rates** tab.

2. The Fuel & Rates tab is used to define Peak Rates and Off-Peak Rates that are applied based on the Charge Definition configuration.

3. Enter the following values.

    | Field          | Value                   |
    | -------------- | ----------------------- |
    | Rate Path Type | Global                  |
    | Rate Type      | Standard                |
    | Start Date     | 1/1/2025                |
    | End Date       | 1/31/2099               |
    | Peak Rate      | 0.3                     |
    | Off-Peak Rate  | 0.2                     |
    | Rate Schedule  | XYZ Transport Rate 1    |
    | Charge Type    | XYZ Charge Definition 1 |

4. Save the Fuel & Rates configuration.

    !!! note "Note"
        1. If the Charge Definition has both **Rate Is Fuel Loss** and **Rate Is Percentage** enabled, the Peak Rate and Off-Peak Rate are applied as a percentage of the nominated volume to calculate fuel loss.

        2. These rates calculate volume loss and do not calculate a monetary amount.

### Validation

Verify that:

* Fuel & Rates are saved successfully.
* The Rate Schedule is assigned correctly.
* The Charge Definition is assigned correctly.
* Peak and Off-Peak Rates are displayed correctly.

---

## Step 10: Create a buy deal

1. The Buy Deal represents the purchase of natural gas from **Party A** at a fixed price.

2. Open the **Deal Management** screen.

3. Some fields may contain default values, such as Trader and UOM. Review these values and modify them if required.

4. Enter the following values.

    | Field          | Value      |
    | -------------- | ---------- |
    | Buy/Sell       | Buy        |
    | Counterparty   | Party A    |
    | Contract       | Contract A |
    | Start Date     | 1/1/2025   |
    | End Date       | 1/31/2025  |
    | Initial Volume | 10,000     |
    | Volume Period  | Monthly    |
    | Pricing Period | Monthly    |

### Reporting Groupings section

Complete all required reporting grouping values according to your organization's setup.

### Location details

Enter the following values.

| Field         | Value            |
| ------------- | ---------------- |
| Supply Region | DC Supply Region |
| Pipeline      | XYZ              |
| Location      | XYZ from KOT     |

### Physical Pricing tab

1. The **Physical Pricing** tab is used to configure pricing details for the deal.

2. Configure Tier 1 using the following values.

    | Field                 | Value                   |
    | --------------------- | ----------------------- |
    | Volume Source         | Defined Period Quantity |
    | Defined Tier Quantity | 10,000                  |
    | Price Type            | Fixed                   |
    | Fixed Price           | 1.50                    |

3. After entering all values, select `Accept`.

### Important notes

- Ensure that the Deal Status displays **Active**.
- Volume Period and Pricing Period must be consistent.
- Different selections for these options are not allowed.
- The Buy Deal becomes available during Pipeline Scheduling after it is accepted.

### Settlement note

1. Settlement calculations are based on:

    - Nominated Volume
    - Nomination Dates

2. Settlement calculations are not based on:

    - Initial Volume
    - Defined Tier Quantity

3. If only part of the volume is nominated, the remaining volume remains in an **Unscheduled** status.

### Validation

Verify that:

* The Deal Status displays **Active**.
* The pricing information is saved successfully.
* The deal is available during scheduling.
* The deal is available during settlement processing.

---

## Step 11: Create a sell deal

1. The Sell Deal represents the sale of natural gas to **Party B** at a fixed price.

2. Open the **Deal Management** screen.

3. Some fields may contain default values, such as Trader and UOM. Review these values and modify them if required.

4. Enter the following values.

    | Field          | Value      |
    | -------------- | ---------- |
    | Buy/Sell       | Sell       |
    | Counterparty   | Party B    |
    | Contract       | Contract B |
    | Start Date     | 1/1/2025   |
    | End Date       | 1/31/2025  |
    | Initial Volume | 10,000     |
    | Volume Period  | Monthly    |
    | Pricing Period | Monthly    |

### Reporting Groupings section

Complete all required reporting grouping values according to your organization's setup.

### Location details

Enter the following values.

| Field         | Value            |
| ------------- | ---------------- |
| Supply Region | DC Supply Region |
| Pipeline      | XYZ              |
| Location      | XYZ from TGT     |

### Physical Pricing tab

1. Configure Tier 1 using the following values.

    | Field                 | Value                   |
    | --------------------- | ----------------------- |
    | Volume Source         | Defined Period Quantity |
    | Defined Tier Quantity | 10,000                  |
    | Price Type            | Fixed                   |
    | Fixed Price           | 3.00                    |

2. After entering all values, select `Accept`.

### Important notes

- Ensure that the Deal Status displays **Active**.
- Volume Period and Pricing Period must be consistent.
- Different selections for these options are not allowed.
- The Sell Deal becomes available during Pipeline Scheduling after it is accepted.

### Settlement note

1. Settlement calculations are based on:

    - Nominated Volume
    - Nomination Dates

2. Settlement calculations are not based on:

    - Initial Volume
    - Defined Tier Quantity

3. If only part of the volume is nominated, the remaining volume remains in an **Unscheduled** status.

### Validation

Verify that:

* The Deal Status displays **Active**.
* The pricing information is saved successfully.
* The deal is available during scheduling.
* The deal is available during settlement processing.

---

## Step 12: Create a transport contract

1. A Transport Contract authorizes the movement of gas through the pipeline.

2. To transfer gas from one point to another, a contract must be established with the pipeline.

3. If gas is transported through multiple interconnected pipelines, contracts must be established with each pipeline.

4. Transport Contracts can be created using either of the following methods:

    - **Pipeline K** screen.
    - **PZL** screen.

    !!! note "Note"
        If Transport Contract creation is initiated from the **Contracts** tab in the **PZL** screen, the application redirects to the **Pipeline K** screen.

### Configure a transport contract using the Pipeline K screen

1. Open the **Pipeline K** screen.

2. Enter the following values.

    | Field                            | Value                    |
    | -------------------------------- | ------------------------ |
    | Pipeline                         | XYZ                      |
    | Contract Type                    | Transport                |
    | Firm/IT                          | Firm                     |
    | Nom Path Model                   | Pathed                   |
    | Name                             | XYZ Transport Contract 1 |
    | Transportation Contract Type     | Firm                     |
    | Pipeline Rate Schedule           | XYZ Transport Rate 1     |
    | Master Counterparty Contract     | Contract A               |
    | Default MDQ                      | 1000                     |
    | Nom Side                         | Receipt                  |
    | Primary City Gate Delivery Point | XYZ from KOT             |
    | Start Date                       | 1/1/2025                 |
    | End Date                         | 1/31/2099                |

### Reporting Groupings section

Complete all required reporting grouping values according to your organization's setup.

### Configure a transport contract using the PZL screen

1. Open the **PZL** screen.
2. Navigate to the **Contracts** tab.
3. Select **Transport Agreements**.
4. Create a new record.
5. Complete all values listed above.

### MDQ Violation Actions

The **MDQ Violation Action** setting determines how the application responds when nominated volumes exceed the configured MDQ.

#### In Screen Warning

When nominated volume exceeds the MDQ:

* A warning message is displayed within the screen.
* Scheduling is allowed to continue.

#### Popup Warning

When nominated volume exceeds the MDQ:

* A popup warning message is displayed.
* Scheduling is allowed to continue after acknowledgement.

#### Popup Warning and Block

When nominated volume exceeds the MDQ:

* A popup warning message is displayed.
* Scheduling is blocked.
* The nomination cannot be completed until the volume is reduced below the MDQ.

### Validation

Verify that:

* The Transport Contract is saved successfully.
* The Rate Schedule is assigned correctly.
* The contract is available in Pipeline Scheduling.
* The contract dates match the transaction period.

---

## Step 13: Create a nomination

1. The **Pipeline Scheduling** screen is used to create nominations by linking a Buy Deal (Receipt) with a Sell Deal (Delivery).

2. This process facilitates the movement of gas between counterparties through the selected pipeline.

3. Enter the following values.

    | Field              | Value                    |
    | ------------------ | ------------------------ |
    | Pipeline           | XYZ                      |
    | Scheduling Date    | 1/10/2025                |
    | Start Date         | 1/1/2025                 |
    | End Date           | 1/31/2025                |
    | Transport Contract | XYZ Transport Contract 1 |
    | Pricing Model      | Pathed                   |
    | Nomination Type    | Cur Bus                  |

4. Select `Load Records`.

5. The application loads:

    - Buy Deal records.
    - Sell Deal records.
    - Transport Contract information.

6. Enter the nomination volume.

    | Field             | Value |
    | ----------------- | ----- |
    | Nomination Volume | 1000  |

7. Select `Create Nom`.

### Nomination processing

When the nomination is created:

- Receipt volumes are copied automatically to the Delivery side.
- Pipeline transportation charges are applied based on the assigned Rate Schedule.
- Fuel loss calculations are applied when configured.

### Review nomination details

1. To review nomination details:

    1. Open the nomination record.
    2. Double-click the nomination.

2. The nomination displays:

    - Scheduled Volume
    - Rate
    - Charge Amount
    - Pipeline Charges

    !!! note "Note"
        The Scheduling Date must fall within the Start Date and End Date range defined for the Buy Deal and Sell Deal.

### Validation

Verify that:

* Buy and Sell Deals are loaded successfully.
* The nomination is created successfully.
* Receipt and Delivery paths are linked correctly.
* Scheduled volumes match the transaction requirements.
* The nomination appears in the **Nomination Listing** section.

---

## Step 14: Generate settlement invoices

1. The **Wholesale Settlements** screen is used to generate settlement invoices for physical gas transactions.

2. Settlement invoices are generated based on:

    - Nominated Volumes
    - Nomination Dates
    - Deal Pricing
    - Transportation Charges

### Generate Physical Deal Activity settlements

1. Open the **Wholesale Settlements** screen.

2. Enter the following values.

    | Field         | Value                  |
    | ------------- | ---------------------- |
    | Activity Type | Physical Deal Activity |
    | Flow Month    | January 2025           |
    | Counterparty  | Optional               |
    | Deal ID       | Optional               |

3. Select `Load Settlement Records`.

4. The application loads all eligible settlement records.

### Settlement initialization options

The following initialization options are available:

#### Initialize Selected Deal

Initializes settlement records only for the selected deal.

#### Initialize Selected Counterparty

Initializes settlement records for all deals belonging to the selected counterparty.

#### Initialize All

1. Initializes settlement records for all available records.

2. After initialization:

    - Records move from the left side of the screen to the right side.
    - Settlement records become available for printing.
    - Daily settlement records are generated.

### Physical Deal Activity

The **Physical Deal Activity** section displays settlement invoices for:

- **Buy Deals**
- **Sell Deals**

### Validation

Verify that:

* Settlement records load successfully.
* Settlement initialization completes successfully.
* Daily settlement records are generated.
* Buy and Sell settlement invoices are available for printing.

---

## Step 15: Generate pipeline activity settlements

1. Pipeline Activity settlements display transportation charges associated with scheduled nominations.

2. Open the **Wholesale Settlements** screen.

3. Select `Pipeline Activity`.

4. Enter the required settlement criteria.

5. Select `Load Settlement Records`.

6. The application loads all transportation-related settlement records.

### Pipeline Activity

Pipeline Activity must be selected to review:

* Transportation Charges
* Fuel Loss Charges
* Pipeline Settlement Amounts
* Rate Schedule Charges

Pipeline charges are generated based on:

* Transport Contracts
* Charge Definitions
* Fuel & Rates configuration
* Scheduled nomination volumes

### Validation

Verify that:

* Pipeline settlement records load successfully.
* Transportation charges are displayed correctly.
* Fuel loss charges are calculated correctly.
* Settlement values match the configured Rate Schedule and Charge Definition.

---

## Step 16: Review Mark to Market (MTM)

The **Mark to Market (MTM)** screen provides detailed information about created deals, nominated volumes, and pricing exposure.

MTM compares:

* Financial pricing values
* Physical pricing values

This comparison helps determine profitability and market exposure.

### Generate an MTM report

1. Enter the following values.

    | Field              | Value    |
    | ------------------ | -------- |
    | Reporting Date     | Required |
    | Physical-Wholesale | Selected |
    | Pipeline           | XYZ      |
    | Deal Number        | Optional |

2. Select `Execute Mark to Market Report`.

3. The report displays:

    - Buy Deal Financial Values
    - Buy Deal Physical Values
    - Sell Deal Financial Values
    - Sell Deal Physical Values

### Reporting Date

1. The Reporting Date determines which market prices are used during **MTM** calculations.

2. Changing the Reporting Date may produce different MTM values.

### Financial analysis

Financial MTM displays:

* Deal Value
* Fixed Price Value
* Market Value
* Financial Exposure

### Physical analysis

Physical MTM displays:

* Physical Delivery Values
* Location Pricing
* Pipeline Pricing
* Physical Exposure

### Validation

Verify that:

* The MTM report generates successfully.
* Financial values are displayed correctly.
* Physical values are displayed correctly.
* Pipeline pricing is reflected correctly.
* Buy and Sell Deal values are available for comparison.

---

## Step 17: Review Transportation Capacity Planning

The **Transportation Capacity Planning** screen provides a detailed report used to monitor received and delivered gas volumes for a specific pipeline location and time period.

The report can be reviewed on:

* Daily basis
* Monthly basis
* Yearly basis

Transportation Capacity Planning helps forecast available capacity and supports nomination planning.

### Load projection data

1. Enter the following values.

    | Field                 | Value        |
    | --------------------- | ------------ |
    | Pipeline              | XYZ          |
    | Definition Month/Year | January 2025 |
    | Projection Date       | Required     |

2. Select `Load Projection`.

3. The application loads projected transportation capacity information.

### Allocate planned volume

1. Enter an allocation value in the **Allocated Volume** column.

2. Save the allocation.

3. After saving:

    - The allocation is reflected in the **Monthly Allocations** tab.
    - Planned volume becomes available for nomination planning.

### Example allocation

Assume a projected volume of:

```text
1000 Dth
```

Allocate:

```text
1000 Dth
```

for a specific day.

After saving:

* The daily allocation is updated.
* Monthly Allocations display the assigned volume.

### Review Monthly Allocations

The **Monthly Allocations** tab displays:

* Day-wise planned allocations.
* Aggregated monthly allocations.

### Review Future Allocations

Future Allocation records display:

* Planned transportation volumes.
* Future transportation commitments.
* Available capacity.

These records can be used during scheduling and planning activities.

### Planned volume in Pipeline Scheduling

1. Planned volume appears in the **Planned** column of the **Pipeline Scheduling** screen.

2. This enables schedulers to compare:

    * Planned Volumes
    * Nominated Volumes

### Validation

Verify that:

* Projection records load successfully.
* Daily allocations are saved successfully.
* Monthly Allocations are updated correctly.
* Future Allocation records display correctly.
* Planned volumes appear in Pipeline Scheduling.

## Expected results

After completing this scenario:

* Counterparties are configured successfully.
* Counterparty Contracts are configured successfully.
* Supply Regions are configured successfully.
* Pipelines, Zones, and Locations are configured successfully.
* Charge Definitions are configured successfully.
* Rate Schedules are configured successfully.
* Fuel & Rates are configured successfully.
* Buy and Sell Deals are created successfully.
* Transport Contracts are created successfully.
* Nominations are created successfully.
* Settlement invoices are generated successfully.
* Pipeline settlement invoices are generated successfully.
* MTM reports are generated successfully.
* Transportation Capacity Planning data is available.

The completed workflow provides a full example of:

* Fixed-price wholesale transaction processing.
* Pipeline transportation management.
* Settlement processing.
* Risk analysis.
* Capacity planning.

## Buy invoice calculation

The Buy Deal uses the following values.

| Field            | Value     |
| ---------------- | --------- |
| Nominated Volume | 1,000 Dth |
| Fixed Price      | $1.50     |
| Number of Days   | 31        |

Calculation:

```text
1,000 × $1.50 = $1,500 per day

$1,500 × 31 days = $46,500
```

### Expected Buy Settlement Amount

```text
$46,500
```

## Sell invoice calculation

1. The Sell Deal uses the following values.

    | Field            | Value     |
    | ---------------- | --------- |
    | Nominated Volume | 1,000 Dth |
    | Fixed Price      | $3.00     |
    | Number of Days   | 31        |

2. Calculation:

    ```text
    1,000 × $3.00 = $3,000 per day

    $3,000 × 31 days = $93,000
    ```

### Expected Sell Settlement Amount

```text
$93,000
```

## Gross margin

1. The Gross Margin is calculated using the Buy and Sell settlement values.

2. Calculation:

    ```text
    $93,000 - $46,500 = $46,500
    ```

### Expected Gross Margin

```text
$46,500
```

!!! note "Note"
    Pipeline transportation charges are deducted separately based on the configured **Charge Definition** and **Rate Schedule**.

---

## Summary

This scenario demonstrated a complete fixed-price wholesale natural gas transaction lifecycle using pipeline transportation charges.

By completing this scenario, you can understand how physical transactions move through the application from configuration and deal capture through scheduling, settlement, risk analysis, and transportation planning.

---