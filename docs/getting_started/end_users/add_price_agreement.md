# Add price agreement

A price agreement defines how natural gas pricing is calculated between a seller and a buyer. It determines how pricing is applied for billing, forecasting, deal execution, and reporting based on configured pricing methods.

The **Price Agreement** screen is used to create and configure pricing structures such as fixed, index-based, or combined pricing. It allows users to define contractual terms, pricing logic, and volume-based or tiered pricing structures.

---

## Business benefits

- Ensures consistent pricing configuration across billing, forecasting, and reporting processes.  
- Supports accurate application of pricing logic based on defined agreement terms.  
- Enables structured configuration of tier-based and component-based pricing.  
- Allows controlled handling of cashouts, variances, and settlement rules.  
- Maintains traceability and audit history for pricing changes and lock actions.  

---

## Prerequisites

Before configuring a price agreement, ensure that:

- You have permission to add or modify records in the **End User Pricing Agreement** screen.  
- The [LDC](../../ldcs/ldcs_configure.md) associated with the agreement is configured.  
- The [end user](../../getting_started/end_users/create_end_user.md) exists and is active.  
- The [facility](../../facility_management/add_facility.md) is associated with the correct end user.  

---

## Procedure to add price agreement

### Step 1: Access the Price Agreement screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *end user configuration* in the search bar.
4. Double-click `End User Configuration` from the search results to open the screen.

      ![create_end_user_1](../images/create_end_user_1.png)

2. Click the **Price Agreement** icon in the header toolbar.

      ![price agreement](../images/price_agreement_2.png)

3. The **End User Pricing Agreement** screen consists of two sections:

      - **Agreement Query:** Search, filter, and manage existing price agreements by LDC, end-user type, and agreement status.
      - **Price Agreement Configuration:** Define the terms, conditions, and pricing structure for the selected end user.

           ![price agreement](../images/price_agreement_1.png)

4. Click the **Add Price Agreement Record** icon to create a new record.

      ![price agreement](../images/price_agreement_3.png)

---    


### Step 2: Configure price agreement details

Configure the price agreement by entering the following details.

**General details**

| Field | Description |
|------|-------------|
| ID (Auto-Generated) | Review the system-generated unique identifier used for tracking, billing, and audit reference. |
| Effective Date | Enter the start date on which the price agreement becomes active. Billing and forecasting are calculated from this date. |
| Apply Term To | Select how the agreement duration is applied, such as billing cycle, delivery month, or contract term. |
| Governed by Master Agreement | Select this option to link the agreement to a master agreement. When selected, inherited fields become read-only. |
| Currency | Select the transaction currency. The selected currency is used in pricing calculations and invoice generation. |
| Supply Region | Select the supply region to filter available LDCs and facilities. |
| Price Agreement Type | Select the pricing structure such as fixed, index, or tiered. This selection controls the available pricing fields. |
| Pricing Campaign | Select the campaign if applicable to associate the agreement with reporting and tracking. |
| Enable Alternate Billing Cycle Volume Source | Select this option to use an alternate data source for billed volume. Additional fields are enabled based on the selection. |
| End User Meter Interval | Select the meter interval to define whether billing uses daily or aggregated volume. |
| This Agreement’s Tiers Will Be Applied to the Following Volume | Select the volume basis to which tiered pricing is applied. |
| How Will Fuel Loss Be Calculated | Select the calculation method such as percentage, fixed, or index-based. |
| WACOG Will Be Applied To | Select the components to which Weighted Average Cost of Gas (WACOG) is applied. |
| Enable Single Weighted Average Price (WACOG) Billing | Select this option to combine pricing components into a single weighted average price. |

![general_details](../images/price_agreement_4.png)


**Organizational, Risk, and Positional Grouping**

