# Create a cash deal

The **Cash Deal** feature is used to create financial transactions where settlement is based on price differences without physical delivery.

Use this feature to manage short-term financial adjustments, settlements, and balancing activities.

## Business benefits

* Enables efficient management of financial-only deals.  
* Supports settlement without physical gas delivery.  
* Reduces operational complexity for short-term adjustments.  
* Improves accuracy in financial reconciliation.  
* Enhances audit visibility for financial transactions.  

---

## Prerequisites

{% include-markdown "../../variable/etrm_prerequisities.md" %}

---

## Procedure to create new cash deal

### Step 1: Access the deal management screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Deal management_ in the search bar.
4. Select `Deal Management` from the results.
    
    ![deal_management](../images/configure_deal_1.png)

5. The **Deal Management** screen opens.
6. The screen contains two primary sections:
    
    - **Deal Query** – Search and filter existing deals. 
    - **Deal Details** – View and configure deal information.

---    

### Step 2: Create a new cash deal

1. Click `Add Cash Deal` or press _Alt + C_.
2. The **Cash Deal Capture** screen opens.
   
    ![cash_deal](../types_of_deal/images/cash_deal_landingpage1.png)

---

### Step 3: Enter transaction details

| Field | Description |
|---|---|
| Instrument | Defines the type of deal being created. | 
| Start date and End date | Defines the duration of the deal. | 
| Description | A brief summary or identifier for the deal. Helps users quickly understand the nature, purpose, or special conditions of the deal. Typically includes relevant details like deal type, counterparty, or special pricing conditions. |
| Trade Date | The **date when the deal was executed**.  | 
| Int Ref ID | An **internal reference ID** used within nGenue for tracking and linking deals across different modules.  | 
| Deal Source | Specifies how the deal was created (e.g., **manually entered, imported from an external system, or generated via an API**).  | 
| Updated By | The user who last modified the deal. | 
| Date/Time Created | The timestamp when the deal was initially created.  | 
| Created By | The user who originally created the deal. | 
| Date/Time Updated | The timestamp of the last modification made to the deal. | 

![transaction_info](./images/cash_deal_transaction_info.png)

---

### Step 4: Configure counterparty details

