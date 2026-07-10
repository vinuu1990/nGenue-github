# Review pipeline nomination planning

The **Pipeline Nomination Planning** screen is a consolidated workspace used to analyze and validate pipeline supply, demand, and net physical position before nominations are created. All the data displayed in this screen is derived, not manually entered here. Each section pulls its data from specific nGenue modules.

It aggregates data from deals, contracts, storage, pooling, interconnects, and imbalance records to provide a single source of truth for pre-nomination balancing in **nGenue**.

---

## Prerequisites

Before accessing the **Pipeline Nomination Planning** screen, ensure that:

- You have permission to view or modify records in the **Pipeline Nomination Planning** screen.  
- The [pipelines](../getting_started/configure_pipeline.md#step-2-create-a-pipeline-record) is configured and active.  
- Transport, storage, pooling, and PAL contracts exist.  
- Purchase and sales deals are available.  
- [Interconnects](../getting_started/configure_pipeline.md#step-5-interconnects) and receipt/delivery points are defined.

---

## Procedure to review pipeline nomination planning

### Step 1: Access the Pipeline Nomination Planning screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Pipeline Nomination Planning* in the search bar.
4. Select `Pipeline Nomination Planning` from the results.

     ![pipeline_nomination_planning_search](./images/pipeline_nomination_planning_1.png)

5. The **Pipeline Storage Overview** screen opens.
6. The screen contains four main sections:

    - **Nomination Settings** (Top panel)
    - **Planned Supply Side** (Left panel)
    - **Physical Position** (Center panel)
    - **Planned Demand Side** (Right panel)

         ![pipeline_nomination_planning_results](./images/pipeline_nomination_planning_2.png)

         Each section contributes to calculating and validating the net pipeline position.

---

### Step 2: Configure planning parameters

1. In the **Nomination Settings** section, configure the required fields:

    | Field | Description |
    |------|------------|
    | As Of Date | Defines the gas day used for planning and data aggregation. ll contract, deal, storage, and pooling data is filtered based on this date. This date is used as the nomination effective date during planning. |
    | Pipeline | Select the pipeline to analyze the operational data. |
    | Zone | Optional filter for pipeline zone. Zone definitions are sourced from [Pipeline Configuration](../getting_started/configure_pipeline.md) screen. |
    | Legal Entity / Business Unit | Filters data based on ownership and responsibility These values map directly to: <br> Deal Management <br> Pipeline Contract ownership <br> Storage Contract ownership |

2. Ensure the selected parameters match the intended planning scope.

---

### Step 3: Execute the planning query

1. Click `Execute Planning Query`.

2. The system retrieves and aggregates data from:

    - **Deal Management (Purchase Deals)**: Transactions representing planned gas purchases. These contribute to supply (gas entering the pipeline).

    - **Pipeline Contracts**: Agreements governing the transportation of gas through pipelines. They define capacity, receipt/delivery points, and operational rules used in planning.

    - **Storage Contracts**: Use this section to view planned withdrawals from storage facilities that inject gas into the pipeline. Storage withdrawals act as physical supply, increase available pipeline volume, and directly impact the Physical Position. Fetch the details from the **[Pipeline Contracts](../etrm/pipeline_contracts.md)** screen.

    - **PAL Contracts**: View withdrawals from PAL agreements where gas returns to the pipeline. Treat these withdrawals as supply, similar to storage withdrawals. Fetch the details from the **PAL contracts** screen.
       
    - **Pooling**: Use this section to view planned withdrawals from storage facilities that inject gas into the pipeline. Storage withdrawals act as physical supply, increase available pipeline volume, and directly impact the Physical Position. Fetch the details from the **[Pipeline Contracts](../etrm/pipeline_contracts.md)** screen.

    - **Interconnects**: Use this section to view planned withdrawals from storage facilities that inject gas into the pipeline. Storage withdrawals act as physical supply, increase available pipeline volume, and directly impact the Physical Position. Fetch the details from the **[PZL](../getting_started/configure_pipeline.md)** screen.

    - **Imbalance records**: Use this section to view planned withdrawals from storage facilities that inject gas into the pipeline. Storage withdrawals act as physical supply, increase available pipeline volume, and directly impact the Physical Position. Fetch the details from the **[PZL](../getting_started/configure_pipeline.md)** screen.

    !!!info
        - Volumes reflect **Deal-Level Planned Quantities**, not scheduled nominations.
        - Receipt locations are validated against pipeline receipt points.
        - Fuel and loss are not netted here - this is gross supply.

3. Planning data is loaded successfully.

---

### Step 4: Review planned supply

1. In the **Planned Supply Side** section, review all sources of gas entering the pipeline.

2. Analyze the following components:

    - **Purchase Deals** - Planned incoming supply.  
    - **Storage Withdrawals** - Gas injected from storage.  
    - **PAL Withdrawals** - Returned gas from park-and-loan agreements.  
    - **Pool Withdrawals** - Gas withdrawn from pools.  
    - **Interconnect Receipts** - Gas entering through [interconnects](../getting_started/configure_pipeline.md#step-5-interconnects).  
    - **Imbalances (long)** - Excess gas contributing to supply.  

3. Validate that:

    - Supply volumes are accurate.  
    - Sources align with operational expectations. 

---

### Step 5: Review planned demand

1. In the **Planned Demand Side** section, review all gas exiting the pipeline.

2. Analyze the following components:

    - **Sales deals** - Planned outgoing demand.  
    - **Storage injections** - Gas sent to storage.  
    - **PAL injections** - Gas delivered under park-and-loan agreements.  
    - **Pool injections** - Gas allocated to pools.  
    - **Interconnect deliveries** - Gas exiting through interconnects.  
    - **Imbalances (short)** - Deficit contributing to demand.  

3. Validate that:

    - Demand volumes are accurate.  
    - Deliveries align with contractual obligations. 

---

### Step 6: Analyze physical position

1. In the **Physical Position** section.
2. Review the calculated net position.
3. The system calculates the net physical position:

    Total Supply <br>
    – Total Demand <br>
    ± Storage activity <br>
    ± Pooling activity <br>
    ± Interconnect flows <br>
    ± Imbalances <br>
    = Net Physical Position <br>

4. Use this result to evaluate the operational feasibility of the pipeline for the selected gas day.
5. Interpret the result:

    - **Balanced** → Supply equals demand  
    - **Long** → Excess gas in the pipeline  
    - **Short** → Insufficient gas to meet demand

### Step 7: Verify pipeline balance

1. Confirm that:

    - Supply and demand are aligned 
    - No unexpected imbalances exist  
    - Physical position is operationally feasible  

2. Identify and resolve any discrepancies before proceeding to nomination.

---

## Key points

- This screen is used for **analysis only** and does not create nominations.  
- All data is **derived from upstream systems** and cannot be edited here.  
- Supply represents gas entering the pipeline.  
- Demand represents gas exiting the pipeline.  
- Physical position determines operational feasibility.  
- Imbalances indicate surplus or deficit conditions. 

---

## Summary

The **Pipeline Nomination Planning** screen enables users to validate pipeline balance before executing nominations.

By reviewing supply, demand, and physical position, you can proactively identify imbalances, ensure operational feasibility, and prepare accurate nomination strategies within **nGenue**.

---