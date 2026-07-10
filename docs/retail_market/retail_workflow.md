---
hide:
 - toc
---

# Retail workflow

The retail workflow in nGenue outlines the process of configuring gas distribution, managing customers, and generating invoices. It starts with supplier-side configuration and ends with customer billing and payment.

```puml

@startuml

scale max 1000 width

actor Supplier
actor Customer

Supplier -> (LDC Configuration): Configures Local Distribution Companies (LDCs).
note right of (LDC Configuration): Defines charge definitions and rate classes.
  
(LDC Configuration) --> (Pool Configuration): Sets up pools for gas distribution.

(Pool Configuration) --> (End User Configuration): Associates end users with pools.
note right of (End User Configuration): Configures pricing agreements and stores addresses.

(End User Configuration) --> (Price Agreement): Defines price agreements.

(End User Configuration) --> (Facility Setup): Links end users to facilities.

rectangle "Data Management" {
  (Facility Setup) --> (Meter Reading): Records gas consumption.
  (Meter Reading) --> (Invoice Generation): Generates invoices.
  (Invoice Generation) --> (Customer): Customer receives invoices and makes payments.
}

@enduml


```

## Workflow steps

The **nGenue retail gas workflow** outlines the step-by-step process involved in configuring gas distribution, managing customers, and handling billing. The workflow follows a structured approach, starting from **supplier-side configurations** to **customer invoicing and payments**.

1. **LDC configuration**
     * The **supplier** configures **Local Distribution Company (LDC)** to define charge definitions and rate classes.
     * This step ensures that gas distribution is categorized appropriately based on pricing structures and market regulations.

2. **Pool configuration**
     * Pools are set up to manage **gas distribution** efficiently.
     * A pool groups multiple end users, allowing streamlined gas allocation and usage tracking.

3. **End user configuration**
     * End users (customers receiving gas supply) are assigned to respective pools.
     * This step involves configuring **pricing agreements** and **storing end-user addresses**.

4. **Price agreement**
     * These agreements ensure transparency in billing and compliance with regulatory standards.
     * Price agreements are defined based on **contractual terms, market rates, and business policies**.

5. **Facility setup**
     * Facilities (customer locations) are linked to respective **end users**.
     * This setup is necessary to track gas consumption at a granular level for accurate billing.

6. **Data management**
This section handles the operational aspects of **meter readings, invoicing, and customer billing**.

    1. ***Meter reading***
        - Gas consumption is recorded based on periodic **meter reads**.
        - These readings form the foundation for **accurate billing and usage tracking**.

    2. ***Invoice generation***
        - Based on the recorded meter readings, invoices are generated.
        - The system applies the appropriate charges, taxes, and rate calculations as per the **LDC configurations and price agreements**.

    3. ***Customer interaction***
        - The **customer receives invoices** for the gas consumed.
        - They **make payments** based on the generated invoices, completing the billing cycle.

---

## Key points

* Workflow starts with LDC configuration.
* Pools organize end users for distribution.
* Price agreements define billing structure.
* Meter data drives invoicing.
* Invoice generation completes the billing cycle.

---

## Summary

The retail workflow in nGenue connects configuration, consumption tracking, and billing into a structured process. It enables suppliers to manage distribution, apply pricing, and generate invoices efficiently.

---