| Field | Description |
|------|-------------|
| Legal Entity | Select the legal entity responsible for the contract. This selection filters available business units and portfolios. |
| Business Unit | Select the business unit responsible for managing the agreement. |
| Portfolio | Select the portfolio used to group related agreements for analysis. |
| Strategy | Select the strategy classification used for reporting and analysis. |
| LDC Pricing Product | Select an existing LDC pricing product to import pricing components, if applicable. |
| Rate Code | Select the predefined rate code used to apply default pricing structures. |
| Quote ID | Review or select the quote identifier associated with the agreement. |


The **Price Agreement** screen contains multiple tabs used to configure pricing details.

![general_details](../images/price_agreement_5.png)

---

#### Pricing Tiers tab

The **Pricing Tiers** tab is used to define pricing based on contracted quantity or usage volume.

- **Add New Tier**: Click to create a new pricing tier.  
- **Edit Tier**: Click to modify an existing pricing tier.  
- **Delete Tier**: Click to remove the selected pricing tier.  
- **Lock Fixed Price**: Click to lock the pricing tier and prevent further modifications.  

When you click `Add New Tier`, the **Add/Edit Market Tier** screen is displayed. This screen consists of two sections: **Parent Price Agreement** and **Commodity Sales Details and Validation**.

![pricing_tiers](../images/price_agreement_6.png)

---

##### Parent Price Agreement section

- **End User / LDC Account #**: Review the auto-populated identifiers.  
- **Agreement Term**: Enter or review the start and end dates for the agreement.  
- **Contract Quantity (CQ)**: Enter the contracted gas volume used for pricing calculations.  
- **Master Agreement Term**: Review the parent agreement details if applicable.  
- **Price ID / ETRM IDs / Source**: Review reference identifiers used for integration and tracking.  

![parent_pricing_tiers](../images/price_agreement_7.png)

---

##### Commodity Sales Details and Validation section

This section includes two main sections: **Pricing methodology** and **Tier pricing validation**.

###### Pricing Methodology

- **Tier ID / Sequence**: Review or specify the tier order used in pricing evaluation.  
- **Pricing Methodology**: Select the pricing method such as fixed, index, or floating.  
- **Input Date / Tier Description**: Review or enter the tier description.  
- **Enable Formula**: Select to define custom pricing formulas.  


Pricing methodology also contains two tabs: **Complex pricing** and **Components**.

![pricing_methodology](../images/price_agreement_8.png)


**A. Complex Pricing tab**

| Field | Description |
|------|-------------|
| Derive Volume From | Select the source of volume such as contract quantity, facility, or forecast. |
| Tier Volume / % of CQ | Enter the tier volume or percentage of contract quantity. |
| Enable Buy Back for This Tier | Select to enable buy-back pricing for unused gas volume. |
| When Volumes Are Prorated to Multiple Facilities | Select the prorating method used for facility-level allocation such as Actual Usage or Contracted Allocation and controls facility-level billing splits. |
| Commodity Status | Select the pricing type such as fixed, floating, or indexed. |
| Index / Fixed Price / Lock Date / Price Fix Index | Enter or select the applicable pricing inputs and lock conditions. |
| Simple Adder / % of Index / Flat Monthly Amount | Enter additional pricing adjustments. |
| Basis Status / Basis / Basis Index / Basis Lock Index / Basis Lock Date | Configure transportation basis and related pricing inputs. |
| Included in Fixed / Index Price | Select whether basis is included in the total price. |

Click `Save` to create the pricing tier. Once the tier is created, you can then add components.

![complex_pricing_tab](../images/price_agreement_9.png)

---

**B. Components tab**

The **Components** tab displays all sub-components that contribute to the total price of a price agreement. These elements are defined in the [**LDC pricing component**](../../prospect_quote_engine/ldc_pricing_product_configuration.md) screen and typically include **Fixed fee**, **Defined tier adder**, **LDC distribution charge**, **Margin**, **Pipeline transportation**, **Purchase of Receivables (POR)**, **Storage charge**, **Tier-1/Contract volume basis**, and **Tier-1/Contract volume commodity**.

