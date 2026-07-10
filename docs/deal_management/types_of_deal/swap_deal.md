# Create a swap deal

The swap deal represents a financial agreement between two parties to exchange cash flows based on different pricing structures, such as fixed versus floating natural gas prices. These deals are typically used for hedging price risk without involving physical delivery.

In **nGenue**, you create and manage swap deals through the **Swap Deal Capture** screen. This screen allows users to define pricing indices, fixed and floating price terms, notional volumes, settlement periods, and counterparty details.

This guide explains how to create a swap deal and review the associated configuration options in the system.

---

## Prerequisites


{% include-markdown "../../variable/etrm_prerequisities.md" %}

---

## Procedure to create a swap deal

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

   For more details about these sections, see [navigate deal management screen](../navigate.md#main-content-area) article.

---

### Step 2: Create a new swap deal

1. Click `Add Swap Deal` or press _Alt + F_.
2. The **Deal capture** screen opens.
     
     ![swap_deal_capture](./images/swap_deal_screen1.png)

---

#### Transaction information fields

| Field | Description |
|---|---|
| Instrument | Defines the type of deal being created. In this case, **Swap Deal** is selected. |
| Buy/sell | Specifies whether the deal is a **buy** (purchase of gas) or a **sell** (sale of gas). This is crucial for financial accounting and tracking gas flow. It also determines whether the company is acquiring gas from a supplier or selling it to an end user. |
| Start date and end date | Defines the duration of the deal. The **start date** indicates when the deal becomes active, and the **end date** marks its expiration. Setting the correct date range ensures that contractual obligations, pricing periods, and gas deliveries align correctly. |
| Initial volume | Specifies the **total amount of natural gas** committed under this deal. The volume is important for **scheduling deliveries**, ensuring compliance with contract terms, and forecasting supply needs. Underestimating or overestimating this value can impact financial and operational planning. |
| Volume period | Determines whether the **initial volume** is distributed on a **daily** or **monthly** basis. This selection affects **billing calculations**, **scheduling logistics**, and **contract fulfillment**. Daily volumes are used in short-term contracts, while monthly volumes are common in long-term agreements. |
| Pricing period | Specifies whether the **price** for the volume is set on a **daily** or **monthly** basis. This aligns with the pricing model agreed upon with the counterparty. Daily pricing is typically used for volatile markets, whereas monthly pricing provides stability. |
| Description | A brief **summary or identifier** for the deal. Helps users quickly understand the **nature, purpose, or special conditions** of the deal. Typically includes relevant details like deal type, counterparty, or special pricing conditions. |
| Trade date | The **date when the deal was executed**. Important for **historical tracking, regulatory reporting, and risk assessment**. Trade dates impact financial reporting, as well as compliance with market regulations. |
| Trader | The **person or entity responsible for executing the deal**. Ensures accountability and allows for tracking individual traders’ activity for **audit and risk management** purposes. |
| Unit of measure | Defines how the gas volume is measured (e.g., **MMBtu, Therms, Dekatherms**). Ensures accurate calculations for **billing, transportation, and reporting**. Different pipelines or markets may require specific units. |
| Btu rate | The **heat content conversion factor** for natural gas. Used to **standardize gas pricing and volume conversions** across different suppliers, pipelines, and contracts. Ensures accurate valuation of gas energy content. |
| [Supply region](../../getting_started/configure_supply_region.md) | Identifies the **geographical region** from which the gas is sourced. This field is necessary for **logistics**, **regulatory compliance**, and **pricing calculations**, as gas costs vary by location due to transportation fees and supply availability. |
| Pricing type | Specifies whether pricing is **deal-based** or **location-based**: <br>1. **Deal-Based Pricing:** The price is set at the deal level, meaning the cost remains fixed for that particular deal regardless of location. <br>2. **Location-Based Pricing:** The price is determined by the **pipeline location** or **market hub**. This allows for **variable pricing** based on regional price fluctuations, market demand, or LDC rules. |
| Deal source | Specifies how the deal was created (e.g., **manually entered, imported from an external system, or generated via an API**). Helps in **data validation and troubleshooting** by tracking deal origins. |
| Deal status | Indicates the **current lifecycle stage** of the deal, such as **Created, Confirmed, Partially Pathed, Canceled, Active, or Scheduled**. Essential for **workflow management and tracking deal progress**. |
| Deal group type | Defines the **category under which the deal falls** (e.g., **wholesale, retail, physical, financial**). Helps in **grouping and filtering deals** based on their nature and purpose. |
| Group identifier | A unique **grouping ID** used to link related deals together. Helps in **tracking multiple deals** that are part of a larger transaction, such as **parent-child deal structures**. |
| Ext ref ID | An **external reference identifier** used when deals are imported from **third-party trading systems or market platforms**. Helps in cross-referencing deals with external data sources. |
| Int ref ID | An **internal reference ID** used within nGenue for **tracking and linking deals** across different modules. Helps in ensuring data consistency across deal management and financial reporting. |
| Date/time updated | The **timestamp of the last modification** made to the deal. Useful for **audit tracking and version control**, ensuring transparency in deal modifications. |
| Updated by | The **user who last modified the deal**. Ensures accountability by tracking changes made by different users. Useful in audits and internal reviews. |
| Date/time created | The **timestamp when the deal was initially created**. Used for **tracking deal history, financial reporting, and auditing purposes**. |
| Created by | The **user who originally created the deal**. Important for **audit trails and compliance reporting**, ensuring transparency in deal creation. |
| This deal is a template | If the checkbox is checked, the deal is **saved as a template**, allowing users to quickly create similar deals in the future. This is useful for standardized contract structures that are frequently reused. |

![transaction_info](./images/swap_deal_trasactionfields.png)

#### Counterparty configuration fields

| Field | Description |
|---|---|
| [Counterparty](../../getting_started/counterparty/create_counterparty.md) | The **entity (supplier or customer)** with whom the deal is being made. This could be a wholesale supplier, marketer, or retail customer. Correct selection ensures accurate contract execution, billing, and risk management. |
| [Legal Entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) | The **registered business entity** of the counterparty. Some counterparties operate under multiple legal entities, so selecting the correct one ensures compliance with contracts and legal requirements. |
| [Business Unit](../../getting_started/configure_book_structure.md#step-3-add-a-business-unit) | The internal **division of the company** managing this deal. Different business units handle wholesale, retail, or trading operations. Proper selection ensures accounting and reporting accuracy. |
| Contact | The **point of contact** for the selected counterparty. This information is useful for communication regarding contract negotiations, scheduling, and issue resolution. |
| Agreement | The **contract governing the deal**. Specifies the terms and conditions, pricing structures, penalties, and obligations between the supplier and buyer. Ensures compliance and minimizes disputes. |

![transaction_info](./images/swap_deal_counterpartyconfig.png)

#### Report groupings fields

| Field | Description |
|---|---|
| [Legal Entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) | The **company division** responsible for the deal. This helps in financial reporting, compliance, and taxation. |
| [Business Unit](../../getting_started/configure_book_structure.md#step-3-add-a-business-unit) | The internal business segment handling the transaction. Used for operational control and profit/loss allocation. |
| [Portfolio/Book](../../getting_started/configure_book_structure.md#step-4-add-a-portfolio) | The **portfolio or trading book** where the deal is recorded. This is important for risk management and financial analysis. |
| [Strategy](../../getting_started/configure_book_structure.md#step-5-add-a-strategy) | Categorizes the deal based on the company's **market strategy**, such as hedging, speculative trading, or customer supply. Helps in risk assessment and profitability tracking. |

![transaction_info](./images/swap_deal_reportgroupings.png)

---

### Step 3: Save the swap deal

1. After entering all mandatory fields, click `Save`.
2. The system stores the deal and navigates to the **Deal Summary** tab.
3. The **Deal Summary** tab displays a high-level overview of the deal.
 
     ![transaction_info](../../deal_management/types_of_deal/images/swap_deal_dealsummary1.png)

---

## Additional tabs in the Swap Deal capture screen

The **Swap Deal Capture** screen provides multiple tabs, each serving a specific function to manage, review, and analyze a Swap Deal effectively. Below is a detailed explanation of each tab and its functionality.

### Swap Details tab

The **Swap Details** tab now includes Receipt Side and Pay Side tabs, letting users view and manage swap counterparties and transaction flows more clearly.

#### Receipt Side fields

In Swap Details, the Receipt Side specifies the details of gas delivery, including volume, pricing index, and use of a daily index, and references market publications to ensure accurate, industry-standard pricing.

![receipt_side](../types_of_deal/images/swap_deal_swapdeal_receiptside.png)


#### Pay Side fields

The Pay Side tab lets users define payment obligations, indices, and settlement terms for accurate swap accounting.

| Field                | Description |
|----------------------|-------------|
| Volume        | Refers to the total quantity of gas being contracted for exchange.   |
| UOM           |  UOM (Unit of Measure) specifies the standard unit used to quantify the traded gas.  |
| Fixed or Floating  |  It indicates whether the contract price is set in advance or linked to a market reference  |
| Fixed Price   |  It refers to a pre-determined price agreed for the gas, regardless of market fluctuations.  |
| Use Daily Index  |  Use Daily Index means the contract price is tied to the daily market index for gas.  |
| Index         |  It refers to a published market price used as a reference to determine the contract’s value.  |
| Publication   | It refers to the official release of market prices used to settle or reference the contract."  |
| % of Index    |  It specifies that the contract price is calculated as a percentage of a reference market index."  |
| Basis/Spread  |  It represents the price difference between a contract and a reference market index or between two locations.  |

![pay_side](../types_of_deal/images/swap_deal_swapdeal_payside.png)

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
| Counterparty      |  The **entity (supplier or customer)** with whom the deal is being made. This could be a wholesale supplier, marketer, or retail customer    |
| Per unit price    | Editable when volume-based calculation is selected; specifies price per unit volume. |

---

### Comments tab

This tab allows users to add any additional remarks or important notes regarding the deal for reference and audit purposes.

![swapdeal_comments](../types_of_deal/images/swap_deal_commentstab.png)

---

### Documents tab

This tab allows users to attach documents related to the deal. Click **add new end user document** to navigate to the store customer document screen. Users can provide document description, document category, and original file name for record keeping.

![swapdeal_documents](../types_of_deal/images/swap_deal_documentstab.png)

---

### Deal Summary tab

This tab provides a comprehensive summary of the deal and helps monitor deal performance across different dimensions. It includes three view options:

| Field                | Description |
|----------------------|-------------|
| Monthly volumes      | Displays monthly volume usage for the selected year. Helps track consumption against contracted volumes on a month-by-month basis. |
| Projected cashflow   | Shows estimated cash inflows and outflows over the deal’s duration based on pricing and consumption patterns. Useful for financial forecasting. |
| Mark to market       | Reflects unrealized gain or loss by comparing the contracted deal price with current market prices. Helps assess financial exposure and market risk. |

![deal_summary](../types_of_deal/images/swap_deal_dealsummary2.png)

**Example usage:**

* If you want to review how much gas volume was used in **March 2025**, select **Monthly volumes**, choose the year, and review the breakdown by month.  
* To check expected revenue or expense over the next few months, switch to **Projected cashflow**.  
* To assess your exposure to current market fluctuations, refer to **Mark to market**, which shows gains or losses based on market price changes.

---

### Volumes by Period

This tab provides detailed distribution of deal volumes and available volumes. It contains the following sub-tabs:

| Sub-tab            | Description |
|--------------------|-------------|
| Volume by period   | Visible only if the volume source is selected as volume by period w/ tolerance. Displays volume distribution either by month or daily, based on pricing and volume period settings. |
| View by BAV        | Displays volume details across stages: contractual quantity, planned, unscheduled, nominated, scheduled, estimated actual, actual, and best available volume (BAV). |

![deal_volume](../images/configure_deal_20.png) 

Key features in **View by BAV** tab:  

* **Date range**: specify start and end dates to filter BAV data.  
* **Load daily volumes**: load volume data for the defined date range.  
* **Recalculate dailies** using dropdown options: contractual quantity (CQ), planned volumes (PV), or both CQ and PV.

![deal_volume](../images/configure_deal_21.png)

---

### Activity Log tab

The Deal activity log tab provides a complete audit trail of changes made to deals, including the user who made each change and the exact date and time it occurred.

![activity_log_tab](../images/configure_deal_26.png)

| Field              | Description |
|--------------------|-------------|
| Date range         | Allows the user to specify start and end dates to filter activity logs. |
| Load deal activity log | Clicking this button displays a complete log of all modifications, with descriptions of what changes were made, who made them, and when, for the specified date range. |
| Deal Id | Unique identifier for the deal. |
| Instrument | Type of financial asset or commodity. |
| Trader | User who executed the deal. |
| Initial data | Original deal data before changes. |
| Data changed to | Updated data after modification. |
| Changed by | User who made the change. |
| Timestamp | Date and time of the change. |
| Comments | Notes or reasons for the update. |

---

## What's next

{% include-markdown "../../variable/post_deal_activities.md" %}

---
