# Configure sales campaign

Sales campaigns are used to define and manage promotional or marketing initiatives within **nGenue**. These campaigns help organizations configure targeted promotional activities by associating campaign timelines, pricing products, campaign types, and eligible LDCs (Local Distribution Companies) within a centralized operational workflow.

The **Sales Campaign** screen in **nGenue** is used to create, manage, update, and maintain campaign records associated with marketing, customer acquisition, promotional pricing, and regional sales activities.

Proper sales-campaign configuration helps organizations streamline promotional management, improve campaign targeting accuracy, and ensure campaigns are correctly associated with applicable products and operational regions.

---

## Business benefits

* Supports structured marketing and promotional campaign management.  
* Improves campaign targeting across products and operational regions.  
* Helps manage campaign timelines and activation periods efficiently.  
* Supports LDC-specific promotional workflows and regional applicability.  
* Improves visibility into campaign-related pricing and operational activities.  
* Helps maintain consistency across marketing and sales operations.  

---

## Prerequisites

Before configuring a sales campaign, ensure that:

* You have permission to add or modify records in the **Sales Campaign** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* Required pricing products and LDC configurations are completed before campaign setup.  
* Organizational campaign-management and promotional requirements are reviewed before configuration.  

---

## Procedure to configure sales campaign

### Step 1: Access the Sales Campaign screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Sales Campaign* in the search bar.  
3. Select `Sales Campaign` from the results.  

     ![sales_campaign](../images/sales_campaign_1.png)

4. The **Sales Campaign** screen opens.  

5. Review the available sections on the screen:

     * **Sales Campaign Selection**: Displays configured sales-campaign records available within the application. This section is used to search, review, and select campaigns for modification or review.  

     * **Sales Campaign Configuration**: Displays detailed configuration information associated with the selected sales campaign and is used to create, update, or manage campaign records.  

         ![sales_campaign](../images/sales_campaign_2.png)

---

### Step 2: Add a sales campaign

1. In the **Sales Campaign Configuration** section, click the `Add a Sales Campaign Record` icon.  

     ![sales_campaign](../images/sales_campaign_3.png)

2. Complete the following fields:

    | Field | Description |
    |------|-------------|
    | Campaign Code | Displays the system-generated identifier associated with the sales campaign record. |
    | Approx Start Date/Approx End Date | Enter the approximate start and end dates associated with the campaign timeline. These dates help define the expected campaign duration and promotional activity period. |
    | Campaign Name | Enter the descriptive name associated with the sales campaign. |
    | Campaign Type | Select the campaign category or promotional type from the available dropdown options. |
    | Is Active | Select this checkbox to activate the campaign and make it available for operational or promotional workflows. |
    | Link Campaign to Specific Price Product | Select the pricing product associated with the campaign. This linkage ensures the campaign applies to the appropriate product configuration. |
    | Campaign Description | Enter a detailed description explaining the campaign purpose, promotional details, or operational objectives associated with the campaign. |

3. Click the `Save Changes to Current Campaign` icon to store the configuration.  

     ![sales_campaign](../images/sales_campaign_5.png)

4. The system creates and stores the new sales-campaign record.  

---

### Step 3: Add or remove LDCs from the campaign

1. Open the **LDC's** tab associated with the selected sales campaign.  

2. Click the `Add or Remove the LDCs from the Campaign` option.  

     ![sales_campaign](../images/sales_campaign_4.png)

3. Manage the LDC assignments using the available selection controls:

     * Click the forward arrow (`>`) to add selected LDCs to the campaign.  

     * Click the backward arrow (`<`) to remove assigned LDCs from the campaign when required.  

         ![sales_campaign](../images/sales_campaign_6.png)

4. The system updates the LDC assignments associated with the selected sales campaign.  

---

### Step 4: Edit a sales campaign (optional)

1. In the **Sales Campaign Selection** section, select the required sales-campaign record.  

2. Click the `Edit Current Sales Campaign` icon.  

3. Update the required fields such as:

     * Campaign timelines  
     * Campaign type  
     * Pricing-product associations  
     * Campaign descriptions  
     * LDC assignments  
     * Campaign activation status  

4. Click the `Save Changes to Current Campaign` icon to apply the updates.  

5. The system updates the selected sales-campaign record.  

---

### Step 5: Delete a sales campaign (optional)

1. In the **Sales Campaign Selection** section, select the required sales-campaign record.  

2. Click the `Delete Current Sales Campaign Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected sales-campaign record.  

!!!note "Note"
    Sales campaigns currently associated with active pricing products, customer enrollments, or operational workflows may not be eligible for deletion.

---

## Sales campaign screen elements

The **Sales Campaign** screen includes toolbar icons used to manage sales-campaign records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![alt text](../images/icons/add_record_icon.png) | Add a Sales Campaign Record | Creates a new sales-campaign record within the application. |
| ![alt text](../images/icons/edit_record_icon.png) | Edit Current Sales Campaign | Opens the selected sales-campaign record for modification. |
| ![alt text](../images/icons/save_icon.png) | Save Changes to Current Sales Campaign | Saves newly created or modified sales-campaign records. |
| ![alt text](../images/icons/edit_current_icon.png) | Cancel Changes to Sales Campaign Record | Discards unsaved changes associated with the current sales-campaign record. |
| ![alt text](../images/icons/delete_icon.png) | Delete Current Sales Campaign Record | Permanently removes the selected sales-campaign record from the application. |

These toolbar actions are available directly within the **Sales Campaign** screen.

---

## Key points

* Sales campaigns help manage promotional and marketing activities across operational regions.  
* Campaigns can be linked to specific pricing products and operational workflows.  
* LDC assignments determine the regions or utilities where campaigns are applicable.  
* Campaign timelines help control promotional activation periods and campaign duration.  
* Review sales-campaign configurations regularly to maintain operational and promotional accuracy.  
* Avoid deleting campaigns currently associated with active operational or customer workflows.  

---

## Summary

The **Sales Campaign** screen is used to create, manage, and maintain promotional campaign records within **nGenue**.

By configuring campaign timelines, pricing-product associations, campaign types, and LDC applicability, organizations can improve promotional management, streamline marketing workflows, support regional targeting, and maintain accurate operational campaign execution throughout the application.

---