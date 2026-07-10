# Configure settlement type

A settlement item type defines the category of settlement transactions within the system, such as physical, financial, brokerage, or transportation settlements. Proper configuration ensures transactions are accurately categorized, accounted for, and reflected in financial postings.

Correct setup directly impacts settlement processing, reporting, and integration with the **General Ledger (GL)**.

## Prerequisites

Before you configure settlement item type, ensure that:
    
 - You have permission to add or modify records in the **Settlement Item Type** screen.
 - Required [Deal Management](../../deal_management/types_of_deal/physical_deal.md), [Pipeline](../../etrm/configure_pipeline_scheduling.md), [Counterparty](../../getting_started/counterparty/create_counterparty.md), [Chart Of Accounts](../../system_configuration/configure_chart_of_accounts.md), [Rate Schedules](../../ldcs/ldcs_rider/configure_ldcs_riders.md), [Billing](../../data_management/billing_generation/configure_billing_generation.md), and [Pricing](../../pricing/configure_pricing.md) configurations are properly set up.

## Procedure to configure settlement type

### Step 1: Access the settlement item type screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Settlement Item Type_ in the search bar.
4. Select **Settlement Item Type** from the results.
 
     ![wholesale_settlements](../settlements/images/settlement_item_type_nav.png)

5. The screen contains two sections:
    - **Settlement Item Types** – Define, edit, or delete settlement type records and accounting attributes.
    - **Default Instrument Settlement Item Types** – Assign default buy or sell settlement types for each instrument.
     
         ![wholesale_settlements](../settlements/images/settlement_item_type_screen.png)

### Step 2: Add or edit settlement item type

1. Click:
     - `Insert Record (+)` to create a new record, or
     - `Edit Record (⏶)` to modify an existing record.

2. Complete the required fields:

    | Fields               | Description                                                           |
    | -------------------- | --------------------------------------------------------------------- |
    | Type ID              | Unique identifier automatically assigned to the settlement item type. |
    | Settlement Type Name | Name of the settlement type displayed in selection lists and reports. |
    | Description          | Additional details describing the purpose or usage.                   |
    | Sorting              | Defines the display order in dropdown lists.                          |
    | Reserved             | Indicates whether the settlement type is system-reserved.             |
    | DR Account           | Debit account used for settlement postings.                           |
    | CR Account           | Credit account used for settlement postings.                          |

3. Click `Post Edit (✓)` to save or `Cancel Edit (☓)` to discard changes.
4. To delete a record, select it and click `Delete Record (-)`.
 
     ![wholesale_settlements](../settlements/images/settlement_item_type.png)

### Step 3: Set default instrument settlement type

In the **Default Instrument Settlement Item Types** section, click `Edit Record (⏶)`.

Configure the following fields:

| Fields                       | Description                                                       |
| ---------------------------- | ----------------------------------------------------------------- |
| Instrument                   | Instrument code associated with the settlement type.              |
| Instrument Name              | Descriptive name of the instrument.                               |
| Code                         | Internal system code for tracking and integration.                |
| Default Buy Settlement Type  | Default settlement type for buy-side transactions.                |
| Default Sell Settlement Type | Default settlement type for sell-side transactions.               |
| Broker Fee                   | Indicates whether broker fees apply during settlement processing. |

3. Double-click the `Default Buy Settlement Type` or `Default Sell Settlement Type` field and select the appropriate value.
4. Click `Post Edit (✓)` to save or `Cancel Edit (☓)` to discard changes.
 
     ![wholesale_settlements](../settlements/images/default_settlement_item_type.png)

### Step 4: Verify the configuration

After executing the report, confirm that the new or updated **Settlement Type Name** appears in the list and that the DR Account and CR Account are correctly assigned.

Then verify that the default buy and sell settlement types are properly mapped to instruments, confirm broker fee settings (if applicable), and ensure the settlement type is available for downstream settlement and billing processes.

## Key points 

- Define settlement item types to categorize settlement transactions such as physical, financial, brokerage, or transportation.
- Ensure accurate accounting by mapping each settlement type to the correct debit (DR) and credit (CR) accounts.
- Support proper settlement processing, reporting, and General Ledger (GL) integration through correct configuration.
- Maintain financial accuracy by aligning settlement types with deal, billing, and pricing structures

## Summary

Configuring settlement item types ensures accurate categorization and automated accounting of settlement transactions. By linking settlement types to appropriate debit and credit accounts and assigning default types at the instrument level, the system supports consistent posting to the General Ledger, improves reporting accuracy, and streamlines settlement reconciliation.

---


<!-- 
## Prerequisites

Before working on the **Settlement item type** screen, ensure the following prerequisites are met: 

