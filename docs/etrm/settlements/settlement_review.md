# Review settlements

A settlement represents the final financial reconciliation stage of a transaction, where obligations between counterparties are calculated based on agreed quantities, pricing structures, rate schedules, and contractual terms.

The **Settlement Review** screen helps validate calculated settlement results before approval, distribution, or General Ledger posting. It serves as the primary verification workspace for reviewing settlement records, validating line-level calculations, confirming accounting attributes, and auditing status transitions to ensure operational accuracy and compliance.

---

## Prerequisites

Before you review settlements, ensure that:

- You have permission to add or modify records in the **Settlement Review** screen 
- Required [Deal management](../../deal_management/types_of_deal/physical_deal.md), [Pipeline](../../etrm/configure_pipeline_scheduling.md), [Counterparty](../../getting_started/counterparty/create_counterparty.md) and [Chart of accounts](../../system_configuration/configure_chart_of_accounts.md), [Settlement Status Definition (Settlements)](../../etrm/settlements/settlement_status_definition.md), [Rate Schedules](../../getting_started/configure_rates_tariffs.md), and [Billing](../../prospect_quote_engine/billing_configuration.md), configurations are properly set up

<!-- 
- Ensure the **nGenue** application is installed and use valid login credentials to log into the application.
- Configure the user permissions including [**User type**](../system_configuration/security_group/user_types.md), [**Security user**](../system_configuration/security_group/security_user_configuration.md), [**Security group**](../system_configuration/security_group/security_group_configuration.md), [**Security assign user**](../system_configuration/security_group/security_group_assign_users.md), and [**Security assign permissions**](../system_configuration/security_group/security_group_assign_permissions.md) in their respective screens to enable access to the **Settlement review** screen.
- Ensure the [**Deal management**](../deal_management/types_of_deal/physical_deal.md), [**Pipeline**](../etrm/configure_pipeline_scheduling.md), [**Counterparty**](../getting_started/counterparty/create_counterparty.md) and [**Chart of accounts**](../system_configuration/configure_chart_of_accounts.md) are properly configured and active.
- Ensure the required [**settlement statuses**](../settlements/settlement_status_definition.md) and [**rate schedules**](../ldcs/ldcs_rider/configure_ldcs_riders.md) are defined.
- Ensure related [**billing**](../data_management/billing_generation/configure_billing_generation.md) and **pricing** data has been finalized. -->
 
## Procedure to review settlements

### Step 1: Access the Settlement Review screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Settlement review_ in the search bar.
4. Select **Settlement review** from the results.
     
     ![wholesale_settlements](../settlements/images/settlement_review_nav.png)

5. The screen contains four sections:

     - **Settlement Review Query** – Defines filter criteria to retrieve settlement records.
     - **Settlement Records** – Displays settlement-level summary information.
     - **Settlement Details** – Shows line-level calculation breakdown.
     - **Settlement Audit** – Provides status change and approval history. 
         
         ![wholesale_settlements](../settlements/images/settlement_review.png)

### Step 2: Load settlement records

1. Enable and complete the required query fields before retrieving settlement records in **Settlement Review Query** section.

    | Fields        | Description          |
    | ----------------- | ----------------|
    | Settlement Type           | Select the category of settlement to be processed. Options include physical deal activity, pipeline activity, financial deal activity, broker fee, production deal activity, or physical NG - option. |
    | Flow Month                | Select the month and year for which the settlement applies.     |
    | [Pipeline](../../getting_started/pipeline.md) | Select the pipeline associated with the deal.      |
    | Location                  | Choose the physical or contractual delivery location associated with the settlement.  |
    | Transport Agmt(s)    | Select the associated transport contract defining transportation terms and rates.     |
    | Storage Contract          | Select the related storage agreement, if applicable.   |
    | Rate Schedule             | Specify the rate schedule used to calculate settlement charges.   |
    | [Counterparty](../../getting_started/counterparty/counterparty.md) | Select the counterparty involved in the transaction.    |
    | Counterparty Agreement(s) | Link the settlement to applicable commercial agreements.   |
    | Deal #(s)                 | Provide the deal number associated with the settlement.   |

