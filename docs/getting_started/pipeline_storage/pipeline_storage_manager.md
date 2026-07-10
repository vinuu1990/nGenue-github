# Pipeline storage manager

This guide explains how to review storage activity, balances, violations, BAV impacts, and valuation results using the **Pipeline Storage Manager** screen in **nGenue**.

The **Pipeline Storage Manager** screen is used to monitor, manage, and analyze storage contract activity across pipelines within a selected date range. It provides a consolidated operational and analytical view of storage balances, injections, withdrawals, BAV impacts, violations, and valuation data.

This screen supports daily storage operations by aligning scheduled storage activity with actual operational outcomes and supporting downstream processes such as valuation, compliance monitoring, reconciliation, and reporting.

The primary purpose of the **Pipeline Storage Manager** screen is to:

- Load and review active storage contracts for a selected pipeline.
- Analyze daily injection and withdrawal activity.
- Track cumulative storage balances and net changes.
- Identify storage rule violations and BAV impacts.
- Support storage valuation, AMA, and capacity release analysis.

---

## Prerequisites

Before reviewing pipeline storage contracts, ensure that:

- You have permission to add or modify records in the **Pipeline Storage Manager** screen.
- [Pipeline](../configure_pipeline.md) and [storage contracts](../../etrm/pipeline_contracts.md) are configured in the system.
- Storage contracts are active for the selected date range 
- Storage rules, limits, and BAV types are defined where applicable.
- [Daily nomination](../../etrm/nominations/add_edit_nominations.md) or [deal](../../deal_management/types_of_deal/create_deal.md) data exists for storage injection or withdrawal activity.

---

## Procedure to review pipeline storage activity

### Step 1: Access the pipeline storage manager screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *pipeline storage manager* in the search bar.
4. Select `Pipeline Storage Manager` from the results.

     ![pipeline_storage_manager_search](./Images/pipeline_storage_manager_1.png)

5. The **Pipeline Storage Overview** screen opens.
6. The screen contains three main sections:

     - **Storage Query** – Used to filter and load storage contracts.
     - **Storage Contracts** – Displays storage contracts matching the selected criteria.
     - **Storage History and Valuation** – Provides detailed operational and valuation views.

           ![pipeline_storage_manager_screen](./Images/pipeline_storage_manager_2.png)

     The **Pipeline Storage Manager** screen is opened and ready for analysis.

---

### Step 2: Define storage query criteria

