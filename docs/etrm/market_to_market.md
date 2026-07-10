# Understand mark-to-market (MTM) and price exposure

**Mark-to-market (MTM)** is a financial valuation method used to measure the current market value of open positions, assets, or liabilities in the nGenue system.

It replaces historical historical contract prices, MTM revalues positions using the prevailing market prices. This provides a real-time view of financial performance and risk exposure.

In natural gas operations, where prices fluctuate daily, MTM ensures that financial reporting reflects current market conditions rather than outdated pricing assumptions. 

After reading this article, you should be able to:

- Define mark-to-market (MTM) in system terms  
- Define price exposure and its impact  
- Understand how MTM valuation is calculated  
- Explain how MTM and exposure support risk and financial analysis


---

## Mark-to-market (MTM) definition

MTM compares:

- The contract price of a position  
- The current market price (derived from [indices or curves](../etrm/indices_and_curves.md))  

The difference between these values represents an unrealized gain or loss.

For example:

- If market price is higher than contract price, the position shows an unrealized gain  
- If market price is lower than contract price, the position shows an unrealized loss

<!-- MTM does not represent cash movement. Instead, it reflects the current economic value of open positions. -->

MTM reflects economic value but does not represent actual cash movement.

---

## Price exposure definition

Price exposure refers to the sensitivity of a position or portfolio to changes in market prices.

In natural gas markets, exposure can arise from:

- Fixed-price purchase contracts  
- Index-linked sales agreements  
- Storage positions  
- Forward commitments  

If market prices move unexpectedly, the financial impact of those movements is referred to as price exposure.

Managing exposure is critical to maintaining stable margins and controlled risk.

---

## Why MTM and price exposure matter

MTM and price exposure enable you to:

- Monitor unrealized profit and loss  
- Evaluate portfolio performance  
- Support hedge effectiveness analysis  
- Manage risk concentration  
- Maintain accurate financial reporting  

Without MTM valuation, organizations may underestimate or overlook hidden market risk in open positions.

---

## Operational application in natural gas markets

MTM is commonly applied across:

- Trading activities to evaluate open positions  
- Investment portfolios tied to commodity markets  
- Long-term supply and sales contracts  
- Storage and transportation positions  

In nGenue, MTM calculations use:

- [Indices](../etrm/indices_and_curves.md#index-definition)  
- [Curves](../etrm/indices_and_curves.md#curve-definition)  
- [Valuation pools](../etrm/valuation_pools.md) 

This ensures consistent and accurate pricing references.

<!-- In systems such as nGenue, MTM calculations rely on configured indices, curves, and valuation pools to ensure consistent pricing references. -->

---

## Relationship b/w MTM and inventory valuation

MTM often works alongside inventory valuation.

While inventory valuation may track historical cost.  <br>
MTM reflects current market value. 

The difference between these values helps organizations understand unrealized gains or losses in stored gas or open supply contracts. 
This comparison strengthens financial transparency and strategic planning.

---

## Summary

**Mark-to-market (MTM)** revalues positions using current market prices to reflect real-time financial exposure. 
Price exposure represents the potential financial impact of market price movements on open positions.

Together, MTM and exposure analysis provide visibility into risk, profitability, and market sensitivity across natural gas operations.

---