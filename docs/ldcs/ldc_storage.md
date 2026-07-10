# Configure LDC storage types

The **LDC Storage Types** screen is used to define and manage storage calculation logic for a **Local Distribution Company (LDC)**.

These configurations control how storage limits, peak/off-peak rules, critical day limits, and calculation factors are applied at the [end user](../getting_started/end_users/overview.md) or [pool](../ldcs/pool_management/understand_pool_management.md) level. Proper configuration ensures accurate storage calculations during allocation and billing processes in **nGenue**.

---

## Prerequisites

Before you configure LDC storage types, ensure that:

- You have permission to access and modify records in the **LDC Storage Types** screen. 
- The [LDC](./ldcs_configure.md) is configured and active.  
- Required master data such as [pools](./pool_management/configure_pool_management.md), [end users](../getting_started/end_users/create_end_user.md), and [facilities](../facility_management/add_facility.md) is available.


---

## Procedure to configure LDC storage types

### Step 1: Access the LDC Storage Types screen

1. Log in to **nGenue**.
2. Use one of the following methods:

    **Option A: Search** <br>
     - Click the `Search` icon.  
     - Enter *LDC Storage Types*.  
     - Select `LDC Storage Types`.  

         ![ldc_storage_type_search](./images/ldc_storage_1.png)

    **Option B: From LDC Configuration** <br>
     - Open the `LDC Configuration` screen.  
     - Select the required LDC.  
     - Click `Open Storage Type Definitions`.

         ![ldc_configuration_screen](./images/ldc_storage_7.png)

3. The screen contains two sections:
    - **LDC Selection**: Lists all LDC records.  
    - **Storage Type Configuration**: Displays configuration details. 

         ![ldc_storage_type_screen_section](./images/ldc_storage_2.png)

        The LDC Storage Types screen is opened and ready for configuration.
   
---

### Step 2: Create a storage type

1. Select the required **LDC**.
2. Click the `Add` icon.

     ![ldc_storage_type_details](./images/ldc_storage_3.png)

3. Enter required details in the **Storage Type Configuration** section.

    | Field | Description |
    | --- | --- |
    | ID | Displays the unique system-generated identifier for the storage type record. The system auto-generates this ID after you configure and save a new storage type record. |
    | Name | Enter the descriptive name of the storage type. Typically follows a naming convention that identifies the LDC and specific storage category (example, *XYZ storage*). |
    | Abbrev | Enter a short abbreviation useful for quick reference of the storage type within the system. |
    | Comments | Free-text field for adding notes or remarks related to the storage type configuration. |

    #### Storage Calculation tab

    | Field | Description |
    | --- | --- |
    | Computation Level | Define the level at which the storage calculation is applied. The options include:<br>• **End User**: Storage is computed individually for each end user.<br>• **Pool**: Storage is computed collectively for all end users under a pool. |
    | Factors | Specify how many calculation factors are used in the storage formula. The options include:<br>• **One**: Only one factor used.<br>• **Two**: Two factors multiplied to determine storage.<br>• **Three**: Three factors multiplied for complex calculation needs. |
    | Factor 1 | Define the first factor used in the calculation formula. The dropdown options include:<br>• **Flat factor**: Applies a fixed value.<br>• **End User DQ**: Uses end user daily quantity as the base. <br>**Note**: When **Factor 1** is set to **End User DQ**, another field, **End User MDQ**, appears. The user can select an MDQ already configured in the **End user MDQ** screen. <br>• **Facility DQ**: Uses facility daily quantity.<br>• **Actual gate delivery**: Uses actual delivered volume at the gate.<br>• **Actual burner tip delivery**: Uses the volume measured at the burner tip.<br>• **Consumption**: Uses total consumption volume. |
    | Factor 2 | The second factor in the calculation formula (available only if **Factors = Two** or **Three**). The options are the same as **Factor 1**. |
    | Factor 3 | The third factor in the calculation formula (available if **Factors = Three**). |
    | Penalties enforced | Define the penalty frequency applicable for the configured storage type:<br>• **Daily**: Penalty calculations performed daily.<br>• **Monthly**: Penalty applied on a monthly basis. |

 ---

### Step 3: Configure peak and off-peak limits

1. Open the `Peak–Off Peak Limits` tab.
2. Define limits for:

    - Peak injections and withdrawals  
    - Off-peak injections and withdrawals  

3. Set limits as either:

    - Percentage of maximum capacity  
    - Fixed volume  

     ![peak-off peak limits](./images/ldc_storage_4.png)

    | Field | Description |
    | --- | --- |
    | Peak - injections | Specify the limit for storage injections during peak periods. The user can define the limit as either:<br>• **% of max**: Percentage of maximum storage capacity.<br>• **Volume**: Fixed volume value. |
    | Peak - withdrawals | Specify the limit for withdrawals during peak periods. Define as **% of max** or **Volume**. |
    | Off-peak - injections | Specify the limit for storage injections during off-peak periods. Define as **% of max** or **Volume**. |
    | Off-peak - withdrawals | Specify the limit for storage withdrawals during off-peak periods. Define as **% of max** or **Volume**. |

4. Peak and off-peak storage limits are configured.

    !!!Tip "Tip"
        Use **% of max** when you want dynamic limits based on total capacity. Use **Volume** when fixed thresholds are preferred.

---

### Step 4: Configure critical day limits

1. Open the `Critical Day Limits` tab.
2. Define limits for:

    - Short day injections and withdrawals
    - Long day injections and withdrawals 

3. Set limits as either:

    - Percentage of maximum capacity 
    - Fixed volume  

     ![critical day limits](./images/ldc_storage_5.png)

    | Field | Description |
    | --- | --- |
    | Short Day - injections | The user can define the injection limit for short critical days as **% of max** or **Volume**.  |
    | Short Day - withdrawals | The user can define the withdrawal limit for short critical days as **% of max** or **Volume**. |
    | Long Day - injections | The user can define the injection limit for long critical days as **% of max** or **Volume**.   |
    | Long Day - withdrawals | The user can define the withdrawal limit for long critical days as **% of max** or **Volume**.  |

4. Critical day storage limits are configured.

---

### Step 5: Save the configuration

1. Click `Save` to store the configuration.

     ![save_configuration](./images/ldc_storage_6.png)

2. Use additional actions as required:
    - `Edit` to modify records.
    - `Delete` to remove records.  
    - `Cancel` to discard changes.

---

### Step 6: Verify the configuration

1. Confirm that:

    - The storage type appears in the list.  
    - Calculation logic is correct.  
    - Limits are applied as expected. 

---

## Key points

- Storage types define calculation logic for storage operations.  
- Factors determine how storage values are computed.  
- Peak and critical day limits control operational thresholds.  
- Proper configuration ensures accurate allocation and billing.

---

## Summary

The **LDC Storage Types** screen enables you to define storage calculation logic, limits, and operational rules for an LDC.

By configuring storage types correctly, you ensure accurate storage calculations, compliance with operational constraints, and seamless integration with downstream processes in **nGenue**.

---
<!-- 
## What’s next

After saving the **LDC Storage Type** configuration:

* The defined storage type will be used in various **storage allocation** and **billing processes**.
* It will automatically reflect in dependent screens where storage computations are required (example, [**LDC pool management**](./pool_management/configure_pool_management.md), [**End user configuration**](../getting_started/end_users/create_end_user.md)).

--- -->

