# Configure pricing adder type

Pricing adders represent operational and financial cost components such as transportation fees, fuel charges, marketing margins, risk premiums, broker fees, or other pricing adjustments that contribute to the final calculated unit price.

The **Pricing Adder Type** screen allows organizations to define reusable pricing adders that can later be referenced within deal pricing structures, pricing formulas, billing configurations, and settlement workflows.

By configuring pricing adder types centrally, organizations can maintain consistent pricing logic, improve automation across deal-management processes, support accurate billing calculations, and ensure pricing structures remain standardized and auditable throughout operational workflows.

---

## Business benefits

* Standardizes pricing-adjustment configurations across deal workflows.  
* Supports automated pricing and billing calculations.  
* Reduces manual pricing-adjustment configuration effort.  
* Improves consistency across retail, physical, and financial deals.  
* Supports reusable pricing components across multiple deal structures.  
* Improves pricing transparency and auditability.  
* Helps organizations manage transportation, margin, and risk-related cost components consistently.  

---

## Prerequisites

Before configuring a pricing adder type, ensure that:

* You have permission to access and modify the **Pricing Adder Type** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* Required [Deal Management](../../deal_management/types_of_deal/physical_deal.md) configurations are available for retail, physical, and financial deal processing.  
* Required [Unit of Measure (UOM)](../../prospect_quote_engine/reference/uom_conversion.md) configurations are completed.  
* Pricing codes and related pricing structures are configured appropriately.  

---

## Procedure to configure pricing adder type

### Step 1: Access the Pricing Adder Type screen

1. Log in to the **nGenue** application.  

2. Click the `Search` icon and enter *Pricing Adder Type* in the search bar.  

3. Select `Pricing Adder Type` from the results.  

     ![pricing_adder_type_nav](../images/pricing_adder_type_nav.png)

4. The **Pricing Adder Type** screen opens.  

5. Review the available screen sections:

     * **Adder Type Selection**: Displays all configured pricing adder type records.  

     * **Adder Type Details**: Displays detailed configuration information for the selected pricing adder type.  

         ![pricing_adder_type](../images/pricing_adder_type_new.png)

---

### Step 2: Create a pricing adder type

1. In the **Adder Type Details** section, click the `Add a Adder Types Record` icon.  

2. Enter the required pricing adder configuration details.

    | Field | Description |
    |------|-------------|
    | ID | Displays the system-generated unique identifier associated with the pricing adder type. This field is non-editable. |
    | Name | Defines the name of the pricing adder type used throughout pricing, billing, and deal-management workflows. |
    | Description | Provides additional details describing the purpose and operational use of the pricing adder type. |
    | Default Value | Defines the default amount or percentage automatically applied when the pricing adder is used within a deal or pricing structure. |
    | Sort Order | Defines the order in which the pricing adder is applied during pricing calculations. |
    | UOM Code | Defines the unit of measure associated with the pricing adder calculation. |
    | Automatically Insert This Adder for New Deals | Automatically includes the pricing adder whenever a new deal is created. |
    | This Adder Applies to Retail Pricing | Enables the pricing adder for retail pricing workflows. |
    | This Adder Applies to Physical Supply Deals | Enables the pricing adder for physical gas supply deals. |
    | This Adder Applies to Financial Deals | Enables the pricing adder for financial or derivative deal pricing workflows. |
    | This Adder Applies to Broker Pricing | Enables the pricing adder for broker pricing or commission-related calculations. |
    | This Adder Applies to Production Deals | Enables the pricing adder for production-related pricing workflows. |

     ![add_pricing_adder_type](../images/pricing_adder_type_new.png)

3. Click `Save`  to save the configuration or click `Cancel` to discard unsaved changes.  

---

### Step 3: Edit a pricing adder type (optional)

1. Select the pricing adder type record that must be modified.  

2. Click the `Edit Current Adder Types` icon.  

3. Update the required pricing-adder configuration details.  

4. Click the `Save` icon to apply the updates.  

5. Click the `Cancel` icon to discard unsaved changes.  

---

### Step 4: Delete a pricing adder type (optional)

1. Select the pricing adder type record that must be removed.  

2. Click the `Delete Current Adder Types Record` icon.  

3. The system permanently removes the selected pricing adder type record.  

---

## Pricing adder type screen elements

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![Add Record](../../getting_started/images/icons/add_record_icon.png) | Add a Adder Types Record | Creates a new pricing adder type record. |
| ![Edit Record](../../getting_started/images/icons/edit_record_icon.png) | Edit Current Adder Types | Opens the selected pricing adder type record for modification. |
| ![Save](../../getting_started/images/icons/save_icon.png) | Save Changes to Current Adder Types | Saves the changes made to the current pricing adder type configuration. |
| ![Cancel](../../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to Adder Types Record | Discards unsaved changes made to the current pricing adder type configuration. |
| ![Delete](../../getting_started/images/icons/delete_icon.png) | Delete Current Adder Types Record | Permanently removes the selected pricing adder type record. |

These controls are available directly within the **Pricing Adder Type** screen.

---

## Key points

* Pricing adder types define additional pricing components applied during pricing calculations.  
* Pricing adders support retail, physical, financial, broker, and production workflows.  
* Centralized pricing-adder management improves pricing consistency and automation.  
* Sort order controls the sequence of pricing-adder application during calculations.  
* Automatically inserted adders simplify new deal configuration workflows.  
* UOM configurations ensure pricing calculations remain standardized across workflows.  
* Review pricing-adder applicability carefully before enabling deal-type associations.  

---

## Summary

The **Pricing Adder Type** functionality in nGenue allows organizations to define standardized pricing-adjustment components used throughout pricing, billing, and settlement workflows.

By configuring reusable pricing adder types centrally, organizations can improve pricing consistency, support automated deal configuration, maintain accurate pricing calculations, and ensure operational transparency across retail, physical, financial, broker, and production-related pricing processes.

---