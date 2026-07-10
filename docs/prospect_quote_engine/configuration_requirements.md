# Configure PQE prerequisites

Before you generate quotes using the Prospect Quote Engine (PQE), you must complete a set of foundational configurations. These configurations define how pricing is structured, how quantities are calculated, and how charges are applied across different rate classes.

PQE relies heavily on LDC-based configurations. Each component such as pools, meter types, rate classes, daily quantities, and charge definitions must be properly defined and mapped. These configurations work together to ensure that quote calculations are accurate and aligned with business rules.

This document explains the required setup and how each configuration contributes to the PQE workflow.

!!!note "Note"

    Each configuration referenced in this topic (such as LDC, LDC pool, rate class, and others) has a dedicated topic that provides detailed field-level information.

    This topic includes only the fields that are required for PQE configuration. For complete field descriptions and additional options, refer to the respective configuration topics (for example, **[Configure LDC](../ldcs/ldcs_configure.md)**, **[Configure LDC pool](../ldcs/pool_management/configure_pool_management.md)**, **[Configure LDC rate class](../ldcs/ldcs_rider/configure_ldcs_riders.md)**).

---

## Business benefits

* Ensures all required configurations are completed before quoting  
* Improves accuracy of PQE pricing calculations  
* Helps understand dependencies between configurations  
* Reduces errors during quote generation  

---

## Understand the configuration flow

PQE pre-configuration follows a structured sequence. Each step builds on the previous one, and missing configurations can lead to incorrect pricing or failed quote generation.

At a high level, the setup includes:

- Define LDC and its operational structure.  
- Configure rate-related attributes such as pools, meter types, and rate classes.  
- Define daily quantities and charge structures.  
- Map charges and quantities to rate classes.  
- Enable additional components such as POR if applicable.  

These configurations collectively determine how pricing components are calculated during quote generation.

---

## Configure LDC and related setup

This section covers the foundational setup required before configuring rate classes, quantities, and charges. The LDC and its related components define the operational structure that drives all downstream PQE configurations.

### Step 1: Configure LDC

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter *LDC* in the search bar.
4. Select `LDC Configuration`.
5. In the **LDC Configuration** screen, click `Create` to [add a new LDC record](../ldcs/ldcs_configure.md).  
6. Enter all mandatory fields such as LDC name, code, supply region, sales region and business unit. 
    
      ![pqe_prerequisites_1](../prospect_quote_engine/images/pqe_prerequisites_1.png)

7. Review the entered details to ensure accuracy, as this configuration will be used across multiple modules.  
8. Click `Save` to create the LDC.

The LDC acts as the base entity for all PQE configurations. All pools, rate classes, and pricing structures are defined under the selected LDC.

---

### Step 2: Configure LDC pool

After creating the LDC, configure the LDC pool to define operational grouping and pricing context.

1. Navigate to the **LDC Pool** screen.  
3. Select the LDC created in the previous step.  
2. Click `Create` to [add a new pool](../ldcs/pool_management/configure_pool_management.md) for the selected LDC. 
4. Configure the following mandatory fields:

     - Select `Primary Pipeline (Recommended)` from the dropdown.  
     - Enter `Account Number`.  
     - Enter `Account Suffix`.  
     - Enter `Description`.  
     - Select `Pool Nomination Calculation Method` from the dropdown. This defines how the system determines total gas nomination for the pool. The options are:  

         - **Manual Input**: Users manually enter nomination quantities. No system-driven calculation is applied.  
         - **Member Nom Sum**: The system calculates total nomination as the sum of all pool members’ nominations.  
         - **Multi-Point Daily Input**: Allows nomination entry at multiple delivery or receipt points on a daily basis. Useful for pools with multiple operational locations or pipelines. It provides granular control over daily gas scheduling.  

     - Select `Pool Mgmt UOM` from the dropdown. This defines the unit of measure used for pool-level calculations such as nominations and balancing.

           ![pqe_prerequisites_2](./images/pqe_prerequisites_2.png)

