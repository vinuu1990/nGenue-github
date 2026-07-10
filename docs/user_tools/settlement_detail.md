# Review settlement detail

A **Settlement Detail** represents the individual calculated or manually adjusted financial components that make up a settlement. These records capture volumes, prices, charges, and adjustments generated from nominations, deliveries, imbalances, rate applications, and contractual terms. Settlement details directly impact billing accuracy, as they roll up into settlement summaries and invoices.

These records are used throughout the settlement lifecycle to validate calculations, reconcile discrepancies, apply manual adjustments, and audit billing outcomes. They support downstream processes such as invoicing, cashouts, financial reporting, and dispute resolution. Reviewing settlement details ensures that all charges applied to counterparties are transparent, accurate, and traceable back to operational data.

---

## Prerequisites

Before you configure settlement detail, ensure that:

- You have permission to add or modify records in the **Settlement Detail** screen 
- Required [Deal management](../deal_management/types_of_deal/physical_deal.md), [Pipeline](../etrm/configure_pipeline_scheduling.md), [Counterparty](../getting_started/counterparty/create_counterparty.md) and [Chart of accounts](../system_configuration/configure_chart_of_accounts.md), [Settlement Status Definition (Settlements)](../etrm/settlements/settlement_status_definition.md), [Rate Schedules](../getting_started/configure_rates_tariffs.md), [Billing](../prospect_quote_engine/billing_configuration.md), and [Pricing](../pricing/configure_pricing.md) configurations are properly set up
 
<!-- - Configure the user permissions including [**User type**](../system_configuration/security_group/user_types.md), [**Security user**](../system_configuration/security_group/security_user_configuration.md), [**Security group**](../system_configuration/security_group/security_group_configuration.md), [**Security assign user**](../system_configuration/security_group/security_group_assign_users.md), and [**Security assign permissions**](../system_configuration/security_group/security_group_assign_permissions.md) in their respective screens to enable access to the **Settlement Detail (User Tools)** screen. -->

---

## Procedure to review settlement detail

### Step 1: Access the Settlement Detail screen
1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Settlement detail_ in the search bar.
4. Select `Settlement Detail` from the results.

     ![settlement detail](../etrm/images/settlement_detail.png)

5. The screen contains two sections:
    - **Settlement Detail Query** – Used to filter and retrieve settlement records.
    - **Settlement Detail Records** – Displays the settlement detail results.
         
         ![settlement detail](../etrm/images/settlement_detail_1.png)

### Step 2: Load settlement detail records

1. In the **Settlement Detail Query** section, complete the required fields:

    | Field              | Description                                                                 |
    | ------------------- | --------------------------------------------------------------------------- |
    | Pipeline            | Select the pipeline associated with the settlement activity.                |
    | Counterparty        | Select the counterparty for whom settlement details were generated.         |
    | GL Month-Year       | Specify the accounting month and year posted to the General Ledger.         |
    | Settlement Category | Select the settlement classification used to group settlement items. <br> **Unsettled**: Settlement records that are calculated but not yet finalized or posted for billing and financial processing. <br> **Settled**: Settlement records that have been finalized, approved, and posted for billing and financial reporting.     |
    | Location(s)         | Select the pipeline location(s) associated with the settlement charges.     |
    | Deal # (s)          | Enter deal identifiers to filter settlement details tied to specific deals. |
    | Flow Month-Year     | Specify the operational flow month and year being settled.                  |

2. Click `Load Settlement Records` to retrieve records.
3. The results are displayed in the **Settlement Detail Records** section.
     
     ![settlement detail](../etrm/images/settlement_detail_2.png)

     **Result:** Settlement detail records are loaded and available for review.

### Step 3: Review settlement detail records

1. Review records in the **Settlement Detail Records** section.
2. The following fields are displayed:

<!-- The **Settlement Detail Records** section displays the following fields: -->

| Field                 | Description                                                              |
| ---------------------- | ------------------------------------------------------------------------ |
| Detail ID              | Unique identifier for the settlement detail record.                      |
| Settlement #           | Settlement batch or header identifier linked to the detail.              |
| Settlement Item Type   | Type of charge or credit applied.                                        |
| Deal ID                | Deal identifier associated with the settlement record.                   |
| Nom ID                 | Nomination identifier associated with the settled volume, if applicable. |
| PIPELINE_CHARGE_DEF_ID | Pipeline charge definition used to calculate the settlement amount.      |
| Description            | Descriptive explanation of the settlement detail.                        |

![settlement detail](../etrm/images/settlement_detail_3.png)

!!!note
    You can sort, filter, or select individual records to validate calculations, quantities, and pricing logic.

**Result:** Settlement detail records are reviewed and validated for accuracy.
 

### Step 4: Add or adjust settlement detail (if required)

