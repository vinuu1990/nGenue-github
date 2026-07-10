# Review pipeline storage activity

This guide explains how to review storage activity, balances, violations, BAV impacts, and valuation results using the **Pipeline Storage Overview** screen in **nGenue**.

The **Pipeline Storage Overview** screen provides a consolidated view of storage contracts across pipelines and locations. It enables operational, risk, and settlement teams to monitor inventory movements, validate contractual limits, and analyze financial impacts over a selected date range.

---

## Prerequisites

Before reviewing pipeline storage activity, ensure that:

- You have permission to add or modify records in the **Pipeline Storage Overview** screen.
- [Storage contracts](../configure_transport_contract.md) are configured and active for the selected pipeline.
- [Storage locations](../configure_pipeline.md#step-4-create-a-pipeline-location) are properly mapped to [pipelines](../configure_pipeline.md#step-2-create-a-pipeline-record) and [zones](../configure_pipeline.md#step-3-create-a-pipeline-zone).
- [Nominations](../../etrm/nominations/add_edit_nominations.md), [deals](../../deal_management/types_of_deal/create_deal.md), or storage transactions exist for the selected date range.
- Required master data (pipelines, contracts, locations, BAV rules) is configured.

---

## Procedure to review pipeline storage

### Step 1: Access the Pipeline Storage Overview screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *pipeline storage* in the search bar.
4. Select `Pipeline Storage Overview` from the results.

     ![pipeline_storage_overview_1](./Images/pipeline_storage_overview_1.png)

5. The **Pipeline Storage Overview** screen opens.
6. The screen contains two main sections:

     - **Query and Settings**: Controls which storage contracts and data are loaded.
     - **Storage Facilities and Details**: Defines reporting period and layout preferences.

          ![pipeline_storage_overview_2](./Images/pipeline_storage_overview_2.png)

     The **Pipeline Storage Overview** screen is opened and ready for analysis.

---

### Step 2: Configure query and settings filters

1. In the **Query and Settings** section, enter the required filter criteria.

     ![pipeline_storage_overview_3](./Images/pipeline_storage_overview_3.png)

2. Click `Load Storage Contracts` after selecting filters.

     | Field | Description |
     |--------|-------------|
     | Include Storage Contracts Active On | Filters storage contracts that are active as of the selected date. |
     | Pipeline (Required) | Specifies the pipeline for which storage data is reviewed. Mandatory field. |
     | Zone | Filters storage contracts by pipeline zone. |
     | Location | Filters storage data by a specific storage location. |
     | Ext. Legal Entity | Filters storage activity by external legal entity. |
     | Int. Legal Entity | Filters storage activity by internal legal entity. |
     | Ext. Business Unit | Filters storage contracts by external business unit. |
     | Int. Business Unit | Filters storage contracts by internal business unit. |
     | Storage Contract | Restricts results to a specific storage contract. |
     | Storage Contract Group | Filters contracts grouped under a defined storage contract group. |
     | Load Storage Contracts | Loads storage contracts based on selected filters. |

3. The **Pipeline** field is mandatory and must be selected before loading contracts.

---

### Step 3: Define date range and layout settings

1. In the **Storage Facilities and Details** section, define the reporting period.

     ![pipeline_storage_overview_4](./Images/pipeline_storage_overview_4.png)

2. Enter values in `Start Date` and `End Date`.
3. Configure optional settings:
     - Enable `Show Violations Only` if required.  
     - Select or define layout configuration.

4. Click `Load Daily Storage History`.

     | Field | Description |
     |--------|-------------|
     | Start Date | Beginning date for the storage activity review period. |
     | End Date | Ending date for the storage activity review period. |
     | Show Violations Only | Displays only storage records with contractual violations. |
     | Load Daily Storage History | Loads daily storage activity for the selected date range. |
     | View as Layout Configuration | Enables saving or viewing customized pivot layouts. |
     | Layout Name | Name used to save or reference a layout configuration. |
     | Public/Private | Determines whether the layout is user-specific or shared. |
     | Select Layout | Allows selection of a previously saved layout. |

     Storage activity and valuation data are loaded for the selected period.

---

### Step 4: Analyze storage data using pivot view or graph view

The screen  provides two analysis modes:

- **Pivot View** – Configurable tabular view for detailed operational and financial analysis.
- **Graph View** – Visual representation of storage balances and trends over time.

---

#### Pivot View

1. Select fields to display in the pivot grid.

     ![pipeline_storage_overview_pivot_view](./Images/pipeline_storage_overview_5.png)

2. Drag and arrange fields for grouping and comparison.

     | Field | Description |
     |--------|-------------|
     | Pipeline | Pipeline associated with the storage contract. |
     | Max Storage | Maximum contractual storage capacity. |
     | Min Storage | Minimum storage threshold defined in the contract. |
     | Max Inj Qty | Maximum daily injection quantity allowed. |
     | Max WTD Qty | Maximum daily withdrawal quantity allowed. |
     | Is Recallable | Indicates whether injected gas can be recalled. |
     | Storage Abbreviation | Short identifier for the storage contract. |
     | Burn | Fuel or loss associated with storage movements. |
     | Nom Injection | Nominated injection volume for the gas day. |
     | Nom Withdrawal | Nominated withdrawal volume for the gas day. |
     | Cashout | Cashout volume applied for imbalance settlement. |
     | Transfer | Volume transferred between storage or contracts. |
     | Imbalance | Difference between expected and actual storage movement. |
     | BAV Type Code | Code representing the applied BAV calculation type. |
     | BAV Type Name | Description of the BAV logic applied. |
     | Initial MDSQ | Initial maximum daily storage quantity. |
     | Date | Gas day for the storage activity record. |

     Pivot View enables dynamic grouping by contract, location, or date without reloading data.

!!!note "Note"
     Use **Graph View** to see the same pivot table values presented visually in graphical form.

<!-- this note is not aligned; needs reworking -->

---

#### Graph View

1. Click `Graph View` to see the pivot values in graphical form.

     ![pipeline_storage_overview_graph_view](./Images/pipeline_storage_overview_6.png)

2. Use **Graph View** to quickly identify trends, compare values across time periods.


---

### Step 5: Review aggregated storage results

1. The upper grid displays aggregated storage values, typically grouped by contract and location.
     
     | Field | Description |
     |---------|-------------|
     | Contract | Storage contract name. |
     | Location | Storage facility or location name. |
     | Net Change | Net daily change (injection minus withdrawal). |
     | Cumulative | Running storage balance over the selected period. |
     | Val/MM | Valuation rate per unit volume. |
     | Valuation | Total valuation for the storage activity. |
     | Previous Actual COG | Cost of gas from prior actualization cycles. |

      ![pipeline_storage_overview_grid](./Images/pipeline_storage_overview_7.png)

2. Cumulative balances are calculated chronologically across the selected period.

---

### Step 6: Review daily storage history

1. The lower grid displays transaction-level storage activity for reconciliation.

     | Field | Description |
     |---------|-------------|
     | Date | Gas day of the storage activity. |
     | Pipeline | Pipeline associated with the storage contract. |
     | Contract | Storage contract name. |
     | Location | Storage facility name. |
     | Net Change | Net injection or withdrawal for the day. |
     | Cumulative | Storage balance after daily activity. |
     | Val/MM | Daily valuation rate. |
     | Valuation | Valuation impact for the gas day. |
     | Is BAV | Indicates whether BAV logic was applied. |
     | Max Storage | Contractual maximum storage limit. |
     | Min Storage | Contractual minimum storage limit. |
     | Max Inj Qty | Maximum injection allowed for the day. |
     | Max WTD Qty | Maximum withdrawal allowed for the day. |
     | STG Contract Rule Comment | Displays storage rule violations or comments. |

      ![pipeline_storage_overview_values](./Images/pipeline_storage_overview_8.png)

2. This section supports detailed audit and validation of storage behavior.

---

## Results section explanation

After data is loaded:

- Storage balances are calculated cumulatively across the selected period.
- Injection and withdrawal activity is validated against contract limits.
- BAV logic influences imbalance handling and valuation.
- Contractual violations are clearly identified.
- Valuation results support downstream settlement, accounting, and reporting processes.

---

## Key points

* The **Pipeline** selection is mandatory to load storage data.
* Pivot View enables flexible, ad-hoc analysis without reloading data.
* **Show Violations Only** helps isolate non-compliant storage activity.
* Cumulative balances are calculated in chronological order.
* Valuation reflects both volume movement and applied pricing logic.
* Saved layouts improve efficiency and repeatability.

---

## Summary

The **Pipeline Storage Overview** screen provides a comprehensive, end-to-end analytical view of pipeline storage operations by combining daily activity, contractual constraints, BAV impacts, and valuation metrics within a single interface.

By reviewing storage balances, identifying violations, and validating valuation results, you ensure accurate monitoring, compliance, and financial reporting across **nGenue**.

---