# Review back-to-back pricing and supply

Back-to-back pricing helps organizations align customer-facing pricing agreements with supplier-facing supply deals to ensure accurate cost recovery, pricing validation, and supply allocation. This process links pricing tiers, supply deals, WACOG pools, indexes, and volumes so that customer pricing remains directly associated with the corresponding upstream supply cost structure.

Reviewing back-to-back pricing relationships is important because incorrect or missing costing assignments can lead to inaccurate billing, incorrect margin calculations, improper WACOG allocation, or supply mismatches between customer contracts and supplier agreements. By validating pricing tiers against supply deals and WACOG pools, organizations can ensure pricing integrity, improve cost visibility, and maintain accurate financial reconciliation across customer portfolios.

In **nGenue**, the **Review Back-to-Back Pricing and Supply** screen allows users to search price agreements, review pricing-tier details, validate supply relationships, analyze costing methods, and assign pricing tiers to supply deals or WACOG pools.

---

## Business benefits

* Helps align customer pricing agreements with supplier-facing supply deals.
* Supports accurate cost allocation and margin validation.
* Improves visibility into pricing-tier and supply-tier relationships.
* Helps validate WACOG pool and supply-deal costing assignments.
* Supports accurate billing and financial reconciliation processes.
* Helps identify incorrect or missing costing relationships.
* Supports granular cost matching between customer pricing and supplier supply tiers.
* Improves pricing integrity across customer portfolios.

---

## Prerequisites

Before reviewing back-to-back pricing and supply records, ensure that:

* You have permission to view and modify records in the **Review Back-to-Back Pricing and Supply** screen.
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* Required [LDC](../ldcs/ldcs_configure.md) configurations are completed.
* Required [LDC pool](../ldcs/pool_management/configure_pool_management.md) configurations are completed.
* Required [indices and curves](../etrm/configure_indices_and_curves.md) configurations are completed.
* Required [price agreement](../getting_started/end_users/add_price_agreement.md) configurations are completed.
* Required [end user](../getting_started/end_users/create_end_user.md) configurations are completed.
* Required supply deals and pricing tiers are available for review.

---

## Procedure to review back-to-back pricing and supply

### Step 1: Access the Review Back-to-Back Pricing and Supply screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *Review Back-to-Back Pricing and Supply* in the search bar.
4. Select `Review Back-to-Back Pricing and Supply` from the search results.

     ![Review back-to-back pricing](./images/review_back_to_back_pricing_and_supply.png)

5. The **Review Back-to-Back Pricing and Supply** screen opens.

6. Review the available screen sections:

     * **Price Agreement Query**: Allows users to search and filter price agreements and load associated pricing tiers.
     * **Market Pricing Tier Cost Basis Link Records**: Displays pricing-tier details and linked supply-tier relationships.

         ![Review back-to-back pricing screen](./images/review_back_to_back_pricing_and_supply_1.png)

---

### Step 2: Execute a price agreement query

1. In the **Price Agreement Query** section, enter the required details.

    | Field | Description |
    |------|-------------|
    | Month and Year (Required) | Select the delivery month and year used to retrieve pricing tiers for the selected period. |
    | Limited by LDC | Select the LDC used to filter pricing agreements associated with the selected utility. |
    | Pool | Select the LDC pool used to filter agreements associated with a specific pool grouping. |
    | Index | Select the market pricing index used to filter index-based pricing agreements. |
    | Supply Deal | Select the supply agreement linked to customer pricing records. |
    | Deal Tier | Select the tier within the supply deal used for tier-level cost matching. |
    | Fixed Volume Only | Enable this option to display only pricing agreements with fixed contracted volumes. |
    | Fixed Price Only | Enable this option to display only fixed-price pricing agreements. |
    | WACOG Pool | Select the WACOG pool associated with the pricing agreements. |
    | Back to Back to Deal Total | Enable this option to link the selected pricing agreement to the total volume of the supply deal. |
    | Back to Back Deal Tier Details | Enable this option to link pricing tiers to specific supply-deal tiers. |
    | Apply to WACOG Pool | Enable this option to apply WACOG pool cost allocation to the pricing tiers. |

2. Click `Load Price Agreement Data` to retrieve the matching pricing-tier records.

    ![Load price agreement data](./images/review_back_to_back_pricing_and_supply_2.png)

3. Verify that the pricing-tier records appear in the **Market Pricing Tier Cost Basis Link Records** section.

---

### Step 3: Review pricing-tier and supply-link details

1. Review the pricing-tier records displayed in the **Market Pricing Tier Cost Basis Link Records** section.

