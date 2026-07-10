# Understand supply valuation pool

A **Supply Valuation Pool** provides a structured framework for performing Mark-to-Market (MTM) valuation within nGenue.

MTM valuation updates the value of open positions, assets, and liabilities based on current market prices. This ensures that financial records reflect real-time market conditions rather than historical contract prices.

A **Supply Valuation Pool** centralizes the configuration of market indices or curves used for valuation. By organizing valuation references into defined pools, the system can consistently apply pricing logic across positions and reporting periods.

After reading this article, you should be able to:

- Define a supply valuation pool in system terms  
- Understand how MTM valuation is performed  
- Identify how indices and curves are used for valuation  
- Explain how valuation pools support financial reporting and risk analysis

---

## Purpose of a supply valuation pool

A **Supply Valuation Pool** simplifies how market pricing references are assigned to supply positions.

Supply valuation pools enable you to:

- Assign indices or curves for valuation  
- Group related supply positions under a common valuation, pricing logic  
- Maintain standardized MTM calculations  
- Support accurate financial reporting  
- Monitor exposure based on current market conditions

Instead of manually applying pricing references to individual positions, valuation pools provide a centralized control structure.

---

## Role in MTM valuation

MTM valuation compares:

- Contract price  
- Current market price (derived from [indices or curves](../etrm/indices_and_curves.md))  

The difference between these values determines unrealized gain or loss.

The supply valuation pool ensures that:

- The correct market index is applied
- Valuation logic remains consistent across positions 
- Reporting reflects accurate exposure 

This structure reduces pricing discrepancies and improves audit traceability.

---

## Operational impact

Supply valuation pools support:

- Daily or periodic MTM calculations 
- Risk exposure monitoring
- Financial reporting accuracy
- Portfolio performance analysis

<!-- By organizing valuation references centrally, businesses can respond quickly to market fluctuations while maintaining pricing discipline. -->

Centralized valuation enables consistent and timely response to market changes.

---

## Summary

A **Supply Valuation Pool** centralizes market pricing references used for [MTM valuation](../etrm/market_to_market.md#relationship-bw-mtm-and-inventory-valuation). By linking supply positions to defined [indices or curves](../etrm/indices_and_curves.md), the system ensures accurate, consistent, and transparent valuation of open positions.

Properly structured valuation pools enhance financial visibility, support risk management, and maintain alignment between market conditions and reported values.

---