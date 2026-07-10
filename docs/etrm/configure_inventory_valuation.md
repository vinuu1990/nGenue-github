# Configure inventory valuation

Inventory valuation is an important operational and financial process within the nGenue platform. It enables organizations to monitor and evaluate the cost and quantity of natural gas stored within storage facilities over time.

By tracking injections, withdrawals, fuel losses, and sales activities, inventory valuation ensures that gas inventories are accurately represented for operational planning, financial reporting, and profitability analysis.

The **Inventory Valuation** screen provides a centralized view of inventory-related transactions associated with storage contracts. It allows users to apply filters to load relevant records and review inventory values through both summarized and detailed views. Proper configuration ensures that cost of gas (COG), inventory volumes, and related financial metrics are calculated and displayed accurately.

---

## Prerequisites

Before you configure inventory valuation, ensure that:

- You have permission to add or modify records in the **Inventory Valuation** screen
* Pipeline contracts are properly set up in the system.
* Storage volumes tab is configured in the **[Pipeline contract](../etrm/pipeline_contracts.md)** screen.
* [PZL configuration (pipeline location and zone)](../getting_started/configure_pipeline.md) is complete.

---

## Procedure to configure inventory valuation

### Step 1: Navigate to the Inventory Valuation screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Inventory valuation* in the search bar.
4. Select `Inventory Valuation` from results.

    ![inventory_valuation](../etrm/images/inventory_valuation_1.png)

5. The screen is divided into two sections:

     - **Query and Settings** – Allows users to apply filters and refine the dataset to display only the relevant inventory valuation records.
     - **Inventory Valuation Data** – Displays the inventory valuation results based on the applied filters, including both summarized and detailed transaction views.

         ![inventory_screen](../etrm/images/inventory_valuation_2.png)

       The Inventory Valuation screen is opened and ready for configuration.

---

### Step 2: Configure Query and Settings filters

1. Use the filters available in the **Query and Settings** section to refine the data displayed in the grid.
    
    ![Query_settings](../etrm/images/inventory_valuation_3.png)