2. Verify the pricing, supply, index, volume, and costing relationships.

3. Review the available pricing-tier fields.

    | Field | Description |
    |------|-------------|
    | End User | Displays the customer associated with the pricing tier. |
    | Acct# | Displays the internal account number associated with the end user. |
    | LDC | Displays the Local Distribution Company associated with the pricing agreement. |
    | Price Agreement Start | Displays the effective start date of the pricing tier. |
    | Price Agreement End | Displays the expiration date of the pricing tier. |
    | Tier # | Displays the pricing-tier identifier within the price agreement. |
    | Tier Volume | Displays the contracted, allocated, or forecasted volume assigned to the pricing tier. |
    | Price Method | Displays the pricing method used for the pricing tier, such as fixed or index-based pricing. |
    | Current Costing Method | Displays the costing configuration currently assigned to the pricing tier. |
    | Tier Index ID | Displays the market pricing index associated with the pricing tier. |
    | Supply Deal ID | Displays the linked supply agreement associated with the pricing tier. |
    | WACOG Pool ID | Displays the WACOG pool assigned to the pricing tier for blended-cost allocation. |
    | Supply Tier ID | Displays the supply-deal tier linked to the pricing tier. |
    | Price ID | Displays the internal identifier associated with the pricing record. |
    | Market Tier ID | Displays the internal identifier associated with the market pricing tier. |
    | EU ID | Displays the internal identifier associated with the end user. |
    | Supply Path ID | Displays the supply path associated with the pricing tier delivery. |
    | Cost Method | Displays the cost-allocation method assigned to the pricing tier. |
    | Supplier | Displays the wholesale supplier associated with the supply agreement. |
    | Supply Start and End | Displays the effective date range of the linked supply agreement or supply tier. |
    | Cost Pool Method | Displays the WACOG-pool cost-calculation methodology assigned to the pricing tier. |
    | Override Markup | Displays the manually configured markup override value, if applicable. |
    | Override Margin | Displays the manually configured margin override value, if applicable. |
    | Comm Cost Override | Displays the manually configured commodity-cost override value, if applicable. |

     ![market_pricing_tier_cost_basis_link_records](./images/review_back_to_back_pricing_and_supply_3.png)

---

### Step 4: Assign a costing method to a pricing tier

1. Select the required pricing tier from the results grid.

2. Choose the required costing method.

    | Costing Method | Description |
    |------|-------------|
    | Remove Costing Link | Removes any existing supply or WACOG pool costing assignment. The tier becomes cost-unlinked until a new costing method is applied. Use when correcting incorrect mappings or resetting costing. |
    | Back to Back to Entire Deal WACOG | Links the pricing tier to the total WACOG of a supply deal. Enables the Supply deal dropdown. Assigns all supply volumes and costs from the entire deal to the pricing tier. Ideal when customer pricing must reflect the full supply contract cost. |
    | Back to Back to Specific Deal Tier | Links the pricing tier to a specific tier within a supply deal. Enables both **Supply Deal** and **Back to Back Deal Tier** fields. Provides highly granular cost matching between supply and sales tiers. Use when the customer tier corresponds directly to a supplier tier. |
    | Link to a WACOG Pool | Links the pricing tier to a WACOG cost pool instead of a single supply deal. Enables the WACOG group field. Uses blended costs from multiple supply sources. Useful for utilities or marketers operating pooled gas structures. |

3. Configure the related fields based on the selected costing method.

4. Click `Assign Selected Tier to Selected Costing Method` to apply the costing relationship.

    ![Assigning__tier](./images/review_back_to_back_pricing_and_supply_4.png)

5. Verify that the selected costing method is updated in the pricing-tier record.

---

## Key points

* Back-to-back pricing links customer pricing agreements with supplier-facing supply deals or WACOG pools.
* Pricing tiers can be linked to entire supply deals, specific supply tiers, or WACOG pools.
* Costing relationships determine how supply costs flow into customer pricing calculations.
* WACOG pools provide blended-cost allocation across multiple supply sources.
* Tier-level costing relationships support granular cost matching between supply and pricing agreements.
* Incorrect costing assignments can affect billing, margin calculations, and financial reconciliation workflows.

---

## Summary

The **Review Back-to-Back Pricing and Supply** screen helps organizations validate and manage pricing-tier relationships between customer contracts and supplier-facing supply agreements.

By reviewing pricing-tier details, validating supply relationships, and assigning accurate costing methods, users can maintain pricing integrity, improve cost visibility, support accurate billing calculations, and ensure proper supply-to-pricing alignment throughout nGenue.

---