- Ensure the **nGenue** application is installed and use valid login credentials to log into the application.
- Configure the user permissions including [**User type**](../system_configuration/security_group/user_types.md), [**Security user**](../system_configuration/security_group/security_user_configuration.md), [**Security group**](../system_configuration/security_group/security_group_configuration.md), [**Security assign user**](../system_configuration/security_group/security_group_assign_users.md), and [**Security assign permissions**](../system_configuration/security_group/security_group_assign_permissions.md) in their respective screens to enable access to the **Settlement item type** screen.
- Ensure the [**Deal management**](../deal_management/types_of_deal/physical_deal.md), [**Pipeline**](../etrm/configure_pipeline_scheduling.md), [**Counterparty**](../getting_started/counterparty/create_counterparty.md) and [**Chart of accounts**](../system_configuration/configure_chart_of_accounts.md) are properly configured and active.
- Ensure the [**rate schedules**](../ldcs/ldcs_rider/configure_ldcs_riders.md) are defined and related [**billing**](../data_management/billing_generation/configure_billing_generation.md) and **pricing** data has been finalized.

---

## Procedure to configure settlement item type

### Step 1: Navigate to Settlement item type screen

1. Log in to the **nGenue** application.
2. Click the **Search** icon and enter **Settlement item type** in the search bar.
3. Double-click **Settlement item type** to open the respective screen.

    ![wholesale_settlements](../settlements/images/settlement_item_type_nav.png)

4. **Settlement item type (System configuration)** screen has two sections:
     
     1. **Settlement item types**: This section allows to define, edit, or delete settlement item type records and their accounting attributes.
     1. **Default instrument settlement item types**: This section allows to assign default buy or sell settlement types for each instrument to ensure consistent categorization in settlement processing.

        ![wholesale_settlements](../settlements/images/settlement_item_type_screen.png)

### Step 2: Configure Settlement item type

**Add or edit settlement item type record**

1. Click **Insert record** (+) icon to add a new settlement item type or **Edit record** (⏶) icon to modify the existing settlement item type record. 
2. Complete the required fields mentioned in the table below:

    | Fields | Description |
    |------------|------------|
    | Type ID | It is a unique identifier automatically assigned to the settlement item type.  |
    | Settlement type name | Specify the name for the settlement type. This label appears in selection lists and reports to help identify the specific settlement category. |
    | Description | Provide additional details about the settlement type’s purpose or usage for reference. |
    | Sorting | Define the display order of settlement types in dropdowns or selection lists. |
    | Reserved | Indicates whether the settlement type is system-reserved and cannot be modified or deleted. Reserved types are typically used for core settlement functions. |
    | DR account | Specify the debit account where debit postings related to this settlement type will be recorded. |
    | CR account | Specify the credit account used for posting settlement transactions in the GL. |

3. Click **Post edit** (✓) to save the record or **Cancel edit** (☓) to discard the changes.

    ![wholesale_settlements](../settlements/images/settlement_item_type.png)

**Delete settlement item type record**

Click **Delete record** (-) to remove the selected settlement item type from the records.

### Step 3: Set default instrument settlement item type

1. Click **Edit record** (⏶) to set default buy or sell settlement item type for given instrument.
2. The following fields are available for each line item in the **Default instrument settlement item type** section:

    | Fields | Description |
    |------------|------------|
    | Instrument | The instrument code associated with the settlement type. It identifies the market instrument used for settlement calculations and reporting. |
    | Instrument name |  Descriptive name of the instrument. |
    | Code | Internal system code identifying the instrument. This code is used for tracking, integration, and data mapping within the nGenue application. |
    | Default buy settlement type | Specifies the default settlement type automatically applied to all buy-side transactions associated with the instrument which ensures consistency in settlement handling and reduces manual configuration. |
    | Default sell settlement type | Specifies the default settlement type automatically applied to all sell-side transactions for the instrument which helps maintain alignment with counterparty and contractual settlement requirements. |
    | Broker fee |  Indicates whether the broker fee is applicable to the instrument during settlement processing. If enabled, the system includes broker-related charges in the final settlement calculation. |

3. Double-click the **Default buy settlement type** or **Default sell settlement type** field, and select the appropriate buy-side or sell-side settlement type from the dropdown list to set the default settlement type for buy-side or sell-side transactions.
4. Click **Post edit** (✓) to save the configuration or **Cancel edit** (☓) to discard the changes.

    ![wholesale_settlements](../settlements/images/default_settlement_item_type.png)

---

## Summary
 
Configuring settlement item types ensures consistent and accurate categorization of settlement transactions within the wholesale and financial modules of nGenue. By linking each settlement item type to its corresponding debit and credit accounts and associating default types with instruments, the system supports automated accounting, accurate reporting, and streamlined settlement reconciliation.

--- -->
