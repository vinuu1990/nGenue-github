# Understand deal

Deal management refers to the process of creating, executing, and monitoring commercial agreements for natural gas transactions in the nGenue system.

It defines how counterparties transact, how pricing is structured, how volumes are delivered or settled, and how contractual obligations are tracked.

Deal management connects commercial contracts with scheduling, transportation, settlement, and financial reporting.

After reading this article, you should be able to:

- Define deal management in system terms  
- Identify different deal types  
- Understand how deals integrate with operational and financial workflows 
- Navigate to the Deal Management screen

---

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
* Perform actions such as edit, delete, or copy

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

## Types of deals

The system supports multiple deal types to represent different commercial and operational scenarios.

<!-- ![deal_type](./images/deal_types.svg) -->

### Physical deal

A physical deal is a transaction that involves the actual delivery of natural gas between parties, with clearly defined volume, location, and timing. It requires coordination of transportation and storage to ensure fulfillment and enables the movement of gas from supply sources to areas of demand.

### Physical retail deal

A physical retail deal is the sale and delivery of natural gas directly to end users—residential, commercial, or industrial customers. Local Distribution Companies (LDCs) or retailers manage these deals, defining delivery schedules, pricing structures, and usage terms while meeting reliability and regulatory requirements.

### Swap deal

A swap deal is an agreement where two parties exchange specific elements of their natural gas transactions - such as delivery locations or pricing structures - to reduce risk or improve operational efficiency. 

For example, one party may agree to deliver gas at one location in exchange for receiving it at another, helping optimize logistics and align with market conditions.

### Future deal

A futures deal is a financial agreement to buy or sell a specified volume of natural gas at a predetermined price on a future date. It is typically traded on exchanges and used to hedge against price volatility. These contracts can be settled financially or through physical delivery at expiration.

### Physical natural gas (NG) deal

A physical natural gas (NG) deal involves the actual delivery of natural gas between parties under agreed terms for volume, quality, delivery point, and timing. These deals operate in wholesale or retail markets and require coordination with pipelines, storage, and regulatory requirements to ensure contract fulfillment.

### Production deal

A production deal is an agreement for natural gas sold at the well or field based on actual output. Producers enter these deals with marketers or midstream companies to define the purchase, sale, and transportation of gas immediately after production. It enables producers to monetize output and ensures a consistent supply to downstream markets.

### Cash deal

A short-term natural gas transaction executed at current spot market prices to meet immediate supply or demand needs, with prompt settlement and no long-term commitment.

### Physical wellhead deal

A transaction to buy or sell natural gas at the production site (wellhead) before transportation. Producers typically sell gas to midstream operators or marketers, with pricing based on local market conditions and expected transportation costs to downstream markets.


---

## Summary

Deal management connects commercial intent with operational execution.

Across all deal types, the system must track:

- Volume commitments  
- Pricing structures  
- Delivery obligations  
- Counterparty exposure  
- Financial settlement  

This ensures that transactions are structured, tracked, and settled consistently across the system.


---