# Configure active states or provinces

Active states or provinces represent geographic jurisdictions where the organization is authorized to conduct operational, financial, billing, taxation, and regulatory activities within **nGenue**. These configurations are used throughout the application to control operational eligibility, address validation, tax calculations, utility commission rules, facility associations, and compliance workflows.

The **Active States/Provinces** screen in **nGenue** is used to create, manage, update, and maintain geographic jurisdiction records, associated county configurations, and facility mappings used across operational workflows.

Proper state and province configuration helps organizations maintain regulatory compliance, improve geographic consistency, support accurate tax processing, and ensure operational activities are restricted to approved jurisdictions.

---

## Business benefits

* Supports geographically controlled operational workflows.  
* Improves tax-calculation and regulatory-compliance accuracy.  
* Enables consistent address and facility validation.  
* Supports utility commission and county-level tax mapping.  
* Improves operational consistency across billing and service workflows.  
* Helps maintain accurate geographic reporting and facility management.  

---

## Prerequisites

Before configuring active states or provinces, ensure that:

* You have permission to add or modify records in the **Active States/Provinces** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* Geographic tax, county, and regulatory requirements are reviewed before configuration.  
* Facility-management and operational service regions are established before state or province setup.  

---

## Procedure to configure active states or provinces

### Step 1: Access the Active States/Provinces screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Active States/Provinces* in the search bar.  
3. Select `Active States/Provinces` from the results.  

     ![asp_nav](../../system_configuration/images/active_state_nav.png)

4. The **Active States/Provinces (System Configuration)** screen opens.  

5. Review the available sections and tabs on the screen:

     * **States and/or Provinces**: Used to configure active geographic jurisdictions available for operational workflows, taxation, billing, and compliance activities.  

     * **Counties**: Used to configure county-level tax information and county mappings associated with the selected state or province.  

     * **Facilities**: Displays facilities associated with the selected state or county and provides filtering capabilities for operational review.  

         ![asp_screen](../images/active_state_sc.png)

---

### Step 2: Add an active state or province

1. In the **States and/or Provinces** section, click the `Insert Record (+)` option to create a new active state or province record.  

2. Complete the following fields:

    | Field | Description |
    |------|-------------|
    | State ID | Displays the unique internal identifier associated with the active state or province record. |
    | ST | Enter the short abbreviation or state/province code associated with the geographic jurisdiction. |
    | State | Enter the full descriptive name associated with the state or province. |
    | Tax Account | Select the tax account associated with taxation and financial workflows for the selected jurisdiction. |
    | State Utility Commission | Enter the utility commission or regulatory authority associated with the state or province. |
    | PUC Dispute Resolution Instruction | Enter the dispute-resolution instructions associated with Public Utility Commission (PUC) regulatory requirements for the selected jurisdiction. |
    | FIPS Code | Enter the Federal Information Processing Standards (FIPS) code associated with the state or province for geographic and reporting workflows. |
    | GL Map | Select the General Ledger mapping associated with the jurisdiction for accounting and tax-processing workflows. |

3. Click the `Post Edit (✓)` option to save the configuration.  

4. The system creates and stores the new active state or province record.  

5. To discard unsaved changes, click the `Cancel Edit (✕)` option.  

---

### Step 3: Configure counties

1. Open the **Counties** tab associated with the selected active state or province.  

2. Click the `Insert Record (+)` option to create a new county record or click the `Edit Record (⏶)` option to modify an existing county configuration.  

3. Complete the following fields:

    | Field | Description |
    |------|-------------|
    | ST | Displays the abbreviation associated with the selected state or province. |
    | County Name | Enter the descriptive name associated with the county. |
    | County Tax # | Enter the county tax identifier associated with taxation and regulatory workflows. |
    | Default Co Rate % | Enter the default county tax rate percentage associated with the selected county. |
    | County ID | Displays the internal identifier associated with the county record. |
    | State ID | Displays the internal identifier associated with the parent state or province record. |

4. Click the `Post Edit (✓)` option to save the county configuration.  

5. To discard unsaved changes, click the `Cancel Edit (✕)` option.  

6. The system creates or updates the selected county record.  

### Delete counties (optional)

1. Select the required county record.  

2. Click the `Delete Record (-)` option to remove the selected county configuration.  

3. Confirm the deletion request.  

4. The system permanently removes the selected county record.  

     ![asp_counties](../images/active_state_sc.png)

---

### Step 4: View associated facilities

1. Open the **Facilities** tab associated with the selected state or province.  

2. Enable the `Filter for Single County` option and select the required county from the dropdown list.  

3. Select the `List Missing Counties Only` checkbox to display facilities without associated county mappings.  

4. Review the facilities and related operational details displayed for the selected county configuration.  

     ![asp_facilities](../images/active_state_screen.png)

---

### Step 5: Edit an active state or province (optional)

1. In the **States and/or Provinces** section, select the required active state or province record.  

2. Click the `Edit Record (⏶)` option.  

3. Update the required fields such as:

     * State or province information  
     * Tax-account mappings  
     * Utility commission information  
     * PUC dispute instructions  
     * GL mappings  
     * County configurations  

4. Click the `Post Edit (✓)` option to apply the updates.  

5. The system updates the selected active state or province record.  

---

### Step 6: Delete an active state or province (optional)

1. In the **States and/or Provinces** section, select the required state or province record.  

2. Click the `Delete Record (-)` option.  

3. Confirm the deletion request.  

4. The system permanently removes the selected state or province record.  

    !!!note "Note"
        Active states or provinces currently associated with operational facilities, billing workflows, taxation rules, or customer records may not be eligible for deletion.

---

## Key points

* Active states and provinces control valid geographic jurisdictions within operational workflows.  
* County configurations support county-level taxation and regulatory processing.  
* FIPS codes support geographic reporting and jurisdictional mapping workflows.  
* Utility commission and PUC settings help maintain regulatory compliance.  
* Facility filtering improves geographic operational visibility and management.  
* Review geographic configurations regularly to maintain tax and regulatory accuracy.  
* Avoid deleting jurisdictions currently associated with operational workflows or facilities.  

---

## Summary

The **Active States/Provinces** screen is used to create, manage, and maintain geographic jurisdiction configurations within **nGenue**.

By configuring active states, provinces, counties, tax mappings, regulatory details, and facility associations, organizations can improve operational consistency, maintain regulatory compliance, support accurate taxation workflows, and ensure geographically controlled operational processing throughout the application.

---