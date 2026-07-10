# Understand counterparty contracts

A counterparty contract is a configuration that defines the commercial and legal agreement between your organization and an external entity in the nGenue system.

It governs how transactions are billed, settled, and reported. Counterparty contracts connect operational activities, such as nominations and transportation, with financial processes, including settlement, invoicing, and accounting.

After reading this article, you should be able to:

- Define a counterparty contract in system terms  
- Understand how counterparty contracts support settlement and billing  
- Identify how counterparty contracts relate to other contract types


---

## Why counterparty contracts are required

Every operational transaction ultimately has a financial and legal impact.
Counterparty contracts ensure that these impacts are:
 
 * Contractually valid
 * Financially accurate
 * Legally compliant
 * Consistently processed across systems

Without a properly configured counterparty contract, the system cannot reliably perform settlement, billing, or invoice generation.

---

## Key objectives of a counterparty contract

Counterparty contracts enable you to:

- Define the commercial relationship between parties.  
- Establish billing and invoicing rules.  
- Control settlement and netting behavior.  
- Specify languages used for confirmations and invoices.  
- Manage default usage behavior when multiple contracts exist.  
- Support integration with external financial and trading systems.  

---

## Relationship with other contracts

Counterparty contracts do not operate in isolation. They are closely tied to other contract types in the system:

| Contract type                    | Relationship                                                       |
| -------------------------------- | ------------------------------------------------------------------ |
| Transport Agreement              | Uses counterparty contract for commercial ownership and settlement |
| Storage Contract                 | Inherits billing and settlement rules from counterparty contract   |
| Capacity Release                 | References counterparty contract for released capacity settlement  |
| Asset Management Agreement (AMA) | Defines counterparty responsibilities and invoicing                |
| Point Operator Agreement         | Links operational activity to financial responsibility             |

---

## Default contract behavior

A counterparty may have multiple contracts with the same pipeline. One contract can be designated as the default.

The default contract:

- Is automatically selected during nominations  
- Ensures consistent settlement behavior  
- Reduces manual intervention during operations


Default contracts are especially important in high-volume or automated scheduling environments.

<!-- ---

## Summary

A counterparty contract is a foundational configuration that governs how business is conducted within pipeline operations.
It bridges the gap between physical gas movement and financial accountability, ensuring that every transaction is backed by clear commercial terms.

Properly configured counterparty contracts enable accurate settlements, reliable invoicing, and compliant financial reporting, making them essential to the stability and integrity of pipeline operations. -->

---