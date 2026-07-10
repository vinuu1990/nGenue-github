# Configure supply aggregation level

Supply aggregation helps organizations consolidate gas supply volumes from multiple pipelines into a centralized aggregation point used for scheduling, balancing, forecasting, WACOG calculations, storage balancing, and operational reporting. Instead of managing each pipeline supply independently during downstream processing, the system groups related supply flows under a single logical aggregation structure.

A supply aggregation level defines how primary and secondary pipeline supplies are combined into a common aggregation point. This configuration is used throughout supply-management workflows to simplify supply planning, improve balancing visibility, support cost allocation, and streamline operational analysis across multiple pipelines.

In **nGenue**, the **Supply Aggregation Level** screen allows users to create aggregation point records, associate primary and secondary pipelines, manage aggregation relationships, and maintain supply aggregation configurations used in downstream supply-management processes.

---

## Business benefits

* Helps consolidate supply volumes from multiple pipelines into a centralized aggregation point.
* Supports supply planning, balancing, forecasting, and scheduling workflows.
* Improves visibility into aggregated supply volumes across pipelines.
* Supports WACOG calculations and storage-balancing processes.
* Simplifies operational reporting and downstream supply analysis.
* Helps maintain organized supply relationships between primary and secondary pipelines.
* Supports accurate supply allocation and operational reconciliation processes.

---

## Prerequisites

Before configuring a supply aggregation level, ensure that:

* You have permission to add or modify records in the **Supply Aggregation Level** screen.
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* Required [pipeline configuration](../etrm/configure_pipeline_scheduling.md) configurations are completed.
* Required pipeline records are active and available for selection.

---

## Procedure to configure supply aggregation level

### Step 1: Access the Supply Aggregation Level screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *Supply Aggregation Level* in the search bar.
4. Select `Supply Aggregation Level` from the search results.

     ![supply_aggregation_level](./images/supply_aggregation_level_1.png)

5. The **Supply Aggregation Level** screen opens.

6. Review the available screen sections:

     * **Aggregation Point Selection**: Displays the list of existing supply aggregation point records.
     * **Aggregation Point Configuration**: Allows users to create, edit, save, and delete supply aggregation point records.

         ![supply_aggregation_level](./images/supply_aggregation_level_2.png)

---

### Step 2: Create a supply aggregation level record

1. In the **Aggregation Point Configuration** section, click the `Add a Supply Aggregation Point Record` icon.

     ![create_supply_aggregation](./images/supply_aggregation_level_3.png)

2. Enter the required details.

    | Field | Description |
    |------|-------------|
    | Supply Aggregation Point Name | Enter the name used to identify the supply aggregation point. |
    | Comments | Enter additional notes or operational comments related to the aggregation point, if required. |
    | Primary Pipeline | Select the primary pipeline associated with the supply aggregation point. |

3. Click `Save` to create the supply aggregation point record.

     ![Save changes to current supply aggregation point](./images/supply_aggregation_level_4.png)

---

### Step 3: Add secondary pipelines

1. Select the required supply aggregation point record.

2. Click the `Edit` icon and choose `Select and Add Secondary Pipelines` from the dropdown list.

4. Select the required secondary pipeline.

5. Click the `Add Selected Secondary Pipeline` icon to associate the secondary pipeline with the aggregation point.

     ![edit_changes](./images/supply_aggregation_level_5.png)

6. Click the `Save` icon to apply the changes.

    ![edit_changes](./images/supply_aggregation_level_6.png)

---

### Step 4: Delete a supply aggregation level record (Optional)

1. In the **Aggregation Point Selection** section, select the required supply aggregation point record.

2. Click the `Delete` icon.

3. Confirm the deletion when prompted.

4. Verify that the aggregation point record is removed from the list.

     ![edit_changes](./images/supply_aggregation_level_7.png)

    !!! note "Note"

        Deleting a supply aggregation point may affect supply calculations, WACOG processing, balancing activities, and pipeline associations dependent on the aggregation configuration.

---

## Supply Aggregation Level screen elements

| Icon | Icon Name | Description |
|------|-----------|-------------|
| ![Add](../getting_started/images/icons/add_record_icon.png) | Add a Supply Aggregation Point Record | Creates a new supply aggregation point record. |
| ![Edit](../getting_started/images/icons/edit_record_icon.png) | Edit Current Supply Aggregation Point | Opens the selected aggregation point record for editing. |
| ![Save](../getting_started/images/icons/save_icon.png) | Save Changes to Current Supply Aggregation Point | Saves the changes made to the selected aggregation point record. |
| ![Cancel](../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to Supply Aggregation Point Record | Discards unsaved changes made to the aggregation point record. |
| ![Delete](../getting_started/images/icons/delete_icon.png) | Delete Current Supply Aggregation Point Record | Permanently removes the selected aggregation point record. |
| ![pipeline](../getting_started/images/icons/pipeline.png) | Add Selected Secondary Pipeline | Associates the selected secondary pipeline with the supply aggregation point record. |

These controls are available in the **Aggregation Point Configuration** section.

---

## Key points

* Supply aggregation levels combine multiple pipeline supplies into a centralized aggregation structure.
* Aggregation points support scheduling, forecasting, balancing, and WACOG workflows.
* A primary pipeline must be assigned during aggregation point creation.
* Secondary pipelines can be associated with the aggregation point after the record is created.
* Aggregation relationships affect downstream supply-management and operational reporting processes.
* Deleting an aggregation point may impact existing supply calculations and pipeline associations.

---

## Summary

Supply aggregation level configuration helps organizations consolidate multiple pipeline supply sources into centralized aggregation points used throughout supply-management workflows.

By associating primary and secondary pipelines with supply aggregation points, users can improve operational visibility, support balancing and forecasting activities, simplify supply planning, and maintain accurate downstream supply-processing relationships within nGenue.

---