# PQE pricing workflow

The **Prospect Quote Engine (PQE)** controls how the system calculates and applies pricing for gas supply contracts. It combines market data, LDC operational rules, and pricing configurations to produce accurate, contract-ready prices.

Use this workflow to: <br>
    - Configure pricing foundations <br>
    - Define operational and tariff structures <br>
    - Build pricing logic <br>
    - Generate and manage customer quotes <br>
    - Activate customers and finalize agreements  <br>

## PQE workflow diagram

The PQE workflow consists of sequential configuration steps. Each step contributes specific data that the system uses to calculate final pricing.

```puml

@startuml
title PQE Pricing Workflow

start

:Initialize PQE Pricing Framework;
note right
Index Sources
Pricing Methods
Market Data
end note

:Configure LDC Settings;
note right
BTU Rate
Fuel Rate
Daily Types
Pooling
end note

:Define Meter Read Cycles (MRC);
note right
Cyclic Group
Cycle Periods
Cycle Period Transactions
end note

:Configure Operational Setup;
note right
LDC Charge Definition
PZL & Storage Rates
Rate Rider
Index Base Definition
end note

:Create LDC Pricing Product;
note right
Inputs:
UOM ID
LDC Pooling
Rate Rider
Product Name/Code
Price Method
Start and End Date
end note

:Select Pricing Method Type;

:Configure Components; 
note right 
Price Component Type
Time-based pricing (Peak Off-Peak Set) 
Allow Override Configuration 
Include part of WACOG integration 
end note 

:Prospect Creation; 

:Historical Usage Configuration; 

:Quote Generation;

split
  :Quote Expire;
  :Re-quote;
  :Quote Acceptance;
split again
  :Quote Acceptance;
end split

:Activate End User;

:Facilities, Price Agreement Generation;

stop
@enduml
```

PQE pricing is composed of three major layers:

1. **Market data layer**
    - Index prices
    - Commodity market feeds

2. **Operational configuration layer**
    - LDC configuration
    - Pipeline tariffs
    - Rate riders
    - Charge definitions
    - Daily Quantities

3. **Pricing execution layer**
    - Pricing products
    - Pricing methods
    - Quote and contract evaluation

This layered structure allows the system to separate operational tariffs from commodity market pricing while maintaining flexibility for multiple pricing models.


## PQE configuration steps

PQE relies on multiple upstream configurations that must exist before pricing can be calculated. These include:

- Index base definitions
- Pricing methods
- LDC operational configuration
- PZL and storage tariffs
- Rate riders
- Pricing product

After these configurations are defined, the system can calculate prices when a contract or quote references the pricing group.

### Step 1: Initialize PQE pricing framework

Define the foundational pricing configuration used across the system. This step establishes how pricing logic is structured and how market data is consumed.

#### Key fields

1. **Index Sources** 

    - Define market data providers (e.g., gas hubs, exchanges) <br>
    - Store daily commodity prices <br>
    - Enable monthly averaging 

    **Example:**

    | Index Source | Description        |
    |--------------|-------------------|
    | Henry Hub    | US gas benchmark  |
    | Dominion     | Regional index    |

2. **Pricing Methods** <br>
    - Configure supported pricing models: <br>

    | Commodity | Basis |
    | ---       | ---   |
    | Fixed   |   Fixed   |
    | Fixed   | Floating   |
    | Fixed from today's index  | Floating  |
    | Fixed from today's index  |   Fixed |
        

        **Note:** These methods are later assigned to pricing products ups and used during quote generation.

3. **Market Data** 

    - Load and validate pricing feeds  
    - Ensure data availability for quoting  

### Step 2: Configure LDC settings

The LDC configuration defines the operational and rate-related attributes for the LDC. It provides baseline operational parameters used in pricing.

#### Key fields

