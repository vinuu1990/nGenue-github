# Configure mark to market (MTM)

The **Mark to Market (MTM)** module provides financial valuation of physical and financial deals based on market prices, contractual terms, and selected reporting parameters. It enables organizations to evaluate unrealized gains and losses, assess exposure, and perform scenario analysis.

The **Mark to Market (MTM)** screen defines filters, instrument selections, and shock parameters required to generate MTM valuations. It supports drill-down capabilities and integrates deal, pricing, index, pipeline, and storage data to ensure accurate financial reporting and analysis.


<!-- The MTM module provides financial valuation of physical and financial deals based on market prices, contractual terms, and selected reporting parameters. It enables organizations to evaluate unrealized gains and losses, assess exposure, and perform scenario analysis.

The **Mark to Market (MTM)** screen defines filters, instrument selections, and shock parameters required to generate MTM valuations. It supports detailed drill-down capabilities and integrates deal, pricing, index, pipeline, and storage data to ensure accurate financial reporting and analysis. -->

---

## Prerequisites

Before you configure mark to market (MTM), ensure that:

- You have permission to access and execute the **Mark to Market (MTM)** screen  
- Relevant legal entities are configured and active  
- Required business units are set up  
- [Deal](../deal_management/quick_deal.md), [pricing](../pricing/pricing_overview.md), and index data are available and up to date  
- At least one instrument is configured, such as:  
     - [Physical](../deal_management/types_of_deal/physical_deal.md)  
     - [Physical retail](../deal_management/types_of_deal/physical_retail_deal.md)  
     - [Futures](../deal_management/types_of_deal/future_deal.md)  
     - [Swaps](../deal_management/types_of_deal/swap_deal.md) 


<!-- 1. **Access permissions:** Verify you have the necessary permissions to access and configure the MTM module.
2. **Legal entity:** Ensure the relevant legal entities are set up in the system.
3. **Business unit:** Confirm that business units aligned with financial operations are configured.
4. **Data availability:** Validate the presence of up-to-date data for deals, pricing, and indexes.
5. **Mandatory instruments:** Ensure at least one of the following instruments is configured:
    * Physical retail
    * Futures
    * Swaps
    * Storage wholesale
    * Pipeline transportation -->

---    

## Procedure to configure mark to market

### Step 1: Access the Mark to Market screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Mark to market_ in the search bar.
4. Select `mark to market (MTM)` from the results.
 
     ![Navigation_MTM](./images/MTM_1.png)

5. The **Mark to Market** screen is opened and ready for configuration.
6. The screen contains two primary sections:
    - **Mark to Market Query** – Define filters and execute the report.
    - **Mark to Market Result** – View calculated valuation results.
         
         ![MTM_sections](./images/MTM_2.png)


### Step 2: Configure mark to market query

1. In the **Mark to Market Query** section, select the required parameters:

     - Select `Legal Entity`
     - Select `Business Unit`
     - Select `Strategy`
     - Select `Reporting Date`
     - Select optional filters such as `Pipeline`, `Portfolio`, `Counterparty`, or `Location`

2. Select at least one **Mandatory Instrument**:

     - [Physical-Retail](../deal_management/types_of_deal/physical_retail_deal.md)  
     - [Physical-Wholesale](../deal_management/types_of_deal/create_deal.md)  
     - Storage Retail/Wholesale  
     - [Futures](../deal_management/types_of_deal/future_deal.md) / [Swaps](../deal_management/types_of_deal/swap_deal.md)  
     - Pipeline Transportation / Imbalances  
     - [Production Deal](../deal_management/types_of_deal/production_deal.md)  


3. (Optional) Configure **Shock Filters**:

     - Price (%)  
     - [Price Adder](../prospect_quote_engine/reference/pricing_adder_type.md)  
     - Volume (%)  
     - Volume Adder  

