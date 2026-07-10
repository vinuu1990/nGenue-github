# Configure swap deal blotter

The **Swap Deal Blotter** screen is used to create, review, and book swap deals between counterparties in the **Deal Management** module.

Use this screen to generate pending swap entries using predefined templates and convert them into booked deals with trade statuses such as *Active* or *What-If*.

The primary purpose of the swap deal blotter is to:

* Create and track swap deals within a selected date range.  
* Associate deals with a **counterparty**, **strategy**, and **template**.  
* Generate pending deal entries for review.  
* Book finalized swap deals with selected trade statuses.  
* Maintain audit traceability for deal execution.  

---

## Prerequisites

Before you configure swap deals, ensure that:

- You have add or modify permissions for the **Swap Deal Blotter** screen.
- Required [counterparties](../getting_started/counterparty/create_counterparty.md) are configured.
- [Legal entities](../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) and [business units](../getting_started/configure_book_structure.md#step-3-add-a-business-unit) are set up.
- [Supply regions](../getting_started/configure_supply_region.md) and [pipelines](../getting_started/configure_pipeline.md) are configured.
- [Portfolios](../getting_started/configure_book_structure.md#step-4-add-a-portfolio) and [strategy](../getting_started/configure_book_structure.md#step-5-add-a-strategy) are defined.
- [Pipeline Zone Location (PZL)](../getting_started/pipeline.md) screen and required fields are configured.
- Pricing configurations and instruments required for deal creation are available.
- Swap deal templates are created and available in the system.
- The selected start and end dates fall within an open trade period.

---

## Procedure to configure swap deals

### Step 1: Access the Swap Deal Blotter screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Swap Deal Blotter_ in the search bar.
4. Select `Swap Deal Blotter` from the results.
 
     ![swap_deal_1](./images/swap_deal_1.png)

5. The **Swap Deal Blotter** screen opens.
6. The screen includes two sections:

     - **Swap Blotter Entries** – Filter and search deals
     - **Swap Deal Details** – View and update selected deals
     
         ![swap_deal_2](./images/swap_deal_2.png)

---

### Step 2: Select a deal template and generate entries

1. In the **Swap Blotter Entries** section, select a template from the `Select Template` dropdown.
2. Select a swap deal template which you have created in the [**Deal Management**](../deal_management/types_of_deal/physical_deal.md) screen.
3. Enter the _Start Dt_ and _End Dt_.
4. (Optional) Select a `Counterparty`.
5. Click `Create Pending Deals for Entry`.
     
     ![swap_deal_3](./images/swap_deal_3.png)

The system generates pending swap entries based on the selected criteria.

---

### Step 3: Review pending swap entries

The system displays the list of swap blotter entries that match the filter criteria. Review the generated swap entries before booking.  

Each record shows key trade details as described in the table below:

| Field | Description |
|--------|--------------|
| Volume | Displays the trade volume associated with the swap deal.|
| Start Dt | Indicates the start date of the swap deal validity. |
| End Dt | Indicates the end date of the swap deal validity. |
| Counterparty | Displays the counterparty organization involved in the swap.|
| Strategy | Displays the selected trading or hedging strategy.|
| Template | Indicates the template type used for deal creation. |
| Trader | Displays the trader name who is creating or booking the deal.|
| Ext Legal Entity | Indicates the external legal entity code linked to the counterparty. |
| Ext Business Unit | Displays the external business unit name. |
| Volume Period     | Defines the frequency of trade volume. The available options are: <br>• **Daily** – Volume applies to each day in the period. <br>• **Weekly** – Volume applies to each week. <br>• **Monthly** – Volume applies to each month. |
| Group ID | Displays the deal grouping identifier (if applicable). Used for linking related trades.|

![swap_deal_3](./images/swap_deal_3.png)

---

### Step 4: Book swap deals

1. Review all pending deal entries.
2. From the **Book Above Deal(s) with Trade Status of** dropdown, select a trade status:

     - **Active**: Books the deal as a live transaction included in reporting.  
     - **What-If**: Books the deal as a simulated transaction for analysis.  

3. Click the **Play (▶)** button to book the selected deal(s).
    
     ![swap_deal_4](./images/swap_deal_4.png)

The system updates the deal status and moves records to the **Swap Deal Details** section.

---

### Step 5: Review booked swap deals

Review the booked swap deals in the **Swap Deal Details** section which are filtered by the selected **Created Date**.
Each record includes in-depth trade attributes as shown below:

| Field | Description |
|--------|--------------|
| Volume | The confirmed trade volume for the booked swap deal. |
| Start Dt / End Dt| The effective start and end dates for the booked swap deal.|
| Counterparty | The counterparty organization associated with the deal.|
| Strategy | The trading strategy under which the deal is booked. |
| Template | The selected swap template applied during booking. |
| Trader | The trader responsible for executing the deal. |
| Ext Legal Entity / Ext Business Unit | The external legal entity and business unit associated with the deal.|
| Period Type       | Defines the trade period type. Options include: <br>• **Daily** – Deal settles or rolls on a daily basis. <br>• **Weekly** – Deal aggregates into weekly settlement periods. <br>• **Monthly** – Deal rolls on a monthly settlement cycle. |
| Link Identifier| A unique system-generated identifier linking this deal to related trades or hedge instruments. |
| Deal Link Type ID| Identifies the type of linkage (e.g., *Swap Pair*, *Mirror Deal*). |
| Price Method      | Specifies how the deal price is determined. Options include: <br>• **Fixed** – A pre-agreed fixed price per unit is applied for the entire deal period. <br>• **Floating** – The price is determined based on an external price index or benchmark (for example, daily or monthly price postings). |
| Deal Source       | Indicates the source of deal creation. Options include: <br>• **Manual Entry** – Entered manually by the trader. <br>• **Imported** – Uploaded through an external interface or data file. <br>• **System Generated** – Automatically created by the system as part of hedging or portfolio balancing logic. |
| Fixed/Float| Identifies whether the deal leg is fixed or floating. Options include: <br>• **Fixed** – Price remains constant for the deal duration. <br>• **Float** – Price varies based on an external index or floating rate. |
| Fixed Price| Displays the fixed price per unit, applicable for fixed leg deals. |
| Index| Displays the price index or benchmark associated with floating leg deals. Examples include published market indices or regional gas hubs. |

If no deals exist for the selected date, the system displays **“No data to display”**.

---

## Key points

* **Validate date ranges**: Avoid overlapping deals for the same counterparty and strategy.  
* **Use valid templates**: Ensure templates and strategies are configured before booking.  
* **Maintain consistency**: Use consistent volume periods to avoid reconciliation issues.  
* **Review before booking**: Verify all entries before booking.  
* **Use What-If for simulation**: Validate scenarios before setting deals to Active.  

---

## Summary

The **Swap Deal Blotter** screen provides a centralized interface to create, review, and book swap deals. It ensures that key trade details such as counterparty, strategy, volume, and pricing are captured accurately.

After configuration, deal details are reflected in the [**Mark to Market**](../etrm/configure_mark_to_market.md) screen for valuation.

---