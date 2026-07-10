# Review gas accrual results

The **Gas Accrual** screen is used to calculate and review daily and monthly gas receipt, burn, and fuel loss data for a specific pipeline. It helps users determine daily imbalances, monitor receipt volumes, and review gas movement for the selected period.

---

## Business benefits

* Tracks daily gas receipts and deliveries.  
* Measures burn and fuel consumption.  
* Calculates average burn rates and total losses.  
* Identifies daily imbalances.  
* Supports operational and accounting reconciliation.  

---

## Prerequisites

Before you review **Gas Accrual**, ensure that:

- You have permission to access or view the **Gas Accrual (Pipeline Scheduling)** screen.  
- The Pipeline is configured in the [Pipeline-Zone-Location (PZL)](../getting_started/configure_pipeline.md) screen.  
- **Transportation contracts** and **daily nominations** are defined and active for the selected pipeline.  
- Daily operational data (receipt and burn) is available for the selected month and year.  

---

## Procedure to review gas accrual results

### Step 1: Access the Gas Accrual screen

1. Log in to **nGenue**.  
2. Click the `Search` icon.  
3. Enter *Gas Accrual* in the search bar.  
4. Select **Gas Accrual** from results.  

5. The **Gas Accrual (Pipeline Scheduling)** screen opens.  
6. The screen contains two main sections:

     - **Gas Accrual Query**: Allows users to define filters and load data for a specific month, year, and pipeline.  

     - **Gas Accrual Results**: Displays daily gas receipt, burn, fuel loss, and imbalance data based on the selected inputs.  

---

### Step 2: Configure query and load data

1. In the **Gas Accrual Query** section, configure the following:

    | Field | Description |
    |------|-------------|
    | Month | Select the month for which gas accrual data is required. |
    | Year | Select the year corresponding to the selected month. |
    | Pipeline (Required) | Select the pipeline. The value is derived from the **PZL Configuration** screen.|

2. Click `Load`.  
3. The system retrieves data and displays it in the **Gas Accrual Results** section.  

---

### Step 3: Review gas accrual results

The **Gas Accrual Results** section displays daily gas data:

| Field | Description |
|------|-------------|
| Date | Displays the transaction date within the selected month. |
| Total Rec | Displays the total receipt quantity for the day. |
| Total Burn | Displays the gas volume used for operational burn. |
| Total Fuel | Displays the calculated fuel loss for the day. |
| Avg Rate | Displays the average fuel loss rate, calculated as *(Total Fuel ÷ Total Rec) × 100*. |
| Daily Imbalance | Displays the difference between total receipts and total consumption. |

This displays receipt, consumption, and imbalance for each day.

---

### Step 4: Validate results

After loading the data:

- Review daily receipt and fuel values.  
- Verify burn and fuel loss calculations.  
- Check daily imbalance values.  

If no data is available, the message **“No data to display”** appears.

---

## Key points

1. The **Pipeline** field is mandatory to load data.  
2. The **Gas Accrual Results** grid is read-only.  
3. Fuel loss and imbalance values are system calculated.  
4. Ensure daily nominations and meter readings are complete before running the process.  
5. Supports reconciliation and reporting.

---

## Summary

The **Gas Accrual** screen is used to review pipeline gas receipt, burn, fuel loss, and imbalance data for a selected period. It helps users validate operational data and review daily gas movement.

---