2. Click `Load Settlement Records` to retrieve results based on the selected criteria.
     
     ![wholesale_settlements](../settlements/images/load_settlement_review.png)

     **Result:** Settlement records are loaded based on selected filters and ready for review.

---

### Step 3: Review settlement records

After loading results, review settlement data across the following sections: 

![wholesale_settlements](../settlements/images/settlement_record_review.png)


#### Settlement Records

The **Settlement Records** section displays settlement-level entries matching the selected query criteria. Each record represents a summarized settlement instance including counterparty information, payment data, accounting attributes, and workflow status.

| Fields                  | Description                                                            |
| ---------------------------- | ---------------------------------------------------------------------- |
| Settle Status                | Displays the current processing status of the settlement.              |
| Counterparty Name            | Specifies the name of the counterparty.                                |
| Cp                           | Short code representing the counterparty.                              |
| Settlement Id                | Unique system-generated identifier for the settlement.                 |
| Settlement Suffix            | Distinguishes multiple settlements under the same ID.                  |
| Supplier Id                  | Identifier linking the settlement to the supplier entity.              |
| Counterparty Contract Id     | Internal reference ID for the governing contract.                      |
| Pipeline Id                  | Identifier of the associated pipeline.                                 |
| Pipeline Transport Agmt Id   | Transport agreement ID used in settlement calculation.                 |
| Broker Id                    | Identifier for the broker involved, if applicable.                     |
| Settlement Status Id         | System ID mapped to the configured settlement status.                  |
| Totalamount                  | Total calculated settlement amount including adjustments.              |
| Payment Info                 | Displays payment method or terms.                                      |
| Recipient Address            | Address where settlement documents or payments are sent.               |
| PO Number                     | Purchase Order number associated with the settlement.                  |
| Paid Amount                   | Amount paid against the settlement total.                              |
| Due Date                      | Due date for payment.                                                  |
| Paid Date                     | Date when payment was completed.                                       |
| Date Created                   | Timestamp when the settlement was created.                             |
| Created By                   | User who created the settlement record.                                |
| Sent Date                    | Date the settlement was sent to the counterparty.                      |
| Eft Account Id               | Identifier for the Electronic Funds Transfer account used for payment. |
| Document Path                | File path to the stored settlement document.                           |
| Gl Month                     | General Ledger posting month.                                          |
| Gl Year                      | General Ledger posting year.                                           |
| Marketer Id                  | Identifier for the marketer responsible for the deal.                  |
| Settlement Source            | Source module that generated the settlement.                           |
| Pipeline Storage Contract Id | Storage contract reference ID.                                         |
| Pipeline Rate Schedule Id    | Rate schedule ID used in calculation.                                  |
| Employeeid                   | Employee responsible for managing the settlement.                      |
| Outside Consultant Id        | Identifier for external consultant involvement.                        |
| Settlement Date              | Effective date of the settlement.                                      |
| Trx Type                     | Transaction type such as Buy, Sell, Fee, or Adjustment.                |
| Settlement Group             | Grouping identifier for reporting or batch processing.                 |
| Pipeline Id 1                | Secondary pipeline reference if applicable.                            |
| Name                         | Descriptive title of the settlement record.                            |


#### Settlement Details

The **Settlement Details** section presents line-level breakdown for the selected settlement record. Each line represents a pricing component, volume calculation, adjustment, or charge contributing to the total settlement value.

