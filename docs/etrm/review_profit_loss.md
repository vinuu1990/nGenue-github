# Review profit and loss

The **Profit and Loss** module provides a detailed financial overview of gas transactions, enabling the measurement of realized and unrealized margins across deals, portfolios, and business units. It consolidates revenues, costs, and exposures from both physical and financial trades to calculate overall profitability.

By providing deal-level visibility, the profit and loss process supports accurate financial reporting, helps assess trading performance, and ensures alignment between commercial operations and accounting results. It plays a critical role in validating daily or monthly profitability, reconciling market movements, and identifying variances impacting gross margins.

---

## Prerequisites

Before you review profit and loss, ensure that:

- You have permission to add or modify records in the **Profit and Loss** screen  
- Required master data such as [LDC](../ldcs/ldcs_configure.md), [End User](../getting_started/end_users/create_end_user.md), [Facility](../facility_management/add_facility.md), [Counterparty](../getting_started/counterparty/create_counterparty.md), [Deal Management](../deal_management/types_of_deal/physical_deal.md), [Index Curve Definition](../etrm/configure_indices_and_curves.md), and [PZL](../getting_started/configure_pipeline.md) are properly configured
- The following components are fully configured in the [Internal Book Structure](../getting_started/configure_book_structure.md):  
    - [Legal Entity](../getting_started/configure_book_structure.md#step-2-create-a-legal-entity)  
    - [Business Unit](../getting_started/configure_book_structure.md#step-3-add-a-business-unit)  
    - [Portfolio](../getting_started/configure_book_structure.md#step-4-add-a-portfolio)  
    - [Strategy](../getting_started/configure_book_structure.md#step-5-add-a-strategy)  

<!-- 
- Ensure **nGenue** application is installed and use valid login credentials to log into the application.
- **User permissions**: Configure the user permissions including **User type**, **Security user**, **Security group**, **Security assign user**, and **Security assign permissions** in their respective screens to enable access to the **Profit and loss (Credit and risk)** screen.
- Ensure [**LDC**](../ldcs/ldcs_configure.md), [**End user**](../getting_started/end_users/create_end_user.md), [**Facility**](../facility_management/add_facility.md), [**Counterparty**](../getting_started/counterparty/create_counterparty.md), [**Deal management**](../deal_management/types_of_deal/physical_deal.md), [**Index curve definition**](../etrm/configure_indices_and_curves.md) and [**PZL**](../getting_started/configure_pipeline.md) are properly configured.
- Ensure **Legal entity**, **Business unit**, **Portfolio**, **Strategy** are fully configured in the [**Internal book structure**](../getting_started/configure_book_structure.md). -->

---

## Procedure to review profit and loss

### Step 1: Access the profit and loss screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Profit and loss_ in the search bar.
4. Select `Profit And Loss` from the results.
 ![profit_loss](../etrm/images/profit_loss_nav.png)

5. The screen contains two primary sections:
    - **Profit And Loss Query** – Define parameters and filters to retrieve records.
    - **Profit And Loss Result** – Displays calculated profit and loss records based on query criteria.

        ![profit_loss](../etrm/images/profit_loss.png)


### Step 2: Execute profit and loss query

1. In the **Profit and Loss Query** section, configure the required parameters:

    - Select `Legal Entity`  
    - Select `Business Unit`  
    - Select `Strategy`  
    - Select `Portfolio`  
    - Select `Pipeline`  
    - Select `End User`  
    - Select `LDC`  
    - Select `From Date` and `To Date`  
    - Enter optional filters such as `Deal Num`, `Price ID`, or `Receipt Point`  

2. Select at least one **Deal Type**:

    - Physical Retail  
    - Physical Wholesale  
    - Storage Retail  
    - Storage Wholesale  
    - Futures  
    - Swaps  
    - Pipeline Transportation  
    - Pipeline Imbalances  
    - Retail Demand  

3. (Optional) Select **Cash Flow Type**:

    - Financial  
    - Physical  
    - Fee  
    - Cashout  

4. (Optional) Configure layout settings:

    | Field | Description |
    |------|------------|
    | Layout Name | Select the saved report layout |
    | Public/Private | Define layout visibility |
    | Select Layout | Apply predefined filters and configurations |

5. Click `Submit`.

    ![profit_loss](../etrm/images/profit_loss_query.png)

6. The following fields are available:

    | Field | Description |
    |------|------------|
    | Legal Entity | Entity for profit and loss calculation |
    | Business Unit | Responsible business unit |
    | Strategy | Strategy classification |
    | Portfolio | Portfolio grouping |
    | Pipeline | Associated pipeline |
    | End User | Associated end user |
    | LDC | Local Distribution Company |
    | From Date | Start date of reporting period |
    | To Date | End date of reporting period |
    | Deal Num | Deal identifier |
    | Price ID | Price agreement reference |
    | Receipt Point | Location filter |
    | Group By Pipeline; Pivot by Exposure Month | <br> - Results by pipeline in the output grid. <br> - Results summarized by exposure month across the report. |
    | Use Historical Monthly Indices | Applies historical pricing |

    **Result:** Profit and loss query is executed and records are generated based on selected filters.

<!-- In the **Profit And Loss Query** section, complete the required fields to define the scope of the report. At least one **Deal Type** must be selected to display data.

> **Profit And Loss Query** fields

| **Fields** |	**Description**  |
| ---- |   ---- |
|  Legal Entity	  |  Select the legal entity for which profit and loss is calculated.  |
|  Business Unit  |  	Select the responsible business unit.  |
|  Strategy	  |  Select the strategy tied to the instrument.  |
|  Portfolio  |  	Select the portfolio for aggregated profit and loss reporting.  |
|  Pipeline  |  	Select the pipeline to filter profit and loss data.  |
|  End User  |  	Select the associated end user.
|  LDC	  |      Select the associated Local Distribution Company.  |
|  From Date  |  	Select the start date of the reporting period.  |
|  To Date  |  	Select the end date of the reporting period.  |
|  Deal Num  |  	Enter the deal number to retrieve profit and loss for a specific deal.  |
|  Price ID  |  	Enter the reference ID assigned to the price agreement.  |
|  Receipt Point  |  	Select the receipt point of supply.  |
|  Group By Pipeline; Pivot by Exposure Month  |  <br> - Results by pipeline in the output grid. <br> - Results summarized by exposure month across the report.  |
|  Use Historical Monthly Indices	| Select to apply historical index prices for valuation. |  |

> **Deal Type**

|  **Fields**  |  	  **Description**   |
|  ----    |      ----  |
|  Physical Retail  |  	Include retail physical gas sales.  |
|  Physical Wholesale  |  	Include wholesale physical trades.  |
|  Storage Retail  |  	Include retail storage activities.  |
|  Futures  |  	Include futures contracts.  |
|  Swaps	  |  Include swap deals for hedging.  |
|  Storage Wholesale  |  	Include wholesale storage activities.  |
|  Pipeline Transportation  |  	Include transportation costs and allocations.  |
|  Pipeline Imbalances  |  	Include imbalance transactions.  |
|  Retail Demand  |  	Include retail demand volumes.  |

> **Cash Flow Type**

|  **Fields**  |  	  **Description**   |
|  ----    |      ----  |
| Financial	  |   Include financial transactions such as Futures and Swaps.  | 
| Physical	  |   Include physical commodity cash flows. | 
| Fee  |   	Include service fees and transport charges. | 
| Cashout  |   	Include settlement adjustments and balancing payments. | 

> **View As Layout Configuration**

|  **Fields**  |  	  **Description**   |
|  ----    |      ----  |
| Layout  | Name	Select the saved report layout name.  |
| Public/Private | 	Define layout visibility as Public or Private. |
| Select Layout | 	Select an existing saved layout to apply predefined filters and column arrangements. |

After defining filters and selecting at least one **Deal Type**, click `Submit` to display the profit and loss records.

 ![profit_loss](../etrm/images/profit_loss_query.png) -->

### Step 3: Review profit and loss data

1. Review results in the **Profit and Loss Result** section.

2. Use drag-and-drop functionality to rearrange columns and customize the view.

3. Select a record to view additional details.

    ![profit_loss](../etrm/images/profit_loss_result.png)

4. The following fields are displayed:

    | Field | Description |
    |------|------------|
    | Value | Calculated profit and loss value |
    | Year | Year of calculation |
    | Quarter | Quarter for which profit and loss is calculated |
    | Month | Month of calculation |
    | Portfolio | Portfolio grouping for aggregated profit and loss data |
    | Instrument | Associated instrument |

    **Result:** Profit and loss data is displayed and available for detailed financial analysis.

<!-- Upon executing the query, records are displayed in the **Profit And Loss Result** section. Data fields can be rearranged using drag-and-drop functionality.

The following table provides available row and column fields:

| **Fields**  |  	**Description**   |
| ----    |    ----   |
| Value  |  	Displays calculated profit and loss value.  |
| Year	  |  Year for which profit and loss is calculated.  |
| Quarter  |  	Quarter for which profit and loss is calculated.  |
| Month	  |  Month for which profit and loss is calculated.  |
| Portfolio	  |  Portfolio under which aggregated profit and loss data is defined.  |
| Instrument  |  	Associated instrument.  |


Select a record to view additional details. Adjust column configurations as needed to refine the data grid.

 ![profit_loss](../etrm/images/profit_loss_result.png) -->

### Step 4: Verify the configuration

1. Confirm that:

    - Selected filters are correctly applied  
    - Deal types and cash flow types are included  
    - Grouping and layout configurations are accurate  
    - Profit and loss values align with deal and pricing data  

2. Investigate and resolve any discrepancies.

    **Result:** Profit and Loss configuration is validated and ready for reporting and analysis.

<!-- After executing the report, confirm that the selected filters and deal types are correctly reflected in the results grid and that the grouping and layout settings are applied as expected.

Then review the aggregated profit and loss values for accuracy and select a record to validate the detailed financial calculations. -->

## Key points

- The system consolidates revenues, costs, and exposures from physical and financial trades to determine overall profitability.
- Provides deal-level visibility to support accurate financial reporting and trading performance assessment.
- Users validate daily or monthly profitability and reconcile market-driven variances using this screen.
- The system ensures alignment between commercial operations and accounting results.

## Summary

The **Profit And Loss** screen provides a structured and flexible view of financial performance across gas transactions and portfolios. It enables accurate margin validation, performance analysis, and exposure tracking while maintaining consistency between operational and accounting data.

By integrating both physical and financial components, it supports transparent reporting, financial control, and informed decision-making within credit and risk management.



<!-- 
1. Log in to the **nGenue** application.
2. Click the **Search** icon and enter *Profit and loss* in the search bar.
3. Double-click **Profit and loss** to open the respective screen.

    ![profit_loss](../etrm/images/profit_loss_nav.png)
   
4. In the **Profit and loss (credit and risk**) screen, there are two sections
   
    1. **Profit and loss query**: This section provides filters that defines the parameters required to fetch the profit and loss records.
    1. **Profit and loss result**: This section displays calculated profit and loss records based on query criteria.

        ![profit_loss](../etrm/images/profit_loss.png)

### Step 2: Execute profit and loss query

1. Complete the following required fields available in **Profit and loss query** section as mentioned in below table. Atleast one of the deal type must be selected to display the data.


    | Fields | Description |
    |------------|------------|
    | Legal entity | Select the legal entity for which profit and loss is calculated to isolate the results as per legal entity for accurate reporting. |
    | Pipeline | Select the pipeline to filter profit and loss data for a specific gas pipeline. |
    | Deal num | Provide the deal number assigned to a specific deal to retrieve profit and loss data linked to that deal. |
    | Price ID | Provide the reference ID assigned to price agreement tied to the specific deal.|
    | Business unit | Select the business unit responsible for the deal to narrow the report to a specific business division. |
    | End user | Select the end user associated with the deal. |
    | Receipt point | Select the receipt point of the supply. |
    | Strategy | Select the strategy tied to financial or physical instruments. |
    | LDC | Select the LDC associated with specific end user to view data at end-user level for retail transactions.  |
    | Portfolio | Select the portfolio to display the profit and loss data tied to that specific portfolio. |
    | Group by | Specify the grouping criteria to enable grouping of profit and loss data based on attributes such as pipeline, business unit, quarter, instrument, index group and pivot either by exposure month or location. |
    | From (to) | Select the date range to fetch the profit and loss data for the chosen period. |
    | Use historical monthly indices | Select this checkbox to apply historical index prices for valuation, as it provides backdated valuation based on actual past market prices.  |

    **Deal type** (Mandatory)

    | Fields | Description |
    |------------|------------|
    | Physical - retail | Select this checkbox to include retail physical gas sale. |
    | Physical - wholesale | Select this checkbox to include wholesale physical trades to show upstream or trading profit and loss impact. |
    | Storage - retail | Select this checkbox to capture storage-related activities tied to retail operations and transactions. |
    | Futures | Select this checkbox to add future contract for financial instruments. |
    | Swaps | Select this checkbox to include swap deals to hedge price risks. |
    | Storage - wholesale | Select this checkbox to capture storage-related activities tied to wholesale operations and transactions. |
    | Pipeline transportation | Select this checkbox to include transportation costs and allocations. |
    | Pipeline imbalances | Select this checkbox to include imbalances in pipeline operations and related transactions. |
    | Retail demand | Select this checkbox to include the volume of gas bought at a specific price and time by the end user. |
    
    **Cash flow type**

    | Fields | Description |
    |------------|------------|
    | Financial | Select this checkbox to include only financial transactions such as futures, swaps.  |
    | Physical | Select this checkbox to include physical commodity flows affecting cash revenue. |
    | Fee | Select this checkbox to capture service fees, transport charges, or other cost-based items. |
    | Cashout | Select this checkbox to capture final settlement adjustments or balancing payments. |

    **View as layout configuration**

    | Fields | Description |
    |------------|------------|
    | Layout name | Select the name of saved report layout to display specific configuration for exposure data.  |
    | Public/Private | Select the visibility of the layout configuration either as public or private. Public layouts are accessible to all the users, while private layouts have a restricted access. |
    | Select layout | Select the existing saved layout. When a layout is selected, the system automatically applies predefined filters, groupings, and column arrangements. |


2. Click **Submit** to display the profit and loss records.

    ![profit_loss](../etrm/images/profit_loss_query.png)

### Step 3: Review profit and loss data

1. Upon executing the query, the price exposure records will be displayed in the **Profit and loss results** section based on the defined filters. Data fields can be rearranged dynamically using drag-and-drop functionality to organize the view. 

    The following table provides filterable row and column fields to drag and drop to display the related data:

    | Fields | Description |
    |------------|------------|
    | Portfolio | Specifies the portfolio under which the aggregated profit and loss data is defined.  |
    | Value | Specifies the date and timestamp when the activity logged. |
    | Instrument | Specifies associated instrument.|
    | Year | Specifies the year for which the profit and loss data was calculated. |
    | Quarter | Specifies the quarter for which the profit and loss data was calculated.  |
    | Month | Specifies the month for which the profit and loss data was calculated. |

2.  Select a record to view its corresponding details. You can also adjust column configurations to refine or expand the displayed data in the data grid.

    ![profit_loss](../etrm/images/profit_loss_result.png)

---
 
## Summary
 
The **Profit and loss** screen provides a detailed and flexible view of financial performance across gas transactions and portfolios. It enables accurate profit validation, margin analysis, and exposure tracking while maintaining consistency between operational and accounting data. By integrating both physical and financial components, it supports transparent reporting, compliance, and informed decision-making in credit and risk management.
 
 
--- -->