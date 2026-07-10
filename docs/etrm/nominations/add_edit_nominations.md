# Configure nomination 

A **Nomination** represents a scheduled request to move a defined quantity of gas through a pipeline system for a specific gas day or date range. Nominations define receipt points, delivery points, contractual pathing, volumes, fuel, and priority, and serve as the foundational input for pipeline scheduling, capacity allocation, and downstream settlement processing.

Nominations are created within the **Pipeline Scheduling** workflow and reviewed or modified in the **Add/Edit Nominations (Pipeline Operations)** screen. Nominations support multi-segment routing, contract-based transportation and storage movements, fuel and loss calculations, Balancing And Allocation Variance (BAV) processing, pipeline charge determination, and EDI-based confirmations.

## Prerequisites

Before you configure nominations, ensure that:

- You have add or modify permissions for the **Add/Edit Nominations (Pipeline Operations)** screen.
- Required [Pipeline Scheduling](../../etrm/configure_pipeline_scheduling.md), [Transport Contracts](../../getting_started/transport_contract.md), [Storage Contracts](../../ldcs/storage_contract_daily_activity.md), [Receipt And Delivery Points](../../etrm/pipeline_path_definitions.md), and [Counterparty configurations](../../counterparty_contract/configure_counterparty_contract.md) are properly set up.

## Procedure to configure nomination

### Step 1: Access the Add/Edit Nominations (Pipeline Operations) screen

1. Log in to nGenue.
2. Navigate to the **Pipeline Scheduling** screen.
3. Locate an existing _nomination record_ in the scheduling grid.
4. Double-click the `nomination record` to open it in the **Add/Edit Nominations (Pipeline Operations)** screen.
 ![nominations](../images/add_edit_nominations_nav.png)

5. The screen contains two sections:
    - **Nomination Structure** – Used to define and review the contractual path, receipt and delivery points, deal references, and nomination metadata.
    - **Nomination Volume Details** – Used to review and manage volume calculations, BAV processing, pipeline charges, EDI attributes, and ranking logic.

        ![nominations](../images/add_edit_nominations_screen.png)

    !!!note "Important"
        Use the Add/Edit Nominations (Pipeline Operations) screen only to review or modify existing nominations. Do not use this screen to create new nominations. <br>
        - Create nominations in the **Pipeline Scheduling** screen. <br>
        - Define scheduling details such as contract, receipt location, delivery location, storage activity, and gas day in the scheduling grid. <br>
        - Open an existing nomination by double-clicking it in the Pipeline Scheduling grid. <br>
        - Edit the nomination in the **Add/Edit Nominations (Pipeline Operations)** screen. <br>
        - Save your changes to update the nomination in the Pipeline Scheduling grid. 

### Step 2: Review and update nomination structure

In the **Nomination Structure** section, review or modify the following fields:

| Fields                      | Description                                                             |
| --------------------------- | ----------------------------------------------------------------------- |
| ID                          | System-generated identifier for the nomination path.                    |
| Start Date                  | Effective start date of the nomination based on the gas day.            |
| End Date                    | Effective end date of the nomination.                                   |
| Transport Contract          | Transportation contract governing the nomination.                       |
| Nom Type                    | Nomination category.                                                    |
| Pipeline                    | Pipeline on which the gas is scheduled.                                 |
| Pathing Model               | Defines whether movement follows a specific route.                      |
| Package ID                  | Identifier grouping related nomination segments into a logical package. |
| Seq Order                   | Execution sequence for segments within a multi-segment path.            |
| Path Rank                   | Priority order of the path when alternate routing options exist.        |
| Status                      | Current processing state of the nomination.                             |
| Upstream Storage Contract   | Storage contract used as the receipt point.                             |
| Downstream Storage Contract | Storage contract used as the delivery point.                            |
| Receipt Point               | Physical or virtual point where gas enters the pipeline.                |
| Delivery Point              | Physical or virtual point where gas exits the pipeline.                 |
| Receipt Interconnect        | Interconnecting facility or pipeline at the receipt location.           |
| Delivery Interconnect       | Interconnecting facility or pipeline at the delivery location.          |
| Upstream Deal #             | Deal identifier associated with receipt volumes.                        |
| Downstream Deal #           | Deal identifier associated with delivery volumes.                       |
| Total Receipt Vol           | Scheduled receipt quantity across the pipeline.                         |
| Total Delivery Vol          | Net delivery quantity after fuel and losses.                            |
| Is Planned For Future       | Indicates whether the nomination applies to future gas days.            |
| Multi Segment               | Identifies nominations spanning multiple pipeline segments.             |
| Date Created                | Timestamp when the nomination was created.                              |
| Created By                  | User who created the nomination.                                        |
| Last Updated                | Timestamp of the most recent update.                                    |
| Updated By                  | User who last modified the nomination.                                  |
| Transaction Type            | Business transaction category for reporting and settlement.             |
| Up ID/Name                  | Identifier and name of the upstream counterparty.                       |
| Up K                        | Upstream counterparty key used for confirmations and allocations.       |
| Down ID/Name                | Identifier and name of the downstream counterparty.                     |
| Down K                      | Downstream counterparty key used for confirmations and allocations.     |
| Third Party K               | Identifier for third-party service providers.                           |
| Third Party BAID            | Business Associate ID used for EDI processing.                          |
| Third Party DUNS            | DUNS number used for external confirmations and compliance.             |

 ![nominations](../images/config_nom.png)

!!!note "Note"
    Use the toolbar icons to: <br> 1. Edit <br> 2. Save Changes To Current Nomination Detail <br> 3. Cancel Changes To Current Record <br> 4. Delete Record (subject to system controls)

### Step 3: Review nomination volume details

##### **BAV View**:
The **BAV View** tab allows users to create or update nominations for specific BAV cycles.

| Fields                                     | Description                                                      |
| ------------------------------------------ | ---------------------------------------------------------------- |
| Copy Existing Noms To New BAV              | Replicates existing nominations into a new BAV cycle.            |
| Create Or Update Noms For The Selected BAV | Generates or updates nominations for the selected BAV type.      |
| From (To)                                  | Date range for BAV creation.                                     |
| Receipt Volume                             | Scheduled receipt quantity before fuel deduction.                |
| Fuel Rate                                  | Applicable fuel percentage or factor.                            |
| Fuel                                       | Calculated fuel quantity.                                        |
| Delivery                                   | Net delivery volume after fuel deduction.                        |
| Allow Volume(s) To Be                      | Specifies whether volumes are overridden or auto-calculated.     |
| Path Existing Nom To New BAV               | Retains nomination pathing while applying it to a new BAV cycle. |

 ![nominations](../images/bav_view.png)

##### **Detail View**
The **Detail View** tab displays daily nomination quantities and contractual validations.

| Fields               | Description                                          |
| -------------------- | ---------------------------------------------------- |
| NOM_Date             | Gas day for the nomination record.                   |
| Is_BAV               | Indicates whether the record belongs to a BAV cycle. |
| BAV_Type_Code        | Reference code for the BAV type.                     |
| Rec_Volume           | Receipt volume for the gas day.                      |
| Fuel_Volume          | Fuel deducted for the gas day.                       |
| Del_Volume           | Delivery volume for the gas day.                     |
| Imbalance            | Difference between receipt and delivery quantities.  |
| Contract_Period_MDQ  | Maximum Daily Quantity defined by the contract.      |
| Contract_Period_MDSQ | Maximum Daily Storage Quantity.                      |
| Receipt_Point_Name   | Name of the receipt location.                        |
| Delivery_Point_Name  | Name of the delivery location.                       |

 ![nominations](../images/detail_view.png)

##### **Pipeline Charges**
The **Pipeline Charges** tab is used to review calculated transportation and fuel charges.

- Select the **Date Range** and click `Load` to display results.

