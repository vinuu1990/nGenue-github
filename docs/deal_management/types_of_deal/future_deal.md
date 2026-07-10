# Create a future deal

A future deal represents a standardized financial contract to buy or sell natural gas at a predetermined price on a specified future date. These exchange-traded instruments are commonly used for hedging and speculative purposes.

In **nGenue**, you create and manage future deals through the **Future Deal Capture** screen. This screen allows users to configure contract specifications such as exchange details, contract quantity, price, expiration date, and settlement terms.

This guide explains how to create a future deal and review the associated configuration options in the system.

---

## Prerequisites


{% include-markdown "../../variable/etrm_prerequisities.md" %}

---

## Procedure to create a future deal

### Step 1: Access the Deal Management screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Deal management_ in the search bar.
4. Select `Deal Management` from the results.
    
    ![deal_management](../images/configure_deal_1.png)

5. The **Deal Management** screen opens.
6. The screen contains two primary sections:

    - **Deal Query** – Search and filter existing deals.
    - **Deal Details** – View and configure deal information.

   For more details about these sections, see [navigating deal management screen](../navigate.md#main-content-area) article.

---

### Step 2: Create a new future deal

1. Click `Add Future deal` or press _Alt+G_.
2. The **Deal Capture** screen opens.
 
    ![futures_capture](../types_of_deal/images/future_deal_screen1.png)

--- 

#### Transaction information fields

| Field | Description |
|---|---|
| Instrument | Defines the type of deal being created. In this case, select **Instrument** as `Future`. |
| Buy/Sell | Specifies whether the deal is a **buy** (purchase of gas) or a **sell** (sale of gas). This is crucial for financial accounting and tracking gas flow. It also determines whether the company is acquiring gas from a supplier or selling it to an end user. |
| Deal Status | Indicates the **current lifecycle stage** of the deal, such as **Created, Confirmed, Partially Pathed, Canceled, Active, or Scheduled**. Essential for **workflow management and tracking deal progress**. |
| Ext Ref ID | An **external reference identifier** used when deals are imported from **third-party trading systems or market platforms**. Helps in cross-referencing deals with external data sources. |
| Int Ref ID | An **internal reference ID** used within nGenue for **tracking and linking deals** across different modules. Helps in ensuring data consistency across deal management and financial reporting. |
| Trade Date | The **date when the deal was executed**. Important for **historical tracking, regulatory reporting, and risk assessment**. Trade dates impact financial reporting, as well as compliance with market regulations. |
| Deal Source | Specifies how the deal was created (e.g., **manually entered, imported from an external system, or generated via an API**). Helps in **data validation and troubleshooting** by tracking deal origins. |
| Trader | The **person or entity responsible for executing the deal**. Ensures accountability and allows for tracking individual traders’ activity for **audit and risk management** purposes. |
| Period Type |   This defines the scheduling period for gas quantities and prices—daily, monthly, or seasonal—helping users align deliveries with operations and settlement cycles for accurate futures tracking.  |
| Execution Broker |   Identifies the intermediary or trader executing the contract, helping users track trades, manage counterparties, and maintain transparency in trading and settlement.  |
| Clearing Broker   | Identifies the intermediary clearing and settling the contract, ensuring trades are processed, margins managed, and obligations met for transparent, low-risk futures transactions.  |
| Created By | The **user who originally created the deal**. Important for **audit trails and compliance reporting**, ensuring transparency in deal creation. |
| Description | A brief **summary or identifier** for the deal. Helps users quickly understand the **nature, purpose, or special conditions** of the deal. Typically includes relevant details like deal type, counterparty, or special pricing conditions. |
| Date/Time Created | The **timestamp when the deal was initially created**. Used for **tracking deal history, financial reporting, and auditing purposes**. |
| Deal Group Type | Defines the **category under which the deal falls** (e.g., **wholesale, retail, physical, financial**). Helps in **grouping and filtering deals** based on their nature and purpose. |
| Group Identifier | A unique **grouping ID** used to link related deals together. Helps in **tracking multiple deals** that are part of a larger transaction, such as **parent-child deal structures**. |
| Date/Time Updated | The **timestamp of the last modification** made to the deal. Useful for **audit tracking and version control**, ensuring transparency in deal modifications. |
| Updated By | The **user who last modified the deal**. Ensures accountability by tracking changes made by different users. Useful in audits and internal reviews. |

![futures_capture](../images/futures_transaction_information_fields.png)


---

#### Counterparty Configuration fields

| Field | Description |
|---|---|
| [Counterparty](../../getting_started/counterparty/create_counterparty.md) | The **entity (supplier or customer)** with whom the deal is being made. This could be a wholesale supplier, marketer, or retail customer. Correct selection ensures accurate contract execution, billing, and risk management. |
| [Legal Entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) | The **registered business entity** of the counterparty. Some counterparties operate under multiple legal entities, so selecting the correct one ensures compliance with contracts and legal requirements. |
| [Business Unit](../../getting_started/configure_book_structure.md#step-3-add-a-business-unit) | The internal **division of the company** managing this deal. Different business units handle wholesale, retail, or trading operations. Proper selection ensures accounting and reporting accuracy. |
| Contact | The **Point of Contact** for the selected counterparty. This information is useful for communication regarding contract negotiations, scheduling, and issue resolution. |
| Agreement | The **Contract governing the Deal**. Specifies the terms and conditions, pricing structures, penalties, and obligations between the supplier and buyer. Ensures compliance and minimizes disputes. |

![transaction_info](../types_of_deal/images/future_deal_counterpartyconfig.png)

---

#### Report Groupings fields

| Field | Description |
|---|---|
| [Legal Entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) | The **company division** responsible for the deal. This helps in financial reporting, compliance, and taxation. |
| [Business Unit](../../getting_started/configure_book_structure.md#step-3-add-a-business-unit) | The internal business segment handling the transaction. Used for operational control and profit/loss allocation. |
| [Portfolio/Book](../../getting_started/configure_book_structure.md#step-4-add-a-portfolio) | The **portfolio or trading book** where the deal is recorded. This is important for risk management and financial analysis. |
| [Strategy](../../getting_started/configure_book_structure.md#step-5-add-a-strategy) | Categorizes the deal based on the company's **market strategy**, such as hedging, speculative trading, or customer supply. Helps in risk assessment and profitability tracking. |

![transaction_info](./images/swap_deal_reportgroupings.png)

---

#### Confirmations-outgoing fields

| Field | Description |
|---|---|
| Confirmation was sent | If checked, it indicates that the **deal confirmation was successfully sent** to the counterparty. This helps in verifying transaction status. |
| Date/Time Last Sent | Displays the **most recent date and time** when the deal confirmation was sent. This helps track the communication status between counterparties. |
| Last Sent By | The **username of the person** who last sent the deal confirmation. This allows for accountability and tracking of confirmations. |

![transaction_info](../types_of_deal/images/future_deal_confirmations_outgoing.png)

---

#### Template fields

Template Fields define pre-configured input parameters that streamline deal entry and ensure consistency across transactions.

| Field | Description |
| --- | --- |
| This deal is a Template | If the checkbox is checked, the deal is **saved as a template**, allowing users to quickly create similar deals in the future. This is useful for standardized contract structures that are frequently reused. |
| Is Deal Locked |  This indicates whether a transaction is finalized and protected from further edits. |

![futuredeal_templatefield](../types_of_deal/images/future_deal_templatefield.png)

---

#### Deal confirmation fields

| Field | Description |
| --- | --- |
| Date/Time Last Confirmed | Displays the **most recent date and time** when the deal was confirmed. This ensures that the transaction is officially recorded. |
| Confirmed By | The **name of the user** who confirmed the deal. This is important for tracking who approved and finalized the transaction. |
| Deal Confirmation Number | A **unique identifier** assigned to each confirmed deal. The number increases sequentially with each confirmation, making it easy to track past confirmations. |
| Deal was Confirmed | If checked, it indicates the **deal is officially confirmed.** This helps ensure that the deal is finalized and cannot be modified without further action. |
| Is Deal Locked | This indicates whether a transaction is finalized and protected from further edits.       |

![transaction_info](../types_of_deal/images/future_deal_dealconfirmation.png)

---

### Step 3: Save the future deal

1. After entering all mandatory fields, click `Save`.
2. The system stores the deal and navigates to the **Details** tab.
3. The **Details** tab displays a high-level overview of the deal.

    ![transaction_info](../types_of_deal/images/future_deal_savingthedeal.png)

---

## Additional tabs in the Future Deal Capture screen

The **Future deal Capture** screen provides multiple tabs, each serving a specific function to manage, review, and analyze a Future deal effectively. Below is a detailed explanation of each tab and its functionality.

---

### Details tab
The Details tab provides a comprehensive view of all key information and attributes for a selected deal.

![details_tab1](../types_of_deal/images/future_deal_detailstab1.png)

![details_tab2](../types_of_deal/images/future_deal_detailstab2.png)

| Field              | Description |
|--------------------|-------------|
| Volume (1 Contracts)   |  Displays the quantity of gas covered by a single contract in the deal.    |
| Price           | The agreed rate per unit of gas for the contract.  |
| # of Contracts  | Shows the total gas contracts in the deal.  |
| Futures Type    | Specifies the category or structure of the futures contract, such as physical or financial, within the deal.  |
| Expiry          |  The date the gas contract or futures agreement expires. |

---

### Fees tab

This tab allows users to add and manage deal-related fees.

![swapdeal_fees](../types_of_deal/images/swap_deal_feestab.png)

| Field             | Description |
|-------------------|-------------|
| Pay/receive type  | Indicates whether the fee is a pay or receive type. |
| Fee type          | Includes broker fee, demand, sleeve, transfer, fuel loss, margin, nom mgmt, AMA opt, pipe fee, premium. |
| Calc period       | Specifies the calculation period for the fee (daily, monthly, or one-time). |
| Calc method       | Defines whether the fee is calculated based on volume or as a flat amount. |
| Counterparty      | The entity (supplier or customer) with whom the deal is being made. This could be a wholesale supplier, marketer, or retail customer    |
| Per unit price    | Editable when volume-based calculation is selected; specifies price per unit volume. |

---

### Comments tab

This tab allows users to add any additional remarks or important notes regarding the deal for reference and audit purposes.

---

### Documents tab

This tab allows users to attach documents related to the deal. Click **add new end user document** to navigate to the store customer document screen. Users can provide document description, document category, and original file name for record keeping.

![documents1](../types_of_deal/images/future_deal_documents1.png)

![documents2](../types_of_deal/images/future_deal_documents2.png)

---

### Activity Log tab
The Deal activity log tab provides a complete audit trail of changes made to deals, including the user who made each change and the exact date and time it occurred.

![activity_log_tab](../types_of_deal/images/future_deal_activitylog.png)

| Field | Description |
|------|-------------|
| Date Range | Allows the user to specify start and end dates to filter activity logs. |
| Load Deal Activity Log | Clicking this button displays a complete log of all modifications, with descriptions of what changes were made, who made them, and when, for the specified date range. |
| Deal ID | Unique identifier for the deal. |
| Instrument | Type of financial asset or commodity. |
| Trader | User who executed the deal. |
| Initial Data | Original deal data before changes. |
| Data Changed To | Updated data after modification. |
| Changed By | User who made the change. |
| Timestamp | Date and time of the change. |
| Comments | Notes or reasons for the update. |

---


## What's next

{% include-markdown "../../variable/post_deal_activities.md" %}

---
