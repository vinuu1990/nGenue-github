# Configure retail cashout definition

A **Retail cashout definition** in nGenue defines the rules, tolerances, formulas, and billing logic used to reconcile end-user gas consumption against contracted quantities.

Retail cashout definitions determine how over-usage and under-usage conditions are handled during billing and settlement processes. These definitions establish allowable usage tolerances, identify when penalties or billing adjustments apply, and define the formulas used to calculate cashout-related charges.

Retail cashout definitions are commonly referenced within **LDC Pricing Product** and **Price Agreement** configurations to ensure consistent cashout calculations across customer contracts and pricing structures.

Examples of commonly used retail cashout definitions include:

* **0% swing**: No deviation from contracted quantities is allowed, and penalties apply immediately when usage differs from contracted values.  
* **10% swing**: Allows up to 10% deviation before billing adjustments or penalties are triggered.  

Proper configuration of retail cashout definitions helps organizations maintain accurate reconciliation processes, support contract compliance, improve billing transparency, and standardize cashout calculations across operational workflows.

---

## Business benefits

* Standardizes retail cashout calculation rules across pricing workflows.  
* Supports accurate reconciliation of contracted versus actual gas usage.  
* Improves billing consistency and transparency.  
* Helps organizations manage over-usage and under-usage scenarios effectively.  
* Supports operational and contractual compliance requirements.  
* Simplifies integration between pricing products and customer agreements.  
* Improves consistency across settlement and billing calculations.  

---

## Prerequisites

Before configuring a retail cashout definition, ensure that:

* You have permission to access and modify the **Retail Cashout Definition** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* Required billing item types and pricing configurations are available.  
* Required [LDC pricing product](../ldc_pricing_product_configuration.md) configurations are completed.  
* Required price agreement configurations are completed before assigning cashout definitions.  

---

## Procedure to configure retail cashout definition

### Step 1: Access the Retail Cashout Definition screen

1. Log in to the **nGenue** application.  

2. Click the `Search` icon and enter *Retail Cashout Definition* in the search bar.  

3. Select `Retail Cashout Definition` from the results.  

     ![retail_cashout_definition](../../getting_started/images/retail_cashout_definition_1.png)

4. The **Retail Cashout Definition** screen opens.  

5. Review the available screen sections:

     * **Cashout Definition List**: Displays all configured retail cashout definition records.  

     * **Cashout Definition Details**: Allows users to create, update, or delete retail cashout definition records.  

6. The **Cashout Definition Details** section includes the following tabs:

     * **General Info**: Used to configure formulas, tolerances, billing-display rules, and operational cashout settings.  

     * **Price Agreement(s)**: Displays all price agreements associated with the selected retail cashout definition. Updates made to the definition automatically apply to linked agreements.  

        ![retail_cashout_definition_screen](../../getting_started/images/retail_cashout_definition_2.png)

---

### Step 2: Create a retail cashout definition

1. In the **Cashout Definition Details** section, under the **General Info** tab, click the `Add a Retail Cashout Definition` icon.  

2. Enter the required configuration details.

    | Field | Description |
    |------|-------------|
    | ID | Displays the system-generated unique identifier associated with the retail cashout definition. |
    | Description | Enter a descriptive name to identify the retail cashout definition within pricing and billing workflows. |
    | Short Name | Enter a short or abbreviated name for the retail cashout definition. |
    | Billing Item Type | Select the billing item type associated with the retail cashout calculation. |
    | Tiering Rule | Select the tiering rule used during retail cashout calculations. |
    | Retail Cashout Formula | Specify the formula used to calculate over-usage and under-usage billing adjustments. |
    | Tier Tolerance % | Specify the allowable percentage deviation before cashout adjustments apply. |
    | OFO Handling | Select how Operational Flow Order (OFO) events should be handled for the retail cashout definition. |
    | Bill Display Order | Specify the order in which the retail cashout item appears on billing statements and invoices. |
    | Cashout Description Formula Builder | Configure the formula used to dynamically generate retail cashout descriptions on billing statements. |

     ![cashout_definition](../../getting_started/images/retail_cashout_definition_3.png)

3. Click the `Save Changes to Current Record` icon to save the configuration.  

     ![save_changes](../../getting_started/images/retail_cashout_definition_4.png)

---

### Step 3: Edit a retail cashout definition (optional)

1. Select the retail cashout definition record that must be modified from the **Cashout Definition List** section.  

2. Open the **Price Agreement(s)** tab.  

3. Click the `Edit Current Retail Cashout` icon.  

4. The system opens the associated **Retail Cashout** screen.  

5. Update the required retail cashout configuration details.  

6. Save the updated configuration.  

     ![edit_current_retail_cashout](../../getting_started/images/retail_cashout_definition_5.png)

---

## Retail cashout definition screen elements

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![Add Record](../../getting_started/images/icons/add_record_icon.png) | Add a Retail Cashout Definition | Creates a new retail cashout definition record. |
| ![Edit Record](../../getting_started/images/icons/edit_record_icon.png) | Edit Current Retail Cashout Definition | Opens the selected retail cashout definition record for modification. |
| ![Save](../../getting_started/images/icons/save_icon.png) | Save Changes to Current Retail Cashout Definition | Saves the changes made to the current retail cashout definition record. |
| ![Cancel](../../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to Current Record | Discards unsaved changes made to the current retail cashout definition record. |
| ![Delete](../../getting_started/images/icons/delete_icon.png) | Delete Retail Cashout Definition | Permanently removes the selected retail cashout definition record. |
| ![copy_this_definition](../../getting_started/images/icons/copy_this_definition.png) | Copy This Definition | Creates a duplicate copy of the selected retail cashout definition for reuse or modification purposes. |

These controls are available directly within the **Retail Cashout Definition** screen.

---

## Key points

* Retail cashout definitions manage over-usage and under-usage reconciliation logic.  
* Tier tolerances define allowable usage deviations before adjustments apply.  
* Retail cashout formulas control billing-adjustment calculations.  
* OFO handling determines how operational flow-order events are processed.  
* Cashout definitions are commonly reused across pricing products and customer agreements.  
* Consistent cashout configuration improves billing accuracy and transparency.  
* Review tolerance percentages and formula logic carefully before assigning definitions to pricing structures.  

---

## Summary

The **Retail Cashout Definition** functionality in nGenue allows organizations to configure standardized rules for managing end-user gas consumption deviations during billing and settlement workflows.

By defining tolerances, formulas, billing-display logic, and operational cashout behavior centrally, organizations can improve reconciliation accuracy, maintain pricing consistency, support contractual compliance, and streamline billing operations across LDC pricing products and customer price agreements.

---