# Retail billing flow

Billing defines how settlement adjustments and penalties are calculated based on contract type, facility structure, and cash-out conditions.  

In the nGenue application, the billing process evaluates multiple decision points such as:

- billing requirement type
- facility configuration
- tier structure
- cash-out quantity comparison
- tolerance levels
- billing duration

The system evaluates these conditions sequentially to determine the correct billing outcome.

---

## Billing flow diagram

The following PlantUML diagram represents the billing workflow used by the system to determine billing outcomes based on requirement type, facility configuration, tier structure, and contract quantity evaluation.

```puml
@startuml
title Billing Decision Flow

skinparam backgroundColor #FAFAFA
skinparam shadowing false
skinparam ArrowColor #4A5A6A
skinparam defaultFontName Segoe UI

skinparam activity {
  BackgroundColor #F4F6F8
  BorderColor #5A6B7A
  FontSize 13
}

skinparam diamond {
  BackgroundColor #E8EEF5
  BorderColor #5A6B7A
}

start

:Billing;

if (Billing Requirement?) then (With Cash Out)

    if (Facility Type?) then (Single Facility)
        :Single Tier (10%);
    else (Multi Facility)
        :Multi Tier (10%);
    endif

else (Full Requirement)

    if (Facility Type?) then (Single Facility)
        :Single Tier;
    else (Multi Facility)
        :Multi Tier;
    endif

endif

:Evaluate Contract Quantity (CQ);

if (Actual Quantity vs CQ?) then (Below CQ)
    :Below CQ;
elseif (Below within Tolerance)
    :Below CQ within Tolerance;
elseif (Equals CQ)
    :Equals to CQ;
elseif (Above within Tolerance)
    :Above CQ within Tolerance;
else (Above CQ)
    :Above CQ;
endif

:Evaluate Billing Duration;

if (Duration?) then (0 Months)
    :Immediate Billing;
elseif (1 Month)
    :Short-Term Billing Adjustment;
else (1+ Months)
    :Extended Billing Adjustment;
endif

:Apply Billing Calculation;

stop
@enduml
```

---

## Billing process overview

The billing workflow evaluates different conditions in a structured sequence.

| Step | Description |
|-----|-------------|
| 1 | Select billing requirement type |
| 2 | Determine facility structure |
| 3 | Select tier configuration |
| 4 | Evaluate CQ comparison conditions |
| 5 | Apply billing duration |

Each stage contributes configuration data that determines how the system calculates billing adjustments.

---

## Step 1: Select billing requirement type

Billing begins by determining the **requirement type** used for the billing calculation.

Two requirement types are supported.

| Requirement type | Description |
|------------------|-------------|
| With Cash Out | Billing is calculated based on cash-out settlement rules when imbalances occur. |
| Full Requirement | Billing is calculated based on the full contractual requirement without cash-out settlement adjustments. |

The selected requirement type determines the billing logic applied during settlement.

---

## Step 2: Determine facility structure

After selecting the requirement type, the system evaluates the **facility configuration** used for billing.

Two facility structures are supported.

| Facility type | Description |
|---------------|-------------|
| Single Facility | Billing calculations apply to one specific facility. |
| Multi Facility | Billing calculations apply across multiple facilities grouped together. |

Facility structure determines how quantities and charges are aggregated during billing evaluation.

---

## Step 3: Configure tier structure

The next step determines the **tier configuration** used for billing calculations.

Different tiers define percentage adjustments that apply during settlement.

### With cash out tier structure

When **With Cash Out** is selected, the following tier options may apply.

| Tier type | Adjustment |
|-----------|------------|
| Single Tier | 10% |
| Multi Tier | 10% |
| Single Tier | 0% |
| Multi Tier | 0% |

These tiers determine the billing adjustment percentage applied based on cash-out conditions.

---

### Full requirement tier structure

When **Full Requirement** is selected, the following tier options are evaluated.

| Tier type | Description |
|-----------|-------------|
| Single Tier | Billing is calculated for a single tier configuration. |
| Multi Tier | Billing is calculated using multiple tier thresholds. |

The tier configuration determines how billing percentages are applied across different quantity levels.

---

## Step 4: Evaluate CQ comparison conditions

After tier configuration is determined, the system evaluates the **Contract Quantity (CQ)** comparison conditions.

These conditions determine how billing adjustments apply relative to the contractual quantity.

| CQ condition | Description |
|--------------|-------------|
| Below CQ | The actual quantity is below the contract quantity. |
| Below CQ within Tolerance | The quantity is slightly below CQ but still within the allowed tolerance range. |
| Equals to CQ | The quantity exactly matches the contract quantity. |
| Above CQ within Tolerance | The quantity exceeds CQ but remains within the allowed tolerance range. |
| Above CQ | The quantity exceeds the contract quantity beyond the allowed tolerance. |

These CQ comparison results determine whether billing penalties or adjustments are applied.

---

## Step 5: Apply billing duration

Once CQ comparison is completed, the system determines the **billing duration period**.

Billing duration represents how long the imbalance condition persists.

| Duration | Description |
|----------|-------------|
| 0 Months | Immediate billing condition without duration carry-forward. |
| 1 Month | Billing adjustments are applied for a one-month duration. |
| 1+ Months | Billing adjustments continue for more than one month until conditions are resolved. |

The duration determines how long billing adjustments remain active.

---

## End-to-end billing scenario

The following example demonstrates how the billing workflow operates.

**Scenario**

| Parameter | Value |
|-----------|------|
| Billing Type | With Cash Out |
| Facility Type | Multi Facility |
| Tier | Multi Tier (10%) |
| Contract Quantity | 10,000 MMBtu |
| Actual Quantity | 10,800 MMBtu |

---

**Step 1 – Billing requirement selection**

Billing type selected: **With Cash Out**

---

**Step 2 – Facility evaluation**

Facility configuration: **Multi Facility**

The system aggregates quantities across multiple facilities.

---

**Step 3 – Tier evaluation**

Tier selected: **Multi Tier (10%)**

Billing adjustment percentage: **10%**

---

**Step 4 – CQ comparison**

Actual quantity = **10,800 MMBtu**  
Contract quantity = **10,000 MMBtu**

CQ condition: **Above CQ within Tolerance**

---

**Step 5 – Billing duration**

Billing duration: **1 Month**

The billing adjustment applies for one billing cycle.

---

## Summary

The billing process evaluates multiple conditions before determining the final billing result.

| Stage | Purpose |
|------|---------|
| Billing Requirement | Determines settlement logic |
| Facility Structure | Defines facility aggregation |
| Tier Configuration | Defines percentage adjustments |
| CQ Comparison | Determines imbalance condition |
| Billing Duration | Determines how long adjustments apply |

This structured billing workflow ensures that billing adjustments are calculated consistently based on contract requirements and operational quantities.

---