# Understand nominations

A nomination is a formal request to transport a specified volume of natural gas from a receipt location to a delivery location during a defined time period in the nGenue system.

Nominations act as the operational input that enables pipeline scheduling. While a deal defines commercial intent and a transport agreement defines capacity rights, a nomination activates the physical movement of gas.

After reading this page, you should be able to:

- Define a nomination in system terms  
- Identify the key details required for a nomination  
- Understand how nominations support scheduling and settlement  
- Explain the relationship between deals, transport agreements, and scheduling 

---

## Why nominations are required

Nominations ensure that:

- Gas volumes are scheduled within contractual limits  
- Pipelines can allocate available capacity  
- Buyers and sellers remain balanced  
- Settlement and imbalance tracking can occur  
- Regulatory and operational compliance is maintained  

A nomination is required to schedule gas movement within the pipeline network.

---

## Nomination details

A nomination typically includes:

- Pipeline  
- Receipt location  
- Delivery location  
- Counterparty  
- Contract reference  
- Scheduled quantity  
- Effective date or gas day  

These details are validated before scheduling approval.

---

## Types of nominations

Depending on business structure, nominations may include:

- Buy nominations  
- Sell nominations  
- Storage injections  
- Storage withdrawals  
- Interconnect transfers  

Each nomination must align with an underlying deal and transport agreement.

---

## Relationship between nominations and scheduling

The process workflow is:

```puml

@startuml
left to right direction

rectangle "Deal" as Deal
rectangle "Transport Agreement" as TA
rectangle "Nomination" as Nom
rectangle "Scheduling" as Sch
rectangle "Settlement" as Set

Deal --> TA
TA --> Nom
Nom --> Sch
Sch --> Set

@enduml
```

Nominations provide the operational input required for scheduling.

---

## Summary

A nomination is the operational instruction that initiates gas movement.

It ensures that contracted volumes are formally scheduled, validated, and tracked within the pipeline network.

---