5. Navigate to the **Default Values** tab and configure the following fields.

     - Select `Bill Format` from the dropdown. This defines how invoices are generated. The options include:  

         - **Format v19A - Simple List by Name**: Displays charges grouped by customer name in a simple format.  
         - **Format v19B - Grouped by Marketer and LDC Charges**: Separates marketer and LDC charges for detailed visibility.  
         - **Format v19C - Contract Summary**: Provides a summarized contract-level billing view.  
         - **Format v19D - Daily Volume From Metered Usage**: Displays billing based on daily metered consumption.  

     - Select `Customer Service Rep` from the dropdown.  
     - Select `Initial Contract Status` from the dropdown.  
     - Select `Retail Billing Method` from the dropdown. This determines how billing is processed (for example, rate ready).
     - Select `Weather Zone` from the dropdown.  

6. Under **Internal Organizational Information**, configure the following:

     - Select `Acctg Group/Legal Entity` from the dropdown.  
     - Select `Business Unit` from the dropdown.  
     - Select `Default Portfolio` from the dropdown.  
     - Select `Default Strategy` from the dropdown. 

         ![pqe_prerequisites_3](./images/pqe_prerequisites_3.png) 

5. Review all entered values to ensure they align with business and operational requirements.  
6. Click `Save` to complete the pool configuration.  

The LDC pool connects operational, geographical, and pricing attributes. It is a critical dependency for rate class configuration and downstream PQE calculations.

---

### Step 3: Configure LDC meter type

Define meter types to specify how consumption is measured for the LDC.

1. Navigate to the **LDC Meter Types** configuration screen.
2. Select the LDC created in Step-1.
2. Click `Create` to [add a new meter type](../ldcs/ldc_meter_types.md).
3. Enter meter type name, and click `Save` to store the configuration.  
    
      ![pqe_prerequisites_4](./images/pqe_prerequisites_4.png) 

Meter types are later mapped to rate classes and directly influence how quantities and charges are calculated.

---

### Step 4: Configure rate class

The **LDC rate class** is a critical configuration that determines how pricing is applied to a group of customers or prospects.

1. Navigate to the **LDC Rate Configuration** screen.  
3. Select the LDC created in Step-1.  
2. Click `Create` to [add a new rate class](../ldcs/ldcs_rider/configure_ldcs_riders.md).  

4. Configure the following fields:

      - Enter `Name`.  
      - Enter `Abbreviation`.  

5. Under the **Definition** tab, configure the following:

      - Select `Usage Unit of Measure` as required (for example, Therm / MMBTU / CCF / MCF).  
      - Select `Calendar Period` as `Calendar Month` or `Mid Month/Cycles`.  
      - Select `Default Meter Type` created in the previous step.

           ![pqe_prerequisites_5](./images/pqe_prerequisites_5.png)

8. Click `Save` to create the rate class.  

Rate class acts as the central point where multiple configurations come together, including charges, quantities, and POR settings.

---

### Step 5: Configure LDC daily quantities

Daily quantities are used as inputs for pricing calculations and must be accurate.

1. Navigate to the **LDC Daily Quantity Types (DQ)** screen.  
3. Select the LDC created in Step-1.  
2. Click `Create` to [add a new daily quantity type](../ldcs/daily_quantity_types.md).  
4. Configure the following fields:

     - Enter `Name`.  
     - Enter `Abbreviation`.  
     - Select `This Value is` based on how daily quantity should be maintained:  
           - **End User Based**: Daily quantity is defined at the end user level. A single value is applied across all facilities associated with the end user. This is used when consumption is managed or estimated at a consolidated customer level.  
           - **Facility Based**: Daily quantity is defined separately for each facility. Each facility can have its own value, enabling more granular and accurate pricing calculations based on location-specific consumption.  

     - Enter `Effective Date Range` (From and To dates). This defines the validity period for the configured daily quantity type.  

5. Click `Save` to create the daily quantity type.  
     
     ![pqe_prerequisites_6](./images/pqe_prerequisites_6.png)

---

### Step 6: Configure LDC charge definition

LDC charge definitions define how different pricing components are calculated.

1. Navigate to the **LDC Charge Definition** screen.  
3. Select the LDC created in Step-1.  
2. Click `Create` to [add a new charge definition](../ldcs/charge_definition.md).

4. Configure the following fields:

      - Enter `Charge Name (As Appears on Reports)`.  
      - Enter `Order`.  
      - Enter `Effective From` date.  
      - Enter `Through` date.  

