# Configure service job type

Service job types are used to define and categorize service-related operational activities within **nGenue**. These job types help standardize how field service tasks, customer service requests, operational activities, and LDC-specific service processes are classified and processed throughout the application.

The **Service Job Type** screen in **nGenue** is used to create, manage, update, and maintain service job type definitions associated with operational workflows, EDI processing, regulatory reporting, and service-management activities.

Service job type configuration helps ensure that service workflows follow the correct operational rules, reporting structures, LDC-specific processing requirements, and EDI integration settings.

---

## Business benefits

* Standardizes service-related workflow classifications.  
* Supports LDC-specific operational and service-processing rules.  
* Improves consistency across service-management workflows.  
* Supports EDI processing and regulatory reporting requirements.  
* Helps maintain structured service-job tracking and reporting.  
* Supports operational traceability across service activities.  

---

## Prerequisites

Before configuring a service job type, ensure that:

* You have permission to add or modify records in the **Service Job Type** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed. 
* [LDC](../../ldcs/ldcs_configure.md) configurations are completed and active.  
* [LDC rate/rider](../../ldcs/ldcs_rider/configure_ldcs_riders.md) configurations are completed and active.  
* Service-management and operational workflows are reviewed before configuring service job types.  

---

## Procedure to configure service job type

### Step 1: Access the Service Job Type screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Service Job Type* in the search bar.  
3. Select `Service Job Type` from the results.  

     ![service_job_type](../../system_configuration/images/service_job_type_nav.png)

4. The **Service Job Type (System Configuration)** screen opens.  

5. Review the available sections on the screen:

     * **Job Selection**: Displays configured service job types available within the application. This section is used to search, filter, review, and select service job type records for modification or review.  

     * **Job Configuration**: Displays detailed configuration information associated with the selected service job type and is used to create, update, or manage service job type records.  

         ![service_job_type](../../system_configuration/images/service_job_type_screen.png)

---

### Step 2: Add a service job type

1. In the **Job Configuration** section, click the `Add a Service Job Type Record` icon.  

2. In the **Definition** tab, complete the following fields:

     * **Lblname**: Enter the display name associated with the service job type. This value is used throughout service-management workflows, operational processing, and reporting activities.  

     * **Job Type Is Specific to LDC**: Select the LDC associated with the service job type to restrict operational usage to the selected LDC workflows.  

     * **Job Type Is Specific to LDC Rate/Rider**: Select the LDC rate/rider associated with the service job type to limit usage to the selected rate/rider configuration.  

     * **Job Type Custom Report**: Select the custom operational or reporting template associated with the service job type.  

     * **EDI Parameters/Switches**: Configure the EDI processing settings and switches associated with the service job type. These settings determine how the service job behaves during EDI processing and regulatory reporting workflows.  

3. Click the `Save Changes to Current Service Job Type` icon to store the configuration.  

     ![service_job_type](../../system_configuration/images/service_job_type_def.png)

4. The system creates and stores the new service job type record.  

---

### Step 3: Review job history information

1. Open the **Job History** tab for the selected service job type.  

2. Review the available information associated with the service job type:

     * **Description**: Displays the description associated with the historical service activity or operational process.  
     * **Owner**: Displays the user or operational owner associated with the service job activity.  
     * **Started**: Displays the date and time when the associated service process or workflow was initiated.  

         ![service_job_type](../../system_configuration/images/service_job_type_history.png)

The **Job History** tab helps operational users review historical activity associated with the selected service job type.

---

### Step 4: Edit a service job type (optional)

1. In the **Job Selection** section, select the required service job type record.  

2. Click the `Edit Current Service Job Type` icon.  

3. Update the required fields such as:

     * Service job display name  
     * LDC-specific settings  
     * LDC rate/rider associations  
     * Reporting configurations  
     * EDI parameters and switches  

4. Click the `Save Changes to Current Service Job Type` icon to apply the updates.  

5. The system updates the selected service job type record.  

---

### Step 5: Delete a service job type (optional)

1. In the **Job Selection** section, select the required service job type record.  
2. Click the `Delete Current Service Job Type Record` icon.  
3. Confirm the deletion request.  
4. The system permanently removes the selected service job type record.  

    !!!note "Note"
        Service job types currently referenced within active service workflows or operational records may not be eligible for deletion.

---

## Service job type screen elements

The **Service Job Type** screen includes toolbar icons used to manage service job type records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![Add Record](../../getting_started/images/icons/add_record_icon.png) | Add a Service Job Type Record | Creates a new service job type record within the application. |
| ![Edit Record](../../getting_started/images/icons/edit_record_icon.png) | Edit Current Service Job Type | Opens the selected service job type record for modification. |
| ![Save](../../getting_started/images/icons/save_icon.png) | Save Changes to Current Service Job Type | Saves newly created or modified service job type records. |
| ![Cancel](../../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to Current Service Job Type Record | Discards unsaved changes associated with the current service job type record. |
| ![Delete](../../getting_started/images/icons/delete_icon.png) | Delete Current Service Job Type Record | Permanently removes the selected service job type record from the application. |

These toolbar actions are available directly within the **Service Job Type** screen.

---

## Key points

* Service job types define how service-related operational activities are categorized and processed.  
* LDC-specific and rate/rider-specific settings help control workflow applicability.  
* EDI parameters and switches determine service-job behavior during EDI and regulatory workflows.  
* Custom reporting configurations can be associated with service job types.  
* Review service job type configurations regularly to maintain operational accuracy.  
* Avoid deleting service job types currently associated with active workflows or operational records.  

---

## Summary

The **Service Job Type** screen is used to create, manage, and maintain service job type definitions within **nGenue**.

By configuring service job types with operational rules, LDC associations, reporting settings, and EDI configurations, organizations can standardize service workflows, improve operational consistency, and support compliant service-processing activities throughout the application.

---