| Fields        | Description                                   |
| ------------- | --------------------------------------------- |
| Charge Group  | Logical grouping of related pipeline charges. |
| Charge Code   | Tariff-defined charge reference code.         |
| Nom Date      | Gas day to which the charge applies.          |
| Charge Name   | Descriptive name of the charge.               |
| Rec Volume    | Receipt volume used in charge calculations.   |
| Fuel Volume   | Fuel quantity used in charge calculations.    |
| Del Volume    | Delivery volume used in charge calculations.  |
| Multiplier    | Charge multiplier factor.                     |
| Charge Volume | Volume basis for the charge.                  |
| MDQ           | MDQ used for charge validation.               |
| Rate          | Applicable tariff rate.                       |
| Rate Source   | Source of the applied rate.                   |

 ![nominations](../images/pipeline_charges.png)

##### **EDI Details**
The **EDI Details** tab displays attributes required for confirmations, scheduling messages, and regulatory reporting with connected pipeline and counterparty systems.

 ![nominations](../images/edi_detail.png)

###### **Rank Info**
 
 The **Rank Info** tab is used to manage priority and tier ranking applied during capacity constraints.
    - **Deal Tier Rank**: Defines ranking priority associated with contract tiers.
    - **Nomination Tier Rank**: Used to define **Receipt** and **Delivery** tier priority when constraints occur.

> **Deal Tier Rank**

    | Fields        | Description                                   |
    | ------------- | --------------------------------------------- |
    | Copy existing Noms to new BAV | Select this checkbox to replicate existing nominations into new BAV cycle. |
    |  Create or update noms for the selected BAV  |  Select this checkbox to generate or update nominations for the chosen BAV type.  |
    |  From (To)  | Specify the date range for BAV creation.   |
    | Receipt Volume   |  Specifies the scheduled receipt quantity before fuel deduction.  |
    |  Fuel Rate  | Specifies the applicable fuel percentage or factor.   |
    |  Fuel  | Specifies the calculated fuel quantity.   |

> **Nomination Tier Rank**: **Receipt**

    | Fields        | Description                                   |
    | ------------- | --------------------------------------------- |
    |  Copy existing Noms to new BAV  | Select this checkbox to replicate existing nominations into new BAV cycle.   |
    | Create or update noms for the selected BAV   |  Select this checkbox to generate or update nominations for the chosen BAV type.  |
    | From (To)   | Specify the date range for BAV creation.   |
    | Receipt Volume   | Specifies the scheduled receipt quantity before fuel deduction.   |
    | Fuel Rate   | Specifies the applicable fuel percentage or factor.   |
    | Fuel   | Specifies the calculated fuel quantity.   |
    
> **Nomination Tier Rank**: **Delivery**

    | Fields        | Description                                   |
    | ------------- | --------------------------------------------- |
    |  Copy existing Noms to new BAV  |  Select this checkbox to replicate existing nominations into new BAV cycle.  |
    |  Create or update noms for the selected BAV  |  Select this checkbox to generate or update nominations for the chosen BAV type.  |
    |  From (To)  | 	Specify the date range for BAV creation.   |
    |  Receipt Volume  |  Specifies the scheduled receipt quantity before fuel deduction.  |
    | Fuel Rate   | Specifies the applicable fuel percentage or factor.   |
    | Fuel  |  Specifies the calculated fuel quantity.  |
   
   ![nominations](../images/rank_info.png)

### Step 4: Save changes

1. Review all updates made in the **Nomination Structure** and related tabs.
2. Click `Save` to apply changes.
3. Updates are reflected back in the **Pipeline Scheduling** grid.

## Key points

- Nominations originate in the Pipeline Scheduling workflow.
- The Add/Edit screen is used strictly for review and modification.
- Multi-segment pathing supports complex transportation routes.
- BAV processing enables variance adjustments.
- Pipeline charges and fuel calculations are validated within the nomination.

## Summary

The **Add/Edit Nominations (Pipeline Operations)** screen provides detailed control over nomination structure, volumes, charges, and ranking logic within pipeline operations. All nominations originate in the Pipeline Scheduling screen and are accessed here for controlled review and modification.

