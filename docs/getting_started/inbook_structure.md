<!-- ---
hide: toc
--- -->

# Understand internal book structure

The internal book structure is a hierarchical model used to organize commercial, operational, and financial activities in the nGenue system. It defines how contracts are grouped, how customers are managed, and how profit and loss (P&L) is tracked across the organization.

The hierarchy consists of four levels:

- Legal entity
- Business unit
- Portfolio
- Strategy

![org_hierarchy](./images/internal%20book%20structure-hierarchy.svg)

Each level provides a different view of performance and risk, from enterprise-level reporting to detailed pricing and hedging decisions.

After reading this article, you should be able to:

- Understand each level of the internal book structure
- Identify how contracts and customers are organized
- Explain how P&L is tracked across the hierarchy

---

## Legal entity

At the top of the hierarchy is the **legal entity**.

A legal entity is an officially registered company participating in the natural gas market. It holds the required licenses, regulatory approvals, and contractual authority to operate.

### Primary responsibilities

- Signs contracts with suppliers, pipelines, utilities, and customers.
- Ensures compliance with state and federal energy regulations.
- Maintains financial books for accounting and statutory reporting.

!!!example
    **ABC Gas Co.** is a licensed supplier authorized to sell natural gas to retail customers across multiple states.  
    It may maintain:  
    - Transportation contracts with pipelines  
    - Delivery agreements with LDCs  
    - Retail supply contracts with end customers  

At this level, performance reflects the organization as a whole.

---

## Business unit

If the legal entity defines *who* the company is, the business unit defines *how* it operates.

A business unit separates the organization into distinct lines of business. This structure isolates financial performance, operational workflows, and compliance requirements, enabling clearer reporting and accountability.

Business units help organizations:

- Measure profit and loss by line of business.
- Align operational processes with regulatory requirements.
- Focus on specific customer types and contract structures.

### Typical business units

| Business unit | Primary responsibility |
|---------------|------------------------|
| Retail | Supplies residential and commercial end users |
| Wholesale | Manages large-scale supply agreements with pipelines or industrial buyers |
| Trading | Optimizes commodity and capacity positions at hubs and exchanges |

This layer introduces operational focus and financial transparency.

---

## Portfolio

Within each business unit, activities are further organized into portfolios.

A portfolio is a logical grouping of customers, contracts, or geographic regions. It enables exposure, margin, and operational tracking at a more granular level.

Portfolios help organizations:

- Group customers by LDC, region, or customer segment.
- Perform detailed risk management and reporting.
- Streamline scheduling, billing, and balancing processes.

At this level, visibility shifts from company-wide totals to targeted operational segments.

---

## Strategy

At the most detailed level of the hierarchy is the strategy.

A strategy defines how a portfolio is priced, procured, and hedged. It represents the commercial approach and risk philosophy applied to a group of customers or contracts.

### Primary responsibilities

- Align procurement with pricing to protect margins.
- Track exposure to fixed versus index pricing.
- Monitor hedge instruments and evaluate risk impact.

!!!example
    **Fixed price strategy**  
    Customers locked into a defined rate (for example, `$5.50/MMBtu`).

    **Index strategy**  
    Customers priced at NYMEX plus basis.

    **Hedging strategy**  
    Futures, options, or financial contracts used to reduce exposure to price volatility.

This is where commercial execution and risk management intersect.

---

## Profit and loss (P&L) visibility in nGenue

A key strength of the internal book structure is multi-level P&L visibility.

Whether performing billing analysis or risk reporting, profit and loss can be viewed across every layer of the hierarchy — from enterprise-level results to individual pricing strategies.

| Hierarchy level | P&L reporting perspective |
|-----------------|---------------------------|
| Legal entity | Overall company performance across all markets and activities |
| Business unit | Performance by line of business (retail vs. wholesale) |
| Portfolio | Performance by region, customer type, or utility |
| Strategy | Margin and risk impact of specific pricing and procurement approaches |

This structured visibility enables decision-makers to:

- Identify profitability drivers  
- Detect underperforming segments  
- Evaluate hedge effectiveness  
- Adjust strategies proactively  

---

## How the hierarchy works together

The following example illustrates how the hierarchy functions in practice:

1. **Legal entity**  
     - ABC Gas Co. operates in New York and New Jersey.

2. **Business units**  
     - Retail: Supplies residential and commercial customers.  
     - Wholesale: Sells bulk gas to municipal buyers.  
     - Trading: Manages supply procurement and NYMEX futures.

3. **Portfolios (within retail)**  
     - NY residential portfolio: All ConEd residential customers.  
     - NJ industrial portfolio: Industrial customers under PSE&G.

4. **Strategies (within NY residential portfolio)**  
     - 50% of customers on a fixed price strategy at `$5.50/MMBtu`.  
     - 30% of customers on an index strategy (NYMEX plus basis).  
     - 20% of exposure hedged using futures contracts.

    ![](./images/internal%20book%20structure_example.svg)

---

## Why the internal book structure is important

The internal book structure enables natural gas businesses to manage contracts, customers, and risk in a structured and transparent manner.

When performing billing or risk reporting, nGenue provides P&L visibility at every level of the hierarchy. This layered financial insight allows organizations to measure performance from the enterprise level down to individual strategies — enabling accurate reporting, stronger governance, and better decision-making.

In short, the internal book structure transforms operational complexity into financial clarity.

---

<!-- ## Next steps

<div class="grid cards" markdown>


-   :material-satellite-uplink:{ .lg .middle } __Configure internal book structure__

    ---

    Trading, risk, and real-time counterparty exposure tracking with integrated reporting.

    [:octicons-arrow-right-24: Know more](./etrm/index.md)

</div>

<div class="grid cards" markdown>


-   :material-satellite-uplink:{ .lg .middle } __Configure internal book structure__

    ---

    Trading, risk, and real-time counterparty exposure tracking with integrated reporting.

    [:octicons-arrow-right-24: Know more](./etrm/index.md)

</div> -->