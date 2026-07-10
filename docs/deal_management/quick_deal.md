# Create a quick deal

The **Quick Deal Process** screen is used to review, validate, and manage multiple deals efficiently in a single interface.

It allows users to query deals, analyze key attributes, and perform bulk updates without navigating individual deal screens.

## Business benefits

* Enables bulk processing of multiple deals in a single action.  
* Improves efficiency in deal validation and confirmation workflows.  
* Reduces manual effort by avoiding individual deal updates.  
* Enhances coordination between trading and operations teams.
* Provides better visibility into deal status and attributes.

---

## Prerequisites

Before creating or managing quick deals, ensure that:

- You have add or modify permission for the **Quick Deal Process** screen.
- Deal master data and instruments are configured in the [**Deal Management**](../deal_management/quick_deal.md) screen.
- [Counterparty](../getting_started/counterparty/create_counterparty.md) and supplier details are set up.
- [LDC](../ldcs/ldcs_configure.md), [pipeline](../getting_started/configure_pipeline.md), and [supply region](../getting_started/configure_supply_region.md) configurations are available.
- Relevant deals exist in the system.

---

## Procedure to create a quick deal

### Step 1: Access the Quick Deal Process screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Quick deal_ in the search bar.
4. Select `Quick Deal Process` from the results.
     
     ![quick_deal_1](./images/quick_deal_1.png)

 5. The **Quick Deal Process** screen opens.
 6. The screen contains two sections:
 
       - **Deal Query** – Filters and load deals based on user-defined parameters. <br>
       - **Deal Details** – Displays the filtered deals and enables users to take actions on selected records.
             
             ![quick_deal_2](./images/quick_deal_2.png)

---

### Step 2: Apply filters and load deals

Use the **Deal Query** section to filter and load deals.

| Field | Description |
|--------|--------------|
| Instrument | Allows selection of the trading instrument such as Swap, Forward, Option, or Physical contract. Functionally, this identifies the deal type, while technically it filters deal records based on the `InstrumentTypeID` in the deal master table. |
| Month & Year | Defines the contract period (delivery month and year) for the deal. It filters deals whose start or end dates align with the selected month-year combination. |
| Buy or Sell | Specifies whether the deal represents a **Buy** or **Sell** transaction. This helps categorize deals from a trading perspective and affects downstream accounting entries. |
| nGenue Deal ID | Displays or filters deals using the unique internal identifier assigned by nGenue. It ensures quick referencing within the deal database. |
| Internal Ref ID | Used to capture custom internal identifiers or external trade references, providing traceability between nGenue and external trading systems. |
| Trader | Allows filtering by the trader responsible for executing the deal. This supports performance tracking and workload management. |
| Counterparty/Supplier | Selects or filters deals based on the counterparty or supplier organization. Technically, this links to the `CounterpartyID` in the deal master configuration. |
| Description | Filters deals using free-text search on the deal description. This is useful for identifying specific contracts or remark-based deals. |
| Contract Type | Defines the contract classification, such as Physical, Financial, or Indexed, depending on how the deal is structured. |
| Retail Demand Pool | Identifies deals associated with retail demand aggregation pools. This helps manage supply-demand balancing for retail markets. |
| Hide if Confirmations Sent | When enabled, hides deals that have already been confirmed to counterparties to reduce clutter in the deal review list. |
| Trade Date Range | Allows filtering of deals executed within a specific date range. Useful for monthly or quarterly deal review processes. |
| Last Updated | Shows or filters deals based on the most recent update timestamp. This ensures that users always work with the latest information. |
| Deal Source | Specifies how the deal was created — e.g., imported via EDI, manually entered, or system-generated. It links to the source field in deal audit logs. |
| Deal Status | Allows filtering based on current deal statuses: <br>• **Created**: newly added deals pending action <br>• **Confirmed**: deals that have been approved and locked <br>• **Partially Pathed**: partially scheduled deals <br>• **Active**: currently valid and tradeable deals <br> - **Canceled**: invalidated or withdrawn deals <br>• **Physical Scheduled**: deals linked to physical transport schedules. |
| Lock | Used to filter deals that are locked for editing. Locking prevents further modifications once a deal has been finalized or confirmed. |
| Additional Physical Filters | Filters that refine deal selection by physical parameters: <br>• **Pipeline**: Selects deals linked to a specific pipeline. <br>• **Pipeline Location**: Filters deals based on delivery points. <br>• **Supply Region**: Filters deals by region of gas supply. <br>• **Index**: Filters deals tied to specific market indexes. <br>• **Baseload Deals Only**: When enabled, restricts results to Baseload-type deals — those delivering consistent volumes throughout the period.|
| Load Deal Records | Executes the query based on selected filters and loads matching deal data in the **Deal Details** section. |

   ![quick_deal_3](./images/quick_deal_3.png)

