# Understand pipeline storage

**Pipeline Storage** defines how storage services behave within a pipeline in the nGenue system.

It determines operational priority, contractual treatment, scheduling logic, and financial handling across workflows such as nominations, scheduling, allocation, billing, and reporting.

After reading this article, you should be able to:

- Define pipeline storage in system terms  
- Identify different storage service classifications  
- Understand how storage types impact system behavior  
- Explain how storage configuration affects operational and financial workflows

---

## What is pipeline storage?

Pipeline storage allows market participants to:

- Inject gas into storage when supply exceeds demand  
- Withdraw gas during high-demand periods  
- Balance seasonal and daily fluctuations  
- Meet contractual and delivery obligations  

> Storage services differ based on access and priority levels.

---

## Storage service classifications

Storage services are typically classified as:

- **Firm**
- **Interruptible**

### Firm storage

Firm storage provides guaranteed access to contracted capacity.

Key characteristics:

- Capacity is reserved for the contract holder  
- Highest operational priority  
- Protected from curtailment under normal system constraints  
- Typically includes reservation charges  

Firm storage is used when reliability and delivery assurance are critical.

---

### Interruptible storage

Interruptible storage provides access only when capacity is available.

Key characteristics:

- No guaranteed access  
- Lower operational priority  
- Subject to reduction or curtailment during constraints  
- Typically lower cost compared to firm  

Interruptible storage is suitable when flexibility is acceptable and cost efficiency is a priority.

---

## Importance of storage type configuration 

The storage type classification drives system behavior across multiple workflows:

- Contract validation and enforcement  
- Nomination processing  
- Scheduling priority  
- Curtailment logic  
- Allocation processing  
- Billing and settlement  
- Reporting and valuation  

Incorrect configuration may result in:

- Improper scheduling priority  
- Incorrect financial treatment  
- Reporting inconsistencies  
- Contract compliance issues  

---

## Parent-child storage relationships

Storage types can be structured hierarchically using parent-child relationships.

Example:

- Firm storage (parent)
  - Seasonal firm (child)
  - Short-term firm (child)

This structure supports:

- Logical grouping  
- Structured reporting  
- Consistent operational inheritance  
- Simplified configuration management  

---

## Summary

**Pipeline Storage** defines the operational and financial rules governing storage services within a pipeline.

It ensures consistent behavior across contracts, scheduling, settlements, and reporting, supporting accurate and reliable system operations.


---