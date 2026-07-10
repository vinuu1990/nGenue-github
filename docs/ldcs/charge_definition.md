# Configure LDC charge definition

This guide explains how to create and configure LDC charge definitions using the **LDC Charge Definition** screen in **nGenue**.

The LDC Charge Definition screen enables you to define billing charges applied by a Local Distribution Company (LDC). These charges can be fixed or variable and are used for transportation, delivery, storage, imbalance, and usage-based billing.

---

## Prerequisites

Before you configure an LDC charge definition, ensure that:

- You have permission to add or modify records in the **LDC Charge Definition** screen.
- The required [LDC](./ldcs_configure.md) is already configured.  
- The following are configured:
    - **[Business Unit](../getting_started/inbook_structure.md)**: A **Business Unit** represents a distinct operational or financial division within your organization. It is typically aligned with a legal entity or a specific line of business and is used to track financial transactions, reporting, and operational responsibilities.
    - **[Supply Region](../getting_started/supply_region.md)**: A **Supply Region** defines the geographical area where the gas is physically supplied or delivered. It is used to group customers and contracts based on their physical delivery zones.
    - **Sales Region**: A **Sales Region** represents a commercial or marketing territory used to manage and track sales activities. You can configure a new one in the **Sales Area** screen within the nGenue application.
      
    Each of these fields must be configured in their respective screens.
        
---

## Procedure to configure LDC charge definition

### Step 1: Access the LDC Charge Definition screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *LDC Charge Definition* in the search bar and select it.
    **OR**
4. Open the `LDC Configuration screen`.
5. Select an `LDC`, then click `Open LDC Charge Definitions`. 

     ![ldc_charge_definition_screen](./images/charge_definition_1.png)

5. The screen provides options to:
    - Add a new charge  
    - Edit existing charges  
    - Save or delete records 

    The LDC Charge Definition screen is opened and ready for configuration.

---

### Step 2: Create a charge definition

1. Click `Add New LDC Charge Definition Record` under **LDC Charge Detail**.
2. Enter the required fields:

    | Field          | Description         |
    | -------------- | ------------------- |
    | Charge Name    | Name of the charge  |
    | Effective From | Start date during which this charge is active.    |
    | Through        | End date            |
    | Order          | Sequence of charge processing |

3. Configure basic options:

     - Enable `Remains Constant` if applicable  
     - Enable `Print When Zero` if required  

         ![ldc_charge_definition_configuration](./images/charge_definition_2.png)

        !!!info
            1. Select the `Remains Constant` checkbox to indicate whether the charge amount remains the same over time. This is helpful for charges that do not vary with conditions like volume or time of year.
            2. Select the `Print When Zero` checkbox if you like you to force the charge to appear even if the calculated amount is zero.This is useful for audit tracking or compliance needs where every possible charge must be shown.

#### Charge Definition tab

Defines how the charge is calculated.