2. Below are the fields available in the **Query and Settings** section.

    | Field | Description |
    |--------|-------------|
    | [Pipeline](../getting_started/configure_pipeline.md) | Identifies the pipeline associated with transactions. |
    | [Zone](../getting_started/configure_pipeline.md#step-3-create-a-pipeline-zone) | Filters data based on zone. |
    | [Location](../getting_started/configure_pipeline.md#step-4-create-a-pipeline-location) | Filters based on location. |
    | External Legal Entity | Represents the external legal entity for the deal and storage contract. |
    | [Internal Legal Entity](../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) | Represents the internal legal entity for the deal and storage contract. |
    | External Business Unit | The external business unit that handles the deal. |
    | [Internal Business Unit](../getting_started/configure_book_structure.md#step-3-add-a-business-unit) | The internal business unit that handles the deal. |
    | Storage Contract | Filters by associated storage contracts. |
    | Storage Contract Group | Groups storage contracts together. |

3. Click `Load Storage Contracts`.

4. The filtered data is displayed in the **Inventory Valuation Data** section.

    **Result:** The relevant inventory valuation data is loaded based on selected filters.

---

### Step 3: Review inventory valuation data

1. After applying filters, review the **Inventory Valuation Data** section.

2. This section contains two tabs:

     - **Summary View**
     - **Detail View**

     Inventory valuation data is available for analysis.

---

### Step 4: Review Summary View data

1. Click the `Summary View` tab.

    ![Query_settings](../etrm/images/inventory_valuation_4.png)

2. This tab provides a high-level overview of inventory valuation, including essential financial and volume-related data.

3. The **Summary View** tab displays fields populated with details from the Deal Management screen, where you configure deals. These fields capture key attributes such as inventory volume unit and COG price.

    | Field | Description |
    |--------|-------------|
    | Actual COG (Cost of Gas) | Includes the cost incurred to produce, transport, and deliver gas, including: <br> 1. Production costs <br> 2. Transportation costs <br> 3. Processing costs |
    | Inventory Volume | Total amount of gas held in storage, measured in cubic feet (cf) or million cubic feet (MMcf). |
    | Actual COG/Unit | The cost of gas per unit of natural gas. |

    !!!note
        Ensure the **Inventory Valuation** screen is properly configured in the **Pipeline Contract** screen under the **Storage Volumes** tab for accurate data representation.

    Summary-level inventory valuation metrics are displayed for quick analysis.
---

### Step 5: Review Detail View data

1. Click the `Detail View` tab.

    ![Query_settings](../etrm/images/inventory_valuation_5.png)

2. This tab provides transaction-level details, including gas injections, withdrawals, and pricing data such as sales, cost fluctuations over time.

3. Below are the fields available in the **Detail View** tab. These data are also retrieved from the **Deal Management** screen.

    | Field  | Description |
    |--------|-------------|
    | Month/Year | A dropdown field for selecting a specific month and year to track gas-related transactions and activities. This helps in organizing and analyzing historical and future data efficiently. |
    | Injection Volume (Inj Volume) | The total volume of natural gas injected into storage facilities during a specific period. This value is crucial for managing gas reserves and forecasting supply availability. |
    | Purchase Price | The price per unit at which natural gas is procured from suppliers, producers, or markets. This cost plays a significant role in financial planning and profitability analysis. |
    | Injection Price (Inj Price) | The price incurred per unit of gas when injecting it into storage or pipelines. This price may include transportation and processing fees associated with gas injection. |
    | Injection Value (Inj Value) | The total monetary value of the gas being injected into storage or pipelines. It provides insights into investment in storage. |
    | Withdrawal Volume (W/D Volume) | The total volume of gas withdrawn from storage for distribution or sale. This value helps in monitoring consumption and maintaining the supply-demand balance. |
    | Sales Price | The price per unit at which natural gas is sold to customers, including utilities, industrial consumers, or other entities. It directly impacts revenue generation. |
    | Withdrawal Price (W/D Price) | The price per unit of gas when withdrawn from storage for usage or distribution. It may vary based on market conditions and contractual agreements. |
    | Withdrawal Value (W/D Value) | The total monetary value of the withdrawn gas. It provides insight into revenue generated from stored gas. |
    | Fuel Loss | The amount of gas lost due to leakage, transportation inefficiencies, or combustion during processing. Tracking fuel loss is essential for operational efficiency and cost management. |
    | Inventory Volume (Inv Volume) | The total volume of gas available in storage after injections and withdrawals. This helps in inventory tracking, ensuring adequate reserves are maintained. |
    | Previous Actual COG | The previously recorded **Cost of Gas (COG)**, representing the historical cost incurred for acquiring and handling gas. It serves as a reference for cost trend analysis. |
    | Actual COG | The latest calculated **COG**, encompassing expenses related to procurement, transportation, storage, and distribution. It reflects the real-time financial burden of gas management. |
    | Actual COG/Unit | The unit cost of gas, determined by dividing the total **Actual COG** by the total gas volume. This metric is crucial for pricing strategies and profitability assessments. |

    !!!note
        These values are populated when **[Pipeline Contracts](../etrm/pipeline_contracts.md)**, **[PZL Configuration](../getting_started/configure_pipeline.md)**, and **[Storage volumes](../etrm/pipeline_contracts.md)** are correctly configured.

    Detailed transaction-level data is displayed for in-depth analysis.

---

## Key points

- Inventory valuation tracks gas volume and cost over time.  
- Filters determine which data is analyzed.  
- Summary view provides high-level financial insights.  
- Detail view provides transaction-level breakdown.  
- Accurate configuration ensures correct COG and reporting.  

---

## Summary

The **Inventory Valuation** screen enables users to monitor and analyze gas inventory cost and volume across storage operations.

Proper configuration ensures:

- Accurate cost of gas calculations  
- Reliable inventory tracking  
- Improved financial reporting  
- Better operational decision-making  

This process supports consistent valuation and visibility across the system.

---