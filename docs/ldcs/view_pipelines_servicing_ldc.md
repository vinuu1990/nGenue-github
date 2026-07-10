# View pipelines servicing LDC

A **pipeline servicing an LDC** represents a pipeline that delivers or transports gas for a specific Local Distribution Company (LDC). These pipeline associations help define the transportation paths used for operational processing, scheduling, reporting, and transaction management.

The **View pipelines servicing LDC** screen allows users to review and manage pipeline associations for a selected LDC. This screen helps maintain accurate relationships between pipelines and LDCs to support operational workflows and transportation activities.

---

## Prerequisites

Before you view pipelines servicing LDC, ensure that:

- You have permission to add or modify records in the **LDC configuration** screen.
- [LDC](../ldcs/ldcs_configure.md) records are configured.
- Pipeline records are configured and active.
- Required master data for pipeline-to-LDC relationships is configured.

---

## Procedure to view pipelines servicing LDC

### Step 1: Access the LDC configuration screen

1. Log in to **nGenue**.
2. Open `LDC configuration`.

     ![view pipelines servicing the LDC](./images/view_pipeline_servicing_ldc_1.png)

3. Select the required LDC record.
4. Click `Pipelines Servicing This LDC`.

     ![view pipelines servicing the LDC](./images/view_pipeline_servicing_ldc.png)

5. The **Record Selection** popup window opens.

---

### Step 2: Associate pipelines to an LDC

1. In the **Available Pipelines** section, select the pipeline to associate with the selected LDC.

2. Click `Select` to move the pipeline to the **Selected pipelines** section using the ![pipeline_servicing_select_icon](./images/pipeline_servicing_select_icon.png) icon. 

     ![view pipelines servicing the LDC](./images/view_pipeline_servicing_ldc_2.png)

3. The selected pipeline is associated with the selected LDC.

---

### Step 3: Remove associated pipelines

1. In the **Selected Pipelines** section, select the pipeline to remove from the selected LDC.

2. Click `Remove` to move the pipeline to the **Available pipelines** section using the ![pipeline_unservicing_select_icon](./images/pipeline_unservicing_select_icon.png) icon.

3. The selected pipeline is no longer associated with the selected LDC.      


---

## Key points

- Multiple pipelines can be associated with a single LDC.
- Moving a pipeline to **Selected Pipelines** associates it with the selected LDC.
- Moving a pipeline to **Available Pipelines** removes the association from the selected LDC.
- Pipeline associations affect how pipeline data is tracked and processed for each LDC.

---

## Summary

The **View Pipelines Servicing LDC** screen enables users to review and manage pipeline associations for Local Distribution Companies in **nGenue**.

By maintaining accurate pipeline-to-LDC relationships, users can support operational processing, transportation management, scheduling activities, and reporting workflows.

---