| Field | Description | Why this field is required? |
|------|-------------|------------|
| This Charge Is | Radio button to select how the charge will be calculated: <ul><li><b>A flat fee</b>: A fixed amount that does not vary with usage or other variables.</li><li><b>Multiplied times a variable</b>: The charge is based on a selected variable, such as usage, imbalance, or storage.</li></ul> | Defines how the charge is calculated. Critical for correct billing logic. |
| This Variable Is | Selection for what variable the charge is multiplied by, if applicable (e.g., usage, imbalance, etc.). | Links the charge amount directly to measurable operational activities. |
| Variable Type | Further specifies the type of variable the charge is based on. Available options include: <ul><li><b>A Meter Type</b>: Selects a specific meter category (e.g., daily meter, cycle meter) for charges based on meter readings.</li><li><b>Net Positive Imbalance</b>: Applies when delivered gas exceeds actual usage, resulting in a positive imbalance.</li><li><b>Net Negative Imbalance</b>: Applies when actual usage exceeds delivered gas, resulting in a negative imbalance.</li><li><b>Subscribed Balancing Service</b>: Applies charges based on the volume of balancing service that the customer has subscribed to.</li><li><b>Used Balancing Service</b>: Applies charges based on the actual balancing service volumes used during the billing period.</li><li><b>Cash Out - Sales</b>: Applies when the customer sells surplus gas to the pipeline (cash-out sales).</li><li><b>Cash Out - Purchases</b>: Applies when the customer purchases deficit gas from the pipeline (cash-out purchases).</li><li><b>Cycle Meter Read</b>: Applies charges based on meter readings taken at specific billing cycles.</li></ul> | Necessary to fine-tune how the charge should vary according to operations. |
| Pull Charge Rates from an LDC Index | Checkbox to indicate if the system should automatically pull charge rates from an external or predefined index. | Reduces manual updates and ensures that rates reflect market/regulatory updates. |
| This charge uses the following index | If pulling rates from an index, specifies which index to use. | Important for dynamic rate calculation based on external pricing changes. |
| With | Allows setting additional boundaries for the calculated charge: <ul><li><b>A minimum amount</b>: Ensures that even if the calculated amount is very low, a baseline minimum is charged.</li><li><b>A maximum amount</b>: Places an upper limit on the charge, no matter how large the variable becomes.</li><li><b>No limit</b>: No minimum or maximum is applied; the calculated charge is used as-is.</li></ul> | Prevents unreasonable charge amounts and supports contractual limits. |
| Charge Applies To | Defines the level at which the charge is applied: <ul><li><b>Individual</b>: Applies the charge to a single facility, meter, or customer account.</li><li><b>Pool</b>: Applies the charge collectively to a group of facilities or customer accounts.</li></ul> | Controls whether charges are applied at a granular level or a group level. |
| Prorate To Facilities Based On | Specifies how charges should be distributed if multiple facilities are involved. Options include: <ul><li><b>Imbalance</b>: Distribution based on imbalance volumes at each facility.</li><li><b>Usage</b>: Distribution based on the amount of usage at each facility.</li><li><b>Position</b>: Distribution based on storage position or pipeline nominations.</li><li><b>Penalty</b>: Distribution based on any penalties incurred by facilities.</li><li><b>Delivery</b>: Distribution based on the amount of gas delivered to each facility.</li><li><b>Service used</b>: Distribution based on the services (like balancing or storage) utilized by each facility.</li></ul> | Ensures fair distribution of charges across facilities based on actual usage, imbalances, or other key events. |
| This Charge Is Billed | Selection for how often the charge should be billed: <ul><li><b>Monthly</b>: Charges are billed once per month, typically at the end of the billing cycle.</li><li><b>Daily</b>: Charges are calculated and billed on a daily basis.</li></ul> | Controls the billing frequency for accurate financial tracking. |
| Unit of Measure (UoM) | Unit associated with the charge (e.g., MMBtu, Therms). | Essential for converting raw data into meaningful charge calculations. |
| This Charge Is a Cash Out | Checkbox to indicate if this charge involves a direct cash settlement instead of standard billing. Typically used for imbalance settlements. | Important for cases where financial settlement (rather than invoice) is required. |

Charge calculation logic is configured.

#### Tiering/Taxing tab

Defines pricing tiers and tax handling.

![ldc_charge_definition_taxing_tiering](./images/charge_definition_3.png)