| Fields                    | Description                                            |
| ------------------------------ | ------------------------------------------------------ |
| Settle Status                  | Displays the current settlement processing status.     |
| Item Type Name                 | Classification of the settlement item.                 |
| Counterparty Name              | Counterparty associated with the settlement line.      |
| Cp                             | Short code for the counterparty.                       |
| Deal #                         | Unique deal identifier.                                |
| Tierorder                      | Pricing or volume tier sequence.                       |
| Settlement Id                  | Parent settlement identifier.                          |
| Detail Description             | Description of the settlement line item.               |
| Volume                         | Quantity associated with the item.                     |
| Price                          | Unit rate applied.                                     |
| Amount                         | Calculated value (Volume × Price).                     |
| Volume Calc Desc               | Explanation of volume calculation.                     |
| Price Component Description    | Description of price components.                       |
| Price Calc Desc                | Explanation of final price determination.              |
| Other Calc Desc                | Additional calculation notes.                          |
| Del Year                       | Delivery year.                                         |
| Del Month                      | Delivery month.                                        |
| Gl Year                        | General Ledger posting year.                           |
| Gl Month                       | General Ledger posting month.                          |
| Dt Created                     | Record creation timestamp.                             |
| Created By                     | User who created the detail record.                    |
| Is Manual Entry                | Indicates if the record was manually entered.          |
| Manual Entry Note              | Notes for manual overrides.                            |
| Supplier Id                    | Supplier identifier.                                   |
| Counterparty Contract Id       | Contract reference ID.                                 |
| Nom Settled Pipe Charge Ppa Id | Nomination or PPA reference ID.                        |
| Supply Deal Id                 | Related supply deal identifier.                        |
| Supplydeal Ppa Id              | Prior Period Adjustment reference ID.                  |
| Pipeline Charge Def Id         | Pipeline charge definition identifier.                 |
| Nomination Id                  | Nomination record reference.                           |
| Pipeline Transport Agmt Id     | Transport agreement ID.                                |
| Settlement Item Type Id        | Configured settlement item type ID.                    |
| Settlement Detail Id           | Unique detail line ID.                                 |
| Pipeline Storage Contract Id   | Storage contract reference.                            |
| Pipeline Rate Schedule Id      | Rate schedule identifier.                              |
| Settlement Source              | Origin module such as Wholesale, Retail, or Brokerage. |
| Parent Deal Id                 | Parent deal reference ID.                              |
| Parent Detail Date             | Date of the parent detail record.                      |
| Supplytierid                   | Supply contract tier identifier.                       |
| Sub Detail Id                  | Sub-detail record identifier.                          |
| Sub Detail Table               | System table reference for sub-detail.                 |
| Supplyexpenseid                | Supply expense record identifier.                      |
| Supplydeal Trigger Id          | Trigger condition identifier.                          |
| Swap Id                        | Swap transaction reference ID.                         |
| Futuresid                      | Futures contract reference ID.                         |
| Pipeline Charge Id             | Pipeline charge instance reference.                    |
| Settlement Group               | Reporting or batch grouping identifier.                |
| Pipeline Id                    | Pipeline associated with the detail.                   |
| Name                           | Descriptive label of the settlement line item.         |

!!!note
     Ensure volume, price, and calculation logic align with contract terms and rate schedules.


#### Settlement Audit

The **Settlement Audit** section maintains a complete audit trail of settlement status transitions, approvals, and updates. It ensures transparency, traceability, and compliance by recording each status change along with the responsible user and timestamp.

| Fields                           | Description                                    |
| -------------------------------- | ---------------------------------------------- |
| Settlement Status Approval Audit | Unique audit record identifier.                |
| Settlement Id                    | Reference to the associated settlement record. |
| From Status Id                   | Original settlement status before change.      |
| To Status Id                     | Updated settlement status after change.        |
| Employee Id                      | User who performed the action.                 |
| Date Updated                     | Timestamp when the status was modified.        |

### Step 4: Verify the review process

1. Confirm that:

   - Settlement Type and Flow Month are correct  
   - Total Amount, Volume, and Price are accurate  
   - GL Month and Year match accounting requirements  
   - Manual adjustments are properly documented  
   - Status transitions follow defined workflow rules  

2. Resolve any discrepancies before approval or posting.

   **Result:** Settlement review is completed and ready for approval or further processing.