From this tab, users can **add**, **edit**, **delete**, and **view** pricing components associated with a specific pricing tier. To create a new component, click Add a New Adder, enter the required information, and select Save. Once saved, the component is automatically linked to the active price tier and becomes part of the overall computed price structure.

Users can update or remove existing components as needed. However, if a component has already been billed or included in a finalized invoice, deletion is restricted. In such cases, nGenue logs the deletion attempt as an audit note to maintain data integrity and ensure historical pricing accuracy.

![components](../images/price_agreement_10.png)

For additional details and configuration steps, refer to the [**LDC pricing component configuration**](../../prospect_quote_engine/ldc_pricing_product_configuration.md) article.

!!!note "Note"
    Price agreements can differ significantly based on the selected pricing methodology. Ensure the chosen method aligns with business and regulatory requirements.

---

###### Tier Pricing Validation

- **View Pricing Configuration**: Displays a read-only summary of the tier setup for review.  
- **Validate Price**: Click to validate the configuration and identify missing fields.  
- **Computed Price**: Review the calculated final price based on configured inputs. Computed Price = (WACOG price from Complex Pricing tab) + (Sum of non-WACOG components from Components tab)
- **Disable Enforcement of Price Configuration**: Select to bypass validation if required.  
- **Disabled By / Reason for Disabling**: Captures the user name and justification, and logs the override in compliance records.  

Click `Save` to complete the pricing tier configuration.

![tier_pricing_validation](../images/price_agreement_11.png)

---


#### Monthly Cashout (Disabled) tab

Configure how the system settles monthly nomination variances by completing the following fields:

| Field | Description |
|------|-------------|
| FOM Variance Calculation Method | Select the calculation method such as Percentage, Volume, or CQ Ratio to define First-of-Month variance reconciliation. |
| Include Fuel in Variance Calculation | Select to include or exclude fuel volumes in the variance calculation. When selected, fuel is added to actual volumes. |
| Fuel Loss Calculation Source | Select the source such as System Default, Facility, or Manual to determine the fuel loss factor used in calculations. |
| Enable Cashout Swing Threshold | Select to enable swing threshold limits and activate threshold and index-related fields. |
| Swing Threshold % | Enter the allowed deviation percentage before charges or credits are applied. For example, entering 10 defines a ±10% tolerance. |
| Swing Long (Charge) Index / Markup / Period End Value | Enter or select the pricing inputs used to calculate charges for over-consumption. The selected index and markup define the charge rate. |
| Swing Short (Credit) Index / Markup / Period End Value | Enter or select the pricing inputs used to calculate credits for under-consumption. The selected index determines the credit rate. |
| Secondary Indices / Overrides | Select or configure additional indices or override settings. Changes to these values recalculate the resulting pricing. |

![Monthly_cashout](../images/price_agreement_12.png)

---

#### Other Cashouts tab

Define custom cashout scenarios that operate outside standard swing rules by completing these fields:

| Field | Description |
|------|-------------|
| ID # | Review the auto-generated identifier assigned to each custom cashout rule. |
| Calculation Level | Select the level such as Agreement, Facility, or Portfolio to define where the rule is applied. |
| Description | Enter a descriptive label used in reports and invoices to identify the rule. |
| Pricing Method | Select the pricing method such as Fixed, Index, or Formula. This selection determines which pricing fields are available. |
| When This Volume / Is Less Than This Volume | Enter the conditional volume range that triggers the cashout rule when the defined threshold is met. |
| Daily | Select to calculate the cashout on a daily basis instead of a monthly basis. |
| End User ID / Facility ID | Select the end user or facility to which the cashout rule is applied. |

![other_cashout](../images/price_agreement_13.png)

---

#### Renewal, Provisions, and Cost tab

Manage renewal, review, and bundled pricing settings by completing the following fields.

