# Configure physical deal blotter

The **Physical Deal Blotter** screen is used to create, manage, and book **physical commodity deals** between counterparties within the **Deal Management** module.

Use this screen to standardize deal creation using predefined templates, volume types, and pricing structures. It also allows you to review pending trades and book finalized deals with statuses such as _Active_ or _What-If_.

The primary purposes of the physical deal blotter are to:

* Create and record physical buy/sell deals within a defined date range.  
* Link each deal to a counterparty, strategy, and predefined template.  
* Apply volume and pricing configurations such as daily or monthly pricing.  
* Generate and book finalized trades with selected trade statuses.  
* Provide visibility into both pending and booked physical trades. 

---

## Prerequisites

Before you configure physical deals, ensure that:

- You have add or modify permissions for the **Physical Deal Blotter** screen.
- Required [counterparties](../getting_started/counterparty/create_counterparty.md) are configured.
- [Legal entities](../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) and [business units](../getting_started/configure_book_structure.md#step-3-add-a-business-unit) are set up.
- [Supply regions](../getting_started/configure_supply_region.md) and [pipelines](../getting_started/configure_pipeline.md) are configured.
- [Portfolios](../getting_started/configure_book_structure.md#step-4-add-a-portfolio) and [strategy](../getting_started/configure_book_structure.md#step-5-add-a-strategy) are defined.
- Deal templates (for example, buy or sell templates) are predefined in the [**Deal Management**](./types_of_deal/physical_deal.md) screen.
- Pricing configurations and instruments required for deal creation are available.
- Physical deal templates are available and configured as templates.

---

## Procedure to configure physical deals

### Step 1: Access the Physical Deal Blotter screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Physical deal_ in the search bar.
4. Select `Phys Deal Blotter` from the results.
 ![phys_deal_1](./images/phys_deal_1.png)

5. The **Physical Deal Blotter** screen opens.
6. The screen includes two sections:

    - **Create New Transactions** – Add and review pending physical deals
    - **Physical Deal Listing** – View booked deals
     ![phys_deal_2](./images/phys_deal_2.png)

---

### Step 2: Configure deal template and input details

The **Physical Deal Blotter – Create New Transactions** section allows users to configure and define physical deal parameters.

| Field | Description |
|--------|--------------|
| Select Template| Displays all predefined physical deal templates created in the **Deal Management** screen. Templates define base deal characteristics such as deal type (buy/sell), pricing type, and period type.|
| Start Date | Defines the start date of the physical delivery or transaction period. Must align with the trading calendar.|
| End Date | Defines the end date of the transaction or delivery period. |
| Counterparty | Displays the list of active counterparties. The selected counterparty will be associated with the physical deal.|
| Volume Type| Determines how the deal volume will be applied. Options include: <br>• **Daily** – The same volume is applied for each day in the deal period. <br>• **Monthly** – The volume applies as an aggregated monthly value. |
| Pricing Type | Determines the pricing structure for the deal. Options include: <br>• **Daily** – The price varies daily and may be indexed. <br>• **Monthly** – The price remains constant for the entire month or contract period.|
| Volume | Specifies the transaction quantity or volume for the deal.|
| Add Deal(s) to Blotter | A command button that creates pending physical deal entries using the defined parameters. When clicked, the system populates the **Trade Details** grid with the generated entry. |

![phys_deal_3](./images/phys_deal_3.png)

---

### Step 3: Review pending deal entries

Once deals are added to the blotter, they appear in the **Trade Details** grid under **Physical Deal Blotter – Create New Transactions**.

| Field | Description |
|--------|--------------|
| Location | Displays the physical delivery or transaction location.|
| Start Dt | Indicates the start date of the physical transaction.|
| End Dt | Indicates the end date of the transaction. |
| Counterparty | Displays the counterparty associated with the deal.|
| Strategy | Displays the associated trading or hedging strategy. |
| Template | Displays the deal template used to create this transaction.|
| Trader | Displays the trader name responsible for executing the deal. |
| Ext Legal Entity | Displays the external legal entity linked to the deal. |
| Ext Business Unit| Displays the external business unit managing the transaction.|
| Volume Period| Indicates how the volume is applied, based on the selected **Volume Type**. Values include *Daily* or *Monthly*. |
| Group Identifier | Displays a system-generated identifier used to group related deals.|
| Deal Group Type| Displays the grouping type, such as *Buy Group*, *Sell Group*, or *Hedge Group*. |
| Index| Displays the market index or benchmark used for pricing floating or indexed deals. |
| Is Use Daily Index | A checkbox that, when selected, indicates that daily index pricing is applied to the deal. |
| Publication| Displays the publication or market data source used to derive index prices. Examples include exchange feeds or pricing agencies. |
| Tier Volume| Displays the volume quantity applied per pricing tier or delivery unit.|
| Fixed Price| Displays the fixed price assigned to the deal if the pricing type is fixed or monthly. |

![phys_deal_4](./images/phys_deal_4.png)

---

### Step 4: Book physical deals

After verifying the pending deals, they can be booked into the system.

1. Review all the pending deal entries displayed in the blotter grid.
2. From the **Book Above Deal(s) with Trade Status of** dropdown, select the desired trade status.

     - **Active**: Books the deal as a live transaction. Active deals are included in reporting, exposure, and valuation.
     - **What-If**: Books the deal as a simulated or hypothetical transaction. What-If deals are used for forecasting or pricing analysis and do not impact real positions.

3. Click the **Play (▶)** button to book the deal(s).
     
     ![phys_deal_5](./images/phys_deal_5.png)

4. The system moves booked deals to the **Physical Deal Listing** section.

---

### Step 5: Review booked physical deals

The **Physical Deal Listing** section displays all booked physical deals filtered by **Created Date**. This section contains trade and pricing details for finalized deals.

| Field | Description |
|--------|--------------|
| Created Date | Displays the date when the deal was created or booked.|
| Location | Displays the physical delivery location of the transaction. |
| Start Dt | The effective start date of the physical transaction. |
| End Dt | The effective end date of the transaction.|
| Counterparty | Displays the counterparty associated with the booked deal.|
| Strategy | Displays the strategy applied to the deal.|
| Template | Displays the template name from which the deal was derived. |
| Trader | Displays the trader who executed the deal.|
| Ext Legal Entity | Displays the external legal entity mapped to the counterparty.|
| Ext Business Unit| Displays the external business unit managing the deal.|
| Period Type| Displays the deal period type (Daily, Monthly). |
| Link Identifier| Displays a system-generated unique link ID connecting related deals.|
| Deal Link Type ID| Identifies the linkage type between deals, such as *Buy-Sell Pair*, *Swap Leg*, or *Mirror Deal*. |
| Index| Displays the index name used for price reference. |
| Is Use Daily Index | Displays whether the daily index is applied (checked = Yes).|
| Publication| Displays the publication or data source used for index pricing. |
| Tier Volume| Displays the assigned tier-level volume for the transaction.|
| Fixed Price| Displays the price per unit for fixed or monthly-priced deals.|

![phys_deal_5](./images/phys_deal_5.png)

If no data is found for the selected date, the message **No data to display** is shown.

---

## Key points

* **Align template and configuration**: Ensure volume type and pricing type match the selected template.
* **Validate date ranges**: Avoid overlapping deals for the same counterparty and location.
* **Verify pricing setup**: Confirm index, publication, and pricing configurations are valid.
* **Review before booking**: Validate all deal details before booking to avoid errors.

---

## Summary

The **Physical Deal Blotter** screen provides a single interface to create, manage, and finalize physical commodity transactions efficiently. It ensures that all trade details such as location, counterparty, volume, and pricing are captured accurately before booking.

After configuration, the details from the **Physical Deal Blotter** screen are also reflected in the [**Mark to Market**](../etrm/configure_mark_to_market.md) screen to facilitate mark-to-market value calculations.

---