1. **[BTU Rate](../ldcs/ldcs_configure.md#btu-rates-tab)**
    - Converts gas volume into energy units
    - Ensures consistent billing calculations
    
    !!!note

        BTU Rate is required because pricing is calculated in energy (MMBtu) rather than volume (MCF). If pool-specific BTU is defined, it overrides the default LDC BTU rate.

    **Example:**

    | Field        | Value |
    |-------------|------|
    | BTU Factor  | 1.03 |


2. **[Fuel Rate](../ldcs/ldcs_configure.md)**

    - Represents gas lost during transportation
    - Configured as a percentage deduction

    This reduces the effective volume delivered to the customer.

    **Example:**

    | Field     | Value |
    |-----------|------|
    | Fuel Rate | 2%   |


3. **Daily Types**
    - Defines classification of days used in pricing
    - Helps apply different rates based on demand patterns
    - Classifies pricing days:
        - Weekday
        - Weekend
        - Holiday
        - Peak day

4. **[Pooling](../ldcs/pool_management/configure_pool_management.md)** <br>
    - Groups customers under shared supply  <br>
    - Enables aggregated balancing and pricing <br>

    Pool-level configurations can override default LDC settings.

### Step 3: Define meter read cycles (MRC) 

Configure how and when consumption data is captured. MRC controls billing cycles and consumption timing.

#### Key fields

1. **Cyclic Group**
    - Groups customers by billing cycle

2. **Cycle Periods**
    - Defines start and end dates for billing

3. **Cycle Period Transactions**
    - Tracks consumption and billing events

[Meter read cycles](../ldcs/ldcs_configure.md#meter-read-cycles-tab) ensure that consumption is aligned with billing periods instead of calendar dates.

**Example:**

| Cycle Group | Description          |
| ----------- | -------------------- |
| Cycle A     | Monthly Residential  |
| Cycle B     | Commercial Customers |

### Step 4: Configure operational setup

Define all operational charges and tariff-related components. It introduces cost structures beyond [commodity pricing](../edi/edi_transactions/edi_814/change/change_commodity_price.md).

#### Key fields

1. **[LDC Charge Definition](../ldcs/charge_definition.md)**
     - Defines recurring charges:
         - Customer charges
         - Distribution fees
         - Service fees

    Charges are applied per billing cycle based on configuration.

    **Example:**

    | Charge Type     | Frequency |
    |----------------|----------|
    | Customer Charge| Monthly  |
    | Service Fee    | Monthly  |

2. **Pipeline & Storage Rates**
    - Defines [transportation](../prospect_quote_engine/ldc_pricing_product_configuration.md) and [storage](../prospect_quote_engine/ldc_pricing_product_configuration.md) tariffs
    - Includes pipeline rate schedules

    These costs are added to the final price of gas delivery.
    
    **Example:**

    | Rate Type | Value        |
    |----------|-------------|
    | Pipeline | $0.50/MMBtu |
    | Storage  | $0.20/MMBtu |

3. **[Rate Rider](../ldcs/ldcs_rider/understand_ldcs_riders.md#understand-ldc-rate-riders)** 
    - Adds regulatory or temporary adjustments
    - Applies conditional pricing modifiers

    **Examples include:**

    - Environmental charges
    - Regulatory fees
    - Seasonal adjustments

4. **Index Base Definition**
    - Defines how market index values are stored and referenced
    - Supports daily price storage and monthly averaging


### Step 5: Create LDC pricing product

Combine multiple configurations into a single pricing structure used during pricing execution.

#### Key fields

1. **UOM ID**
    - Defines unit of measure used in pricing (e.g., MMBtu)

2. **LDC Pooling**
    - Associates pricing group with a specific pool

3. **Rate Rider**
    - Applies additional tariff adjustments

4. **Pricing Group Code**
    - Unique identifier for the pricing configuration

The pricing group acts as the central object that connects all pricing inputs.

**Example:**

| Field         | Value           |
| ------------- | --------------- |
| Pricing Group | OH_RES_SUPPLIER |
| UOM           | MMBtu           |

### Step 6: Select pricing method type

Define how the system calculates the commodity price.

#### Key fields

1. **Fixed Method**
    - Uses a predefined commodity price
    - Suitable for stable pricing contracts

2. **Floating Method**
    - Uses market index values
    - Prices change based on market conditions

3. **Fixed with Index Method**
    - Combines fixed price with current index value
    - Used for hybrid pricing models

    **Example:**

    | Component   | Value |
    | ----------- | ----- |
    | Index       | $3.20 |
    | Margin      | $0.30 |
    | Final Price | $3.50 |

### Step 7: Configure components

Define detailed pricing components and rules.

- Defined Tier Adder 
- Fixed Fee
- LDC Distribution Charge 
- Margin
- Pipeline Transport Fee
- Storage Charge
- Tier 1 /Contract Volume Basis
- Tier 1 /Contract Volume Commodity



#### Key fields

1. **Time-Based Pricing**
    - Supports peak and off-peak pricing structures

2. **Override Configuration**
    - Allows manual adjustments to pricing when required

3. **WACOG Integration**
    - Uses weighted average cost of gas for pricing calculations

    **Example:**

    | Period   | Price |
    | -------- | ----- |
    | Peak     | $4.00 |
    | Off-Peak | $3.20 |
<!-- 
### Step 8: Pricing ready for contracts

Finalize the pricing setup so it can be used in contracts and quotes.

#### Key actions

1. Validate pricing group configuration
2. Confirm pricing method assignment
3. Prepare pricing for usage -->

### Step 8: Prospect creation

Create a potential customer record for quoting.

#### Key fields

1. Name and LDC information
2. Contact and Address
3. Facility or Multiple Facilities
4. DQ Values
5. Credit details
<!-- 2. Location
3. LDC association -->

    **Example:**

    | Field | Value    |
    | ----- | -------- |
    | Name  | ABC Corp |
    | State | Texas    |

### Step 9: Historical usage configuration

Provide customer consumption data to support pricing calculations.

#### Key inputs

1. Monthly usage data
2. Estimated consumption

    **Example:**

    | Month | Usage |
    | ----- | ----- |
    | Jan   | 120   |

### Step 10: Quote generation

Generate pricing based on configured data.

**Includes**

1. Pricing Product
2. Estimated Flow Month
3. Terms to Offer
4. Quote Version and Quote UOM


    !!!note "Note"

        If a quote is created after 3:00 PM on a given day and that same date is selected in the **Quote Expires** field, the system automatically sets the expiration time to **3:00 PM on the following day**.
         
        **Example scenarios:**

        - **Scenario 1:**  
        A quote is created on 02/05/2025 at 3:26 PM. Since this is past the 3:00 PM cutoff, the expiration date is automatically set to **02/06/2025 at 3:00 PM**.

        - **Scenario 2:**  
        A quote has an expiry set to Feb 3rd at 3:00 PM. If a user attempts to accept the quote at 11:00 PM (after expiry), the quote is considered **expired and cannot be accepted**.

### Step 11: Quote outcome handling

Manage the lifecycle of a quote.

!!!info

    Once a quote is **accepted**, the system automatically disables the **re-quote** functionality.

    This behavior applies to:
    - Prospects
    - Converted end users

    This ensures that accepted pricing remains locked and cannot be modified through re-quoting.

!!!note

    When a quote is both **Accepted** and **Expired**, the system prioritizes the accepted state.

    - The **“View Expired Quote Details (Read Only)”** option is disabled
    - The **“View Accepted Quote Details (Read Only)”** option is enabled instead

    **Behavior details:**

    - *View Accepted Quote Details (Read Only)*:
        - Remains available for all accepted quotes  
        - Allows users to view finalized quote details in read-only mode

1. **Quote Expire**
    - Quote becomes invalid after a defined period

2. **Re-quote**

    - Generate updated pricing based on current data
    - Available only when the quote is not accepted

    !!!note
        Re-quote functionality is disabled immediately after quote acceptance.

3. **Quote Acceptance**
    - Customer accepts the quote

    !!!note

        Once a quote is **accepted**, the system automatically disables the **re-quote** functionality.

        This behavior applies to: <br>
        - Prospects <br>
        - Converted end users

        This ensures that accepted pricing remains locked and cannot be modified through re-quoting.

### Step 12: Activate end user

Convert the prospect into an active customer. Right click on accepted quote, from the popup window click `Convert to Active End User`.

1. Account activation
2. Pricing assignment.

### Step 13: Facilities and price agreement generation

Finalize the contract and operational setup.

1. Facility creation
2. Price agreement generation
3. Contract linkage

    **Example:**

    | Field        | Value     |
    | ------------ | --------- |
    | Term         | 12 Months |
    | Pricing Type | Fixed     |

## Summary

The **Prospect Quote Engine (PQE)** workflow defines how pricing is configured, calculated, and applied to customers within the system.

The process follows a structured sequence where each step builds on the previous one to ensure accurate and complete pricing.

--- 
