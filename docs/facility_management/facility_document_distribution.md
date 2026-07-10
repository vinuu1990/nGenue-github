# Configure facility document distribution

In natural gas operations, documents such as invoices, confirmations, nominations, contracts, and operational reports must be delivered accurately and consistently to the appropriate stakeholders. These documents support billing operations, compliance requirements, forecasting activities, operational coordination, and customer communication workflows. 

When document distribution is handled manually or inconsistently, organizations may experience missed communications, audit gaps, delayed reporting, and operational inefficiencies. 

The **Facility Document Distribution** screen in nGenue provides a centralized mechanism to configure which reports and documents are distributed to specific facilities and how frequently they are delivered. By defining distribution rules at the facility level, organizations can automate report delivery, improve operational consistency, reduce manual effort, and maintain reliable document-distribution workflows. 

---

## Business benefits

* Automates facility-level document distribution workflows.  
* Improves consistency in operational and billing communications.  
* Reduces manual document-management effort.  
* Supports audit and compliance-related reporting requirements.  
* Ensures reports are delivered to the appropriate facilities.  
* Supports scheduled report delivery aligned with operational cycles.  
* Improves visibility and control over distribution configurations.  

---

## Prerequisites

Before configuring facility document distribution, ensure that:

* You have permission to add or modify records in the **Facility Document Distribution** screen.  
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* The required [LDC](../ldcs/ldcs_overview.md) is configured and active.  
* Required [Pool](../ldcs/pool_management/configure_pool_management.md) configurations are completed.  
* Required [Rate Rider](../ldcs/ldcs_rider/configure_ldcs_riders.md) configurations are completed.  
* Required [Legal Entity](../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) configurations are completed.  
* Required [Facility](add_facility.md) records exist and are active.  
* Reports intended for distribution are enabled for document delivery.  
* Faxing or report-delivery mechanisms are configured, if applicable.  

---

## Procedure to configure facility document distribution

### Step 1: Access the Facility Document Distribution screen

1. Log in to the **nGenue** application.  

2. Click the `Search` icon and enter *Facility Document* in the search bar.  

3. Select `Facility Document Distribution` from the results.  

      ![facility_document_distribution_1](./images/facility_document_distribution_1.png)

4. The **Facility Document Distribution** screen opens. 

---

### Step 2: Define facility filter criteria

1. Use the left panel of the screen to identify the facilities for which document-distribution rules must be configured.

2. Complete one or more of the following filters.

     | Field | Description |
     |------|-------------|
     | Filter by LDC | Selects the Local Distribution Company used to limit facilities and report configurations to a specific operational context. |
     | Filter by Pool | Narrows facility results using the selected operational pool configuration. |
     | Filter by Rider | Filters facilities associated with the selected rate rider configuration. |
     | Filter by Group | Filters facilities associated with a specific legal entity or operational group. |

3. Click `Load End Users (Active Only)` to loads active end users and associated facilities based on the selected filter criteria.

     ![facility_document_distribution_2](./images/facility_document_distribution_2.png)

---

### Step 3: Select the facility

1. In the **Facility (Active Only)** section, review the list of active facilities returned based on the selected filter criteria.  

2. Select the required facility record.  

3. The system loads the existing document-distribution configuration associated with the selected facility.  

4. Review the facility status information displayed on the screen.  

     ![facility_document_distribution_3](./images/facility_document_distribution_3.png)

---

### Step 4: Configure report distribution

1. In the **Reports with distribution capability** section, configure which reports are automatically distributed to the selected facility. The examples include:

     * Copy of Invoice  
     * Pricing Confirmation  
     * Load Profile – Month to Date  
     * Physical Deal Confirmation  
     * Retail Sales Contract  
     * Retail Gas Quote  
     * Collection  

2. Click `Add Report`to add the selected report from the available-report list to the facility distribution configuration or click `Remove Report` to remove the selected report from the facility distribution configuration.

---

### Step 5: Configure distribution frequency

1. Navigate to the **Faxing Frequency** section.

2. Select the required distribution frequency based on the reporting requirement.

     | Option | Description |
     |------|-------------|
     | None | Disables automated report distribution. |
     | Daily | Distributes reports every day. |
     | Weekly | Distributes reports once per week. |
     | Monthly | Distributes reports once per month, commonly aligned with billing cycles. |

3. Click `Save Frequency` to apply the configuration or click `Cancel Change` to discard uncommitted changes.

      ![facility\_document\_distribution\_4](./images/facility_document_distribution_4.png)

---

## Facility document distribution screen elements

| Screen Element | Description |
|------|-------------|
| Load End Users (Active Only) | Loads active end users and associated facilities based on the selected filter criteria. |
| Add Report | Adds the selected report to the facility-level distribution configuration. |
| Remove Report | Removes the selected report from the facility-level distribution configuration. |
| Save Frequency | Saves the selected report-distribution frequency configuration. |
| Cancel Change | Discards unsaved distribution-frequency changes. |

These controls are available directly within the **Facility Document Distribution** screen. 

---

## Key points

* Document distribution is configured at the facility level.  
* Only reports enabled for distribution appear in the available-report list.  
* Distribution frequency controls how often reports are automatically delivered.  
* Monthly distribution is commonly aligned with billing cycles.  
* Proper distribution configuration reduces manual processing effort and audit risk.  
* Facility-level report distribution improves operational communication consistency.  
* Review distribution configurations regularly to ensure accurate report delivery.  

---

## Summary

The **Facility Document Distribution** screen in nGenue provides a centralized and structured approach for managing facility-level report and document delivery workflows.

By allowing users to configure report eligibility, assign reports to facilities, and define automated delivery frequencies, the feature helps organizations improve operational consistency, support compliance requirements, reduce manual distribution effort, and maintain reliable communication workflows across billing and operational processes. 

---