In the **Settlement Detail Records** section, use the icons in the vertical toolbar to manage records. Select one of the following actions to:

- `Add A New Settlement Detail`: Creates a manual settlement adjustment record.
- `Edit Settlement Detail`: Modify an existing record
- `Delete Settlement Detail`: Permanently removes the selected settlement detail record. <br>
     
     ![settlement detail](../etrm/images/settlement_detail_4.png)

#### Add a new settlement detail

1. Click `Add A New Settlement Detail`.
2. Complete the required fields in the **Add Manual Settlement Adjustment** screen:

##### General information

| Field               | Description                                                 |
| -------------------- | ----------------------------------------------------------- |
| ID                   | System-generated identifier for the adjustment.             |
| Date/Time Created    | Date and time the adjustment is created.                    |
| Created By           | User who created the settlement adjustment.                 |
| Settlement Source    | Source of the settlement entry.                             |
| GL Month-Year        | GL month and year to which the adjustment applies.          |
| Settlement Type      | Type of settlement adjustment being applied.                |
| Counterparty         | Counterparty impacted by the adjustment.                    |
| Flow Month-Year      | Flow month and year to which the adjustment applies.        |
| Settlement Item Type | Category of charge or credit being adjusted. <br> **Physical Sale**: Revenue generated from the sale of physical commodities delivered to a counterparty. <br> **Physical Purchase**: Cost incurred from purchasing physical commodities received from a counterparty. <br> **Pipeline Charges**: Fees applied for transportation, storage, or related services provided by the pipeline. <br> **Broker Fees**: Charges paid to brokers for facilitating trades or contractual agreements. <br> **Futures Sale**: Proceeds from selling futures contracts as part of hedging or trading activities. <br> **Futures Buy**: Cost incurred from purchasing futures contracts for hedging or trading purposes. <br> **Swap Buy**: Payments made under a swap agreement where the position is to receive pricing benefits. <br> **Swap Sell**: Payments received under a swap agreement where the position is to provide pricing terms. <br> **Fees**: Miscellaneous service or administrative charges applied as part of the settlement. **Triggers**: Conditional settlement adjustments applied when predefined contractual or operational thresholds are met.**Production Purchase**: Cost associated with acquiring produced volumes directly from production sources.   |
| Volume               | Volume associated with the adjustment, if applicable.       |
| Price                | Unit price used to calculate the amount.                    |
| Amount               | Total settlement amount.                                    |
| Detailed Description | Explanation describing the reason for the adjustment.       |
| Manual Entry Note    | Internal note explaining why the manual entry was required. |
| Other Cal Desc       | Additional calculation context or reference information.    |
| Volume Cal Desc      | Calculation details related to volume. |
| Price Cal Desc       | Calculation details related to price. |

##### Manual Deal Adjustment Information

| Field               | Description                                                 |
| -------------------- | -----------------------------------------------------------|
| Deal ID | Select the deal associated with this adjustment. |
| Supply Tier ID | Select the supply tier linked to the deal. |
| UOM | Select the unit of measure for the volume. |
| Supply Expense ID | Select the related supply expense category. |
| Swap or Future | Select whether the adjustment applies to a swap or future. |
| Swap ID | Select the swap contract linked to this adjustment. |
| Future ID | Select the futures contract linked to this adjustment. |

##### Manual Pipeline Adjustment Information
        
| Field               | Description                                                 |
| -------------------- | ----------------------------------------------------------- |
| Pipeline Charge Def | Select the pipeline charge definition for this adjustment. |
| Nomination ID | Select the nomination associated with this pipeline adjustment. |
| Pipeline Transport Agmt ID | Select the related pipeline transportation agreement. |
| Pipeline Storage Contract ID | Select the related storage contract, if applicable. |
| Pipeline Charge ID | Select the specific pipeline charge being adjusted. |
| Pipeline Rate Schedule | Select the applicable pipeline rate schedule. |

3. Click `Accept` to save the record.

**Result:** Manual settlement detail is created and saved successfully.

### Step 5: Verify the configuration

1. Confirm that:

   - Settlement Item Type, Volume, Price, and Amount are accurate  
   - GL Month-Year and Flow Month-Year are correctly assigned  
   - Manual adjustments are properly documented  
   - Totals reconcile with the settlement header  

2. Resolve any discrepancies if required.

   **Result:**  
   Settlement detail configuration is verified and aligned with contract and financial requirements.

<!-- After reviewing or adjusting records, confirm that the **Settlement Item Type, Volume, Price,** and **Amount** align with the contract terms and that the correct **GL Month-Year** and **Flow Month-Year** are applied.

Ensure you document all manual adjustments in **Detailed Description** and **Manual Entry Note**, and verify that the totals reconcile with the related settlement header. -->

## Key points