| Field | Description | Why this field is required? |
|------|-------------|------------|
| Tiering Level | Radio button to define the number of tiers for the charge: <ul><li><b>Not Tiered</b>: No tiering applied; one single rate applies.</li><li><b>2 Tiers</b>: Two levels of rates based on thresholds.</li><li><b>3 Tiers</b>: Three levels of rates based on thresholds.</li><li><b>4 Tiers</b>: Four levels of rates based on thresholds.</li></ul> | Determines whether a single rate or multiple tiered rates are applied depending on usage or volume brackets. |
| Tiers are stepped against a | Selection to determine what basis is used to evaluate the tiers: <ul><li><b>Volume</b>: Tiers are based on absolute quantity (e.g., MMBtu, Therms).</li><li><b>Percentage</b>: Tiers are based on a percentage of a target or limit (e.g., contracted volume).</li></ul> | Controls how the system calculates tier eligibility and rate application. |
| Tiering Variable Type | Dropdown to select the operational basis used for tiering, such as: <ul><li><b>**Not applicable**</b>: No specific operational variable is tied to the tiering calculation.</li><li><b>**Maximum storage**</b>: Based on the maximum volume stored over a time period.</li><li><b>**Storage Level**</b>: Based on the storage inventory at a given point in time.</li><li><b>**Penalty Therms**</b>: Based on quantities subject to penalties due to contractual or operational violations.</li><li><b>**A Daily Quantity**</b>: Based on a quantity measured each day (e.g., daily usage, nominations).</li><li><b>**Nomination**</b>: Based on nominated quantities submitted for scheduling services (e.g., transportation, storage).</li><li><b>**Deliveries**</b>: Based on actual delivered volumes to a facility or delivery point.</li><li><b>**Consumption**</b>: Based on the end customer's or facility's actual gas consumption.</li> <li><b> Imbalance
<li><b> The End User</b></li> <li><b> # of Facilities</b></li> <li><b> # of Meter</b></li> <li><b> A Meter Type</b></li> <li><b> Net Positive Imbalance</b></li> <li><b> Net Negative Imbalance </b></li> <li><b> Subscribed Balancing Service</b></li> <li><b> Used Balancing Service</b></li> <li><b> Cash Out - Sales</b></li> <li><b> Cash Out - Purchases</b></li> </ul> | Specifies the operational quantity that determines which tier applies. Proper selection is critical to ensure accurate tier-based rate application. |
| Specific Storage Balance | (Optional) Additional filter where tiering is based on a selected specific storage balance if applicable. | Allows fine-grained control over how storage-related activities affect tiered charges. |
| Specific Daily Value | (Optional) Additional filter where tiering is based on specific daily metrics if applicable. | Supports daily-based tier calculations, such as daily nominations or usage thresholds. |
| For Tax Purposes, Treat As | Radio button to define how this charge should be treated for taxation: <ul><li><b>Marketer based charge</b>: Treated as a charge from the marketer's side for tax calculations.</li><li><b>3rd party pass through</b>: Treated as a direct pass-through of a third party’s cost, usually tax-exempt or handled differently.</li></ul> | Ensures accurate tax handling and reporting depending on the charge's nature. |

Tiering and taxation rules are configured.

#### Applicable Months/C-Days tab

Defines when the charge applies.

![months_c-days](./images/charge_definition_4.png)

|Field |Description |Why this field is required? |
|-----|-----------|----------|
|This Charge Applies During (Jan-Dec) Months | Selection for which months the charge applies.| Defines the time period during which the charge is applicable.|
|This Charge Applies To |Defines what the charge applies to: <ul><li><b>Non-critical days</b>: Refers to days with regular or non-urgent operational conditions, where no special urgency or high impact is present.</li><li><b>Critical short days</b>: Refers to days with urgent or demanding operational conditions that last for a short period, typically due to sudden surges or temporary limitations.</li><li><b>Critical long days</b>: Refers to days with critical conditions that extend over a longer duration, usually involving high demand or operational challenges that last for a prolonged period.</li></ul>|Specifies the types of days or periods to which the charge is applicable.|
|Enable All Months | Checkbox to enable all months for the charge to apply.|Enables the charge to apply throughout the entire year.|
|Disable All Months | Checkbox to disable all months for the charge to apply.|Disables the charge for the entire year.|

Applicable time periods for the charge are defined.

#### Calculation Notes tab

Add any additional information or notes as needed. This section can include clarifications, special instructions, or considerations related to the LDC charge definition. Ensure that any important details that could affect the charge calculation or application are included here for future reference.

### Step 3: Save the configuration

1. Click `Save`. 
2. The configuration appears in the **LDC Charge Selection** panel under the LDC that was selected earlier.
3. The LDC charge definition is saved successfully.

### Step 3: Save the changes

1. Click on the `Save` icon to record your LDC charge definition. Once saved, the configuration will be displayed in the **LDC Charge Selection** panel under the LDC that was selected earlier.  
2. If you need to modify the charge definition later, you can revisit the saved configuration in the panel and make any necessary adjustments. Saving the configuration ensures that the LDC charge definition is correctly applied and retained for future use.