<!-- After reviewing the settlement records, confirm that the selected **Settlement Type** and **Flow Month** align with the intended reporting period, validate the **Total Amount**, **Volume**, and **Price** calculations, and verify that the **GL Month** and **GL Year** match the correct accounting period.

Then review any manual adjustments and supporting notes, ensure the status transitions in **Settlement Audit** meet approval requirements, and correct any discrepancies before approval or posting. -->

## Key points

- Serves as the central validation workspace for settlement verification
- Enables review of both settlement-level and line-level data
- Provides complete audit tracking of status changes and approvals
- Supports financial accuracy before posting to General Ledger
- Strengthens compliance, reconciliation accuracy, and operational transparency

## Summary

The **Settlement Review** screen ensures that all settlement calculations, accounting attributes, and approval workflows are validated prior to final processing. By reviewing settlement records, analyzing detailed calculation components, and auditing status transitions, organizations maintain financial integrity and regulatory compliance.

A structured review process minimizes reconciliation errors, improves governance controls, and ensures accurate settlement processing across wholesale, pipeline, brokerage, and financial transaction modules.

---












<!-- 
## Procedure to review settlements

### Step 1: Navigate to Settlement review screen

1. Log in to the **nGenue** application.
2. Click the **Search** icon and enter **Settlement review** in the search bar.
3. Double-click **Settlement review** to open the respective screen.

    ![wholesale_settlements](../settlements/images/settlement_review_nav.png)

4. **Settlement review (Settlements)** screen has four sections:

     1. **Settlement review query**
     1. **Settlement records**
     1. **Settlement details**
     1. **Settlement audit**

        ![wholesale_settlements](../settlements/images/settlement_review.png)

### Step 2: Load settlement records

1. Enable and select the required fields mentioned in the below table before loading the settlement records.

    | Fields | Description |
    |------------|------------|
    | Settlement type | Select the category of settlement to be processed. Options include physical deal activity, pipeline activity, financial deal activity, broker fee, production deal activity or physical NG - option. The selected type determines how the transaction is processed and posted within the system. |
    | Flow month | Select the month and year for which the settlement applies. |
    | Pipeline | Select the pipeline associated with the deal.|
    | Location | Choose the physical or contractual delivery location associated with the settlement. This identifies where the gas was delivered, received, or measured for the transaction. |
    | Transport agreement(s) | Select the associated transport contract. These agreements define the transportation terms, capacities, and rates applicable to the settlement. |
    | Storage contract | Select the storage agreement related to the transaction, if applicable. This links the settlement to gas stored or withdrawn under specific contractual conditions. |
    | Rate schedule | Specify the rate schedule applied to the settlement. It determines the pricing, tariff, or rate structure used for calculating charges or payments associated with the transaction. |
    | Counterparty | Select the counterparty involved in the transaction. The counterparty represents the entity with whom the settlement and financial reconciliation occur. |
    | Counterparty agreement(s) | Links the settlement to one or more counterparty agreements that define commercial and financial terms such as pricing, credit conditions, and payment terms between the entities. |
    | Deal #(s) | Provide the deal number of a specific deal associated with the settlement.  |

2. Click **Load settlement records** to fetch the settlement records based on selected criteria.

    ![wholesale_settlements](../settlements/images/load_settlement_review.png)

### Step 3: Review settlement records

Once the settlement records are loaded, the details can be reviewed and analyzed across three main sections of the screen.

![wholesale_settlements](../settlements/images/settlement_record_review.png)

#### Settlement records

The **Settlement records** section displays all settlement entries that match the selected query criteria. Each record represents an individual line-level settlement instance and includes detailed information such as deal data, counterparty details, and accounting attributes. These records can be reviewed to confirm settlement status, amounts, payment details, and related reference identifiers before approval or further processing.
 
The table below describes each field displayed for settlement records:

| Field name | Description |
|------------|------------|
| Settle status |Displays the current processing status of the settlement.|
| Counterparty name | Specifies the name of the counterparty associated with the settlement. |
| Cp | Represents a short code or abbreviation representing the counterparty. |
| Settlement id | It is a unique system-generated identifier for each settlement record. |
| Settlement suffix | Reference suffix used to distinguish between multiple settlements under the same ID. |
| Supplier id | Identifier linking the settlement to the associated supplier entity. |
| Counterparty contract id |  Internal reference ID for the contract governing transactions with the counterparty. |
| Pipeline id | Identifier of the pipeline associated with the settlement transaction. |
| Pipeline transport agmt id |ID of the transport agreement used to move the product or service being settled. |
| Broker id | Identifier for the broker involved in facilitating the deal, if applicable. |
| Settlement status id | System-level ID that maps to the configured settlement status definition. |
| Totalamount |Total calculated amount for the settlement, inclusive of all charges and adjustments. |
| Payment info | Displays notes or details regarding the payment method or terms for the settlement. |
| Recipient address | The mailing or physical address where settlement documents or payments are sent.|
| Ponumber |Purchase Order number associated with the settlement, if applicable. |
| Paidamount | Amount that has been paid against the total settlement value. |
| Duedate | The due date for payment or settlement completion. |
| Paiddate | The actual date when payment for the settlement was made. |
| Dt created | Timestamp indicating when the settlement record was initially created. |
| Created by | Username or ID of the user who created the settlement record. |
| Sent date | The date when the settlement was sent or transmitted to the counterparty. |
| Eft account id |  Identifier for the Electronic Funds Transfer (EFT) account used to process the settlement payment. |
| Document path |File path or link to the settlement document or invoice stored in the system. |
| Gl month |General Ledger posting month for accounting purposes. |
| Gl year | General Ledger posting year for accounting purposes. |
| Marketer id | Identifier for the marketer or internal account responsible for the deal. |
| Settlement source | Source module or process that generated the settlement. |
| Pipeline storage contract id | Reference ID for any storage contract linked to the pipeline settlement. |
| Pipeline rate schedule id | ID corresponding to the rate schedule used to calculate settlement charges. |
| Employeeid |Identifier of the employee managing or responsible for the settlement. |
| Outside consultant id | Identifier for any external consultant involved in the settlement process. |
| Settlement date |The effective date on which the settlement is recognized or executed. |
| Trx type | Type of transaction, such as Buy, Sell, Fee, or Adjustment. |
| Settlement group | Categorization or grouping of settlements for batch processing or reporting. |
| Pipeline id 1 | Secondary pipeline reference if multiple pipelines are involved in the transaction. |
| Name | Descriptive name or title associated with the settlement record. |

#### Settlement details

The **Settlement details** section presents line-level information for each settlement record listed in the Settlement Records section. Each line item corresponds to a specific settlement component such as a charge, adjustment, or volume-price calculation that contributes to the overall settlement amount. This section allows detailed verification of pricing, volumes, calculation logic, and any manual adjustments impacting the final settlement value.
 
The following table lists and describes each field displayed in the **Settlement details** section:

| Field name | Description |
|-------------|--------------|
| Settle status | Displays the current processing status of the settlement. |
| Item type name | Describes the classification of the settlement item. |
| Counterparty name | The name of the counterparty associated with the deal or settlement line.|
| Cp | Represents a short code or abbreviation representing the counterparty. |
| Deal # | The unique identifier for the deal tied to this settlement entry.|
| Tierorder | Represents the pricing or volume tier sequence applicable for this settlement calculation. |
| Settlement id |  System-generated unique identifier linking the line item to its parent settlement record. |
| Detail description | Provides a detailed description of the settlement item or charge. |
| Volume | Indicates the Quantity or volume associated with this settlement item |
| Price | The rate or unit price applied to the volume to calculate the settlement amount. |
| Amount | he total monetary value for the settlement item, typically calculated as Volume × Price. |
| Volume calc desc | Textual description of how the volume was determined or adjusted. |
| Price component description |Explains individual components or factors that contributed to the final price. |
| Price calc desc | Notes or explanation of how the final price was calculated.|
| Other calc desc | Captures any other manual or automated calculation notes affecting this line item. |
| Del year | Delivery year for which the transaction applies. |
| Del month | Delivery month associated with the settlement transaction. |
| Gl year | The General Ledger accounting year for posting. |
| Gl month | The General Ledger accounting month for posting. |
| Dt created | Timestamp of when the settlement detail record was created. |
| Created by |The username or ID of the user who created the settlement detail. |
| Is manual entry | Indicates whether this record was entered manually or generated automatically. |
| Manual entry note | Notes entered by the user when a manual adjustment or override was made. |
| Supplier id | Identifier for the supplier linked to the settlement item.|
| Counterparty contract id |Contract reference ID for the counterparty associated with this detail. |
| Nom settled pipe charge ppa id |Reference to the nomination or PPA record used in calculating the pipeline charge. |
| Supply deal id | Internal ID linking to the related supply deal. |
| Supplydeal ppa id |Identifier for the Prior Period Adjustment (PPA) associated with the supply deal. |
| Pipeline charge def id |  Identifier for the pipeline charge definition applied in this settlement.|
| Nomination id | Reference to the nomination record tied to this settlement.|
| Pipeline transport agmt id | ID of the transport agreement used for settlement calculations. |
| Settlement item type id | System ID for the settlement item type configured in setup. |
| Settlement detail id |Unique ID for the settlement detail line itself. |
| Pipeline storage contract id |Identifier for any storage contract tied to this settlement. |
| Pipeline rate schedule id | ID corresponding to the rate schedule determining the settlement’s rate structure. |
| Settlement source |Origin of the settlement detail, such as Wholesale, Retail, or Brokerage.|
| Parent deal id | ID of the parent deal, if the settlement detail is linked to a hierarchical deal structure. |
| Parent detail date | Date corresponding to the parent detail record. |
| Supplytierid |Identifier for the tier within the supply contract structure used in pricing. |
| Sub detail id | Identifier for any sub-detail record related to this settlement line. |
| Sub detail table |Database or system table reference where the sub-detail is stored. |
| Supplyexpenseid | Identifier linking to a supply expense record associated with the settlement.|
| Supplydeal trigger id | Identifier for a trigger condition or event that caused this settlement entry to be generated.|
| Swap id | ID linking the settlement detail to an associated swap transaction. |
| Futuresid | Identifier linking to a futures contract related to this settlement. |
| Pipeline charge id | Reference to the specific pipeline charge instance applied. |
| Settlement group | Category or grouping identifier for reporting or batch processing. |
| Pipeline id | Identifier of the pipeline relevant to this settlement detail.|
| Name | Descriptive label or title of the settlement line item.|

#### Settlement audit

The **Settlement audit** section provides a historical log of all settlement status changes and approval actions performed within the system. It is used for tracking, validation, and compliance purposes, ensuring that all settlement approvals, rejections, or updates are fully traceable to the responsible user and timestamp. This audit trail helps maintain transparency and accountability in the wholesale settlement review and approval process.

The following table lists and describes each field displayed in the **Settlement audit** section:

| Fields | Description |
|------------|------------|
| Settlement_status_approval_audit | A unique audit record identifier used to track each approval or status update related to a settlement.  |
| Settlement ID | References the corresponding settlement record for which the audit entry was created. |
| From_status_ID |  Indicates the original settlement status before the change.|
| To_status_ID |  Displays the new settlement status after the update or approval action. |
| Employee ID | Identifies the employee or user who performed the approval, rejection, or modification action. |
| Date updated | Captures the exact date and timestamp when the settlement status was modified. |


---

## Summary

The settlement review process ensures that all settlement data including amounts, adjustments, and audit trails is accurate and verified before financial posting or invoice distribution. By systematically reviewing, validating, and auditing each record, users can maintain data integrity, minimize reconciliation errors, and ensure compliance with contractual and accounting requirements.

--- -->