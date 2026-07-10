# Navigate to deal management

This page explains how to open the **Deal Management** screen and understand its layout.

After completing this task, you should be able to:

- Open the Deal Management screen  
- Identify key areas of the screen  
- Navigate available actions and deal options

## Prerequisites

Before creating a deal, ensure that:

- You have the required permissions to access the Deal Management module.


## Procedure to open deal management

## Access the Deal Management screen

To open the **Deal Management** screen:

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter *Deal Management* in the search bar.
4. Select `Deal Management` from the results.<br>
 ![deal_management](./images/configure_deal_1.png)

5. The **Deal Management** screen opens. 

---

### Deal Management screen overview

When you open the **Deal Management** screen, you will see the following layout:

![deal_management_1](./images/deal_management_1.png)

The screen is divided into three primary areas:

- Top menu bar  
- Left navigation panel  
- Main content area  

---

### Top menu bar

The top-left section of the screen contains action icons used to manage deals.

![deal_management_2](./images/deal_management_2.png)

| Icon | Description |
|------|------------|
| ![](./images/icons/icon_1.png) | Refresh supply deal records |
| ![](./images/icons/icon_2.png) | Configure grid columns |
| ![](./images/icons/icon_3.png) | Export grid data to Excel |
| ![](./images/icons/icon_4.png) | Open supply summary |
| ![](./images/icons/icon_5.png) | Run comprehensive monthly deal cost calculation |
| ![](./images/icons/icon_6.png) | Manage market and supply links |
| ![](./images/icons/icon_7.png) | Print trader report |
| ![](./images/icons/icon_8.png) | Roll current deal to next period |
| ![](./images/icons/icon_9.png) | Roll all deals to next period |
| ![](./images/icons/icon_10.png) | Open deal template |
| ![](./images/icons/icon_11.png) | View deal activity log |

---

### Left navigation panel

The left navigation panel provides quick access to create, modify, and manage different types of deals in the system. Each icon represents a specific deal type or action.  

You can use these icons to:

* Create new deal records based on transaction type
* Modify or maintain existing deal records
* Perform quick actions such as edit, delete, or copy

| Icons | Description | Reference link |
|------|------------|----------------|
| ![](./images/icons/icon_12.png) | Creates a new **physical deal**. Use this option to record standard physical buy or sell transactions involving the delivery of commodities between counterparties. This deal type captures pricing terms, contract quantities, delivery periods, and operational details. | [Physical deal](../deal_management/types_of_deal/physical_deal.md) |
| ![](./images/icons/icon_13.png) | Creates a new **physical retail deal**. This option is typically used for retail-level transactions, where gas or commodities are supplied to end customers. It includes customer-specific terms, billing configurations, and retail pricing structures. | [Physical retail deal](../deal_management/types_of_deal/physical_retail_deal.md) |
| ![](./images/icons/icon_14.png) | Creates a new **swap deal**. A swap deal is used to exchange financial or physical positions between counterparties without direct physical delivery at the same location. It is commonly used for balancing or hedging positions across regions or books. | [Swap deal](../deal_management/types_of_deal/swap_deal.md) |
| ![](./images/icons/icon_15.png) | Creates a new **futures deal**. Use this option to record exchange-traded futures contracts. These deals are typically financial instruments used for hedging or speculative purposes and are settled based on exchange rules. | [Futures deal](../deal_management/types_of_deal/future_deal.md) |
| ![](./images/icons/icon_16.png) | Creates a new **physical wellhead deal**. This deal type is used when futures pricing is associated with wellhead-level transactions, often linking production points with financial hedge structures. | [Physical wellhead deal](../deal_management/types_of_deal/physical_wellhead_deal.md) |
| ![](./images/icons/icon_17.png) | Creates a new **physical natural gas deal**. This option is specifically used for natural gas transactions involving pipeline delivery, receipt points, and transport-linked configurations. | [Physical natural gas deal](../deal_management/types_of_deal/physical_ng_option_deal.md) |
| ![](./images/icons/icon_18.png) | Creates a new **production deal**. Use this option to capture deals related to gas production volumes, including ownership splits, allocation rules, and production-based pricing. | [Production deal](../deal_management/types_of_deal/production_deal.md) |
| ![](./images/icons/icon_19.png) | Creates a new **cash deal**. A cash deal is typically used for financial settlements that do not involve physical movement, such as adjustments, balancing entries, or financial-only transactions. | [Cash deal](../deal_management/types_of_deal/cash_deal.md) |
| ![](./images/icons/icon_20.png) | Opens the selected deal record in edit mode. Use this option to update pricing, quantities, dates, counterparties, or other deal attributes. | Not applicable |
| ![](./images/icons/icon_21.png) | Deletes the selected deal record from the system. Ensure that the deal is not finalized, invoiced, or referenced in downstream processes before deletion. | Not applicable |
| ![](./images/icons/icon_22.png) | Creates a copy of the selected deal record. This is useful when creating a similar deal with minor modifications, reducing manual data entry. | [Copy deal](../deal_management/copy_deal.md) |