| Field | Description |
|------|-------------|
| Allow Automatic Rollover | Select to extend the agreement upon expiry and create a successor record with updated dates. |
| This Agreement Was Rolled Over On | Review the system-generated timestamp indicating when the agreement was rolled over. |
| Renewal Notification Date | Enter the date used to trigger renewal reminders and workflow notifications. |
| Last Revised | Review the most recent modification date. This value is updated each time the agreement is saved. |
| This Agreement Has Been Marked for Review (Enter Review Notes Here) | Select to mark the agreement for review and enter notes for compliance or legal validation. |
| Enable Bundled Pricing | Select to combine all pricing components into a single rate and restrict component-level edits. |
| Contracting Language | Enter the legal or commercial terms associated with the agreement. These terms are included in contract documents. |
| Use This Agreement as a Template | Select to save the configuration as a template for reuse in future agreements. |

![renewal_provisions_and_cost_tab](../images/price_agreement_14.png)

---

#### Lock History tab

Review the log of all locking actions and audit details.

| Field | Description |
|------|-------------|
| Locked By / Lock Date & Time / Lock Result | Review the user, timestamp, and result of the lock action to verify execution status. |
| Tier Action | Review the operation type such as Lock, Unlock, or Re-lock applied to the pricing tier. |
| Original → New Fields | Review the before and after values for tier, volume, prices, basis, markups, and related attributes. |
| Basis All-In Old / New + Index IDs | Review whether the basis is included in the commodity price and verify associated index identifiers. |
| New Date Time Created / Description / Fixed Price / Index Definition / Commodity Status / Action Notes | Review the updated configuration details along with the reason or notes associated with the change. |
| Price Lock Request History ID | Review the reference identifier linked to the original lock request for traceability. |

![lock_history](../images/price_agreement_15.png)

---


#### Retail Cashouts tab

Configure end user–level cashout rules by clicking `Add New Cashout` and entering the required details.

- **Retail Cashout Apply ID**: Review the unique identifier assigned to each retail cashout rule.  
- **Cashout Description**: Enter a descriptive label that appears on invoices to identify the charge or credit.  
- **Retail Cashout Def ID**: Select the template used to populate default tolerance and index settings.  
- **LDC ID / Pooling ID**: Select the LDC and pool to associate the cashout rule with the correct configuration.  
- **Customer ID / End User ID**: Select the customer or end user to which the cashout rule applies.  
- **Price Master ID / Price ID**: Review or select the price reference to maintain consistency with the parent agreement.  
- **Start Date**: Enter the date on which the retail cashout rule becomes active.  
- **Tolerance**: Enter the allowable variance before a charge or credit is triggered.  
- **Is Daily Calculation**: Select to calculate the cashout on a daily basis instead of monthly.  
- **OFO Exempt**: Select to exclude the retail cashout from Operational Flow Order (OFO) penalties. If not selected, LDC-defined surcharges are applied during OFO events.  

![retail_cashout](../images/price_agreement_16.png)

For step-by-step configuration, refer to the [Retail cashouts](../../prospect_quote_engine/ldc_pricing_product_configuration.md#step-4-configure-retail-cashouts) article.

---

### Step 3: Save the pricing agreement

After completing all configurations across all tabs, click the Save icon to store the pricing agreement in the system.

![save_price_agreement](../images/price_agreement_17.png)

---

## Key points

- A price agreement defines how pricing is calculated and applied for an end user.  
- The **Effective Date** determines when pricing becomes active.  
- Pricing tiers control volume-based pricing structure.  
- The **Complex Pricing** and **Components** tabs determine the final computed price.  
- Cashout tabs define settlement of variances.  
- Lock history maintains audit traceability.  
- Renewal settings control lifecycle and reuse.   

---

## Summary

A price agreement is used to define pricing rules for natural gas transactions between a seller and a buyer. It allows users to configure pricing methods, contractual terms, tier structures, and cashout rules across multiple sections.

The **Price Agreement** screen supports this process by enabling structured configuration of pricing components, ensuring that billing, forecasting, and reporting are based on the defined agreement.

---