---

### Step 4: Verify the configuration

1. Confirm that:

   - The charge appears in the list  
   - All required fields are populated  
   - Charge logic is correctly applied  

    The charge definition is verified and ready for use.


<!-- ## Example scenario

Suppose the LDC wants to charge customers based on their **daily gas usage** with a minimum charge of **$50 per month**:

- **Charge Name**: Daily Usage Charge
- **Order**: 1
- **Effective From**: 04/01/2025
- **Through**: 03/31/2026
- **This Charge is**: Multiplied Times a Variable
- **This Variable is**: Daily Usage
- **Pull Charge Rates from an LDC Index**: No
- **With**: A Minimum of $50
- **Charge Applies to**: Individual
- **Prorate to Facilities Based on**: Usage
- **This Charge is Billed**: Monthly
- **Unit Of Measure**: Dth
- **This charge is a cash out**: Unchecked -->

<!-- ## Example Scenario

In this example, the LDC wants to charge customers based on their **daily gas usage**, with a minimum charge of **$50 per month**. Here's how to configure the LDC charge:

* **Charge name**: Daily Usage Charge  
* **Order**: 1  
* **Effective from**: 04/01/2025  
* **Through**: 03/31/2026  
* **This charge is**: Multiplied times a variable  
* **This variable is**: Daily usage  
* **Pull charge rates from an LDC index**: No  
* **With**: A minimum of $50  
* **Charge applies to**: Individual  
* **Prorate to facilities based on**: Usage  
* **This charge is billed**: Monthly  
* **Unit of measure**: Dth  
* **This charge is a cash out**: Unchecked -->

!!!example "Example"

    In this example, the LDC wants to charge customers based on their **daily gas usage**, with a minimum charge of **$50 per month**. Here's how to configure the LDC charge:

    * **Charge name**: Daily usage charge
        * *Description*: Enter a descriptive name for the charge that will appear on billing reports and invoices.

    * **Order**: 1  
        * *Description*: Set the sequence in which this charge will be applied or displayed. In this case, it is the first charge applied.

    * **Effective from**: 04/01/2025  
        * *Description*: Specify the start date for when this charge becomes active.

    * **Through**: 03/31/2026  
        * *Description*: Specify the end date for when this charge is no longer applicable.

    * **This charge is**: Multiplied times a variable  
        * *Description*: Choose this option if the charge is based on a variable such as daily usage.

    * **This variable is**: Daily usage  
        * *Description*: Select or enter the variable on which the charge will be calculated. In this case, it is based on daily gas usage.

    * **Pull charge rates from an LDC index**: No  
        * *Description*: Indicate whether the charge rates should be pulled from an LDC index. If not, select ***"No."***

    * **With**: A minimum of $50  
        * *Description*: Set the minimum charge amount. This ensures the customer is charged at least $50, even if the calculated charge based on usage is lower.

    * **Charge applies to**: Individual  
        * *Description*: Specify whether the charge applies to individual customers or facilities.

    * **Prorate to facilities based on**: Usage  
        * *Description*: Choose whether the charge should be prorated to facilities based on usage. In this case, prorating is based on daily usage.

    * **This charge is billed**: Monthly  
        * *Description*: Indicate the billing frequency for this charge. In this example, it is billed monthly.

    * **Unit of measure**: Dth  
        * *Description*: Enter the unit of measure for the charge. In this case, it is in Dth (Dekatherms), a unit used to measure gas usage.

    * **This charge is a cash out**: Unchecked  
        * *Description*: Specify whether this charge is a cash-out charge. In this case, it is unchecked, meaning it is not a cash-out charge.

---



## Key points

- Charge definitions control billing calculations and financial accuracy  
- Variable-based charges depend on operational data  
- Tiering allows flexible pricing structures  
- Time-based rules ensure proper charge application  
- Proper configuration prevents billing discrepancies  

---

## Summary

The **LDC Charge Definition** screen enables you to define and manage billing charges for an LDC.

By configuring calculation logic, tiering rules, applicable periods, and validation settings, you ensure accurate billing, regulatory compliance, and consistent financial reporting in **nGenue**.

---

