---
hide:
 - toc
---

# ETRM workflow

This page describes the end-to-end ETRM workflow in the nGenue platform, from deal creation to settlement.

The workflow outlines how trading, risk, logistics, and financial processes are connected within the system.

After reading this article, you should be able to:

- Understand the sequence of steps in the ETRM workflow
- Identify required configurations before starting
- Follow the process from deal creation to settlement

```puml

@startuml

scale max 1000 width

start

:Create a deal;
note right
The process starts with creating a deal and verifying configurations.
end note

if (Are configurations complete?) then (No)
  :Configure prerequisites;
  note right
  Prerequisite configurations are mandatory before proceeding.
  
  Prerequisites include:
  - Configure legal entity, business unit, strategy, and portfolio
  - Configure supply region
  - Configure pipeline, pipeline location, and pipeline zone
  - Configure counterparty
  - Create rate schedule
  end note
  :Configurations completed;
else (Yes)
  :Proceed to deal type selection;
endif

if (Deal type?) then (buy deal)
  :Create buy deal;
else (sell deal)
  :Create sell deal;
endif

:Create transport contract;
note right
Defines terms for natural gas movement.
end note

:Proceed to nominations;
  repeat
  :Select nomination type;
  note right
  Nomination types available:
  
    - **Buy nominations**: Requests related to purchased natural gas being transported or stored.
    - **Sell nominations**: Requests related to sold natural gas being transported to the buyer.
    - **Interconnects**: Nominations specifying natural gas flow between different pipeline systems or facilities.
    - **Pool and storage**: Nominations involving injection into or withdrawal from storage facilities or pooling points.
  end note
  :Process nomination;
  repeat while (More nominations?)

:Finalize nomination;

:Perform settlement process;
note right
Reconcile financial and operational data.
end note

:Print settlement report;

stop
@enduml
```

## Workflow explanation

Here is the detailed workflow sequence for the ETRM process, reflecting the flow described in the above diagram.

1. **Create a deal**

    1. The process begins when the trader initiates [creating a deal](../deal_management/types_of_deal/physical_deal.md).
    2. The system verifies whether all prerequisite configurations are completed.

2. **Check configurations**<br>
If configurations are incomplete, the trader must complete them:
    {% include-markdown "../variable/etrm_prerequisities.md" %}
    <br>

    Once configurations are complete, the system allows proceeding to deal type selection.

3. **Select deal type**

    1. Based on the trader's choice, the system creates either:
        1. [Buy deal:](../deal_management/overview.md) Represents the purchase of natural gas.
        1. [Sell deal:](../deal_management/overview.md) Represents the sale of natural gas.

4. **Create transport contract**

    1. After selecting the deal type, the trader creates a [transport contract.](../getting_started/transport_contract.md)
    2. The contract outlines the terms and conditions for transporting natural gas.

5. **Proceed to nominations**<br>
The system moves to the [nominations](../etrm/pipeline_scheduling.md) phase to schedule the movement of natural gas.

6. **Select nomination type**

    1. Traders select from various nomination types:
        1. **Buy nominations**: Requests for purchased natural gas being transported or stored.
        2. **Sell nominations**: Requests for sold natural gas being transported to buyers.
        3. **Interconnects**: Specify gas flow between different pipeline systems or facilities.
        4. **Pool and storage nominations**: Include injection into or withdrawal from storage facilities or pooling points.

7. **Create and finalize nomination**
    1. The system processes the selected nominations, allowing for adjustments if necessary.
    2. Once all required nominations are complete, the system finalizes them.

8. **Perform scheduling process**<br>
The system reconciles financial and operational data as part of the pipeline scheduling process. [Learn more.](../etrm/pipeline_scheduling.md)

9. **Print settlement report**<br>
The workflow concludes with the trader printing a settlement report for record-keeping and compliance.

---