| Field | Description |
|---|---|
| [Counterparty](../../getting_started/counterparty/create_counterparty.md) | The **entity (supplier or customer)** with whom the deal is being made. This could be a wholesale supplier, marketer, or retail customer. Correct selection ensures accurate contract execution, billing, and risk management. | 
| [Legal Entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) | The **registered business entity** of the counterparty. Some counterparties operate under multiple legal entities, so selecting the correct one ensures compliance with contracts and legal requirements. | 
| [Business Unit](../../getting_started/configure_book_structure.md#step-3-add-a-business-unit) | The internal **division of the company** managing this deal. Different business units handle wholesale, retail, or trading operations. Proper selection ensures accounting and reporting accuracy. | 
| Contact | The **point of contact** for the selected counterparty. This information is useful for communication regarding contract negotiations, scheduling, and issue resolution. | 
| Agreement | The **contract governing the deal**. Specifies the terms and conditions, pricing structures, penalties, and obligations between the supplier and buyer. Ensures compliance and minimizes disputes. | 

![transaction_info](../types_of_deal/images/cash_deal_counterpartyconfig.png)

---

### Step 5: Configure report groupings

![transaction_info](../types_of_deal/images/cash_deal_reportgroupings.png)

| Field | Description |
|---|---|
| [Legal Entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) | The **company division** responsible for the deal. This helps in financial reporting, compliance, and taxation. | 
| [Business Unit](../../getting_started/configure_book_structure.md#step-3-add-a-business-unit) | The internal business segment handling the transaction. Used for operational control and profit/loss allocation. | 
| [Portfolio/Book](../../getting_started/configure_book_structure.md#step-4-add-a-portfolio) | The **portfolio or trading book** where the deal is recorded. This is important for risk management and financial analysis. | 
| [Strategy](../../getting_started/configure_book_structure.md#step-5-add-a-strategy) | Categorizes the deal based on the company's **market strategy**, such as hedging, speculative trading, or customer supply. Helps in risk assessment and profitability tracking. |

---
    
### Step 6: Save the cash deal

1. After entering all mandatory fields, click `Save`.
2. The system stores the deal and navigates to the **Fees** tab.
3. The **Fees** tab displays a high-level overview of the deal.

    ![Retail_city_gate_demand](./images/cash_deal_savingthedeal.png)

 ---

## Additional tabs in the Cash Deal Capture screen

The **Cash Deal Capture** screen provides multiple tabs, each serving a specific function to manage, review, and analyze a Cash Deal effectively. Below is a detailed explanation of each tab and its functionality.

### Fees tab

This tab allows users to add and manage various deal-related fees. Click **add a new deal expense** to configure fees.

| Field             | Description |
|-------------------|-------------|
| Pay Receive  | Indicates whether the fee is a pay or receive type. |
| Fee Type          | Includes broker fee, demand, sleeve, transfer, fuel loss, margin, nom mgmt, AMA opt, pipe fee, premium. |
| Calc Period       | Specifies the calculation period for the fee (daily, monthly, or one-time). |
| Calc Method       | Defines whether the fee is calculated based on volume or as a flat amount. |
| Per Unit Price    | Editable when volume-based calculation is selected; specifies price per unit volume. |
| Amount            | Editable when flat calculation is selected; displays or allows manual entry of the total fee amount. |
| Description      |  Describes the fees applied to the deal or transaction.  |
| Start Dt         |  Indicates the date on which the contract or delivery period begins.  |
| End Dt           |  Indicates the date on which the contract or delivery period concludes.  |
| Updated By       |  The **user who last modified the deal**. Ensures accountability by tracking changes made by different users. Useful in audits and internal reviews. | Text | N | Auto-updated based on user actions | Deal configuration screen |

![fees_tab](../types_of_deal/images/cash_deal_feetype.png)

#### Summary

| Calc period | Calc method | Supported | Functionality overview |
|-------------|-------------|-----------|------------------------|
| Monthly     | Volume      | ✅        | Fee = volume × price; settlement based on flow month volumes. |
| Monthly     | Flat        | ✅        | Flat amount applied; settlement as amount × fee date range (months). |
| Daily       | Volume      | ✅        | Daily volume-based fee applied and displayed; monthly settlement based on flow month. |
| One time    | Flat        | ✅        | One-time flat fee; settlement includes fee if flow month falls in date range. |
| Daily       | Flat        | ❌        | Not supported. |
| One time    | Volume      | ❌        | Not supported. |

---

### Comments tab

This tab allows users to add any additional remarks or important notes regarding the deal for reference and audit purposes.

---

### Documents tab

This tab allows users to attach documents related to the deal. Click **add new end user document** to navigate to the store customer document screen. Users can provide document description, document category, and original file name for record keeping.

![documents_tab](../types_of_deal/images/cash_deal_document1.png)
![documents_tab](../types_of_deal/images/cash_deal_document2.png)

---

### Trader Intent tab

This tab captures the trader’s reasoning or strategy behind executing the deal. It is useful for audit trails and business insights, helping management and risk teams understand deal objectives and context.

 ![trader_intent_tab](../types_of_deal/images/cash_deal_traderintent.png)

---

### Activity Log tab

The Deal activity log tab provides a complete audit trail of changes made to deals, including the user who made each change and the exact date and time it occurred.

 ![activity_log_tab](../types_of_deal/images/cash_deal_activitylog.png)

| Field              | Description |
|--------------------|-------------|
| Date range         | Allows the user to specify start and end dates to filter activity logs. |
| Deal Id | Unique identifier for the deal. |
| Instrument | Type of financial asset or commodity. |
| Trader | User who executed the deal. |
| Initial data | Original deal data before changes. |

---


## Next steps

{% include-markdown "../../variable/post_deal_activities.md" %}

---