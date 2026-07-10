# Understand indices and curves

Indices and curves define how pricing is structured and applied over time in the nGenue system.

An **Index** represents a pricing reference, such as **NYMEX** a published market benchmark, basis value, or internally defined price. 

A **Curve** represents how that pricing reference behaves over time, whether daily, monthly, and across forward period.

Together, indices and curves provide the foundation for pricing calculations used in deals, settlements, invoicing, and financial reporting.

After reading this article, you should be able to:

- Define indices and curves in system terms  
- Differentiate between index and curve functionality  
- Understand how time-based pricing is applied  
- Explain how indices and curves impact settlement and billing  


---

## Index definition

An index is a defined pricing benchmark used to value natural gas transactions.

Indexes may represent:

- Exchange-based pricing (for example, NYMEX).
- Location-based pricing (hub or basis values).
- Local Distribution Company (LDC) rates.
- Internally derived or composite pricing models.

When a deal references an index, it means the final transaction price is either directly tied to that index or calculated using it as a base component.

Indexes allow pricing to remain aligned with market movements while maintaining structured and consistent calculations.

---

## Curve definition

A curve organizes index values across time.

Market prices change daily, monthly, and across forward delivery periods. 

A **Curve** ensures that:

- The correct price is applied to the correct delivery date
- Historical values remain traceable
- Forward pricing can be modeled accurately
- Settlements reflect the pricing period defined in the deal

For example, a monthly curve may provide one value per month, while a daily curve may provide values for each trading day. This time-based structure is essential for accurate settlement and reporting.

---

## Why indices and curves matter

Indices and curves are not just pricing references; they drive multiple downstream processes.

They are critical for:

- Structuring fixed, floating, or index-linked deals.  
- Calculating settlement amounts.  
- Supporting margin and exposure analysis.  
- Generating accurate invoices.  
- Maintaining audit transparency.  

If indices or curves are misaligned, pricing inconsistencies can cascade across deals, settlements, and financial reports.

A properly structured index and curve setup ensures pricing discipline across the organization.

---

## Relationship b/w benchmark and basis pricing

In many pricing structures, benchmark pricing (such as NYMEX) is combined with a basis differential.

For example:

- Final price = NYMEX (Benchmark index) + Basis  
- Final price = Published index – Location adjustment  

**Indices** define individual pricing components, while **Curves** ensure that values are applied correctly for each time period.

This hierarchical relationship allows flexible but controlled pricing structures.

---

<!-- ## Operational integration in nGenue

Within nGenue, indices and curves integrate with:

- Deal management  
- Physical pricing logic  
- Settlement processing  
- Invoice generation  
- Reporting and analytics  

When a deal is executed, the system retrieves the applicable curve value based on:

- The index referenced in the contract  
- The pricing period  
- The effective dates  

This integration ensures that commercial pricing decisions flow consistently into operational and financial outcomes.

--- -->

## Summary

- **Indices** define pricing references.  
- **Curves** define how those prices evolve over time.

Together, they form the pricing engine that supports deal execution, settlement accuracy, margin visibility, and financial reporting within nGenue.

---