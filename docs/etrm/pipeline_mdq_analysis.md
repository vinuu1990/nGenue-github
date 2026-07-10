# Analyze pipeline MDQ usage

The **Pipeline MDQ Analysis** screen enables you to evaluate how much of a contract’s **Maximum Daily Quantity (MDQ)** is consumed within a selected period and how much capacity remains available.

This screen provides visibility into:

* Daily MDQ consumption
* Nomination volumes applied against MDQ
* Remaining MDQ balance
* Contract-level constraint adherence
* Release quantities reducing available MDQ
* Net receipt and delivery volumes after fuel

Use this screen to monitor MDQ utilization and support operational and contractual decision-making.

---

## Prerequisites

Before you analyze MDQ usage, ensure that:

- You have add or modify permissions for the **Pipeline MDQ Analysis** screen.
- Transportation contracts are configured with **MDQ values** in the **Pipeline Contract** screen.
- Pipelines and contract types are configured in the system.
- Daily nominations and scheduled quantities are available.
- Capacity release records exist if the contract supports MDQ release.

---

## Procedure to analyze MDQ usage 

### Step 1: Access the Pipeline MDQ Analysis screen


1. Log in to **nGenue**.
2. Click `Search`.
3. Enter _Pipeline MDQ_ in the search bar.
4. Select `Pipeline MDQ Analysis` from the results. 
 ![pipeline_mdq_1](./images/pipeline_mdq_1.png)

5. The **Pipeline MDQ Analysis (Pipeline Management)** screen appears.
6. The screen contains two sections:

    - **Pipeline MDQ Analysis Query**: Defines filters to retrieve MDQ data
    - **Pipeline MDQ Analysis Results**: Displays aggregated MDQ usage

     ![pipeline_mdq_2](./images/pipeline_mdq_2.png)
     

### Step 2: Define filters in the Pipeline MDQ Analysis Query section

Use the Pipeline MDQ Analysis Query section to specify the data to retrieve.

| Fields | Description |
| --- | --- |
| From | The starting date of the analysis period. MDQ usage is evaluated beginning from this date. All nominations and MDQ entries earlier than this date are ignored. |
| To | The ending date of the analysis period. Users can analyze MDQ usage up to a future date or limit it to past historical usage.|
| Pipeline(s) | A list of available pipeline systems. Checking a pipeline ensures only MDQ data belonging to that pipeline is included. Multiple pipelines can be selected simultaneously for cross-pipeline MDQ review. |
| Contract Type(s)| Allows filtering MDQ data by contract category. MDQ is typically associated with firm transport contracts. |

Once filters are selected, click `Load MDQ Analysis` to populate the results section.

![pipeline_mdq_3](./images/pipeline_mdq_3.png)

### Step 3: Review MDQ summary results

The results grid displays aggregated **Daily MDQ Usage** by contract.

1. **Nom_Date**: The gas day for which MDQ is being evaluated. All nomination activity referencing this date contributes to that day's MDQ usage.
2. **Agreement Name**: The specific transportation contract used. This value groups MDQ usage by contract, allowing users to quickly determine which contract is nearing or exceeding its MDQ.
3. **MDQ**: Maximum Daily Quantity defined in the contract. This value is populated from the **Pipeline Contract** screen allotted in the **Default MDQ Value** field within the **Transport Agreement** section.
    ![pipeline_mdq_5](./images/pipeline_mdq_5.png)

4. **Qty Used**: The total scheduled quantity for the gas day. It includes receipt volumes attributed to that contract. If multiple nominations exist, this number is the sum of all relevant nominations. The data is populated from the volume that you nominate in the **Pipeline Scheduling** screen.
    ![pipeline_mdq_6](./images/pipeline_mdq_6.png)

5. **MDQ Balance**: The **MDQ Balance** is calculated as: **MDQ – Qty** Used. This is the remaining capacity available for the day. **0** means the contract is fully utilized.
    
    ![pipeline_mdq_4](./images/pipeline_mdq_4.png)

This section helps analysts quickly see whether daily scheduled quantities approached or exceeded available MDQ.

### Step 4: Review capacity release MDQ details

The bottom left grid displays capacity releases associated with the MDQ contract. If the pipeline supports capacity releases, part of the MDQ can be temporarily allocated to a replacement shipper.

| Fields | Description |
| --- | --- |
| Release Start | Start date of the release period where the contract holder transfers part of their MDQ to another party. Only MDQ within this timeframe is impacted. |
| Release End | Last date of the release period. After this date, MDQ fully returns to the contract holder.|
| Released MDCQ | The maximum daily contract quantity that has been released. This reduces the host shipper’s available MDQ during the release window. |
| Release Name| Identifier or description of the release record. Often reflects the replacement shipper or contract number.|

* If no release activity exists, the grid will show **No data to display**.
* Released quantities reduce the available MDQ during the release period.

### Step 5: Review detailed Nomination-Level MDQ Usage

The lower-right grid displays nomination-level data contributing to MDQ usage.

| Fields | Description |
| --- | --- |
| Nomination # | Unique ID for the nomination transaction. Helps trace MDQ usage to a specific nomination.|
| Nom Date | The nomination date associated with the scheduled gas. Should correspond with NOM_DATE in the summary section. |
| Rec Volume | The receipt-side quantity nominated. This contributes directly to Qty Used.|
| Fuel Loss| Volume deducted as fuel for pipeline transportation. Does not change MDQ but affects net delivery. |
| Del Volume | The delivered volume after fuel adjustments. Reflects the net scheduled flow.|

* Totals are displayed at the bottom of the grid.
* Fuel loss does not affect MDQ but impacts delivered volume.

<!-- The totals at the bottom row provide aggregate Rec and Del volumes for the selected period. -->

### Step 6: Analyze results and validate MDQ usage

After loading the data, review the results to:

* Verify MDQ compliance
* Identify dates where MDQ was fully consumed
* Check whether releases reduced MDQ availability
* Confirm nomination volumes match usage totals
* Detect over-nominations or scheduling conflicts

This step ensures accurate MDQ planning and avoids contractual penalties.

---

### Step 7: Verify the configuration

1. Select a `date range` and pipelines.
2. Click `Load MDQ Analysis`.
3. Confirm that:
    - MDQ and usage values are displayed correctly
    - MDQ balance reflects expected calculations
    - Release data appears when applicable
    - Nomination totals match scheduled quantities



## Key points to remember

1. MDQ values come directly from the transportation contract setup.
2. MDQ Balance reaching zero indicates the contract is fully utilized for the day.
3. Capacity releases reduce available MDQ and may cause MDQ Balance shortages.
4. Fuel Loss does **not** impact MDQ calculations—it only affects delivered volume.
5. Contract Type filtering helps analyze MDQ by AMA, FT, IT, etc.
6. The collapsible top grid allows grouping by date, contract, or MDQ value.

---

## Summary

The **Pipeline MDQ Analysis** screen provides a complete view of daily MDQ utilization, nomination consumption, and release-adjusted capacity. 

It helps you to:

* Monitor MDQ adherence
* Validate nomination behavior
* Identify contract limitations
* Ensure compliance with pipeline tariff rules

This screen is essential for daily scheduling, long-term contract management, and preventing MDQ overuse.

---

