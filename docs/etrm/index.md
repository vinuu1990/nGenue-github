# Understand ETRM

**Energy Trading and Risk Management (ETRM)** is a system used to manage the full lifecycle of energy trading activities, including trade capture, risk analysis, contract management, logistics, and settlement.

The nGenue ETRM platform provides integrated modules that allow users to execute trades, monitor exposure, manage operations, and ensure compliance within a single system.

After reading this article, you should be able to:

* Understand how the ETRM system is structured
* Identify which modules support your role
* Navigate to task-based documentation for specific workflows

---

## Intended audience

This page is intended for:

* Natural Gas Marketers
* Wholesale Traders
* LDC Operators
* Suppliers

---

## When to use this page

Use this page to:

* Understand the scope and structure of the ETRM system
* Identify which modules support your role and workflow
* Navigate to task-based documentation for specific actions

---

## What you can do with ETRM

With the nGenue ETRM platform, you can:

* Capture and manage physical and financial trades
* Monitor positions and exposure in real time
* Analyze risk using standard and scenario-based models
* Manage counterparty credit and exposure limits
* Schedule and track pipeline and storage operations
* Support compliance with regulatory and internal policies

---

## Core components of ETRM

The platform is organized into four functional areas. Each module supports a specific part of the trading workflow.

![nGenue\_ETRM](./images/etrm_components.svg)

### 1. Trading

Use the Trading module to capture and manage transactions.

You can:

* Create and update physical and financial trades
* View real-time positions (long, short, hedged)
* Track pricing using market data
* Maintain a centralized record of transactions

**Related tasks:**

* [Create a trade](../deal_management/types_of_deal/create_deal.md)
* [Modify a trade](../deal_management/types_of_deal/create_deal.md#deal-configuration)
* [View position reports](../etrm/rate_audit_logs.md)

---

### 2. Risk management

Use the Risk Management module to evaluate exposure and market impact.

You can:

* Analyze portfolio exposure
* Run Value at Risk (VaR) calculations
* Model market scenarios (price, demand changes)
* Evaluate hedging strategies

**Related tasks:**

* [Perform scenario analysis](../ldcs/ldcs_forecast/understand_ldcs_forecast.md)

---

### 3. Counterparty credit

Use the Counterparty Credit module to manage financial risk from trading partners.

You can:

* Assign and manage credit limits
* Monitor real-time exposure by counterparty
* Track collateral and payment performance
* Receive alerts when limits are exceeded

**Related tasks:**

* [Set credit limits](../getting_started/configure_supply_region.md#step-3-configure-credit-limits-for-supply-region)

* [Monitor counterparty exposure](../etrm/configure_mark_to_market.md)

---

### 4. Risk limits

Use the Risk Limits module to enforce internal controls.

Unlike Risk Management (which analyzes exposure), Risk Limits defines and enforces allowable thresholds.

You can:

* Define position and credit limits by user, desk, or entity
* Configure alerts for threshold breaches
* Track compliance with internal policies
* Maintain audit trails of user activity

**Related tasks:**

* [Configure risk limits](../getting_started/counterparty/create_counterparty.md#contacts-tab)

---

## Example workflow

The following example shows how a typical trading workflow uses multiple modules:

1. A trader **creates a trade** in the Trading module
2. The system updates **positions and exposure in real time**
3. A risk analyst reviews exposure in the **Risk Management module**
4. The system checks limits defined in the **Risk Limits module**
5. Counterparty exposure is validated in the **Counterparty Credit module**
6. Operations teams manage delivery through **pipeline or storage modules**

This workflow illustrates how modules work together to support trading, risk control, and operational execution.

---

## ETRM workflow lifecycle

The system supports the full trading lifecycle from deal creation to settlement.


### 1. Deal and contract management

You can:

* Create contracts with pricing terms and delivery schedules
* Manage contract lifecycle (active, expired, settled)
* Link trades to contracts

**Related tasks:**

* [Create a contract](../counterparty_contract/configure_counterparty_contract.md)

---

### 2. Pipeline path operations

You can:

* Configure pipeline routes and paths
* Schedule nominations and deliveries
* Monitor capacity and throughput

**Related tasks:**

* [Configure pipeline paths](../getting_started/configure_pipeline.md#step-2-create-a-pipeline-record)
* [Schedule nominations](../etrm/nominations/add_edit_nominations.md)

---

### 3. Storage and inventory management

You can:

* Track inventory across storage locations
* Plan injection and withdrawal cycles
* Allocate storage costs to contracts

**Related tasks:**

* [Monitor storage inventory](../etrm/pipeline_storage.md)
* [Plan injection and withdrawal](../etrm/pipeline_storage_position.md#step-3-review-the-pipeline-storage-contract-results)

---

### 4. Risk and performance monitoring

You can:

* Monitor market price movements
* Run profitability and scenario analysis
* Track market, credit, and operational risk

**Related tasks:**

* [Run profitability analysis](../etrm/review_profit_loss.md)

---

## Get started

To begin using the ETRM system:

1. Identify your role (Trader, Risk Analyst, Operator, Administrator)
2. Confirm your access permissions for relevant modules
3. Navigate to the appropriate module
4. Follow task-based documentation for your workflow

---

## Key considerations

* Access to modules depends on user roles and permissions
* Data accuracy depends on correct trade and contract entry
* Risk calculations use current market data and configured models
* Regulatory requirements vary by region and configuration

---

## Summary

The nGenue ETRM platform supports trading, risk management, logistics, and compliance within a unified system. Each module contributes to a specific stage of the workflow, enabling users to manage operations consistently across the trading lifecycle.

---