5. Under the **Charge Definition** tab, configure the following:

      - Select `This Charge is` based on how the charge should be calculated:

           - **A Flat Fee**: A fixed amount is applied without considering any variable input. This is typically used for constant charges such as service fees or fixed monthly charges. No variable selection is required.

           - **Multiplied Times a Variable**: The charge amount is calculated by multiplying a rate with a selected variable. This is used for consumption-based or usage-driven charges.

      - If **Multiplied Times a Variable** is selected, configure `Variable Type`:

           - **Not Applicable**: No variable is used. This is typically not selected when multiplication logic is required.  
           - **Maximum Storage / Storage Level**: Used when charges depend on storage capacity or utilization levels.  
           - **Penalty Terms**: Used for penalty-based charges such as overuse or imbalance penalties.  
           - **A Daily Quantity**: Uses the daily quantity (DQ) defined earlier. Commonly used for distribution or consumption-based charges.  
           - **Nomination**: Uses nominated gas quantities for charge calculation.  
           - **Deliveries**: Uses actual delivered gas volumes.  
           - **Consumption**: Uses actual consumption values for calculating the charge.  

      - Select `Specific Daily Value` when **Variable Type** is **A Daily Quantity**. This links the charge to the DQ type configured earlier.  

      - Select `This Charge is Billed` as **Daily** or **Monthly** based on billing frequency.  

      - Select `Unit Of Measure` as required. This defines the unit (for example, Dth) used in calculation.  

     ![pqe_prerequisites_7](./images/pqe_prerequisites_7.png)

6. Click `Save` to create the charge definition.

---

### Step 7: Assign LDC charges to LDC rate class

1. Navigate to the **LDC Rate Configuration** screen.  
2. Select the LDC created in Step-1. The rate class gets auto-selected.
3. Click `Assign LDC Charges to This Tariff` icon.

      ![pqe_prerequisites_8](./images/pqe_prerequisites_8.png)

4. In the **Record Selection** window:

      - Select the charge definition created in the previous step from **Available Tariff Based Charges**.  
      - Click `>` to move it to **Selected Tariff Based Charges**.  
      - Click `Accept` to save the mapping.
          
           ![pqe_prerequisites_9](./images/pqe_prerequisites_9.png)

---

### Step 8: Assign LDC daily quantities to LDC rate class

1. Navigate to the **LDC Rate Configuration** screen.  
2. Select the LDC created in Step-1. The rate class gets auto-selected.
3. Click `Assign Daily Factors to This Tariff` icon.

     ![pqe_prerequisites_10](./images/pqe_prerequisites_10.png)

4. In the **Record Selection** window:

      - Select the LDC daily quantities previous created (Step-5) from **Available Applicable Daily Factors**.  
      - Click `>` to move it to **Selected Applicable Daily Factors**.
      - Click `Accept` to save the mapping.  

           ![pqe_prerequisites_11](./images/pqe_prerequisites_11.png)

This ensures that the system uses the correct quantity values when calculating charges. 

!!! note
     **Step 7** and **Step 8** are essential because PQE calculations are driven by rate class configuration.

---

### Step 9: Configure Purchase of Receivables (POR) setup

If your business uses **Purchase of Receivables (POR)**, configure it within the [rate class](../ldcs/ldcs_rider/configure_ldcs_riders.md).

1. Navigate to the **LDC Rate Configuration** screen.  
2. Select the LDC created in Step-1. The rate class gets auto-selected.
3. Enable the `Enable POR` checkbox. This will enable the **POR** tab to the extreme right.
     
     ![pqe_prerequisites_12](./images/pqe_prerequisites_12.png)

4. Navigate to the **POR** tab and configure the POR values:

     - Click `Create` to add a new POR record.  
     - Enter `Start Date` and `End Date`.  
     - Enter `Rate %`. 
     - Enter a short comment in the `Remark` section.

         ![pqe_prerequisites_13](./images/pqe_prerequisites_13.png) 

6. Click `Save` to store the POR configuration.  

    !!!note
        Once the POR is configured in the **LDC Pricing Products** screen, the values defined in the rate class are automatically populated.

---

## Key points

* PQE pricing depends on LDC-based configurations  
* Rate class drives charge and quantity mapping  
* Charges and DQ must be assigned to rate class  
* Missing configurations can impact quote generation

---


## What's next

After completing the PQE prerequisite configurations:

- Proceed to create a prospect record in the **Prospect Quote Engine** screen.  
- Add facility details and usage information for the prospect.  
- Generate a new quote using the configured LDC pricing product.

These steps ensure that all configured components are utilized in quote calculation and validation.

---