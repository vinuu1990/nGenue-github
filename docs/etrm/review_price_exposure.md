# Review price exposure

The **Price Exposure** provides an analytical interface to identify and quantify volumes exposed to market price fluctuations. It consolidates exposure data from physical and financial deals and helps assess how sensitive a portfolio or position is to changes in commodity prices.

Monitoring price exposure is essential for managing financial risk, evaluating hedge effectiveness, and understanding the impact of market movements on realized and unrealized margins.

The **Price Exposure** screen allows users to filter and analyze exposure data by instrument, location, counterparty, portfolio, and other business dimensions.

---

## Prerequisites

Before you review price exposure, ensure that: 

- You have permission to add or modify records in the Price Exposure screen
- Required master data such as [LDC](../ldcs/ldcs_overview.md), [End User](../getting_started/end_users/overview.md), [Counterparty](../getting_started/counterparty/counterparty.md), [Deal Management](../deal_management/overview.md), [Index Curve Definition](../etrm/configure_indices_and_curves.md), [PZL](../getting_started/configure_pipeline.md), and [Price Agreement](../getting_started/end_users/add_price_agreement.md) are properly configured
- The following components are fully configured in the [Internal Book Structure](../getting_started/configure_book_structure.md):
    - [Legal Entity](../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) 
    - [Business Unit](../getting_started/configure_book_structure.md#step-3-add-a-business-unit)
    - [Portfolio](../getting_started/configure_book_structure.md#step-4-add-a-portfolio)
    - [Strategy](../getting_started/configure_book_structure.md#step-5-add-a-strategy)

## Procedure to review price exposure

### Step 1: Access the price exposure screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Price exposure_ in the search bar.
4. Select `Price Exposure` from the results.
 ![price_exposure_nav](../etrm/images/price_exposure_nav.png)

5. The **Price Exposure** screen opens.
6. The screen contains two primary sections:
    - **Exposure Query** – Define parameters and filters to run the report.
    - **Exposure Result** – Displays calculated exposure data based on selected criteria.
     ![price_exposure_screen](../etrm/images/price_exposure.png)

### Step 2: Configure and execute exposure query

1. In the **Exposure Query** section, select the required parameters:

    - Select `Legal Entity`
    - Select `Business Unit`
    - Select `Strategy`
    - Select `Reporting Date`
    - Select optional filters such as `Pipeline`, `Portfolio`, `Counterparty`, or `Location`

2. Select at least one **mandatory instrument**:

    - Physical-Retail
    - Physical-Wholesale
    - Storage Retail/Wholesale
    - Futures / Swaps
    - Pipeline Transportation / Imbalances
    - Production Deal

3. (Optional) Configure layout settings under **View As Layout Configuration**:

    | **Field**   | **Description**   |
    |  ----  |   ------ |
    | Layout Name	| Select a saved report layout  |
    | Public/Private |	Define layout visibility  |
    | Select Layout	| Apply predefined filters and column configurations  |

4. Click `Execute Exposure Report`.

    ![execute_exposure_query](../etrm/images/execute_exposure_query.png)

5. The following fields are available:

    | Field | Description |
    |------|------------|
    | Legal Entity | Entity for exposure calculation |
    | Business Unit | Unit for analysis |
    | Strategy | Strategy classification |
    | Reporting Date | Valuation reference date |
    | Pipeline | Associated pipeline |
    | End User | End user filter |
    | LDC | Local Distribution Company |
    | Portfolio | Portfolio grouping |
    | Deal Num | Deal identifier |
    | Retail Agmt ID | Retail agreement reference |
    | Receipt Point | Location filter |
    | Counterparty | Counterparty filter |
    | Group By / Pivot | Defines aggregation and summarization |
    | Show Daily Values | Displays daily-level exposure |
    | Instruments | Required instruments for report execution |

    **Result:** Exposure query is executed and exposure records are generated based on selected filters.

<!-- In the **Exposure Query** section, complete the required fields to define the scope and parameters of the exposure report. At least one key instrument must be selected to display data.

| **Field**   | **Description**   |
|  ----  |   ------ |
| [Legal Entity](../getting_started/configure_book_structure#step-2-create-a-new-legal-entity)   | Select the legal entity for which exposure is calculated.   |
|  [Business Unit](../getting_started/configure_book_structure#step-3-add-a-business-unit-to-the-legal-entity)  |  Select the business unit for exposure analysis.  |
|  [Strategy](../getting_started/configure_book_structure#step-5-add-a-strategy)  | Select the strategy to review exposure under a specific strategy.   |
| Reporting Date   |  Specify the as-of date for exposure calculation.  |
|  [Pipeline](../getting_started/pipeline.md)  |  Select the associated pipeline to analyze transportation-related exposure.  |
|  [End User](../getting_started/end_users/overview.md)  |  Select the end user to filter exposure records.  |
| [LDC](../ldcs/ldcs_overview.md)      |  Select the Local Distribution Company associated with exposure.   |
|  [Portfolio](../getting_started/configure_book_structure#step-4-add-a-portfolio)  |  Select the portfolio to review aggregated exposure.  |
| Deal Num | Enter the deal number to retrieve exposure for a specific deal.  |
|  Retail Agmt ID  | Enter the retail agreement reference number to filter results.  |
|  Receipt Point  | Select the receipt point for location-specific exposure.   |
| Counterparty | Displays list of counterparties |
|  Group By Pipeline; Pivot by Exposure Month  |  <br> - Results by pipeline in the output grid. <br> - Results summarized by exposure month across the report.  |
|  Show Daily Values  |  Displays valuation results at a daily level.  |
|  [Instruments](../deal_management/types_of_deal/create_deal.md)  | At least one instrument must be selected to execute the report. Available options include: <br> - **Physical-Retail** : Retail demand requirements.  <br> - **Physical-Wholesale** : Natural gas wholesale transactions. <br> : **Storage Retail/Wholesale** : Storage-related transactions. <br> - **Futures/Swaps** : Financial hedge instruments.  <br> - **Pipeline Transportation/Imbalances** : Transportation and imbalance costs.   <br> - **Production Deal** : Production-related agreements. | -->

<!-- > View As Layout Configuration 

| **Field**   | **Description**   |
|  ----  |   ------ |
| Layout Name | Select the saved report layout name. |
| Public/Private | Define layout visibility as Public or Private. |
| Select Layout | Select an existing saved layout to automatically apply predefined filters and column arrangements. | -->

<!-- After defining filters and [instruments](../deal_management/types_of_deal/create_deal.md), click `Execute Exposure Report` to display the exposure records.

 ![execute_exposure_query](../etrm/images/execute_exposure_query.png) -->

### Step 3: Review exposure result

1. Review results in the **Exposure Result** section.

2. Use drag-and-drop functionality to rearrange columns and customize the view.

3. Select a record to view additional details.

    ![exposure_result](../etrm/images/exposure_result.png)

4. The following fields are displayed:

    |  **Fields**  | **Description**   |
    | ----   | -----    |
    |  Instrument Name  | Name of the instrument linked to the deal.   |
    |  Instrument ID  |  Identifier associated with the deal instrument.  |
    | Start Date   |  Beginning of valuation period.  |
    |  End Date  |  End of valuation period.  |
    |  Buy/Sell  | Transaction direction.   |
    |  Pay/Rec  |  Indicates pay or receive position.  |
    | End User ID | Identifier of the associated end user. |
    |  Deal ID  | Unique deal identifier.   |
    |  Counterparty  | Counterparty associated with the deal.   |
    |  Internal Legal Entity  | Legal entity tied to the deal.   |
    | Internal Business Unit   |  Business unit responsible for the deal.  |
    |  Portfolio  | Portfolio assignment of the deal.   |
    |  Strategy  |  Strategic grouping classification.  |
    | Location   |  Geographic or contractual location.  |
    | Side Type | Indicates buy or sell classification.|
    | Side ID | Identifies the transaction side. |
    |  Month  |  Filters results by month.  |
    |  Facility ID | Facility linked to the transaction.   |
    |  Tier ID  |  Pricing tier associated with the deal.  |
    | LDC |  Filters by Local Distribution Company. |
    | Index Group | Index grouping associated with the deal. |
    | Pipeline   | Associated pipeline information.   |
    | Index   |  Pricing index used in the deal.  |
    | Year | Year of the transaction. |
    | Exposure Month Cal| Month for which exposure is calculated. |
    | Daily Date |	Specific daily transaction date. |

    **Result:** Exposure data is displayed and available for detailed analysis.

<!-- The **Exposure Result** section displays exposure records based on the selected filters. Data fields can be rearranged using drag-and-drop functionality to customize the view. -->

<!-- Select a record to view additional details. You may adjust column configurations to refine or expand the data grid.
 ![exposure_result](../etrm/images/exposure_result.png) -->

### Step 4: Verify the configuration

1. Confirm that:

    - Selected filters are correctly applied  
    - Required instruments are included in results  
    - Grouping and layout configurations are accurate  
    - Exposure values align with deal and pricing data  

2. Investigate and resolve any discrepancies.

**Result:** Price Exposure configuration is validated and ready for risk analysis.

<!-- After executing the report, confirm that the selected filters and instruments are correctly applied and that the grouping and layout configurations appear as expected in the results grid.

Then review the exposure values for accuracy and select a record to validate the detailed exposure information. -->

## Key points

- At least one key instrument must be selected to display exposure data.
- Reporting Date determines the exposure calculation reference point.
- Group By enables flexible aggregation across business dimensions.
- Layout configurations improve reporting efficiency and consistency.
- Accurate deal and pricing setup directly impacts exposure accuracy.

## Summary

The **Price Exposure** screen provides a consolidated view of market-exposed volumes across portfolios and deal types. By executing the exposure report, users can analyze positions and assess financial risk across physical and financial instruments.

Proper configuration ensures accurate exposure visibility and supports effective credit and risk management within **nGenue**.
 








<!-- 
## Prerequisites

- Ensure the **nGenue** application is installed and use valid login credentials to log into the application.
- **User permissions**: Configure the user permissions including **User type**, **Security user**, **Security group**, **Security assign user**, and **Security assign permissions** in their respective screens to enable access to the **Price exposure** screen.
- Ensure the [**LDC**](../ldcs/ldcs_configure.md), [**End user**](../getting_started/end_users/create_end_user.md), [**Counterparty**](../getting_started/counterparty/create_counterparty.md), [**Deal management**](../deal_management/types_of_deal/physical_deal.md), [**Index curve definition**](../etrm/configure_indices_and_curves.md), [**PZL**](../getting_started/configure_pipeline.md) and [**Price agreement**](../getting_started/end_users/add_price_agreement.md) are properly configured.
- Ensure the **Legal entity**, **Business unit**, **Portfolio**, **Strategy** are fully configured in the [**Internal book structure**](../getting_started/configure_book_structure.md).


---

## Procedure to review price exposure

### Step 1: Navigate to Price exposure screen

1. Log in to the **nGenue** application.
2. Click the **Search** icon and enter *Price exposure* in the search bar.
3. Double-click **Price exposure** to open the respective screen.

    ![price_exposure_nav](../etrm/images/price_exposure_nav.png)

4. In the **Price exposure (credit and risk)** screen, there are two sections:
   
    1. **Exposure query**: This section provides filters that defines the parameter to run the query.
    1. **Exposure result**: This section displays the calculated exposure data based on query criteria.

        ![price_exposure_screen](../etrm/images/price_exposure.png)

### Step 2: Execute exposure report query

1. Complete the following required fields available in the **Exposure query** section to define the scope and parameters of the price exposure report. Each field helps filter or control how exposure data is retrieved or displayed. Atleast one of the key instruments must be selected to display the data.

    | Fields | Description |
    |------------|------------|
    | Legal entity | Select the legal entity for which the exposure is being calculated, to display the record specific to the chosen entity while ensuring entity-level exposure visibility.  |
    | Pipeline | Select the pipeline associated with exposure to analyze transportation-related exposure specific to delivery routes. |
    | Deal num | Provide the deal number assigned to a specific deal to retrieve exposure data linked to that deal. |
    | Retail agreement ID | Provide reference number assigned to a specific retail price agreement to limit the results to exposures tied to that particular price agreement. |
    | Business unit | Select the business unit to analyze exposure performance across different operational units. |
    | End user | Select the end user to filter the exposures tied to that specific end user. |
    | Receipt point | Select the receipt point to identify location-specific exposure. |
    | Strategy | Select the strategy to review risk positions or performance under specific strategies. |
    | LDC | Select the LDC to display the exposures associated with the chosen LDC, helping to align exposure with distribution-level operations. |
    | Counterparty | Select the counterparty to filter the exposure data tied to that specific counterparty which provides insight into collective market exposure. |
    | Reporting date | Specify the as-of date for exposure calculation. |
    | Portfolio | Select the portfolio to display the exposures tied to the specific portfolio, which helps analyze exposure aggregation or diversification across asset portfolios. |
    | Show daily values | Select this option to display daily-level exposure values rather than aggregated totals, useful for detailed daily mark-to-market tracking. |
    | Group by | Specify the grouping criteria to enable grouping of exposure data based on attributes such as pipeline, business unit, quarter, instrument, index group and pivot either by exposure month or location.  |

    **Key instruments** (Mandatory)

    | Fields | Description |
    |------------|------------|
    | Physical- retail | Select this checkbox to include exposure from physical retail transactions. |
    | Physical-wholesale | Select this checkbox to include exposure from wholesale physical trades, while enabling evaluation of supply side exposure. |
    | Storage-retail | Select this checkbox to include exposure from storage capacity and withdrawal positions related to retail operations. |
    | Futures | Select this checkbox to add future contract exposure, helps to assess hedging effectiveness and market coverage. |
    | Swaps | Select this checkbox to include swap positions in exposure results, additionally captures financial exposure from derivative instruments. |
    | Storage-wholesale | Select this checkbox to add wholesale storage  deals to the exposure report for complete view of wholesale storage exposure. |
    | Pipeline transportation | Select this checkbox to include exposure related to pipeline capacity or transport agreements. |
    | Pipeline imbalances | Select this checkbox to include imbalances in pipeline operations and related transactions. |
    | Retail demand | Select this checkbox to include the volume of gas bought at a specific price and time by the end user. |
    
    **View as layout configuration**

    | Fields | Description |
    |------------|------------|
    | Layout name | Select the name of saved report layout to display specific configuration for exposure data.  |
    | Public/Private | Select the visibility of the layout configuration either as public or private. Public layouts are accessible to all the users, while private layouts have a restricted access. |
    | Select layout | Select the existing saved layout. When a layout is selected, the system automatically applies predefined filters, groupings, and column arrangements. |

6. Click **Execute exposure report** to display the nomination detail records.

    ![execute_exposure_query](../etrm/images/execute_exposure_query.png)

### Step 3: Review price exposure

1. Upon executing the query, the price exposure records will be displayed in the **Exposure result** section based on the defined filters. Data fields provided in the following table can be rearranged dynamically using drag-and-drop functionality to organize the view. 

    | Fields | Description |
    |------------|------------|
    | Instrument name | Specifies the name of the associated instrument.  |
    | Instrument ID | Specifies the reference ID of the instrument linked to the deal. |
    | Start date | Specifies the start date of contract period defined in the associated deal. |
    | End date | Specifies the end date of contract period defined in the associated deal. |
    | Buy/sell | Indicates whether the deal is a purchase or sale deal. |
    | Pay/receive | Indicates whether the transaction is a pay or receive. |
    | End user ID | Specifies the reference ID assigned to the end user tied to the exposure report. |
    | Deal ID | Specifies the reference ID used to identify a specific deal associated with the exposure. |
    | LDC | Specifies the LDC related to the deal. |
    | Counterparty | Specifies the counterparty associated with the deal. |
    | Internal legal entity | Specifies the legal entity associated with the deal. |
    | Internal business unit | Specifies the internal business unit responsible for the deal. |
    | Portfolio | Specifies the portfolio tied to that particular deal. |
    | Strategy | Specifies the strategies under the associated deal. |
    | Location | Specifies the geographical location that marks the gas supply defined in the associated deal.  |
    | Side type | Indicates the transaction side type either buy or sell. |
    | Side ID | Indicates the identifier for the transaction type. |
    | Month | Specifies the month of the transaction occurred. |
    | Facility ID | Specifies the identifier of the facility tied to the associated deal. |
    | Tier ID | Indicates the identifier of the pricing tier linked to the deal. |
    | Index group | Specifies the name of the end user associated with the activity record. |
    | Index | Defines the pricing index used for the deal. |
    | Daily date | It is a specific daily date for transaction details. |
    | Exposure month cal | Specifies the month for which the exposure is calculated. |
    | Year | Specifies the year of the transaction occurred. |
    | Pipeline | Specifies the pipeline associated with the deal. |

2. Select a record to view its corresponding details. You can also adjust column configurations to refine or expand the displayed data in the data grid. 

    ![exposure_result](../etrm/images/exposure_result.png)

---

## Summary

The **Price exposure** screen provides a consolidated view of all market-exposed volumes across different deal types and portfolios. By executing the exposure report, users can analyze positions, assess risk, and identify exposure levels tied to physical, financial, and derivative instruments. This process ensures accurate monitoring of exposure data and supports proactive credit and risk management by giving visibility into how market movements impact portfolio performance. 

--- -->