4. Click `Execute Mark to Market Report`.

     ![MTM_query](./images/MTM_3.png)

 5. The following fields are available:

     | Field | Description |
     |------|------------|
     | Legal Entity | Entity responsible for the deals |
     | Business Unit | Division for analysis |
     | Strategy | Financial or trading classification |
     | Reporting Date | Valuation date |
     | Pipeline | Associated pipeline |
     | End User | Final customer filter |
     | LDC | Local Distribution Company |
     | Portfolio | Portfolio grouping |
     | Deal Num | Deal identifier |
     | Retail Agmt ID | Retail agreement filter |
     | Receipt Point | Transaction location |
     | Group By / Pivot | Organizes output data |
     | Show Daily Values | Displays daily results |
     | Mandatory Instruments | Required instruments for execution |
     | Shock Filters | Simulates pricing or volume changes |

   **Result:** MTM query parameters are configured and the report is executed.

<!-- The **Mark to Market (MTM)** query section enables you to define valuation parameters and filter criteria. These selections determine which deals and instruments are included in the calculation.

After selecting the required filters and instruments, click `Execute Mark to Market Report` to generate results.

 ![MTM_query](./images/MTM_3.png)

| **Field**   | **Description**   |
|  ----  |   ------ |
| [Legal Entity](../getting_started/configure_book_structure#step-2-create-a-legal-entity)   | Select the entity responsible for the deals.   |
| [Business Unit](../getting_started/configure_book_structure#step-3-add-a-business-unit)  |  Specify the relevant division for analysis.  |
| [Strategy](../getting_started/configure_book_structure#step-5-add-a-strategy)  | Select the financial or trading strategy classification.   |
| Reporting Date   |  Define the valuation date for the report.  |
| [Pipeline](../getting_started/pipeline.md)  |  Select the associated transportation pipeline, if applicable.  |
|  End User  |  Select the associated end user to filter deals linked to a specific final customer.  |
| LDC      |  Select the Local Distribution Company to filter deals associated with that distribution entity.   |
|  [Portfolio](../getting_started/configure_book_structure#step-4-add-a-portfolio)  |  Select the portfolio to include deals assigned to a specific trading or management portfolio  |
| Deal Num | Enter or select the deal number to retrieve valuation results for a specific transaction.  |
|  Retail Agmt ID  | Filter for a specific retail agreement.   |
|  Receipt Point  | Specify the transaction receipt location.   |
|  Group By Pipeline; Pivot by Exposure Month  |  <br> - Results by pipeline in the output grid. <br> - Results summarized by exposure month across the report.  |
|  Show Daily Values  |  Displays valuation results at a daily level.  |
|  Mandatory Instruments  | At least one instrument must be selected to execute the report. Available options include: <br> - **[Physical-Retail](../deal_management/types_of_deal/physical_retail_deal.md)** : Retail demand requirements.  <br> - **[Physical-Wholesale](../deal_management/types_of_deal/create_deal.md)** : Natural gas wholesale transactions. <br> : **Storage Retail/Wholesale** : Storage-related transactions. <br> - **[Futures](../deal_management/types_of_deal/future_deal.md)/[Swaps](../deal_management/types_of_deal/swap_deal.md)** : Financial hedge instruments.  <br> - **Pipeline Transportation/Imbalances** : Transportation and imbalance costs.   <br> - **[Production Deal](../deal_management/types_of_deal/production_deal.md)** : Production-related agreements. |
|  Shock filters  |  Shock filters simulate market scenarios by adjusting pricing or volume assumptions. <br> - **Price (%)** : Applies a percentage-based price adjustment. <br> - **[Price Adder](../prospect_quote_engine/reference/pricing_adder_type.md)**: Adds a fixed amount to the price. <br> - **Volume (%)**: Applies a percentage-based volume adjustment. <br> - **Volume Adder**: Adds a fixed quantity to the volume. |

Once configured, click `Execute Mark to Market Report`. The system aggregates and calculates results in the **Mark to Market result** section. -->

### Step 3: Review mark to market results

1. View results in the **Mark to Market Result** section.

2. Use available filters and grouping options to analyze results.

3. Enable `Show Daily Values` for detailed analysis if required.

     ![MTM_result](./images/MTM_4.png)

4. The following fields are displayed:

     |  Fields  | Description  |
     | ----   | -----    |
     |  Instrument Name  | Name of the instrument linked to the deal.   |
     |  Instrument ID  |  Identifier associated with the deal instrument.  |
     | Start Date   |  Beginning of valuation period.  |
     |  End Date  |  End of valuation period.  |
     |  Buy/Sell  | Transaction direction.   |
     |  Pay/Rec  |  Indicates pay or receive position.  |
     |  Deal ID  | Unique deal identifier.   |
     | End User ID | Filters deals by specific ID |
     |  Counterparty  | Counterparty associated with the deal.   |
     |  Internal Legal Entity  | Legal entity tied to the deal.   |
     | Internal Business Unit   |  Business unit responsible for the deal.  |
     |  Portfolio  | Portfolio assignment of the deal.   |
     |  Strategy  |  Strategic grouping classification.  |
     | Pipeline   | Associated pipeline information.   |
     | Location   |  Geographic or contractual location.  |
     | Price   |  Price value applied to the deal.  |
     | Side Type | Indicates buy or sell classification.|
     | Side ID | Identifies the transaction side. |
     | Index ID   |  Identifier of the pricing index.  |
     |  Month  |  Filters results by month.  |
     |   Facility ID | Facility linked to the transaction.   |
     |  Tier ID  |  Pricing tier associated with the deal.  |
     | LDC |  Filters by Local Distribution Company. |
     | End User Name | Filters by specific end user.|
     |  Lock Date  |   Date price or volume was locked. |
     | Basis Lock Date   | Date basis was locked.   |
     | Trade Date   |  Date the trade was executed.  |
     | Index   |  Index used for pricing.  |
     | Row Area | Organizes data by: <br> 1. **Year** <br> 2. **Month**  <br> 3. **Daily Date** |

     ![MTM_bottom_grid](./images/MTM_5.png)

     **Result:** MTM valuation results are generated and available for analysis.
<!-- 
|  Volume  |  Transaction volume.  |
| Value | Displays financial valuation results. |
| Volume | Displays quantity-based metrics. | -->

   

 <!-- The mark to market result section displays calculated values based on the selected filters and instruments.

It provides:

- High-level summaries of deals, pipelines, storage, or transportation.
- Filtering by end user, receipt point, portfolio, or strategy.
- Grouping options for structured analysis.
- Daily-level visibility using the Show daily values toggle.

     ![MTM_result](./images/MTM_4.png) -->

### Step 4: Verify the configuration

After executing the report:

1. Validate records

     - Confirm that selected filters are correctly applied.
     - Verify that chosen instruments are reflected in the results grid.

2. Validate key configurations

     - Review totals in the **Value** tab.
     - Compare quantities in the **Volume** tab.
     - Drill down into a record to confirm pricing and volume calculations.

3. Investigate and resolve any discrepancies.

     **Result:** MTM configuration is validated and ready for reporting and analysis.

## Key points

- At least one mandatory instrument must be selected to execute mark to market.
- Reporting date determines valuation logic and pricing reference.
- Shock filters enable price and volume sensitivity analysis.
- Daily view provides granular exposure analysis.
- The module integrates deal, pricing index, storage, and transportation data.
- Drill-down functionality supports audit and reconciliation.
- Accurate deal configuration directly impacts valuation results.

## Summary

The **Mark to Market (MTM)** screen provides a centralized valuation framework for physical and financial transactions. By configuring query filters, selecting instruments, and applying shock scenarios, users can generate accurate exposure reports.

Proper configuration ensures reliable unrealized valuation reporting, improved risk visibility, and alignment between operational data and financial analysis within nGenue.





<!-- 
### Step 1: Navigate to Internal MTM screen

1. Log in to the **nGenue** application.
2. Click the **Search** icon and type *MTM* in the search bar.
3. Double-click **MTM** in the search results to open the **Mark to market** screen.
![Navigation_MTM](./images/MTM_1.png)
4. The next screen has two main sections: **Mark to market query**, and **Mark to market result**.
![MTM_sections](./images/MTM_2.png)

#### Mark to market query

The **Mark to market query** section enables detailed analysis by providing comprehensive filters and essential parameters for accurate data representation. You can customize their view based on criteria like legal entity, business unit, pipeline, or via deal number. 

Key instruments, including physical retail, futures, or swap deal must be selected to populate data. Shock filters allow scenario testing by adjusting price or volume variables. The table below describes the available fields and their functions:

| Fields      | Description                          |
| ----------- | ------------------------------------ |
|Legal entity | Select the entity responsible for the deals.|
|Business unit | Specify the relevant division for analysis. |
|Strategy | Select the financial approach or investment plan.|
|Reporting date | Define the date for which the MTM report will be generated.|
|Pipeline | If applicable, select the transportation mode (e.g., physical, transportation).|
|End user and LDC| Include retail and Local distribution company data.|
|Portfolio and deal number | Focus on specific portfolios or transactions.|
|Retail agreement ID | Filter for specific retail agreements. |
|Receipt point | Specify the transaction receipt location. |
|Group By | Organize data by specific criteria such as portfolio or strategy. |
|Show daily values | Displays transaction data daily. |
|Mandatory instruments | To display data, at least one of the following instruments must be selected. These are essential for running the module. The following options are available: <br> 1. **Physical retail:** Retail demand requirements.<br>2. **Physical wholesale:** Captures natural gas deals. <br>3. **Storage retail/wholesale:** Represents storage transactions. <br>4. **Futures/saps:** Financial hedging instruments. <br> 5. **Pipeline transportation/imbalances:** Tracks costs and allocations. <br>6. **Production deals:** Tracks production-related agreements. |
|Shock | Simulate market scenarios by applying adjustments. The following filters are available: <br>1. **Price (%):** Simulates price changes.<br>2. **Price adder:** Adds a fixed value to the price. <br>3. **Volume (%):** Adjusts volume percentage.<br>4. **Volume adder:** Adds a fixed quantity to the volume. |

Once all filters and instruments are selected, click on the **Execute mark to market report** button to generate the data. This report aggregates, calculates, and displays relevant information for thorough analysis in the **Mark to market result** section.
![MTM_query](./images/MTM_3.png)

#### Mark to market result

The **Mark to market result** section displays an overview of the selected data based on the filters applied in the **Mark to market query** section and provides deeper insights into the data such as:

1. A high-level summary of the configured deals, pipelines, storages, or transportations.
2. Display data for a specific end user or receipt point.  
3. Group by additional criteria like business unit or strategy.  
4. View daily values or compare financial impacts using the **Show daily values** toggle.

The table below describes the available fields and their functions:  

| Fields      | Description                          |
| ----------- | ------------------------------------ |
|Instrument ID | The ID associated with the deal's instrument.|
|End date | Specifies the end date for the data range. |
|Buy/sell | Filters based on transaction type.|
|Pay/rec | Indicates pay or receive status. |
|Internal legal entity | Filters by the legal entity tied to the deal|
|Strategy| Defines the strategic grouping.|
|Location | Filters data based on location criteria. |
|Price | Allows filtering by specific price values or ranges. |
|Side ID | Identifies the buy/sell side. |
|Index ID | Filters data based on the associated index. |
|Month | Limits data to a specific month. |
|Facility ID | Filters by the facility ID linked to the deal |
|Tier ID | Targets specific pricing tiers. |
|LDC | Filters by the Local Distribution Company. |
|End user name | Narrows results to specific end users. |
|Lock date | Filters by dates when pricing or volume was locked. |
|Basis lock date | Filters by the date basis was locked. |
|Trade date | Filters based on the trade execution date. |
|Index | Specifies the index used in the deal. |
|Start date | Specifies the start date for the data range. |
|Instrument name | Filters data by the instrument's name. |
|Counterparty | Limits results to specific counterparties. |
|Internal business unit | Filters by the business unit handling the deal. |
|Portfolio | Groups data based on the selected portfolio. |
|Pipeline | Displays pipeline-specific data |
|Deal ID | Shows data filtered by the specific deal ID. |
|Side type | Highlights whether the data is related to the buy or sell side. |
|Row area | Organizes data based on temporal and hierarchical criteria:<br>1. **Year:** Groups data by year.<br>2. **Month:** Groups data by month. <br>3. **Daily date:** Provides a daily breakdown of data. |

These configurable areas in the **Mark to market result** section enable detailed data analysis and offer flexibility for visualizing results based on various parameters and hierarchical structures.

Finally, the **Value** and the **Volume** tabs represent the financial value and the volume metrics for the selected filters.
![MTM_result](./images/MTM_4.png)

A detailed breakdown of specific entries or records selected from the **Mark to market result** section is seen at the bottom of the page. It provides in-depth insights, supports drill-down functionality for transaction-level analysis. 

Additionally, it allows seamless navigation by redirecting you to the associated deal, pipeline, storage, or transportation entry. Clicking on a record in the **Mark to market result** section redirects you to the corresponding deal or associated instrument, ensuring seamless access to its detailed information.
![MTM_bottom_grid](./images/MTM_5.png)

--- -->

## Example scenarios

### <u>Scenario 1</u>

To illustrate the workings of the MTM within the nGenue application, consider a sample scenario involving the following parameter:

1. **Deal type:** A physical NG deal.
2. **Deal period:** 11 January, 2024 to 12 December, 2024
3. **Volume:** `1,000 CC Dth`
4. **Volume period:** Daily
5. **Pricing period:** Daily.

The deal includes two distinct **physical pricing** tiers, one applicable to the month of **November** and the other to **December.** These tiers allow for specific configurations that align with different time frames during the deal’s term.  

For the **November** tier, the daily volume of `1,000 CC Dth` accumulates over `30 days`, resulting in a total volume of `30,000 CC Dth` for the month.

The **Index value** for **November** is configured at `$1.25`. To calculate the financial value for November, the total volume is multiplied by the Index value: <br>
`30000 CC Dth * $1.25 = $37,500`

This amount, `$37,500`, represents the financial side for the month of **November,** based on the deal's configured parameters and pricing structure. 

Such detailed configurations, including daily pricing and tiered structures, enable precise data calculations and financial assessments within the MTM module. This ensures accurate reporting and a comprehensive view of deal performance.

The financial value calculated for the **November** tier of the deal **(Deal Number = 1)** is seamlessly reflected in the Mark-to-Market (MTM) module.

For instance, the calculated financial total of `$37,500` (derived from the daily volume of 30000 CC Dth multiplied by the Index value of `$1.25` index value) will be visible in the MTM under the relevant deal parameters. This ensures that all financial metrics associated with the deal are accurately represented, allowing for thorough analysis and reporting.

 ![MTM_scenario_1](./images/MTM_6.png)

### <u>Scenario 2</u>

Consider a different scenario where both **price (%)** and **volume (%)** are increased by **5%.** The adjustments and resultant calculations are as follows:

#### Price Adjustment

1. The original price is `$1.25`.  
2. A 5% increase in price is calculated as `5% of $1.25 = $0.0625`.
3. The adjusted price becomes `$1.25 + $0.0625 = $1.3125`. 

#### Volume Adjustment

1. The original volume is `30,000 CC Dth`.
2. A 5% increase in volume is calculated as `5% of 30,000 CC Dth = 1,500 CC Dth`.
3. The adjusted volume becomes `30,000 CC Dth + 1,500 CC Dth = 31,500 CC Dth`.

#### Final Value

The adjusted price `($1.3125)` is multiplied by the adjusted volume `(31,500 CC Dth)` to calculate the total value: 

`$1.3125 × 31,500 CC Dth = $41,344`

 ![MTM_scenario_2](./images/MTM_7.png)

This scenario illustrates how shock filters dynamically impact pricing and volume, providing valuable insights into potential financial outcomes.

---
