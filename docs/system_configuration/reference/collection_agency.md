# Configure collection agency

Collection agencies are used to manage third-party organizations responsible for handling overdue receivables, delinquent customer balances, and external collection activities. These agencies become part of downstream credit-management and receivable workflows when customer accounts require formal external collection processing.

The **Collection Agency** screen in **nGenue** is used to create, manage, update, and maintain collection agency records used in customer credit and receivable-management workflows. Configured agencies become available for assignment during overdue account handling, collection processing, and billing-related operational activities.

Maintaining accurate collection agency records helps organizations improve receivable management, support external collection coordination, and maintain operational traceability across collection workflows.

---

## Business benefits

* Supports external collection and delinquent-account management workflows.  
* Centralizes collection agency information within the application.  
* Improves tracking of overdue receivable escalation processes.  
* Simplifies assignment of collection agencies during credit-management workflows.  
* Maintains operational consistency across billing and receivable-management activities.  

---

## Prerequisites

Before configuring a collection agency, ensure that:

* You have permission to add or modify records in the **Collection Agency** screen.
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.    
* Organizational receivable-management and collection workflows are reviewed before configuring collection agencies.  

---

## Procedure to configure collection agency

### Step 1: Access the Collection Agency screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Collection Agency* in the search bar.  
3. Select `Collection Agency` from the results.  

     ![collection_agency](../../system_configuration/images/collection_agency_nav.png)

4. The **Collection Agency** screen opens.  

5. Review the available sections on the screen:

     * **Agency Selection**: Displays all configured collection agency records available within the system. This section is used to search, review, and select collection agencies for modification or review.  

     * **Agency Configuration**: Displays detailed configuration information associated with the selected collection agency and is used to create, update, or manage agency records.  

         ![collection_agency](../../system_configuration/images/collection_agency_screen.png)

---

### Step 2: Add a collection agency

1. In the **Agency Configuration** section, click the `Add a Collection Agency Record` icon.  

2. Complete the following fields:

    | Field | Description |
    |------|-------------|
    | Agency Name | Enter the official name of the collection agency responsible for handling overdue receivables and delinquent customer accounts. |
    | Primary Contact | Enter the name of the primary agency representative responsible for operational communication and collection coordination activities. |
    | Address | Enter the complete business address associated with the collection agency. |
    | Voice | Enter the primary contact telephone number associated with the collection agency. |
    | Fax | Enter the fax number associated with the collection agency, if applicable. |
    | E-Mail | Enter the email address associated with the collection agency for communication and notification purposes. |
    | Comment | Enter additional operational notes, agency-related comments, or collection-management details associated with the record. |

3. Click the `Save Changes to Current Collection Agent` icon to store the configuration.  

     ![collection_agency](../../system_configuration/images/agency_config.png)

4. The system creates and stores the new collection agency record.  

---

### Step 3: Edit a collection agency (optional)

1. In the **Agency Selection** section, select the required collection agency record.  

2. Click the `Edit Current Collection Agent` icon.  

3. Update the required fields such as:

     * Agency contact information  
     * Address details  
     * Communication information  
     * Operational comments  

4. Click the `Save Changes to Current Collection Agent` icon to apply the updates.  

5. The system updates the selected collection agency record.  

---

### Step 4: Delete a collection agency (optional)

1. In the **Agency Selection** section, select the required collection agency record.  

2. Click the `Delete Current Collection Agent Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected collection agency record.  

!!!note "Note"
    Collection agencies currently associated with active receivable-management or customer collection workflows should not be deleted until all dependent operational activities are completed.

---

## Collection agency screen elements

The **Collection Agency** screen includes toolbar icons used to manage collection agency records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![Add Record](../../getting_started/images/icons/add_record_icon.png) | Add a Collection Agency Record | Creates a new collection agency record within the application. |
| ![Edit Record](../../getting_started/images/icons/edit_record_icon.png) | Edit Current Collection Agent | Opens the selected collection agency record for modification. |
| ![Save](../../getting_started/images/icons/save_icon.png) | Save Changes to Current Collection Agent | Saves newly created or modified collection agency records. |
| ![Cancel](../../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to Current Collection Agent Record | Discards unsaved changes associated with the current collection agency record. |
| ![Delete](../../getting_started/images/icons/delete_icon.png) | Delete Current Collection Agent Record | Permanently removes the selected collection agency record from the system. |

These toolbar actions are available directly within the **Collection Agency** screen.

---

## Key points

* Collection agencies support external receivable and delinquent-account management workflows.  
* Accurate agency contact information helps improve operational communication and coordination.  
* Collection agency records become available during customer credit and collection workflows.  
* Review collection agency information regularly to maintain operational accuracy.  
* Avoid deleting agencies currently associated with active receivable-management processes.  
* Security and access-control configurations are required before accessing this functionality.  

---

## Summary

The **Collection Agency** screen is used to create, manage, and maintain third-party collection agency records within **nGenue**.

By configuring collection agencies, organizations can support external receivable-management workflows, improve collection coordination activities, and maintain structured handling of overdue customer balances and delinquent accounts throughout operational billing and credit-management processes.

---