This structured workflow ensures contractual compliance, accurate volume calculations, reliable charge determination, and proper downstream confirmation and settlement processing.



<!-- ## Prerequisites

Before working on the **Adit/edit nominations (Pipeline operations)** screen, ensure the following prerequisites are met: 

- Ensure the **nGenue** application is installed and use valid login credentials to log into the application.
- Configure the user permissions including [**User type**](../../system_configuration/security_group/user_types.md), [**Security user**](../../system_configuration/security_group/security_user_configuration.md), [**Security group**](../../system_configuration/security_group/security_group_configuration.md), [**Security assign user**](../../system_configuration/security_group/security_group_assign_users.md), and [**Security assign permissions**](../../system_configuration/security_group/security_group_assign_permissions.md) in their respective screens to enable access to the **Adit/edit nominations (Pipeline operations)** screen.
- Ensure that [**Pipeline scheduling**](../../etrm/configure_pipeline_scheduling.md) is configured, as nominations can only be created and edited through scheduling workflows.

---

## Procedure to configure nomination 

### Step 1: Navigate to Adit/edit nominations (Pipeline operations) screen

1. Log in to the **nGenue** application.
2. Navigate to the **Pipeline Scheduling** screen, where nomination creation and modification are enabled and governed as part of the scheduling process.
3. In the **Nomination Settings** section, create nominations within the pipeline scheduling workflow.
4. From the scheduling grid, double-click a nomination record to open it in the **Add/Edit Nominations (Pipeline Operations)** screen for review or modification.
5. The **Add/Edit Nominations (Pipeline Operations)** screen is accessible from the Home page, while nomination creation and management remain governed by the pipeline scheduling workflow.

    ![nominations](../images/add_edit_nominations_nav.png)

6. **Adit/edit nominations (Pipeline operations)** screen has two sections:

    1. **Nomination structure**
    1. **Nomination volume details**

        1. **BAV view** 
        1. **Detail view** 
        1. **Pipeline charges**
        1. **EDI details** 
        1. **Rank info** 

            ![nominations](../images/add_edit_nominations_screen.png)

### Step 2: Configure nominations

The **Add/Edit Nominations (Pipeline Operations)** screen is used to review and modify nominations that have already been created as part of the Pipeline Scheduling process. This screen does not support direct creation of new nominations.

Nominations are initially created within the **Pipeline Scheduling** screen, where scheduling intent is defined by selecting applicable contracts, receipt and delivery locations, storage activity, and gas days.

Once a nomination exists in the scheduling grid, it can be accessed for review or modification. By double-clicking a nomination record in the **Pipeline scheduling** grid, the system opens the selected nomination in the **Add/Edit Nominations (Pipeline Operations)** screen.

All changes made in the **Add/Edit Nominations (Pipeline Operations)** screen are saved back to the Pipeline Scheduling context and are reflected in the scheduling grid after completion of the update.

For detailed guidance on creating nominations during scheduling, refer to **Pipeline Scheduling (Create and View Nominations)**.

#### Step 2.1 : Nomination structure

The following table lists the icons available on the **Nomination volume details** section of the Add/Edit Nominations (Pipeline Operations) screen and their respective functions:
 
| Icons | Icon name | Description |
| ------ | ----------- | ------------ |
| ![Edit Record](../../getting_started/images/icons/edit_record_icon.png) | Edit  | Enables modification of the selected nomination. |
| ![Save](../../getting_started/images/icons/save_icon.png) | Save changes to current nomination detail | Saves the modifications made to the current record. |
| ![Cancel](../../getting_started/images/icons/edit_current_icon.png) | Cancel changes to current record | Discards unsaved changes made to the record. |
| ![Delete](../../getting_started/images/icons/delete_icon.png) | Delete record | Removes the selected nomination, subject to system controls. |


