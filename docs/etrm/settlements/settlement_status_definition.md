# Configure settlement status

A settlement status defines workflow stages used in wholesale settlement processing. Each status represents a step in the settlement lifecycle—such as initiated, reviewed, approved, or distributed—and determines how settlements progress through operational and approval checkpoints.

Proper configuration ensures structured workflow control, approval governance, compliance tracking, and accurate settlement lifecycle management.

<!-- 
The settlement status definition allows configuration of settlement workflow stages used in wholesale settlement processing. Each status represents a step in the settlement lifecycle—such as initiated, reviewed, approved, or distributed—and determines how settlements progress through operational and approval checkpoints.

Proper configuration ensures structured workflow control, approval governance, compliance tracking, and accurate settlement lifecycle management. -->

## Prerequisites

Before you configure settlement status, ensure that:

- You have permission to add or modify records in the **Settlement Status Definition** screen.
- Required [Deal Management](../../deal_management/types_of_deal/physical_deal.md), [Pipeline](../../etrm/configure_pipeline_scheduling.md), [Counterparty](../../getting_started/counterparty/create_counterparty.md), [Chart Of Accounts](../../system_configuration/configure_chart_of_accounts.md), [Rate Schedules](../../ldcs/ldcs_rider/configure_ldcs_riders.md), [Billing](../../data_management/billing_generation/configure_billing_generation.md) and [Pricing](../../pricing/configure_pricing.md) configurations are properly set up.

## Procedure to configure settlement status

### Step 1: Access the Settlement Status Definition screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Settlement status definition_ in the search bar.
4. Select `Settlement Status Definition (Settlements)` from the results.
     
     ![wholesale_settlements](../settlements/images/settlement_status_definition_nav.png)
  
5. The screen contains two sections:
    - **Status Selection** – Displays all available settlement statuses so you can select and review them.
    - **Status Configuration** – Allows you to define settings and workflow rules for the selected status. This section includes two tabs for configuring status details and related workflow behavior.
        - **Configuration** tab – General properties and workflow rules.
        - **Settlement Approvers** tab – Assign approval users. <br>
             
             ![wholesale_settlements](../settlements/images/settlement_status_def_screen.png)

### Step 2: Configure settlement status

1. Click `Add A Settlement Status` to create a new status.
2. Complete the required fields: <br>
     
     ![wholesale_settlements](../settlements/images/settlement_status_def_screen.png)

> General configuration

| Fields                          | Description                                          |
| ------------------------------- | ---------------------------------------------------- |
| ID                              | Unique identifier for the settlement status.         |
| Settlement Status Name          | Display name used in settlement workflows.           |
| Flow Order                      | Determines sequence in the workflow process.         |
| Description And Work Flow Notes | Internal notes explaining the purpose of the status. |

> Status Is Applicable For

| Fields                           | Description                                                  |
| -------------------------------- | ------------------------------------------------------------ |
| Physical Settlements             | Applies the status to physical settlement transactions.      |
| Pipeline Settlements             | Enables the status for pipeline settlements.                 |
| Brokerage Settlements            | Applies to brokerage-related settlements.                    |
| Financial Instrument Settlements | Enables for swaps, futures, and other financial instruments. |
| Applies To Detail Records Only   | Restricts status to line-level settlement records.           |

> Work Flow Rules

| Fields                                                            | Description                                       |
| ----------------------------------------------------------------- | ------------------------------------------------- |
| Is Default Initial Status                                         | Sets this as the starting workflow status.        |
| Status Can Be Skipped                                             | Allows bypassing this status in the workflow.     |
| Settlement Status Can Be Set Backwards On Or Prior To This Status | Allows reverting settlements to this stage.       |
| Settlement Can Be Distributed On Or After This Status             | Enables distribution once this status is reached. |
| Settlement PDF Document Has Been Created                          | Indicates settlement PDF generation.              |
| Status When Settlement Is Sent                                    | Automatically applies when settlement is sent.    |
| Needs Approval                                                    | Requires approval from assigned users.            |

3. Click `Save Changes To Current Settlement Status` to apply configuration. 

     ![wholesale_settlements](../settlements/images/settlement_status_config.png)

### Step 3: Configure settlement approvers

1. Navigate to the **Settlement Approvers** tab.
2. Click `Add User` to assign approvers.
     
     ![wholesale_settlements](../settlements/images/settlement_approvers.png)

3. Move users from **Available(s)** to **Selected** using the forward arrow `(❯)`.
4. To remove an approver, move the user back using the backward arrow `(❮)`
     
     ![wholesale_settlements](../settlements/images/select_approvers.png)

    !!! note
        Only assigned users can review or approve settlements at this specific status level.

    **Result:** Approvers are assigned and can review or approve settlements at this stage.

### Step 4: Verify the configuration

After executing the report, confirm that the new **Settlement Status Name** appears in the status list and that the selected **Settlement Types** and **Flow Order** align with the defined workflow requirements.

If **Needs Approval** is enabled, verify the approval settings, ensure distribution and backward movement rules function as expected, and confirm that the assigned approvers can access and approve settlements at this status.

## Key points

- Controls the end-to-end settlement workflow lifecycle.
- Defines approval checkpoints and authorized approvers.
- Determines when settlements can be distributed, reverted, or skipped.
- Impacts audit trail, compliance governance, and operational transparency.
- Ensures structured movement from draft to approved and finalized settlement stages.