- Settlement detail records drive the financial accuracy of settlement invoices.
- Manual adjustments must be clearly documented for audit traceability.
- Incorrect GL or Flow Month-Year selection may impact financial reporting.
- Detail-level validation prevents downstream billing disputes.
- All settlement summaries are derived from these underlying detail records.

## Summary

The **Settlement Detail** screen provides detailed visibility into the financial components that form wholesale settlements. By reviewing and validating settlement detail records, users ensure billing accuracy, financial integrity, and operational transparency.

Proper management of settlement details strengthens reconciliation processes, supports audit readiness, and ensures that settlement amounts accurately reflect contractual and operational data.







<!-- 


## Procedure to review settlement details

### Step 1: Navigate to the Settlement Detail (User Tools) screen

1. Log in to **nGenue** application.
2. Click the **Search** icon and enter *Settlement Detail* in the search bar.
3. Double-click **Settlement Detail** to open the respective screen. 

4. In **Settlement Detail (User Tools)** screen consists of two sections:

    1. **Settlement Detail Query**
    1. **Settlement Detail Records**

### Step 2: Review settlement details

The following table lists the icons available on the **Settlement Detail Records** section and their respective functions:
 
| Icons | Icon name | Description |
| ------ | ----------- | ------------ |
| ![Add Record](../getting_started/images/icons/add_record_icon.png) | Add a new settlement detail | Opens a form to manually create a settlement adjustment record. |
| ![Edit Record](../getting_started/images/icons/edit_record_icon.png) | Edit settlement detail | Opens the selected settlement detail record for modification. |
| ![Delete](../getting_started/images/icons/delete_icon.png) | Delete settlement detail | Permanently removes the selected settlement detail record. |

#### Load settlement records

1. Complete the Field available in the **Settlement Detail Query** section to retrieve settlement details.

    | Field | Description |
    |------------|------------|
    | Pipeline | Select the pipeline associated with the settlement activity being reviewed. |
    | Counterparty | Select the counterparty for whom settlement details were generated. |
    | GL Month-Year | Specify the accounting month and year in which the settlement is posted to the general ledger. |
    | Settlement category | Select the settlement classification used to group settlement items. |
    | Location(s) | Select the pipeline location(s) associated with the settlement charges. |
    | Deal # (s) | Enter deal identifiers to filter settlement details tied to specific deal. |
    | Flow Month-Year | Specify the flow month and year for which operational volumes were settled. |

2. Click **Load Settlement Records** to retrieve settlement details based on the selected criteria.
3. After completing the query, the settlement records are displayed in the **Settlement Detail Records** section with the following fields:

    | Field | Description |
    |------------|------------|
    | Detail ID | Displays the unique identifier for the settlement detail record. |
    | Settlement # | Displays the settlement batch or header identifier associated with the detail record. |
    | Settlement item type |Displays the type of charge or credit applied  |
    | Deal ID | Displays the deal identifier linked to the settlement record. |
    | NOM ID | Displays the nomination identifier associated with the settled volume, if applicable. |
    | Pipeline_charge_def_ID | Displays the pipeline charge definition used to calculate the settlement amount. |
    | Description | Displays a descriptive explanation of the settlement detail. |

#### Add a settlement detail record

1. Click the **Add a new settlement detail** icon.
2. Complete the available Field in the **Add Manual Settlement Adjustment** screen as mentioned in the table below:

    | Field | Description |
    |------------|------------|
    | ID | Specifies the system-generated identifier for the manual settlement adjustment. |
    | Date/Time created | Specify the date and time when the settlement adjustment is created. |
    | Created by | Specify the user who created the settlement adjustment. |
    | Settlement source | Select the source of the settlement entry, indicating how the record was generated. |
    | Settlement type | Select the type of settlement adjustment being applied. |
    | Counterparty | Select the counterparty impacted by this settlement adjustment. |
    | Flow Month-Year | Specify the flow month and year to which the adjustment applies. |
    | Settlement item type | Select the category of charge or credit being adjusted. |
    | Volume | Enter the volume associated with the settlement adjustment, if applicable. |
    | Price | Enter the unit price used to calculate the settlement amount. |
    | Amount | Indicate the total settlement amount based on volume and price. |
    | Detailed description | Enter a detailed explanation describing the reason for the adjustment. |
    | Manual entry note | Enter internal notes explaining why the manual settlement was required. |
    | Other cal desc | Enter additional calculation context or reference information. |

3. Click **Accept** to save the settlement detail.

---

## Summary

The **Settlement Detail** screen provides visibility into the individual financial components that drive settlements and billing in nGenue. By reviewing and managing settlement detail records, helps to validate calculations, apply necessary adjustments, and ensure billing accuracy before invoices are generated. Proper maintenance of settlement details supports financial integrity, audit readiness, and transparent reconciliation between operational activity and financial outcomes.

--- -->