1. In the **Nomination structure**, complete fields available in this section that are listed in the table below:

    | Fields | Description |
    |------------|------------|
    | ID | It is a system generated identifier for the nomination path.  |
    | Start date | Specify the effective start date of the nomination based on the gas day. |
    | End date | Specify the  effective end date of the nomination. |
    | Transport contract | Select the transportation contract governing the nomination. |
    | Nom type | Select the nomination category. |
    | Pipeline | Select the pipeline on which the gas is scheduled. |
    | Pathing model | Specify whether the movement follows a specific route.   |
    | Package ID | Provide the ID assigned to groups related nomination segments into a logical package. |
    | Seq order | Specify the execution sequence for segments within a multi-segment path. |
    | Path rank | Specify the priority order of path when alternate routing options. |
    | Status | Specifies the current processing state of the nomination. |
    | Upstream storage contract |Specifies the storage contract used as the receipt point.  |
    | Downstream storage contract | Specifies the storage contract used as the delivery point.  |
    | Receipt point | Specifies the physical or virtual point where gas enters the pipeline. |
    | Delivery point | Specifies the physical or virtual point where gas exits the pipeline. |
    | Receipt interconnect | It is a interconnecting facility or pipeline at the receipt location. |
    | Delivery interconnect | It is a interconnecting facility or pipeline at the delivery location. |
    | Upstream deal # | It is a unique identifier for the deal associated with receipt volumes. |
    | Downstream deal # | Specifies the deal reference associated with delivery volumes. |
    | Total receipt vol | Specifies the scheduled receipt quantity across the pipeline. |
    | Total delivery vol | Specifies the net delivery quantity after fuel and losses. |
    | Is planned for future | Indicates whether the nomination applies to future gas days. |
    | Multi segment | Identifies nominations spanning multiple pipeline segments. |
    | Date created | Specifies the timestamp when the nomination was created. |
    | Created by | Specifies the user who created the nomination.  |
    | Last updated | Specifies the date and timestamp of the most recent update.  |
    | Updated by |  Specifies the user who last modified the nomination. |
    | Nom up k | Describes the action or event.|
    | Nom down k | It is a unique identifier for the activity record. |
    | Transaction type | Specifies the business transaction category for reporting and settlement. |
    | Up ID/name | Identifier and name of the upstream counterparty. |
    | Up k | Specifies the upstream counterparty key used for confirmations and allocations.  |
    | Pkg ID | Specifies the logical package identifier for grouped nominations.  |
    | Down ID/name | Specifies the identifier and name of the downstream counterparty.  |
    | Down k | Downstream counterparty key used for confirmations and allocations.|
    | Third party k | It is a unique identifier for third-party service providers. |
    | Third party BAID | It is a Business Associate ID used for EDI processing. |
    | Third party DUNS | It is a DUNS number used for external confirmations and compliance. |

    ![nominations](../images/config_nom.png)

#### Step 2.2: Nomination volume details 

##### BAV view tab

This tab allows to edit nomination details and save and cancel the changes. Modify volumes grid consists of following fields 

| Fields | Description |
|------------|------------|
| Copy existing Noms to new BAV | Select this checkbox to replicate existing nominations into new BAV cycle. |
| Create or update noms for the selected BAV | Select this checkbox to generate or update nominations for the chosen BAV type. |
| From (To) | Specify the date range for BAV creation. |
| Receipt volume | Specifies the scheduled receipt quantity before fuel deduction.|
| Fuel rate | Specifies the applicable fuel percentage or factor. |
| Fuel | Specifies the calculated fuel quantity.  |
| Delivery | Specifies the net delivery volume after fuel deduction. |
| Allow volume(s) to be | Specifies the volumes are either overridden or auto-calculated. |
| Path existing Nom to new BAV | Retains nomination pathing while applying it to a new BAV. |

![nominations](../images/bav_view.png)

##### Detail view tab

This tab displays daily nomination quantities, balances, and contractual validations.