1. In the **Storage Query** section, enter the required fields:

     | Field | Description |
     |--------|------------|
     | [Pipeline (Required)](../configure_pipeline.md) | Specifies the pipeline for which storage contracts are reviewed. This is a mandatory field. |
     | [Pipeline Location](../configure_pipeline.md#step-4-create-a-pipeline-location) | Filters storage contracts by pipeline location, if applicable. |
     | Date Range From | Defines the start date for reviewing storage activity. |
     | Date Range To | Defines the end date for reviewing storage activity. |

      ![pipeline_storage_manager_3](./Images/pipeline_storage_manager_3.png)

2. Click `Load Storage Contracts`.

3. Storage contracts that match the selected criteria are displayed in the **Storage Contracts** grid.

---

### Step 3: Review storage contracts

1. In the **Storage Contracts** grid, review the loaded records.

     | Field | Description |
     |---------|------------|
     | Contract ID | Internal system identifier for the storage contract. |
     | Pipeline | Pipeline associated with the storage contract. |
     | Contract Name | Name of the storage contract. |
     | Location Name | Storage facility or location associated with the contract. |
     | Contract Number | Contract reference number. |
     | Description | Additional descriptive details for the storage contract. |
     | County   | The county or administrative region where the storage facility is geographically located.    |
     | Meter #  |  Identifier of the meter used to measure injection, withdrawal, or storage volumes for the contract.   |
     | Contract Notes | Free-text field for capturing additional remarks, operational notes, or special conditions related to the contract.  |
     | Accounting Group ID | Identifier linking the contract to a specific accounting group for financial tracking and reporting.   |
     | Business Unit ID  | Identifier representing the business unit responsible for managing or owning the contract. |
     | Strategy ID  |  Identifier linking the contract to a storage or trading strategy used for planning and optimization.   | 
     | Pipeline Name  | Descriptive name of the pipeline associated with the contract |
     | Wacog Valuation Method  | Method used to calculate the **Weighted Average Cost of Gas (WACOG)** for stored volumes, determining how inventory value is derived over time.  |
     | Storage Group Name  | Name of the storage group to which the contract belongs, used for logical grouping and reporting.  | 
     | Pipeline Storage Contract Group ID | Identifier for the group that clusters related storage contracts for management and reporting purposes.   |
     | Pipeline Location ID    |  Unique identifier for the pipeline location associated with the storage contract.  |
     | Pipeline Storage Type ID  | Identifier specifying the type of storage (e.g., cavern, reservoir, LNG) associated with the contract.   |
     | Pipeline ID  |  Unique identifier for the pipeline linked to the storage contract.  |

2. Select a storage contract to load detailed activity in the **Storage History and Valuation** section.

---

### Step 4: Review storage history and valuation

1. After selecting a `Storage Contract`, review the available tabs in the **Storage History and Valuation** section.

2. Apply filters and refresh storage history.

3. In the **Storage History and Valuation** section, refine the displayed data using the following options:

     | Options | Description |
     |---------|------------|
     | Date Range | Restricts displayed storage activity to a specific period. |
     | BAV Type(s) | Filters data based on selected BAV types. |
     | BAV Only | Displays only records where BAV is applied. |
     | Show Violations Only | Displays only records that violate storage rules. |

4. Click `Refresh Daily History` to reload data based on the selected filters.

#### Daily Inj/Wtd History tab

1. The **Daily Inj/Wtd History** tab displays daily storage activity, including injections, withdrawals, and balances.


     | Field | Description |
     |--------|------------|
     | Date | Gas day for the storage activity. |
     | Pipeline | Pipeline associated with the storage contract. |
     | Contract | Storage contract name. |
     | Location | Storage facility location. |
     | Net Change | Net daily change in storage volume. |
     | Cumulative | Running storage balance as of the selected date. |
     | Is BAV | Indicates whether Best Available Volume logic is applied. |
     | Max Storage | Maximum storage capacity allowed. |
     | Min Storage | Minimum storage level allowed. |
     | Max Inj Qty | Maximum allowable injection quantity. |
     | Max WTD Qty | Maximum allowable withdrawal quantity. |

      ![pipeline_storage_manager_tab_1](./Images/pipeline_storage_manager_4.png)

2. Use this tab to validate daily operational activity against contractual limits.

#### Monthly Valuations tab

1. The **Monthly Valuations** tab provides summarized valuation data for storage positions.


     | Field | Description |
     |--------|------------|
     | Val/MM | Valuation per unit volume. |
     | Valuation | Total monetary value of stored gas. |
     | Previous Actual COG | Prior cost of gas used for valuation comparison. |

      ![pipeline_storage_manager_tab_2](./Images/pipeline_storage_manager_5.png)

2. Use this tab to support financial reconciliation and reporting.

#### Storage Balance Strategy and Targets tab

1. The **Storage Balance Strategy and Targets** tab compares storage balances against predefined strategic targets.

2. This tab:

      - Displays planned versus actual balances.
      - Supports operational planning.
      - Highlights deviations from target storage levels.

          | Field | Description |
          |--------|------------|
          | Target Date    | The specific date for which the storage balance target is defined. It represents the checkpoint at which actual balances are compared against planned values.   |
          | Vol or Perc    | Indicates whether the target is expressed as an absolute volume or as a percentage of total storage capacity.    | 
          | Min Range      | The minimum acceptable storage level (volume or percentage). Falling below this range may indicate underutilization or supply risk.   |
          | Max Range      | The maximum allowable storage level (volume or percentage). Exceeding this range may indicate overcapacity or operational constraints.   |
          | Pipeline Storage Contract ID     | Unique identifier for the storage contract associated with the pipeline, used to track contractual storage rights and obligations.   |
          | Pipeline Storage Contract Plan ID      |  Identifier for the specific plan or version of the storage contract, often used for planning scenarios or forecast configurations.  |
          | MSQ       | **Maximum Storage Quantity** the upper limit of gas or commodity that can be stored under the contract at a given time.    |
          | MDID        | **Maximum Daily Injection/Demand** the maximum quantity that can be injected into storage (or demanded) per day.   |
          | MDWQ      | **Maximum Daily Withdrawal Quantity** the maximum quantity that can be withdrawn from storage per day.   |
          | Min SQ     | **Minimum Storage Quantity** the minimum required inventory level that must be maintained in storage, often defined contractually.   |
          | Contract Name     | The descriptive name of the pipeline storage contract for easy identification in the system.  |
          | Pipeline Location ID     | Identifier representing the physical or logical location within the pipeline network where the storage is situated.   |
          | Pipeline ID     | Unique identifier for the pipeline associated with the storage facility.   |
          | Cumulative Balance    | The aggregated storage balance up to the target date, reflecting total injected minus withdrawn quantities over time.   |

#### AMA and Capacity Release tab

1. The **AMA and Capacity Release** tab displays information related to Asset Management Agreements and capacity release activity.

2. This tab:
     - Tracks capacity released to third parties.
     - Supports reconciliation of released volumes against storage balances.
     - Helps ensure compliance with contractual and regulatory requirements.

#### Storage Balancing Rules tab

1. The **Storage Balancing Rules** tab displays balancing rules configured for the storage contract.

2. This tab:   
     
     - Identifies defined rule thresholds.
     - Highlights violations when activity exceeds limits.
     - Supports proactive operational monitoring.

---

### Step 5: Verify storage data

Confirm that:

- Loaded data matches selected filters  
- Storage balances are accurate  
- Violations are correctly identified  
- Valuation reflects pricing and volume changes 

---

## Results section explanation

After reviewing storage activity:

- Storage balances reflect finalized operational volumes.
- Daily injections and withdrawals update cumulative balances.
- Valuation data supports financial reporting and settlement.
- Rule violations are visible for compliance review.
- Data supports downstream processes such as:
     
     - Storage valuation
     - Risk analysis
     - Regulatory reporting
     - Operational planning

---

## Key points

- **Pipeline** is a mandatory field in the storage query section.
- Storage contracts must be active for the selected date range.
- Daily storage activity drives cumulative balances and valuation.
- BAV logic directly impacts storage balances and compliance.
- Use show violations only to quickly identify operational risks.

---

## Summary

The **Pipeline Storage Manager** screen provides a centralized operational view of pipeline storage contracts by combining contract data, daily storage activity, valuation metrics, and balancing rules in a single interface.

This screen allows you to monitor storage performance, validate contractual compliance, analyze valuation impact, and support informed operational and financial decision-making across **nGenue**.

---