## Summary

The **Settlement Status Definition** screen enables structured control over the settlement workflow lifecycle. By defining status sequences, workflow rules, and approval assignments, organizations ensure settlements move through a transparent, auditable, and compliant review process.

Proper configuration strengthens governance, improves operational efficiency, and supports accurate settlement processing across wholesale and retail modules.

---
<!-- 
## Prerequisites

Before working on the **Settlement status definition** screen, ensure the following prerequisites are met: 

- Ensure the **nGenue** application is installed and use valid login credentials to log into the application.
- Configure the user permissions including [**User type**](../system_configuration/security_group/user_types.md), [**Security user**](../system_configuration/security_group/security_user_configuration.md), [**Security group**](../system_configuration/security_group/security_group_configuration.md), [**Security assign user**](../system_configuration/security_group/security_group_assign_users.md), and [**Security assign permissions**](../system_configuration/security_group/security_group_assign_permissions.md) in their respective screens to enable access to the **Settlement status definition** screen.
- Ensure the [**Deal management**](../deal_management/types_of_deal/physical_deal.md), [**Pipeline**](../etrm/configure_pipeline_scheduling.md), [**Counterparty**](../getting_started/counterparty/create_counterparty.md) and [**Chart of accounts**](../system_configuration/configure_chart_of_accounts.md) are properly configured and active.
- Ensure the [**rate schedules**](../ldcs/ldcs_rider/configure_ldcs_riders.md) are defined and related [**billing**](../data_management/billing_generation/configure_billing_generation.md) and **pricing** data has been finalized.

---

## Procedure to settlement status

### Step 1: Navigate to Settlement status definition screen

1. Log in to the **nGenue** application.
2. Click the **Search** icon and enter **Settlement status definition** in the search bar.
3. Double-click **Settlement status definition** to open respective screen.

    ![wholesale_settlements](../settlements/images/settlement_status_definition_nav.png)

4. **Settlement status definition (Settlements)** screen has two sections:
   
    1. **Status selection**: Displays all existing settlement statuses configured in the system. Use this section to view, create and manage settlement status record. 
    1. **Status configuration**: Provides detailed setup and configuration options for each selected settlement status. This section includes the following tabs:
        
        1. **Configuration**: Defines general properties such as status name, flow order, description, and workflow rules.
        1. **Settlement approvers**: Assigns users who are authorized to review and approve settlements at this particular status level.

            ![wholesale_settlements](../settlements/images/settlement_status_def_screen.png)

### Step 2: Configure settlement status

1. Click the **Add a settlement status** record icon to configure settlement status.

    ![wholesale_settlements](../settlements/images/settlement_status_def_screen.png)

2. Complete the required fields mentioned in the table below:

    | Fields | Description |
    |------------|------------|
    | ID | Unique identifier for the settlement status.  |
    | Settlement status name | Specifies the display name of the settlement status in workflows. |
    | Flow order | Determines the sequence in which this status appears in the settlement process. |
    | Description and work flow notes | Provides internal notes or detailed explanation about the purpose of this status. |

    *Status is applicable for*

    | Fields | Description |
    |------------|------------|
    | Physical settlements | Applies this status to physical settlement transactions. |
    | Pipeline settlements | Enables use of this status for pipeline settlement workflows. |
    | Brokerage settlements | Applies this status to brokerage-related settlements. |
    | Financial instrument settlements | Enables this status for financial instrument settlements such as swaps or futures. |
    | Applies to detail records only | Restricts the status to detailed line-level records within settlements. |

    *Work flow rules*

    | Fields | Description |
    |------------|------------|
    | Is default initial status | Defines this as the first status in the settlement workflow. |
    | Status can be skipped | Allows the workflow to bypass this status if needed. |
    | Settlement status can be set backwards on or prior to this status | Permits reverting settlements to this status when required. |
    | Settlement can be distributed on or after this status | Enables settlement distribution once this status is reached. |
    | Settlement PDF document has been created | Indicates that the settlement report or PDF has been generated. |
    | Status when settlement is sent | Specifies the status automatically applied when the settlement is sent. |
    | Needs approval | Marks whether this status requires approval from designated approvers. |

3. Click **Save changes to current settlement status** icon to apply the changes.

    ![wholesale_settlements](../settlements/images/settlement_status_config.png)


### Step 3: Configure settlement approvers

1. In the **Settlement approvers** section, click the **Add user** icon to assign approvers for the settlement status.

    ![wholesale_settlements](../settlements/images/settlement_approvers.png)

2. Select the user from the **Available(s)** users, then click the forward arrowhead (**❯**) icon to move them to **Selected** users section.
3. To remove an approver, click the backward arrowhead (**❮**) icon to move back selected user to **Available** user.

    ![wholesale_settlements](../settlements/images/select_approvers.png)

4. Only the users assigned in this section will have access to approve and review settlements at this specific status level. 

---

## Summary

The **Settlement status definition** screen allows configuration of settlement workflow stages, rules, and approval assignments essential for accurate and controlled wholesale settlement processing. By defining appropriate statuses and approvers, the organization ensures that all settlements move through a transparent, auditable, and compliant review process.

---
  -->