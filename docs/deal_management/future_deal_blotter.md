# Configure futures deal blotter

The **Futures Deal Blotter** screen is used to create, and manage futures deals within the **Deal Management** module.

Use this screen to generate pending futures contracts using predefined templates, review trade details, and book finalized deals with statuses such as *Active* or *What-If*.

The primary purpose of the futures deal blotter is to:

* Create and track futures contracts for a selected time frame.  
* Associate deals with templates, strategies, and counterparties.  
* Generate pending deal entries for review.  
* Book futures contracts with selected trade statuses.  
* Maintain audit traceability for trading workflows. 

---

## Prerequisites

Before you configure futures deals, ensure that:

- You have add or modify permissions for the **Futures Deal Blotter** screen.
- Required [counterparties](../getting_started/counterparty/create_counterparty.md) are configured.
- [Legal entities](../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) and [business units](../getting_started/configure_book_structure.md#step-3-add-a-business-unit) are set up.
- [Supply regions](../getting_started/configure_supply_region.md) and [pipelines](../getting_started/configure_pipeline.md) are configured.
- [Portfolios](../getting_started/configure_book_structure.md#step-4-add-a-portfolio) and [strategy](../getting_started/configure_book_structure.md#step-5-add-a-strategy) are defined.
- [Pipeline Zone Location (PZL)](../getting_started/configure_pipeline.md) screen and required fields are configured.
- Pricing configurations and instruments required for deal creation are available.
- Futures templates are predefined in the [**Deal Management**](./types_of_deal/physical_deal.md) screen. This is done by selecting the **This deal is a template** checkbox while creating a futures deal.
- Contract months and contract sizes are configured in [Global Settings](../system_configuration/configure_global_settings.md).

---

## Procedure to configure futures deals

### Step 1: Access the Future Deal Blotter screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Futures Deal Blotter_ in the search bar.
4. Select `Futures Deal Blotter` from the results.
    
     ![futures_deal_1](./images/futures_deal_1.png)

5. The **Future Deal Blotter** screen opens.
6. The screen includes two sections:

    - **Futures Blotter Entries** – View and manage pending futures deals
    - **Futures Details** – View booked futures deals
         
         ![futures_deal_2](./images/futures_deal_2.png)

---     

### Step 2: Select a deal template

The **Futures Blotter Entries** section allows you to define filters and generate pending futures deals.

| Field | Description |
|--------|--------------|
| Select Template| Lists all predefined futures templates created in the **Deal Management** screen. Each template defines key deal attributes such as contract month, price method, and contract size.|
| Counterparty | Dropdown to select the counterparty involved in the futures contract. Displays all active counterparties available in the system. |
| Contract Month | Dropdown that specifies the contract month for the futures deal. It lists all active contract months configured in the system, such as *DEC-25* or *JAN-26*.|
| No. of Monthly Contracts | Field used to specify the number of monthly contracts to be created within the defined date range.|
| Create Pending Deals for Entry | Button used to generate pending futures deal entries based on the selected template, counterparty, and contract month. When clicked, the system auto-populates the **Futures Blotter Entries** grid with generated records. |

![futures_deal_3](./images/futures_deal_3.png)

After clicking `Create Pending Deals for Entry`, the system populates the grid with pending entries.

---

### Step 3: Review pending futures blotter entries

Once pending deals are generated, they appear in the **Futures Blotter Entries** grid for verification. Review the generated deals in the **Futures Blotter Entries** grid before booking.

| Field | Description |
|--------|--------------|
| No. of Contracts| Displays the total number of futures contracts created for the selected counterparty and contract month.|
| Start Dt| Represents the start date of the futures contract.|
| End Dt| Represents the end date of the futures contract.|
| Clearing Broker | Displays the clearing broker responsible for clearing the trade through the exchange. |
| Strategy| Displays the strategy applied to the deal (e.g., hedge or trading). |
| Template| Displays the futures template name used for deal creation.|
| Trader| Displays the trader name associated with the deal.|
| Ext Legal Entity| Displays the external legal entity linked to the counterparty or clearing broker. |
| Ext Business Unit | Displays the business unit responsible for executing the trade. |
| Period Type | Specifies the trading period frequency. Options include: <br>• **Daily** – Contract is executed or rolled daily. <br>• **Monthly** – Contract is maintained at a monthly level. <br>• **Quarterly** – Contract spans over a quarterly period. |
| Group Identifier| Displays a unique ID grouping related trades or multi-leg contracts.|
| Deal Group Type | Indicates the type of deal grouping such as *Hedge Group*, *Arbitrage*, or *Spread*.|
| IS_BASE_LOAD| Indicates whether the contract represents base load trading volume. Options include: <br>• **Y** – Contract represents a base load position. <br>• **N** – Contract does not represent base load. |
| CONTRACT_SIZE | Displays the standard size of each futures contract as defined by the exchange. |
| Price Method| Defines how the price is determined for the futures contract. Options include: <br>• **Fixed** – Uses a predetermined price fixed at the time of trade creation. <br>• **Floating** – Price varies based on a reference market or exchange index. <br>• **Average** – Uses an average of settlement prices across a defined period. |
| Deal Source | Indicates the origin of deal creation. Options include: <br>• **Manual** – Created directly by the trader. <br>• **Imported** – Uploaded via interface or external file. <br>• **System Generated** – Automatically created by a batch or automated rule. |
| Price | Displays the price assigned to the futures contract.|
| Month | Displays the trading month associated with the contract.|
| Year| Displays the trading year associated with the contract. |

 ![futures_deal_4](./images/futures_deal_4.png)

---

### Step 4: Book futures deals

After validating the entries, book the deals.

1. Review all pending deal entries for accuracy.
2. From the **Book Above Deal(s) with Trade Status of** dropdown, select a trade status.

    - **Active**: Books the deal as a live transaction included in reporting.  
    - **What-If**: Books the deal as a simulated transaction for analysis.  

3. Click the **Play (▶)** button to book the deals.
4. The system moves booked deals to the **Futures Details** section.

     ![futures_deal_5](./images/futures_deal_5.png)

---

### Step 5: Review futures deals

The **Futures Details** section displays all booked deals for the selected date.

| Field | Description |
|--------|--------------|
| Created Date| Displays the date on which the futures deal was created or booked.|
| No. of Contracts| Displays the number of futures contracts booked for the selected period.|
| Start Dt| Represents the effective start date of the booked deal. |
| End Dt| Represents the end date of the booked deal. |
| Clearing Broker | Displays the clearing broker name associated with the booked trade. |
| Strategy| Displays the strategy applied to the futures contract.|
| Template| Displays the template name from which the futures contract was derived. |
| Trader| Displays the name of the trader who executed the deal.|
| Ext Legal Entity| Displays the external legal entity assigned to the trade. |
| Ext Business Unit | Displays the external business unit executing the trade.|
| Period Type | Defines the period type for the trade (Daily, Monthly, Quarterly).|
| Link Identifier | Displays a unique identifier linking this deal with other associated trades.|
| Deal Link Type ID | Displays the type of linkage with other trades, such as *Spread*, *Calendar Roll*, or *Cross-Month Hedge*.|
| IS_BASE_LOAD| Indicates whether the contract represents a base load position (Y/N). |
| CONTRACT_SIZE | Displays the standardized size of the contract as defined by the exchange.|
| Price Method| Displays the selected price method for the booked deal: Fixed, Floating, or Average.|
| Price | Displays the assigned or settled price for the futures contract.|
| Month | Displays the trading month. |
| Year| Displays the trading year.|
| Futures Type| Displays the classification of the futures contract, such as *Financial Futures*, *Commodity Futures*, or *Energy Futures*. |
| Contract Month| Displays the specific contract month selected at the time of booking. |
| CP Type | Displays the counterparty type, such as *Agent*, *Broker*, or *End User*. |
| Template| Displays the name of the template under which the deal was generated. |

If no records exist, the system displays **No data to display**.

---

## Key points

* **Align contract month with templates**: Ensure the selected contract month matches the template configuration.
* **Avoid overlapping deals**: Do not create deals with overlapping date ranges for the same counterparty.
* **Validate contract count**: Ensure the number of contracts reflects the intended trading volume.
* **Verify broker and pricing**: Confirm the clearing broker and pricing method before booking.
* **Use trade status appropriately**: Use Active for live trades and What-If for simulations.

---

## Summary

The **Futures Deal Blotter** screen provides a structured interface to create, review, and book futures contracts. It ensures that trade details such as contract month, pricing method, and counterparty are captured accurately.

After configuration, deal details are available in the [**Mark to Market**](../etrm/configure_mark_to_market.md) screen for valuation.

---