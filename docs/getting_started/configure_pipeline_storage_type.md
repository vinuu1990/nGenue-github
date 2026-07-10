# Add pipeline storage

This guide explains how to configure and manage storage service classifications within a pipeline using the **Pipeline Storage Type** screen.

Storage types define how storage capacity behaves operationally, how it is valued, and how it is treated across contracts, nominations, scheduling, and settlements. Proper configuration ensures consistent storage behavior across operational and financial workflows in nGenue.

The primary purpose of the **Pipeline Storage Type** screen is to:

- Define storage service categories for a pipeline.
- Classify storage as **[Firm](../etrm/pipeline_storage.md#firm-storage)** or **[Interruptible](../etrm/pipeline_storage.md#interruptible-storage)**.
- Establish parent–child storage type relationships.
- Provide standardized abbreviations for downstream usage.
- Ensure consistent behavior across contracts, valuation, and reporting.

Correct configuration ensures that storage contracts function properly in scheduling, valuation, and accounting processes.

---

## Prerequisites

Before you configure a pipeline storage type, ensure that:

- You have add or modify permissions for the **Pipeline Storage Type** screen.
- The **[pipeline](./configure_pipeline.md)** is already configured in the system.
- There is clear business understanding of pipeline storage offerings (Firm vs Interruptible).

---

## Procedure to configure a pipeline storage type

### Step 1: Access the Pipeline Storage Type screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Pipeline storage* in the search bar.
4. Select `Pipeline Storage Type`.
   ![pipeline_storage_type_1](./images/pipeline_storage_type_1.png)

5. The screen contains two main sections:
     * **Pipeline Storage Types** – Displays the list of configured storage types for the selected pipeline.
     * **Pipeline Storage Type Details** – Allows you to create, edit, and manage storage type records.

      ![pipeline_storage_type_1](./images/pipeline_storage_type.png)

      The Pipeline Storage Type screen is opened and ready for configuration.
      
---

### Step 2: Filter storage types by pipeline

1. In the `Pipeline Filter` dropdown, select the required pipeline.
2. The left-hand grid refreshes automatically to display all storage types configured for the selected pipeline.
   ![pipeline_storage_type_2](./images/pipeline_storage_type_2.png)

   Filtering ensures that storage types are configured within the correct pipeline context and prevents cross-pipeline configuration errors.

---

### Step 3: Create or edit a storage type

1. Click `Add a Pipeline Storage Type Record` to create a new storage type.
2. Enter the required details in the **Pipeline Storage Type Details** panel.
    ![pipeline_storage_type_3](./images/pipeline_storage_type_3.png)

    | Field | Description |
    |--------|-------------|
    | ID | System-generated unique identifier for the storage type. This value is automatically assigned when the record is saved and is used internally for references across contracts and transactions. |
    | [Pipeline](./configure_pipeline.md) | Displays the pipeline to which the storage type belongs. This value is inherited from the selected **Pipeline Filter** and cannot be changed once saved. |
    | [Parent Storage Type](../etrm/pipeline_storage.md) | Defines a hierarchical relationship between storage types. This allows child storage services (for example, Interruptible Storage) to inherit logical grouping from a parent type (such as Firm Storage). This hierarchy is useful for reporting and rule-based processing. |
    | Name | The descriptive name of the storage type. This name is displayed throughout the system in contracts, nominations, valuation screens, and reports. |
    | Abbreviation | A short code representing the storage type. This is used in grids, reports, and downstream references where space is limited. Example: `FS`, `IS`, `PAL`. |
    | [Firm or IT](../etrm/pipeline_storage.md) | Defines whether the storage type is **Firm** or **Interruptible**. <br><br>• **Firm**: Guaranteed service with priority access to capacity. Used for firm storage contracts and protected inventory.<br>• **Interruptible**: Lower-priority service that may be curtailed during constraints. Used for optional or market-driven storage services. |

3. Click `Save`.

4. The configured storage type appears in the **Pipeline Storage Types** list on the left.

---

## Key points

- Storage types are **master data** and impact multiple downstream processes.
- The **Firm** or **IT** selection directly affects scheduling priority and curtailment behavior.
- Parent storage type enables logical grouping and reporting consistency.
- Abbreviations must be unique and meaningful for operational clarity.
- Changes to storage types should be carefully governed, as they affect existing contracts.

---

## Summary

The **Pipeline Storage Type** screen provides a structured mechanism to define how storage services behave within a pipeline.

By configuring storage types correctly, organizations ensure:

- Consistent contract behavior.  
- Accurate valuation and settlement.  
- Proper scheduling priority.  
- Clear operational and financial reporting.  

This configuration serves as a foundational master data component for all storage-related activities in the system and should be finalized before creating storage contracts or nominations.

---