# Manage bulk quotes for prospects

Bulk quote management helps users create, review, and process quotes for multiple prospects without handling each prospect separately. This is useful when several prospects belong to the same sales segment, customer category, campaign, broker group, region, or pricing scenario and need to be quoted together with consistent pricing assumptions.

In nGenue, bulk quote processing is supported through the **Buyers Group** feature in the **Prospect Quote Engine** screen. A buyers group allows users to organize related prospects under a common group name, associate prospects with that group, and then filter prospects during quote generation or review. This reduces manual selection effort and helps ensure that the correct set of prospects is loaded for quote processing.

By using buyers groups, users can manage quote activities more efficiently, especially when working with large prospect lists. The feature helps maintain consistency across grouped prospects, improves visibility during quote preparation, and supports faster processing for bulk quote workflows.

---

## Business benefits

* Helps users organize multiple prospects under one buyers group.
* Supports bulk quote creation and review for grouped prospects.
* Improves consistency when managing quotes for related prospects.
* Reduces manual effort when filtering and loading prospects.
* Helps users quickly identify prospects associated with a specific buyers group.
* Supports cleaner prospect segmentation for sales and quote workflows.

---

## Prerequisites

Before managing bulk quotes for prospects, ensure that:

* You have permission to add or modify records in the **Prospect Quote Engine** screen.
* The required prospects are available in the system.
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.

---

## Procedure to manage bulk quotes for prospects

### Step 1: Access the Prospect Quote Engine screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter `Prospect Quote Engine` in the search bar.
4. Select `Prospect Quote Engine` from the search results.
5. The **Prospect Quote Engine** screen opens.

---

### Step 2: Create a buyers group

1. Go to the **Buyers Group** field.
2. Click the `+` icon next to the **Buyers Group** field to open the **Buyers Group** screen.
     
     ![buyers_group](../images/buyers_group.png)

3. Review the available screen panels:

     * **Left Panel**: Displays the list of existing buyers groups.
     * **Right Panel**: Displays the details of the selected buyers group.

4. Click `Add New` to create a buyers group.

     ![buyers_group_add_new](../images/buyers_group_1.png)

5. Enter the **Buyers Group Name**.

6. Review the system-generated metadata fields:

     * **Date Created**: Displays the date and time when the buyers group was created.
     * **Created By**: Displays the username of the user who created the buyers group.
     * **Last Updated**: Displays the date and time when the buyers group was last updated.
     * **Updated By**: Displays the username of the user who last modified the buyers group.

7. Click `Save` to store the buyers group.

     ![buyers_group_save](../images/buyers_group_2.png)

---

### Step 3: Associate prospects with a buyers group

1. Open the **Prospect** tab in the **Prospect Quote Engine** screen.
2. Add or edit the required prospect.
3. Locate the **Buyers Group** field.
4. Select the required **Buyers Group** from the dropdown list.

    ![associate_prospect](../images/buyers_group_3.png)

5. Save the prospect details.
6. The prospect is associated with the selected buyers group and becomes available for group-based filtering and quote operations.

---

### Step 4: Filter prospects by buyers group

1. In the **Prospect Quote Engine** screen, enable the **Buyers Filter** checkbox.
2. Select the required **Buyers Group** from the dropdown list.
3. Click `Load`.

     ![filter_prospect](../images/buyers_group_4.png)

4. The system displays only the prospects associated with the selected buyers group.

    !!! note "Note"
         Filtering by buyers group helps streamline bulk quote creation for grouped prospects, supports consistent pricing, and simplifies quote processing.

---

## Key points

* A buyers group is used to group related prospects for bulk quote processing.
* Buyers groups are created from the **Buyers Group** field in the **Prospect Quote Engine** screen.
* Prospects must be associated with a buyers group before they can be filtered by that group.
* The **Buyers Filter** checkbox is used to filter prospects by buyers group.
* The `Load` action displays only the prospects linked to the selected buyers group.
* Metadata fields such as **Date Created**, **Created By**, **Last Updated**, and **Updated By** are system-generated.

---

## Summary

The buyers group feature helps users manage bulk quotes for prospects by grouping related prospects under a single buyers group.

By creating a buyers group, associating prospects with it, and using the buyers group filter, users can quickly load the required prospects and process quotes more efficiently. This improves quote-management consistency, reduces manual filtering effort, and supports streamlined bulk quote workflows.

---