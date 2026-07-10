# Run monthly initialization process

In the natural gas industry, core system records such as charges, indexes, weather data, pool balances, and daily usage placeholders must exist before operational processing, billing, and settlement can occur. 
These records are created on a monthly basis to support all downstream workflows. Skipping or partially completing monthly initialization can cause missing daily usage records, failed calculations, billing delays, and incomplete reporting.

The **Monthly Initialization Process** screen prepares the system for upcoming operational months by creating these required baseline records. This ensures that daily usage processing, pricing, balancing, forecasting, and billing activities can proceed without interruption.

---

## Prerequisites

Before working with the **Monthly Initialization Process** screen, ensure that:

- You have permission to add or modify records in the **Monthly Initialization Process** screen.  
- Required master data such as [LDC](./ldcs_overview.md), [LDC pools](./pool_management/understand_pool_management.md), [rate charges](./ldc_meter_types.md), [indexes](../etrm/indices_and_curves.md), and [weather zones](../volume_management/weather_zone.md) is configured.  
- No billing or settlement processes are actively running for the selected period.  
- You understand the operational impact of initializing future months.

---

## Procedure to run the monthly initialization process

### Step 1: Access the Monthly Initialization Process screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Monthly Initialization Process* in the search bar.
4. Select `Monthly Initialization Process` from the results.

     ![monthly_initialization_process_1](./images/monthly_initialization_process_1.png)

5. The **Monthly Initialization Process** screen opens.

     ![monthly_initialization_process_4](./images/monthly_initialization_process_4.png)

     The **Monthly Initialization Process** screen is opened and ready for configuration.

    !!!note
        At the top of the screen, the system displays important reference information:<br>
            1. **Last Initialization was for**: Indicates the most recent month and year that were initialized.<br>
            2. **Month was last initialized on**: Displays the date on which the last initialization was completed.<br>
            3. **Initialization will create records for 3 months forward** – Indicates that running the process creates records for the selected month and the next two months.<br>
        This information helps prevent duplicate initialization and ensures correct sequencing.

---

### Step 2: Define the month and initialization scope

1. In the **Month to Initialize** section, configure the required fields:

    | Field | Description |
    | --- | --- |
    | Month| Select the calendar month from which initialization should start.|
    | Year | Select the year corresponding to the selected month. |
    | Start at | Specifies the initialization step where the process should begin. This option is commonly used when restarting a partially completed initialization or when a specific downstream component needs to be reinitialized. The available options are described below: <br><br> **LDC Charges** – Initializes monthly LDC-level charge records required for pricing and billing calculations. This step must be completed before any rate- or usage-dependent processes can run. <br><br> **Indexes** – Initializes monthly index records used for floating or indexed pricing structures. This step is required for contracts and rate riders that depend on market or index-based pricing. <br><br> **Weather** – Creates monthly weather records used for load profiling, forecasting, and weather-driven usage calculations. <br><br> **Group Balancing** – Initializes group balancing records used to track pooled or grouped volume balancing across facilities or end users. This step supports imbalance management and settlement workflows. <br><br> **Daily Usage** – Creates daily usage placeholder records required for daily volume processing, allocations, and reconciliation. No daily usage calculations can occur without this step. <br><br> **End User MDQ’s** – Initializes daily Maximum Daily Quantity (MDQ) limits at the end user level. These limits are used for validation, balancing, and cashout calculations. <br><br> **Facility MDQ’s** – Initializes daily MDQ limits at the facility level, supporting facility-specific balancing and constraint enforcement. <br><br> **System History** – Updates system history and audit records to reflect the initialization activity. This step ensures traceability and compliance reporting. |
    | This Step Only | When selected, runs only the chosen initialization step without executing subsequent steps. This option is typically used for targeted corrections or controlled reprocessing.|

     ![monthly_initialization_process_2](./images/monthly_initialization_process_2.png)

2. These settings control where the initialization begins and how much of the process is executed.
3. Ensure the selected options match the intended initialization scope.

---

### Step 3: Review initialization status

1. In the **Completed Initializations** section, review the status of each step:

    | Initialization step    | Description                                                                   |
    | ---------------------- | ----------------------------------------------------------------------------- |
    | Monthly LDC Charges    | Creates monthly charge records required for pricing and billing calculations. |
    | Monthly Indexes        | Initializes index records used for floating or indexed pricing structures.    |
    | Weather Records        | Creates monthly weather records used for load profiling and forecasting.      |
    | Pool Balance Records   | Initializes pool-level balance tracking for volume management.                |
    | Daily Usage Records    | Creates daily usage placeholders required for daily volume processing.        |
    | Daily End User Limits  | Initializes daily volume limits at the end user level.                        |
    | Daily Facility Limits  | Initializes daily volume limits at the facility level.                        |
    | System History Updated | Indicates whether system audit and history tables were updated.               |

2. Identify:
     - Completed steps (checked)  
     - Pending steps (unchecked) 

---

### Step 4: Start or manage initialization

1. Review all selected month, year and ensure accuracy.
2. Confirm that no conflicting processes are running.
3. Click `Start Initialization` to begin.
4. If needed:
    - Click `Abort` to stop the process.  
    - Click `Cancel` to exit without starting. 

     ![monthly_initialization_process_3](./images/monthly_initialization_process_3.png)

5. Monitor system messages for progress and execution status.

!!!note "Note"
    During execution, the screen displays progress information and system messages that indicate the current step and processing context.

---

## Key points

- Monthly initialization prepares the system for future operational periods.  
- The process creates records **three months forward** from the selected month.  
- Initialization must be completed before usage, pricing, and billing can proceed.  
- The process supports partial execution and restart scenarios.  
- Always run initialization during controlled operational windows. 

---

## Summary

The **Monthly Initialization Process** screen provides a structured and auditable way to prepare nGenue for future operational activity.

By creating required records in advance and tracking execution status, this process ensures that volume processing, pricing, billing, and settlement workflows operate smoothly and without interruption.

---