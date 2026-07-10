# Configure rates and tariff

This guide explains how to configure pipeline tariff structures, including charge definitions, rate schedules, and fuel and rate data in nGenue.

Accurate configuration ensures correct nomination validation, settlement calculations, fuel loss allocation, and financial reporting. The rates and tariff configuration is managed in **PZL Configuration** screen.

The rates and tariff configuration in **nGenue** is managed within the **PZL Configuration** screen. This setup defines charge structures, rate schedules, and detailed fuel and rate data that collectively drive settlement and valuation processes.

---

## Prerequisites

Before you configure rates and tariff, ensure that:

- You have permission to add or modify records in the **PZL Configuration** screen.
- The associated **[pipeline](./configure_pipeline.md)**, **[zones](./configure_pipeline.md#step-3-create-a-pipeline-zone)**, and **[locations](./configure_pipeline.md#step-4-create-a-pipeline-location)** (points, interconnects, citygates) are configured.
- All applicable charges (transportation, storage, balancing, etc.) are identified.
- **[Rate schedule](./configure_rates_tariffs.md#step-3-setup-rate-schedules)** requirements are defined for firm and interruptible services.

---

## Procedure to configure rates and tariff

### Step 1: Access the PZL Configuration screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *PZL configuration* in the search bar.
4. Select `PZL Configuration` from results.
5. Navigate to the `Supporting Pipeline Configuration and Rates` section.

    !!!info
         When building tariff information for a [new pipeline,](./configure_pipeline.md) start by defining the charge definitions, including settlement types and parameters. Then, configure the rate schedule by adding charge definitions to specific rate schedules. Finally, populate the fuel and rates tab with the necessary fuel rates and associated rate schedule charges.

6. The rates and tariff configuration is managed across three tabs.

     ![three_tabs](./images/rates_and_tariff_2.png)

     The PZL Configuration screen is opened and ready for rate configuration.

    |Rate Schedules | Fuel and Rates | Charge Definitions |
    |--- |--- |---|
    | 1. This tab is essential for defining rate schedules based on the pipeline services for transport, storage or other pipeline offerings.<br><br> 2. Specify the rate schedule according to the applicable pipeline tariff and contract. Capture effective start and end dates. | 1. Captures the detailed fuel and rate information.<br><br>2. Input the applicable charges for each service offering or transaction.<br><br>3. Specify fuel rates to account for transportation losses or adjustments.<br><br>4. Enter rates for accurate settlement calculations. |1. Focuses on establishing charge parameters critical for settlement and nomination calculations.<br><br> 2. Define the charge categories, such as commodity charges, pipeline fees, or additional tariffs charges.<br><br> 3. Specify the settlement type to ensure proper allocation and calculation of charges. |

---

### Step 2: Define the charge definitions

Charge definitions establish how costs are calculated and applied during nominations and settlements.
This determines when a charge is applied seasonally, against usage, as a fixed fee, as part of storage or transport, etc.

To add a new charge definition, follow the below steps:

1. Click `Add New Charge Definition`. 

     ![add_new_charge](./images/rates_and_tariff_1.png)

2. The **Pipeline Charge Definition** screen opens. <br> This screen allows you to define, manage, and categorize pipeline charges related to transportation, storage, fuel, imbalance, and settlement activities. These charge configurations guide the system in calculating operational costs, applying tariff-based fees, interpreting seasonal or percentage-driven charges, and determining settlement behavior for nominations and daily transactions.
    
    !!! Info "Alternative way to access the **Pipeline Charge Definition** screen"
        You can also access this screen by searching for *Pipeline charge* in the nGenue home screen search bar. Double-click `Pipeline Charge Definition` from the search results to navigate directly to the screen.

3. The next screen is divided into two sections: **Pipeline Charge Listing** and **Pipeline Charge Setting**.
     * The **Pipeline Charge Listing** section enable you to quickly filter specific charges definition assigned to a pipeline.
     * The **Pipeline Charge Setting** section supports a range of functionalities, including rate multipliers, seasonal adjustments, and account overrides. You can define settlement types and charge classifications, as well as configure complex charge structures like percentage-based rates, fuel loss adjustments, and fixed or daily charges.
    
         ![add_new_charge_definition_section](./images/rates_and_tariff_3.png)

#### Configure charge settings

In the **Pipeline Charge Setting** section, fill in the below details:

1. Enter the *descriptive name* of the charge (example, “Fuel Loss Charge”, “Storage Injection Fee”) and a *unique identifier* in the `Charge Name` and `Code` fields, respectively.
    
    !!!example "Example"

         If the charge name is **"ABC charge,"** the code could be **"ABCC"**. <br>
         - `Charge Name` (descriptive name)  <br>
         - `Code` (unique identifier)


2. The `ID` is system-generated after saving the charge which cannot be edited.
3. Select `Pipeline`. 
4. The **Pipeline** dropdown is set to default to the pipeline chosen in the **PZL Configuration** screen.
5. Enter `Start Date` and `End Date`. This dates captures when the charge definition is used by the pipeline, not the time of a specific published rate.  This allows for charges to be added or deprecated if required by pipeline tariff rate case changes.
6. Select `Calculate Rate X` multiplier if applicable. **Calculate Rate X** allow you to define and configure a specific calculation formula for a charge. This feature enables the system to dynamically compute the rate based on predefined parameters such as volume, distance, percentage, or fixed values, ensuring accurate and automated billing for various transactions. The following multipliers are available in the dropdown:

        | Field | Description |
        |---|---|
        | Receipt Volume                        | Total gas volume received into the pipeline. Used for receipt-based charges.      |
        | Delivered Volume                      | Total quantity delivered from the pipeline. Used for delivery-side fees.          |
        | Fuel Volume                           | The fuel quantity used during operations; often tied to fuel loss charges.        |
        | Injected Volume                       | Storage injection quantity. Basis for injection fees.                             |
        | Withdrawn Volume                      | Storage withdrawal quantity. Basis for withdrawal fees.                           |
        | Date-Based Fuel Rate                  | A seasonal or date-dependent fuel rate value.                                     |
        | Maximum Daily Quantity                | The highest daily transportable volume; often used for demand-based reservations. |
        | Maximum Daily Storage Quantity        | Represents the max allowed storage injection/withdrawal capacity daily.           |
        | Date-Based Pipeline Rate Value        | Allows use of a calendar-based pipeline rate table.                               |
        | Storage Balance                       | Current storage inventory. Useful for capacity-based charges.                     |
        | Cashout Volume Excess Storage Balance | Volume exceeding storage limits, subject to cashout penalties.                    |
        | Specific Volume                       | A manually input or user-defined volume parameter.                                |
        | Applicable MDIQ                       | Maximum Daily Injection Quantity allowed under contract.                          |
        | Applicable MDWQ                       | Maximum Daily Withdrawal Quantity allowed under contract.                         |
        | Storage Burn                          | Gas consumed directly from storage during operations.                             |
        | Planned Storage Percentage            | Percentage-based fee applied on planned storage targets.                          |
        | Authorized Overrun                    | Volumes exceeding contracted limits under tariff rules.                           |
        | None / Use Input Amount               | A flat-rate or manually entered fee.                                              |
        | Storage Transfer                      | Gas transferred between storage accounts or partners.                             |
        | Storage Imbalance                     | Variance between scheduled and actual storage volumes.                            |
        | Used Capacity Release                 | Portion of capacity released and utilized.                                        |
        | Purchased Capacity Release            | Purchased capacity under a release program.                                       |
        | Wellhead Production                   | Raw production gas volume measured at wellhead.                                   |
        | Wellhead Volume After Fuel            | Net wellhead volume after accounting for fuel burn.                               |

7. The **Selected Pipeline Storage Type** option becomes relevant or applicable only when you are configuring a charge that pertains to storage operations.

    !!!example "Example"
         Charges like storage injection fees, withdrawal fees, or storage capacity charges fall under storage-related charges. If you are working with non-storage charges, such as transportation or fuel charges, this field will not have any impact or relevance.

8. Choose the `Settlement Item Type` from the dropdown:

    | Field | Description |
    |---|---|
    | Physical Sale | Represents the sale of physical natural gas or commodities delivered at a specified location. |
    | Physical Purchase | Represents the purchase of physical natural gas or commodities from a supplier at a specified location.|
    | Pipeline Charges | Charges incurred for the transportation of gas through a pipeline, such as fuel, demand, or reservation fees.|
    | Broker Fees | Fees charged by brokers for facilitating commodity trades or transactions. |
    | Futures Sale | Represents the sale of futures contracts for natural gas or related commodities on a trading platform.|
    | Futures Buy | Represents the purchase of futures contracts for natural gas or related commodities. |
    | Swap Buy | Represents entering into a swap agreement as a buyer to lock in a price for a commodity. |
    | Swap Sale | Represents entering into a swap agreement as a seller to lock in a price for a commodity.|
    | Option Buy| Represents the purchase of an options contract, giving the right to buy or sell a commodity at a set price.|
    | Option Sale | Represents the sale of an options contract, granting the buyer the right to buy or sell at a set price.|
    | Fees | General charges or costs associated with transactions, such as service fees or transaction costs.|
    | Triggers | Specific conditions or thresholds that initiate a predefined financial or operational action. |
    | Production purchase | Represents the purchase of natural gas directly from production sources, such as wellhead gas. | 

9. The **Override CR/DR Account** field allows you to specify a custom credit (CR) or debit (DR) account for a particular transaction. This field is used when the default account assignment needs to be replaced with a specific account due to unique business requirements or scenarios. By overriding, you can ensure that the transaction is posted to the correct account as per their operational needs.

10. Additional checkboxes:
    * **Seasonal Rates Apply**: Indicates that the rate varies based on the season or specific time periods.  
    * **Rate is a Percentage**: Specifies that the rate is calculated as a percentage, typically used for fuel-related charges.  
    * **Rate is a Fuel Loss**: Identifies the rate as related to fuel loss during transportation or operations.  
    * **Rate is Fixed Monthly**: Indicates that the rate remains constant on a monthly basis, irrespective of volume or other factors.  
    * **Common Storage/Transport Charge**: Determines whether the charge appears in dropdowns for selection across storage or transportation categories.  
    * **Rate is Daily**: Specifies that the rate is calculated and applied on a daily basis.  

11. `Save` the configuration.
12. Once configured, use the `Configure Nomination Charge Types` button to assign relevant charge type codes (NAESB standard or otherwise) to the defined charge to determine when a charge will apply to a nomination. Use the **<** and **>** key to move the charge type from the list on the left to the selected list on the right or vice versa.

    ![configure_nomination_charge_type](./images/rates_and_tariff_4.png)

13. Click `Accept`.

    ![configure_nomination_charge_type_acceptance](./images/rates_and_tariff_5.png)

    **Result:** The charge definition is created and available for rate schedule configuration.

14. Upon completing the process and saving the changes, the charge will be included in the listing panel of the **Charge Definition** screen.

---

### Step 3: Setup rate schedules

**Rate schedules** group applicable charges and define how tariffs are applied. These would include both firm and interruptive services for transportation, storage, park and loan and other pipeline services.

1. Go to `Rate Schedules` in **Supporting Pipeline Configuration and Rates** section.
2. Click `Add New Rate Schedule Record`.

     ![add_new_storage_type](./images/rates_and_tariff_6.png)
    
    !!! note "Note"

        Whenever you create or configure a new pipeline, a rate schedule is created by default. However, you can edit the details or delete the records as per your need.

3. Enter below details:
    1. `PIPELINE_RATE_SCHEDULE_ID`: This is auto-generated once you save the configuration.
    2. `Name`: Give a name to the rate schedule.
    3. `Code`: Give an abbreviation to the rate schedule name.
    4. `Firm/Int`: Drop-down to select firm or interruptible (IT).
    5. `Start Dt/End Dt`: Start and end date associated with the application of the schedule itself (not the individual rates).  End date is not mandatory.
    6. `Schedule Type`: This is used for categorizing transport and storage.

4. Click `Save`.
5. Assign charge definitions using the **Pipeline Charge** button in the **Charge Definition** screen.

    ![pipeline_charge_selection](./images/rates_and_tariff_7.png)

---

### Step 4: Setup fuels and rates

The **Fuel and Rates** tab is the final step in building out the rate schedules. This tab captures the applicable charges (including in-kind fuel) that is updated each time a new rate is published by the pipeline. It allows users to input charges for various services or transactions, specify fuel rates to account for transportation losses, and applicable rates for precise settlement calculations.

The **Fuel and Rates** tab contains three sub-tabs:

1. *Pipeline Charges Rate Data*
2. *Test Rate Calculations*, and
3. *Rate Matrix.*
    
     ![fuel_rate_screen](./images/rates_and_tariff_8.png)

---

#### Pipeline Charges Rate Data tab

This tab provides two core functionalities, filtering existing rates and manage rates. There are different filters available to refine the rate record. You can filter via:

1. **Date Range:** Specify the period for rate applicability.
2. **Rate Schedule(s):** Select one or multiple rate schedules.
3. **Charges:** Filter by specific charges.
4. **Filter by Zone:** Narrow results based on zones.
5. **Filter by Location:** Select specific locations for the rates. 
6. **Filter by Rate Path Type:** Choose the rate path type for detailed filtering.
     
     ![pipeline_charge_rate_data](./images/rates_and_tariff_9.png)

    Once the desired filters are set, click `Load Rates` to display the filtered rates.

    Use the **Add** or **Edit** button located under the filter section to manage rates. Configured rates are then displayed in the grid with relevant details.
    Use the **Add** or **Edit** button located under the filter section to manage rates. Configured rates are then displayed in the grid with relevant details.
 
     ![add_edit_pipeline_charge_rate](./images/rates_and_tariff_10.png)


#### Configure rate details 

**To create a new rate:**

1. Click `Add` to create a new rate.
2. Select `Rate Path Type` from the dropdown list. 
    * **AllPts>DP: All points to one delivery point**
        * Indicates that charges apply for transporting natural gas from all receipt points to a single, specific delivery point.
        * **Use case**: When a system collects gas from multiple sources and delivers it to one endpoint.
    * **AllStgPnts:  All storage/pooling points**
        * Refers to charges or transactions associated with all designated storage or pooling points in the system.
        * **Use case**: When gas is temporarily stored or aggregated at specific points before delivery.
    * **AllZ>DZ: All zones to delivery zone**
        * Covers the transportation of gas from multiple zones (regions) to a single delivery zone.
        * **Use case**: Aggregating gas from various regions to deliver to a unified zone.
    * **Global**
        * A universal charge applied to all transactions in the system.
        * Includes charges like **ACA (Annual Charge Adjustment)** or other system-wide fees.
    * **P>P: Point to point**
        * A direct transaction or transportation charge for moving gas from one specific point to another.
        * **Use case**: Transporting gas between two fixed locations without intermediate stops.
    * **RP>AllPts: Receipt point to all points**
        * Indicates the transportation of gas from a single receipt point to all possible delivery points in the network.
        * **Use case**: Distribution from one entry point to multiple delivery destinations.
    * **PR>DZ: Receipt point to delivery zone**
        * Covers the transportation of gas from a specific receipt point to a designated delivery zone.
        * **Use case**: When gas from a single source is allocated to an entire delivery region.
    * **RP>AllZ: Receipt zone to all zones**
        * Charges apply for transporting gas from a receipt zone to all other zones in the network.
        * **Use case**: Broad distribution from one region to multiple other regions.

3. Define the category of rate from the `Rate Types` dropdown:

    * **Standard:** Often called the maximum rate as defined by the tariff.
    * **Discounted:** Discounted rate off the maximum rate.  Often for a specific amount of time.
    * **Negotiated:** Applies to a specific contract
    * **Override:** Temporary rate to apply to a single rate path for a short amount of time.

4. `Start/End Date`: Sets the effective period for the rate.

    !!! note "Note"
        End Date must populate only when a new rate applies.

5. **Peak/Off-Peak Rate:** Rate applied during periods relating back to the periods defined for the pipeline.
6. **Rate Schedule:** Lists [rate schedules](./configure_rates_tariffs.md#step-3-setup-rate-schedules) defined for the selected pipeline.
7. **Charge Type:** Lists defined [charge type definition](./configure_rates_tariffs.md#step-2-define-the-charge-definitions) associated with the selected Rate Schedule.
8. **Receipt/Delivery Zone:** Specifies the zones for receipt and delivery if applicable.
9. **Receipt/Delivery Location:** Indicates specific locations for the transaction if applicable.<br>
     
     ![add_pipeline_charge_rate](./images/rates_and_tariff_11.png)

10. You can choose to save the defined rate and continue adding a new rate or simply `Save and Close`. Once closed the charge details are listed in the **Fuels and Rates > Pipeline Charges Rate Data** tab.
     
     ![preview_pipeline_charge_rate](./images/rates_and_tariff_12.png)

     The rate is created and available for settlement calculations.

---

#### Test Rate Calculation tab

1. The **Test Rate Calculations** tab will allow you to verify the effective rates based on the charges configured in the Pipeline Charges Rate Data. You can input specific details and calculate the effective rate for accuracy before applying it to transactions.
2. Click `Calculate Effective Rate` to generate the results in the **Effective Source** and **Effective Rate** fields.
 
 ![test_rate_calculation](./images/rates_and_tariff_13.png)

 The system calculates the effective rate for validation.

--- 

#### Rate Matrix tab

The **Rate Matrix** tab utilizes the required filters to quickly create rate records based on the receipt and delivery types (location, zone, etc.).  Please note that all filters must be selected to utilize this feature.
 
 ![rate_matrix](./images/rates_and_tariff_14.png)

 **Result:** Rates are created based on selected receipt and delivery combinations.

!!! note "Note"
    The **Rate Path Type** filter must align with the charge definition type in order to enter and save rates.must match the charge definition type to enter and save rates.

---

## Key points

- Charge definitions drive settlement and nomination logic  
- Rate schedules organize charges by service type  
- Fuel and rates define actual pricing and loss calculations  
- Rate validation ensures accurate settlement outcomes  
- Proper configuration ensures compliance with tariff rules

---

## Summary

The rates and tariff configuration within the **PZL Configuration** screen establishes the foundation for accurate settlement, nomination validation, fuel calculations, and financial reporting.

By correctly configuring charge definitions, rate schedules, fuel and rates, organizations ensure compliance with tariff structures, proper charge allocation, and accurate downstream valuation and accounting processes.

---