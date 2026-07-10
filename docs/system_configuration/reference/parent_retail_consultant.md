# Configure parent retail consultant

Parent retail consultants are used to manage hierarchical consultant relationships within **nGenue**. A parent retail consultant acts as the primary organizational or operational entity responsible for coordinating and managing associated retail consultants across billing, commission, reporting, and financial workflows.

The **Parent Retail Consultants** screen in **nGenue** is used to create, manage, update, and maintain parent consultant records associated with consultant-management, commission-processing, CRM integration, and General Ledger (GL) accounting workflows.

Proper parent consultant configuration helps organizations maintain structured consultant hierarchies, improve financial traceability, support accurate commission processing, and ensure consultant-related operational consistency throughout the application.

---

## Business benefits

* Supports structured consultant hierarchy management.  
* Improves consultant-related billing and commission workflows.  
* Supports accurate General Ledger posting and financial tracking.  
* Enables CRM and consultant-management integration workflows.  
* Improves operational traceability across consultant relationships.  
* Supports auditable consultant-related accounting and reporting activities.  

---

## Prerequisites

Before configuring a parent retail consultant, ensure that:

* You have permission to add or modify records in the **Parent Retail Consultants** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* General Ledger accounts and vendor-accounting structures are configured before consultant setup.  
* CRM integration identifiers and consultant-management workflows are reviewed before configuration.  
* Organizational commission and consultant-reporting requirements are established before creating consultant hierarchies.  

---

## Procedure to configure parent retail consultant

### Step 1: Access the Parent Retail Consultants screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Parent Retail Consultants* in the search bar.  
3. Select `Parent Retail Consultants` from the results.  

     ![parent_retail_consultant](../images/parent_retail_consultant_1.png)

4. The **Parent Retail Consultants** screen opens.  

5. Review the available sections on the screen:

     * **Parent Consultant List**: Displays configured parent retail consultant records available within the application. This section is used to search, review, and select consultant records for modification or review.  

     * **Parent Consultant**: Displays detailed consultant information and is used to create, update, or manage parent retail consultant records.  

6. Review the available tabs within the **Parent Consultant** section:

     * **General Info**: Used to configure consultant identity information, contact details, GL accounts, CRM integration details, and operational settings.  

     * **Retail Consultant**: Used to add, review, or manage retail consultants associated with the selected parent consultant.  

         ![parent_retail_consultant](../images/parent_retail_consultant_2.png)

---

### Step 2: Add a parent retail consultant

1. In the **Parent Consultant** section, click the `Add a Parent Retail Consultant Record` icon.  

     ![parent_retail_consultant](../images/parent_retail_consultant_2.png)

2. In the **General Info** tab, complete the following fields:

    | Field | Description |
    |------|-------------|
    | Parent Consultant ID | Displays the system-generated unique identifier associated with the parent retail consultant record. This identifier is used internally for consultant hierarchy mapping, commission processing, invoice associations, and GL accounting workflows. |
    | Active | Select this checkbox to activate the parent retail consultant record for operational usage. Active consultants become available for assignment in consultant-management, billing, and commission-processing workflows. |
    | Name | Enter the legal or operational name associated with the parent retail consultant organization or consultant entity. |
    | Email | Enter the primary email address associated with the consultant for operational communication, notifications, and CRM-related workflows. |
    | Phone | Enter the primary contact number associated with the consultant organization or operational representative. |
    | Website | Enter the official website URL associated with the consultant organization. |
    | Address | Enter the complete business or mailing address associated with the consultant organization. |
    | City | Enter the city associated with the consultant address. |
    | State | Enter the state or regional designation associated with the consultant address. |
    | Zip | Enter the postal or ZIP code associated with the consultant address. |
    | GL Expense Account | Select the General Ledger expense account used to post consultant-related expenses such as commissions, consulting fees, or operational charges. |
    | CRM ID | Enter the CRM-system identifier associated with the consultant organization to support CRM integration and operational tracking workflows. |
    | GL A/P Account | Select the General Ledger Accounts Payable account associated with consultant-payment and liability workflows. |
    | GL Vendor ID | Enter the vendor identifier associated with the consultant within the accounting or vendor-management system. |
    | GL A/R Account | Select the General Ledger Accounts Receivable account associated with consultant-related receivable or revenue-sharing activities. |

3. Click the `Save Changes to Current Parent Retail Consultant` icon to store the configuration.  

     ![parent_retail_consultant](../images/parent_retail_consultant_4.png)

4. The system creates and stores the new parent retail consultant record.  

---

### Step 3: Configure retail consultants under a parent consultant

1. Open the **Retail Consultant** tab associated with the selected parent retail consultant.  

2. Click the `Add New Retail Consultant` icon.  

3. The system redirects to the **Retail Consultant** screen for consultant setup and management.  

4. Configure the retail consultant information based on operational and organizational requirements.  

     ![parent_retail_consultant](../images/parent_retail_consultant_5.png)

---

### Step 4: Edit a parent retail consultant (optional)

1. In the **Parent Consultant List** section, select the required parent retail consultant record.  

2. Click the `Edit Current Parent Retail Consultant` icon.  

3. Update the required fields such as:

     * Contact information  
     * Consultant hierarchy details  
     * GL-account mappings  
     * CRM integration information  
     * Operational consultant settings  

4. Click the `Save Changes to Current Parent Retail Consultant` icon to apply the updates.  

5. The system updates the selected consultant record.  

---

### Step 5: Delete a parent retail consultant (optional)

1. In the **Parent Consultant List** section, select the required consultant record.  

2. Click the `Delete Current Parent Retail Consultant Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected consultant record.  

    !!!note "Note"
        Parent retail consultants currently associated with active retail consultants, commission workflows, billing processes, or accounting activities may not be eligible for deletion.

---

## Parent retail consultant screen elements

The **Parent Retail Consultants** screen includes toolbar icons used to manage consultant records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![alt text](../images/icons/add_record_icon.png) | Add a Parent Retail Consultant Record | Creates a new parent retail consultant record within the application. |
| ![alt text](../images/icons/edit_record_icon.png) | Edit Current Parent Retail Consultant | Opens the selected parent retail consultant record for modification. |
| ![alt text](../images/icons/save_icon.png) | Save Changes to Current Parent Retail Consultant | Saves newly created or modified parent retail consultant records. |
| ![alt text](../images/icons/edit_current_icon.png) | Cancel Changes to Parent Retail Consultant Record | Discards unsaved changes associated with the current consultant record. |
| ![alt text](../images/icons/delete_icon.png) | Delete Current Parent Retail Consultant Record | Permanently removes the selected parent retail consultant record from the application. |

---

## Key points

* Parent retail consultants help maintain structured consultant hierarchies within the application.  
* Consultant records support billing, commissions, CRM integration, and General Ledger workflows.  
* GL-account mappings ensure consultant-related transactions are posted accurately within accounting processes.  
* CRM identifiers support integration and operational consultant tracking.  
* Parent consultants can manage multiple associated retail consultants.  
* Review consultant configurations regularly to maintain operational and financial accuracy.  
* Consultant records associated with active operational workflows may not be eligible for deletion.  

---

## Summary

The **Parent Retail Consultants** screen is used to create, manage, and maintain consultant hierarchy records within **nGenue**.

By configuring parent retail consultants with operational, accounting, CRM, and consultant-management information, organizations can improve consultant tracking, maintain structured commission-processing workflows, support accurate GL posting, and ensure operational consistency across consultant-related business activities.

---