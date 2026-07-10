# Configure physical pricing for a deal

Physical pricing configuration is a critical component of deal setup in nGenue, as it determines how contract volumes are valued, settled, and reported throughout the deal lifecycle. Accurate pricing configuration ensures that fixed or index-based structures are calculated correctly, adders and fees are applied appropriately, and downstream financial processes reflect the agreed commercial terms. Proper setup of pricing tiers allows flexibility in structuring complex deals while maintaining consistency and compliance with business requirements.

The **[Deal Management](../deal_management/types_of_deal/create_deal.md)** screen enables users to define and manage physical pricing tiers within a deal. Each deal can contain one or more pricing tiers, allowing structured pricing across defined periods, percentages, or remaining volumes.

---

## Prerequisites

Before you configure physical pricing, ensure that:

- You have add or modify permissions for the **[Deal Management](../deal_management/types_of_deal/create_deal.md)** screen.
- A **[deal](../deal_management/types_of_deal/create_deal.md)** is active in the nGenue application.

---

## Procedure to add physical pricing for a deal

### Step 1: Access the Deal Management screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *deal management* in the search bar.
4. Select `Deal Management`.
5. Open the required deal. When you create a deal via the **Deal Management** screen, a pricing tier is auto-created by default.

6. Click `Add a New Tier`.

       ![alt text](./images/physical_pricing_1.png)

       The pricing tier configuration screen is opened.

---

### Step 2: Review Deal Information section

1. On the next screen, review the **Deal Information** section. This section displays a summary of the deal configuration, including supplier, trader deal id, deal start date, deal end date, and other relevant information.

       ![alt text](./images/physical_pricing_4.png)

---

### Step 3: Configure Supply Tier Configuration details

1. In the **Supply Tier Configuration** section, enter the required details.

      | Field | Description |
      |---|---|
      | Tier Sequence | This is an auto-generated number that represents the sequence of pricing tiers applied within the deal. It helps to determine the order in which multiple pricing tiers are evaluated and applied. |
      | Description | A user-defined text field that allows you to add a brief explanation or label for the pricing tier. This helps in identifying the purpose or specifics of each pricing configuration. |
      | Enable Buy/Sell Back | This checkbox option allows you to enable or disable the buy-back or sell-back functionality for the specific pricing tier. It is typically used when agreements allow repurchasing or reselling of volumes. |
      | Transaction Notes | A free-text field where you can add any relevant notes or comments associated with the transaction. This can include special conditions, internal references, or reminders for review. |
      | Trx Number (Optional) | An optional field where you can input a transaction number for tracking or reference purposes. This may be used for audit, reporting, or linking to external systems or documentation. |

---

### Step 4: Configure Volume and Pricing

1. Click the `Volume and Pricing` tab.
2. Select a value in `Volume Source` from the dropdown.

       - **Defined Period Quantity:** Allows you to enter a fixed volume quantity for the pricing tier over a defined period. This is used when the deal specifies exact quantities for pricing calculation.
       - **% of Total:** Calculates the tier volume as a percentage of the total contract volume. Useful for tiered pricing based on volume allocation rules.
       - **Remaining Volume:** Automatically assigns the remaining unallocated volume to this pricing tier after other tiers have been configured.
       - **Volume Period:** Enables defining volumes on a periodic basis (monthly, quarterly, etc.) and allows different volumes to be set for each period within the pricing tier.

1. Go to the **Pricing** tab.
2. Select the required pricing type.

       - **Fixed Pricing Type:** In this pricing type, a fixed price per unit is set for the entire duration or specified periods of the deal. The price does not fluctuate and remains constant throughout. Use this when the price is agreed upon in advance and does not change based on market indices or other factors.
       - **Index Pricing Type:** In this pricing type, the price is calculated based on a market index (such as NYMEX or any published price index) plus or minus a differential. Prices change with index fluctuations. Use this when pricing is dynamic and tied to market fluctuations, allowing the customer to benefit from market movements.

3. If `Index` is selected, configure the following fields:

      | Field | Description |
      |---|---|
      | % of Index | Specify the percentage of the selected index price to apply. For example, entering `100%` will use the full index price, while `95%` will apply a 5% reduction on the index price. |
      | WACOG Price (Dropdown) | Stands for Weighted Average Cost of Gas. This dropdown allows you to select a WACOG price reference if applicable, as an alternative or additional reference point to the index. |
      | Use Daily Index (Checkbox) | When enabled, this allows you to choose how daily index values should be considered in pricing. It activates a dropdown with the following options: <br> - **Period End Value**: Use the index value at the end of the period. <br> - **Average**: Calculate and use the average index value over the selected period. <br> - **High**: Use the highest index value recorded during the period. <br> - **Low**: Use the lowest index value recorded during the period. |
      | Adder | A value (positive or negative) that can be added or subtracted from the calculated index price. This is used to adjust the final price based on contract terms or risk factors. For example, an adder of `+0.05` will add 0.05 per unit to the index price. |

4. The final calculated value is displayed in the `Total WACOG Price` field.

!!!example
       If you select an index type of **NYMEX**, set *% of Index* to `100%`, select *Average* under **Use Daily Index**, and add an **Adder** of `+0.03`, the final price calculation will be: **(Average NYMEX price for the period × 100%) + 0.03**.

---

### Step 5: Review tier details

1. Review the following tabs:

       - **Volumes by Period:** Displays the volume distribution by month or day based on the pricing and volume periods.
       - **Volume for Deal Term:** Provides a summary of the tier, including configured volume, price, and final value.
             - **Adders Section:** Displays details of adder prices. New adders can be added in this section.
             - **Fees Section:** Displays fees information. Additional expenses can be added using the `Create` button. <br>
                            ![alt text](./images/physical_pricing_3.png)

2. Verify all entered details for accuracy.
3. Click `Accept` to apply the physical pricing to the deal.
4. Confirm that the pricing information is accurately reflected in the **Deal Summary** screen.

---

## Key points

- Pricing tiers allow flexible deal structuring  
- Fixed pricing ensures stable pricing  
- Index pricing reflects market fluctuations  
- Adders adjust pricing based on contract terms  
- Accurate configuration ensures correct settlement and reporting  

---

## Summary

The **Deal Management** screen enables configuration of physical pricing for deals using tier-based structures.

By defining volume sources, pricing types, and adjustments, you ensure accurate valuation, settlement, and financial reporting throughout the deal lifecycle in **nGenue**.

<!-- Configuring physical pricing within a deal ensures that volumes are accurately valued according to fixed or index-based pricing structures. By properly defining pricing tiers, volume sources, adders, and fees, users can ensure accurate settlement, reporting, and downstream financial processing. A correctly configured pricing structure provides transparency, operational consistency, and financial accuracy throughout the lifecycle of the deal. -->

---