---

### Main content area

The main content area is divided into two sections:

- **Deal Query**: The **Deal Query** section allows you to search, filter, and retrieve existing deals using specific criteria.
    ![deal_query](./images/configure_deal_2.png)

- **Deal Details**: After applying filters in the **Deal Query** section, the system retrieves matching deals and displays them in the **Deal Details** section.
 ![deal_details](./images/configure_deal_3.png)

---

## Result

After completing these steps:
 
- You can create, modify, and manage deals  
- You can search and review deal records 

----

<!-- ### Deal Query section

The **Deal Query** section allows you to search, filter, and retrieve existing deals using specific criteria.



### Available fields in Deal Query

| Field | Description |
|-------|------------|
| Instrument | Displays available deal types. Options include: <br> - Physical NG <br> - Futures <br> - Swap <br> - Physical NG - Option <br> - Retail Demand Requirements <br> - Wellhead NG <br> - Production <br> - Cash |
| Date range | Filters deals based on effective start and end dates. |
| nGenue deal ID | Unique system-generated deal identifier. |
| Internal ref ID | Internal organizational reference for tracking. |
| Trader | Trader responsible for the deal. |
| Counterparty/Supplier | Counterparty or supplier associated with the deal. |
| Description | Short description of the deal. |
| Retail demand pool | Demand pool grouping for retail supply management. |
| Hide if confirmations sent | Hides deals for which confirmations have already been issued. |
| List deal templates only | Displays only deal templates and excludes executed deals. |
| Buy or sell | Indicates whether the deal is a BUY or SELL transaction. |
| Trade date range | Filters deals by trade execution date. |
| Last updated | Displays the last modification date. |
| Contract type | Type of contract (Firm, Interruptible, Indexed, Fixed price, etc.). |
| Deal source | Indicates whether the deal was imported, manually created, or system-generated. |

---

### Additional physical filters

| Field | Description |
|-------|------------|
| Pipeline | Pipeline associated with the deal. |
| Supply region | Geographical region supplying the gas. |
| Baseload deals only | Filters steady, non-fluctuating baseload contracts. |
| Pipeline location | Receipt or delivery location on the pipeline. |
| Index type/group | Pricing index or group applied to the deal. |
| Meter # | Meter number used for measurement and allocation. |

---

### Deal status section

This section displays the current lifecycle state of the deal.

| Status | Description |
|--------|------------|
| Partially pathed | Deal is created but not fully assigned to a pipeline path. |
| Created | Deal is entered but not confirmed. |
| Confirmed | Deal is finalized and approved. |
| What-if | Hypothetical deal used for analysis only. |
| Active | Deal is currently valid and operational. |
| Physical scheduled | Deliveries are scheduled for transport. |
| Physical pathed | Deal is fully assigned to a pipeline path. |
| Canceled | Deal is voided and inactive. |

---

### Deal Details section

After applying filters in the **Deal Query** section and clicking **Load Deals Record**, the system retrieves matching deals and displays them in the **Deal Details** section.

![deal_details](./images/configure_deal_3.png) -->