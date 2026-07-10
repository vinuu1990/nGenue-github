# Configure zip code tax relationships

Zip code tax relationships in **nGenue** define the association between geographic locations and applicable tax rates used during billing, invoicing, settlement, and financial-processing workflows.

These relationships map ZIP codes, cities, and states to corresponding tax percentages, enabling the system to automatically apply accurate state, county, local, and additional tax calculations based on geographic location.

Proper zip-code tax relationship configuration helps organizations maintain tax accuracy, improve billing consistency, support regulatory compliance, and streamline automated tax-processing workflows across the application.

---

## Business benefits

* Supports automated location-based tax calculations.  
* Improves billing and invoice tax accuracy.  
* Helps maintain compliance with regional taxation requirements.  
* Reduces manual tax-calculation and processing errors.  
* Supports accurate financial reporting and settlement workflows.  
* Centralizes geographic tax-management processes within the application.  

---

## Prerequisites

Before configuring zip code tax relationships, ensure that:

* You have permission to add or modify records in the **Zip Code Tax Relationships** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* State, county, and local tax requirements are reviewed before configuration.  
* Geographic ZIP-code and jurisdictional tax information is available before setup.  

---

## Procedure to configure zip code tax relationships

### Step 1: Access the Zip Code Tax Relationships screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Zip Code Tax Relationships* in the search bar.  
3. Select `Zip Code Tax Relationships` from the results.  

     ![zip_code_tax](../images/zip_code_tax_1.png)

4. The **Zip Code Tax Relationships** screen opens.  

5. Review the available sections on the screen:

     * **Tax Query**: Allows users to search and filter tax records using ZIP code, city, state, and ordering criteria.  

     * **Tax Records**: Displays configured tax relationship records and allows users to create, update, or manage tax configurations.  

        ![zip_code_tax](../images/zip_code_tax_2.png)

---

### Step 2: Execute a tax query

1. In the **Tax Query** section, select one or more of the following search filters:

     * ZIP code  
     * City  
     * State  
     * Order  

2. Click `Load Tax Data` to retrieve tax records matching the selected criteria.  

     ![zip_code_tax](../images/zip_code_tax_3.png)

3. Review the tax records displayed in the **Tax Records** section.  

---

### Step 3: Create a tax relationship record

1. In the **Tax Records** section, click the `Add a Tax Zip Record` icon.  

     ![zip_code_tax](../images/zip_code_tax_4.png)

2. Complete the following fields:

    | Field | Description |
    |------|-------------|
    | Zip | Enter the ZIP code associated with the tax relationship configuration. |
    | City | Enter the city associated with the selected ZIP code. |
    | State | Enter the state abbreviation associated with the ZIP code and tax jurisdiction. |
    | ST Rate | Enter the applicable state-level tax percentage associated with the location. |
    | CO Rate | Enter the applicable county-level tax percentage associated with the location, if applicable. |
    | Local Rate | Enter the city-level or local tax percentage associated with the location, if applicable. |
    | Start Date / End Date | Define the effective start and expiration dates associated with the configured tax rates. |
    | Other Rate | Enter any additional tax percentage associated with special jurisdictional or regulatory tax requirements. |
    | ID | Displays the system-generated unique identifier associated with the tax relationship record. |

3. Click the `Save Changes to Tax Zip` icon to store the configuration.  

     ![zip_code_tax](../images/zip_code_tax_5.png)

4. The system creates and stores the new tax relationship record.  

---

### Step 4: Edit a tax relationship record (optional)

1. In the **Tax Records** section, select the required tax relationship record.  

2. Click the `Edit Current Tax Zip` icon.  

3. Update the required fields such as:

     * ZIP code  
     * City and state information  
     * State, county, local, or additional tax rates  
     * Effective date ranges  

4. Click the `Save Changes to Tax Zip` icon to apply the updates.  

5. The system updates the selected tax relationship record.  

---

### Step 5: Delete a tax relationship record (optional)

1. In the **Tax Records** section, select the required tax relationship record.  

2. Click the `Delete Current Tax Zip Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected tax relationship record.  

    !!!note "Note"
        Tax relationship records currently associated with invoices, settlements, taxation workflows, or historical financial transactions may not be eligible for deletion.

---

## Zip code tax relationships screen elements

The **Zip Code Tax Relationships** screen contains toolbar icons used to manage tax relationship records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![alt text](../images/icons/add_record_icon.png) | Add a Tax Zip Record | Creates a new ZIP-code tax relationship record within the application. |
| ![alt text](../images/icons/edit_record_icon.png) | Edit Current Tax Zip | Opens the selected tax relationship record for modification. |
| ![alt text](../images/icons/save_icon.png) | Save Changes to Current Tax Zip | Saves newly created or modified tax relationship records. |
| ![alt text](../images/icons/edit_current_icon.png) | Cancel Changes to Tax Zip Record | Discards unsaved changes associated with the current tax relationship record. |
| ![alt text](../images/icons/delete_icon.png) | Delete Current Tax Zip Record | Permanently removes the selected tax relationship record from the application. |

These toolbar actions are available directly within the **Zip Code Tax Relationships** screen.

---

## Key points

* Zip code tax relationships automate location-based tax calculations throughout billing workflows.  
* State, county, local, and additional tax percentages can be configured independently.  
* Effective date ranges support changing tax rates over time.  
* Geographic tax mappings improve invoice accuracy and regulatory compliance.  
* Centralized tax configurations reduce manual processing and billing errors.  
* Review tax relationship records regularly to maintain jurisdictional accuracy.  
* Avoid deleting tax records currently associated with historical financial transactions or operational workflows.  

---

## Summary

The **Zip Code Tax Relationships** screen is used to create, manage, and maintain location-based taxation configurations within **nGenue**.

By configuring ZIP-code tax mappings, jurisdictional tax rates, geographic relationships, and effective date ranges, organizations can improve billing accuracy, support automated taxation workflows, maintain regulatory compliance, and ensure reliable financial-processing operations across the application.

---