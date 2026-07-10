# Understand pipeline scheduling

Pipeline scheduling is the process of planning and confirming the physical movement of natural gas across a pipeline network in the nGenue system.

It coordinates the transfer of gas between receipt and delivery locations, ensuring that contracted volumes move accurately and on time.

[Pipeline Scheduling](./configure_pipeline_scheduling.md) connects commercial agreements with physical execution by aligning transport rights, nominations, and operational constraints.

After reading this article, you should be able to:

- Define pipeline scheduling in system terms  
- Identify the key components required for scheduling  
- Understand how scheduling works in the system  
- Explain how scheduling supports gas movement and settlement  

<!-- ![effective_pipeline_scheduling_process](./images/effective_pipeline_scheduling.svg) -->

---

## Purpose of pipeline scheduling

Pipeline scheduling enables you to:

- Transport contracted volumes within pipeline capacity limits  
- Match receipt and delivery locations accurately  
- Fulfill counterparty and contractual obligations  
- Comply with pipeline operating rules  
- Minimize imbalances between scheduled and actual volumes

    !!!info
        Scheduling is required to enable physical gas movement within pipeline constraints. Without proper scheduling, gas cannot physically flow even if contracts are in place.

---

## Key components required for scheduling

Effective pipeline scheduling requires the following elements:

### Pipeline configuration
- Defined receipt and delivery locations  
- Valid pipeline or interconnect setup  
- Assigned pipeline zones  

### Agreements
- Active deal between counterparties  
- Valid transport agreement  
- Assigned contract number  

### Volume commitment
- Confirmed nominated quantity  
- Defined scheduling period  
- Matching buy/sell obligations  

---

## How pipeline scheduling works

Pipeline scheduling follows a structured process:

1. A deal establishes commercial intent.  
2. A transport agreement defines movement rights.  
3. A nomination is created for the required volume.  
4. The system processes and validates the scheduled movement.  

Scheduled transactions can be tracked in the [Deal Management](../deal_management/overview.md#access-the-deal-management-screen) screen.

---

## Summary

Pipeline scheduling converts commercial agreements into physical gas movement.  

It ensures that contracted volumes are transported in a structured, compliant, and balanced manner across the pipeline network.

---