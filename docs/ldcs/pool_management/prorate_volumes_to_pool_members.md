# Prorate volumes to pool members

This guide explains how to allocate pool-level gas volumes to individual pool members using the **Prorate Volumes to Pool Members** screen in **nGenue**.

The **Prorate Volumes to Pool Members** screen provides a controlled and auditable mechanism to distribute volumes such as usage, nominations, or deliveries across pool members based on a defined proration basis. It ensures consistent allocation and supports accurate downstream billing and settlement.

---

## Prerequisites

Before prorating volumes to pool members, ensure that:

- You have permission to add or modify records in the **Prorate Volumes to Pool Members** screen.
- The [LDC](../ldcs_configure.md) is configured and active.
- One or more LDC pools exist and contain mapped pool members.
- Pool members (end users/accounts) are properly configured.
- Source volumes (usage, nominations, deliveries, or projections) are available for the selected period.
- Required master data (pools, members, nominations, and usage data) is configured.

---

## Procedure to prorate volumes to pool members

### Step 1: Access the Prorate Volumes to Pool Members screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Prorate Volumes to Pool Members* in the search bar.
4. Select `Prorate Volumes to Pool Members` from the results.

     ![proprate_volumes_1](./images/proprate_volumes_1.png)

5. The **Prorate Volumes to Pool Members** screen opens.
6. The screen contains two main sections:

    - **Prorate Configuration**: Defines proration inputs and calculation rules.
    - **Prorate Records**: Displays pool members and calculated prorated volumes.

         ![proprate_volumes_2](./images/proprate_volumes_2.png)

        The proration screen is ready for configuration and processing.

---

### Step 2: Configure proration inputs

1. In the **Prorate Configuration** section, enter required values.

    | Field | Description |
    | --- | --- |
    | LDC (Required)| Select the LDC for which you want to prorate pool member volumes. The system only shows pools linked to the selected LDC. |
    | Filter by Pool| Enable this option to restrict proration to a specific pool. |
    | Pool| Select the pool that will receive the prorated volumes. |
    | Period for Pro rata Basis | Enter the start and end dates used to derive the proration basis values. |
    | Volume Type | Select the type of volume being allocated (for example, usage or delivery).|
    | Date to Apply On| Enter the gas day on which the prorated volumes should be applied. |
    | Volume to Prorate | Enter the total pool-level volume that must be allocated across pool members.|
    | Est | Select this checkbox if the entered volume is an estimate. |
    | Pro rata Basis| Select the method to distribute the volume across pool members. Options include: <br> **Projected Usage**: Distributes the volume based on projected usage values for each pool member. <br> **Net Usage**: Distributes the volume based on actual net usage recorded for pool members. <br> **Original Nomination**: Distributes the volume based on original nomination quantities. <br> **Marketer Delivery**: Distributes the volume based on marketer delivery volumes. |

2. Click `Load Member List`.
3. Eligible pool members are loaded into the **Prorate Records** section.

---

### Step 3: Review prorated records

The **Prorate Records** section displays pool members and their calculated share of the prorated volume.

| Fields              | Description                                                               |
| ------------------- | ------------------------------------------------------------------------- |
| End User            | Displays the end user associated with the pool member.                    |
| Account Number      | Displays the account number tied to the end user.                         |
| Projected Usage     | Displays projected usage used as the proration basis (if applicable).     |
| Net Usage           | Displays actual net usage used for proration.                             |
| Original Nomination | Displays original nominated volumes.                                      |
| Delivery            | Displays delivery volumes associated with the pool member.                |
| Other Volume        | Displays any additional volume contributing to the proration calculation. |
| EU_ID               | Displays the internal identifier for the end user.                        |

Once loaded:

* The system calculates each member’s proportional share automatically.
* The sum of all prorated values equals the **Volume to Prorate**.
* The system applies the prorated values to the selected **Date to Apply On**.

---

### Step 4: Apply proration

1. Confirm that all values are correct.
2. Save or apply the proration.

---

### Step 5: How proration is calculated

Proration is calculated using the following method:

1. The system determines the **total basis volume** across all eligible pool members.
2. Each member’s allocation is calculated as:
    ```
    (Member basis volume ÷ Total basis volume) × Volume to Prorate
    ```
3. Calculated volumes are applied to the specified gas day.
4. System rounding rules are applied to ensure consistency and balance.

This approach ensures fair, consistent, and auditable distribution of pool-level volumes.

---

### Step 6: Verify the configuration

After proration is applied:

- Pool-level volumes are distributed proportionally across members.
- Each member receives a calculated allocation based on the selected basis.
- Total allocated volume equals the **Volume to Prorate**.
- Allocations are stored against the specified gas day.
- Results are available for downstream billing, settlement, and reporting.

---

## Key points

- The **LDC selection is mandatory** to perform proration.
- The **Pro rata Basis** directly determines how volumes are distributed.
- The **Volume to Prorate** must equal the total pool-level volume being allocated.
- Accurate basis values are critical for fair distribution.
- Prorated results directly impact **billing, settlement, and reconciliation**.

---

## Summary

The **Prorate Volumes to Pool Members** screen enables accurate and auditable distribution of pool-level gas volumes across individual pool members.

By applying standardized proration logic and validating member-level allocations, this process ensures consistency, transparency, and financial accuracy across pool management, billing, and settlement workflows in **nGenue**.

---