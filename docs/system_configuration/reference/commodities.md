# Configure commodities

Commodities in **nGenue** represent standardized categories or classifications of goods, materials, products, or tradable items used throughout operational, logistical, pricing, settlement, and reporting workflows.

A commodity helps organizations consistently identify, categorize, track, price, and process products across transactions, operational activities, integrations, accounting workflows, and reporting structures.

The **Commodities** screen in **nGenue** is used to create, manage, update, and maintain commodity records used throughout operational and financial workflows within the application.

Proper commodity configuration helps organizations maintain data consistency, improve transaction accuracy, support standardized reporting, streamline integrations, and ensure reliable operational processing across business activities.

---

## Business benefits

* Supports standardized classification of products and tradable goods.  
* Improves consistency across operational and transactional workflows.  
* Enhances pricing, reporting, and settlement accuracy.  
* Supports external integrations and reference-code mapping.  
* Improves operational visibility and commodity-level reporting.  
* Centralizes commodity-management processes across the application.  

---

## Prerequisites

Before configuring commodities, ensure that:

* You have permission to add or modify records in the **Commodities** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* Commodity-classification and operational naming standards are reviewed before configuration.  
* Reporting, pricing, and integration requirements are defined for commodity workflows.  

---

## Procedure to configure commodities

### Step 1: Access the Commodities screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Commodities* in the search bar.  
3. Select `Commodities` from the results.  

     ![commodity](../images/commodities_1.png)

4. The **Commodities** screen opens.  

5. Review the available sections on the screen:

     * **Commodity Selection**: Displays configured commodity records available within the application. This section is used to search, review, and select commodity records for modification or review.  

     * **Commodity Configuration**: Displays detailed configuration information associated with the selected commodity and is used to create, update, or manage commodity records.  

         ![commodity](../images/commodities_2.png)

---

### Step 2: Create a commodity

1. In the **Commodity Configuration** section, click the `Add a Commodity Record` icon.  

     ![commodity](../images/commodities_3.png)

2. Complete the following fields:

     * **Commodity ID**: Displays the system-generated unique identifier associated with the commodity record.  

     * **Commodity Name**: Enter a clear and descriptive name associated with the commodity. This name is used throughout operational, pricing, settlement, and reporting workflows.  

     * **Code**: Enter a short reference code associated with the commodity. Commodity codes are commonly used for integrations, reporting, pricing rules, and external-system mappings.  

3. Click the `Save Changes to Current Commodity` icon to store the configuration.  

     ![commodity](../images/commodities_4.png)

4. The system creates and stores the new commodity record.  

---

### Step 3: Edit a commodity (optional)

1. In the **Commodity Selection** section, select the required commodity record.  

2. Click the `Edit Current Commodity` icon.  

3. Update the required fields such as:

     * Commodity name  
     * Commodity code  
     * Commodity classifications  
     * Operational reference details  

4. Click the `Save Changes to Current Commodity` icon to apply the updates.  

5. The system updates the selected commodity record.  

---

### Step 4: Delete a commodity (optional)

1. In the **Commodity Selection** section, select the required commodity record.  

2. Click the `Delete Current Commodity Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected commodity record.  

    !!!note "Note"
        Commodities currently associated with operational transactions, pricing workflows, settlements, reporting configurations, or integrations may not be eligible for deletion.

---

## Commodities screen elements

The **Commodities** screen contains toolbar icons used to manage commodity records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![alt text](../images/icons/add_record_icon.png) | Add a Commodity Record | Creates a new commodity record within the application. |
| ![alt text](../images/icons/edit_record_icon.png) | Edit Current Commodity | Opens the selected commodity record for modification. |
| ![alt text](../images/icons/save_icon.png) | Save Changes to Current Commodity | Saves newly created or modified commodity records. |
| ![alt text](../images/icons/edit_current_icon.png) | Cancel Changes to Commodity Record | Discards unsaved changes associated with the current commodity record. |
| ![alt text](../images/icons/delete_icon.png) | Delete Current Commodity Record | Permanently removes the selected commodity record from the application. |

---

## Key points

* Commodities provide standardized classification for products, materials, and tradable items.  
* Commodity records are used across operational, pricing, settlement, and reporting workflows.  
* Commodity codes support external integrations and reference mapping.  
* Standardized commodity naming improves reporting consistency and operational visibility.  
* Proper commodity configuration improves transaction-processing accuracy across the application.  
* Review commodity records regularly to maintain operational and reporting consistency.  
* Avoid deleting commodities currently associated with active operational workflows or transactions.  

---

## Summary

The **Commodities** screen is used to create, manage, and maintain commodity classifications within **nGenue**.

By configuring commodity names, reference codes, and standardized operational classifications, organizations can improve transaction consistency, streamline reporting, support reliable integrations, maintain accurate operational processing, and ensure consistent commodity management across business workflows.

---