---

### Step 3: Review and update deals
 
The **Deal Details** section allows fetching of several deal records based on filters applied in the **Deal Query** section.

| Field | Description |
|--------|--------------|
| Deal ID | Unique identifier for the deal in nGenue. |
| Instrument | Displays the deal instrument type, such as Swap, Forward, or Fixed-Float Swap. |
| Deal Description | Textual description of the deal for identification and reporting. |
| Start Date / End Date | Defines the contract’s active duration. Functionally, these determine billing or settlement eligibility. |
| Trade Deal # | Represents the external trade number or reference used for reconciliation with trading partners. |
| Firm | Indicates whether the deal is firm (binding) or interruptible. This classification affects capacity commitments and financial exposure. |
| Buy/Sell | Shows whether the contract represents a **Buy** or **Sell** position. |
| DateTime Created | Timestamp of when the deal was created. Useful for audit tracking and review. |
| Created By | Displays the user ID of the person who created the deal. Supports traceability and change control. |
| Volume | Specifies the deal volume in units such as MMBtu, Dth, or Mcf. This is critical for balancing and settlement calculations. |
| UOM (Unit of Measure) | Defines the measurement unit used for volume (e.g., MMBtu). Ensures consistency in volume aggregation. |
| Period | Indicates the billing or settlement frequency, such as **Daily**, **Monthly**, or **Quarterly**. |
| Deal Lock Status | Dropdown used to lock or unlock selected deals from editing. Locked deals cannot be modified until manually unlocked. |
| Deal Confirmation Status | Dropdown to update the confirmation stage — e.g., Pending, Sent, or Confirmed. |
| Process | Executes batch updates based on the selected Lock or Confirmation Status values. | 

   ![quick_deal_4](./images/quick_deal_4.png)

---   

### Step 4: Select the deal(s)

Once the deals are displayed in the **Deal Details** section:

1. Users can select multiple deal records by checking the boxes beside each **Deal ID**.  
2. Two primary actions can then be performed on these selected deals:

    * **Deal Lock Status**: The **Deal Lock Status** dropdown allows users to control the editability of selected deals. This feature is used primarily during internal review and confirmation stages to ensure data consistency.
        * **Lock**: Locks the selected deals, preventing any further modifications to deal terms, volume, or pricing. Once locked, the deal becomes read-only and ready for confirmation or scheduling.
        * **Unlock**: Unlocks previously locked deals, allowing authorized users to make necessary corrections or updates before reconfirmation. This is typically used in exceptional scenarios or correction cycles.

    * **Deal Confirmation Status**: The **Deal Confirmation Status** dropdown allows users to update the confirmation state of selected deals in bulk. It reflects the communication and acknowledgment stage of the deal with the counterparty or external system.
        * **Received**: Indicates that confirmation acknowledgment has been received from the counterparty but has not yet been fully verified internally.
        * **Matched**: Represents that the deal has been successfully matched with the counterparty’s version and verified for consistency. Functionally, this is the stage before final locking.
        * **Sent**: Marks that the deal confirmation document has been sent to the counterparty (via email, EDI, or integration) but acknowledgment is still pending.
        * **Not Sent**: Identifies deals that have not yet been dispatched for confirmation. This is the initial state before any confirmation action.

These actions are applied using the dropdown menus available at the bottom of the screen, followed by clicking the **Process** button.

---

### Step 5: Process the deal(s)

Once the desired status selections are made:

1. Select the relevant deals from the **Deal Details** section.
2. Choose the appropriate **Deal Lock Status** or **Deal Confirmation Status**.  
3. Click the **Process** button. The **Process** button executes the batch update for all selected deals, applying the chosen status (lock/unlock or confirmation stage) across multiple records simultaneously. This capability allows traders and operations teams to efficiently process large deal volumes in a single action rather than updating each deal individually.
    
     ![quick_deal_5](./images/quick_deal_5.png)

---

## Key points

* **Use filters effectively**: Apply relevant filters to narrow results.  
* **Validate before processing**: Ensure deal details are correct.  
* **Use lock carefully**: Lock deals only after verification.  
* **Process in bulk**: Use batch updates to improve efficiency.  

---

## Summary

The **Quick Deal Process** screen provides a centralized interface for reviewing and managing multiple deals. It improves operational efficiency by enabling bulk updates, reducing manual effort, and ensuring data consistency.

---