| Fields | Description |
|------------|------------|
| NOM_date | Specifies the gas day for the nomination record.  |
| Is_BAV | Indicates whether the record belongs to a BAV cycle. |
| BAV_type_code | Specifies the reference for the BAV type. |
| Rec_volume | Specifies the receipt volume for the gas day. |
| Fuel_volume | Specifies the fuel deducted for the gas day. |
| Del_volume | Specifies the delivery volume for the gas day. |
| Imbalance | Indicates the difference between receipt and delivery quantities. |
| Contract_period_MDQ | Indicates Maximum Daily Quantity defined by the contract. |
| Contract_period_MDSQ | Indicates Maximum Daily Storage Quantity. |
| Receipt_point_name | Specifies the name of the receipt location. |
| Delivery_point_name | Specifies the name of the delivery location. |

![nominations](../images/detail_view.png)

##### Pipeline charges tab

This tab is used to review and validate pipeline calculated transportation and fuel charges. Select date range and click Load and the data will be displayed and darg drop the column fields that are needed to be displayed.

| Fields | Description |
|------------|------------|
| Charge group | Specifies the logical grouping of related pipeline charges. |
| Charge code | Specifies the reference code for tariff defined charge. |
| Nom date | Specifies the gas day to which the charge applies. |
| Charge name | Specifies the descriptive name of the charge. |
| Rec volume | Indicates receipt volume used in charge calculations. |
| Fuel volume  | Indicates fuel quantity used in charge calculations. |
| Del volume | Indicates delivery volume used in charge calculations. |
| Multiplier | Specifies the charge multiplier factor. |
| Charge volume | Specifies the volume basis for the charge. |
| MDQ | Specifies MDQ used for charge validation. |
| Rate | Specifies applicable tariff rate. |
| Rate source | Specifies the source of the applied rate. |

![nominations](../images/pipeline_charges.png)

##### EDI details tab

This tab displays EDI-related attributes required for confirmations, scheduling messages, and regulatory reporting with connected pipeline and counterparty systems.

![nominations](../images/edi_detail.png)

##### Rank info tab 

This tab is used to manage priority and tier ranking applied during capacity constraints.

**Deal tier rank**

| Fields | Description |
|------------|------------|
| Copy existing Noms to new BAV | Select this checkbox to replicate existing nominations into new BAV cycle. |
| Create or update noms for the selected BAV | Select this checkbox to generate or update nominations for the chosen BAV type. |
| From (To) | Specify the date range for BAV creation. |
| Receipt volume | Specifies the scheduled receipt quantity before fuel deduction.|
| Fuel rate | Specifies the applicable fuel percentage or factor. |
| Fuel | Specifies the calculated fuel quantity.  |

**Nomination tier rank**

*Receipt*

| Fields | Description |
|------------|------------|
| Copy existing Noms to new BAV | Select this checkbox to replicate existing nominations into new BAV cycle. |
| Create or update noms for the selected BAV | Select this checkbox to generate or update nominations for the chosen BAV type. |
| From (To) | Specify the date range for BAV creation. |
| Receipt volume | Specifies the scheduled receipt quantity before fuel deduction.|
| Fuel rate | Specifies the applicable fuel percentage or factor. |
| Fuel | Specifies the calculated fuel quantity.  |

*Delivery*

| Fields | Description |
|------------|------------|
| Copy existing Noms to new BAV | Select this checkbox to replicate existing nominations into new BAV cycle. |
| Create or update noms for the selected BAV | Select this checkbox to generate or update nominations for the chosen BAV type. |
| From (To) | Specify the date range for BAV creation. |
| Receipt volume | Specifies the scheduled receipt quantity before fuel deduction.|
| Fuel rate | Specifies the applicable fuel percentage or factor. |
| Fuel | Specifies the calculated fuel quantity.  |

![nominations](../images/rank_info.png)

---

## Summary

The **Add/Edit nominations (Pipeline operations)** screen in nGenue provides a comprehensive view of nomination structure, volumes, charges, and ranking logic for natural gas pipeline operations. All nominations originate in the Pipeline scheduling screen and are accessed here strictly for review and modification.

This controlled workflow ensures alignment with pipeline scheduling practices, contractual compliance, accurate volume and charge calculations, and reliable downstream confirmation and settlement processes.

---
 -->
