# Create a production deal

A **Production Deal** represents an agreement related to the ownership, allocation, or marketing of natural gas production volumes. These deals typically capture production forecasts, ownership shares, pricing terms, and delivery commitments.

In nGenue, you create and manage production deals through the Production deal capture screen. This screen enables users to define production volumes, allocation structures, pricing methodologies, and associated counterparties.

This guide explains how to create a production deal and review the associated configuration options in the system.

---

## Prerequisites


{% include-markdown "../../variable/etrm_prerequisities.md" %}

---

## Procedure to create production deal

### Step 1: Access the deal management screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Deal management_ in the search bar.
4. Select `Deal Management` from the results.
    
    ![deal_management](../images/configure_deal_1.png)

5. The **Deal Management** screen opens.
6. The screen contains two primary sections:

   * **Deal Query** – Search and filter existing deals.
   * **Deal Details** – View and configure deal information.

---

### Step 2: Create a new production deal

1. Click `Add Production Deal` or press _Alt + P_.
2. The **Production Deal Capture** screen opens.

    ![new_production_deal](./images/production_deal_capture_screen1.png)

    #### Transaction information fields

    | Field | Description |
    |---|---|
    | Instrument | Defines the type of deal being created. In this case, **Production** is selected as it involves the physical delivery of natural gas. Selecting the correct instrument ensures the deal is processed under the appropriate market rules and contract terms. | Dropdown | Y | Predefined list | Deal configuration screen |
    | Buy/Sell | Specifies whether the deal is a **Buy** (purchase of gas) or a **Sell** (sale of gas). This is crucial for financial accounting and tracking gas flow. It also determines whether the company is acquiring gas from a supplier or selling it to an end user. | Dropdown | Y | Manual selection | Deal configuration screen |
    | Start Date and End Date | Defines the duration of the deal. The **Start Date** indicates when the deal becomes active, and the **End date** marks its expiration. Setting the correct date range ensures that contractual obligations, pricing periods, and gas deliveries align correctly. | Date picker | Y | Manual input | Deal configuration screen |
    | Initial Volume | Specifies the **total amount of natural gas** committed under this deal. The volume is important for **scheduling deliveries**, ensuring compliance with contract terms, and forecasting supply needs. Underestimating or overestimating this value can impact financial and operational planning. | Numeric | Y | Manual input | Deal configuration screen |
    | Volume Period | Determines whether the **initial volume** is distributed on a **daily** or **monthly** basis. This selection affects **billing calculations**, **scheduling logistics**, and **contract fulfillment**. Daily volumes are used in short-term contracts, while monthly volumes are common in long-term agreements. | Dropdown | Y | Predefined list | Deal configuration screen |
    | Pricing Period | Specifies whether the **price** for the volume is set on a **daily** or **monthly** basis. This aligns with the pricing model agreed upon with the counterparty. Daily pricing is typically used for volatile markets, whereas monthly pricing provides stability. | Dropdown | Y | Predefined list | Deal configuration screen |
    | Description | A brief **summary or identifier** for the deal. Helps users quickly understand the **nature, purpose, or special conditions** of the deal. Typically includes relevant details like deal type, counterparty, or special pricing conditions. | Text | N | Manual input | Deal configuration screen |
    | Trade Date | The **date when the deal was executed**. Important for **historical tracking, regulatory reporting, and risk assessment**. Trade dates impact financial reporting, as well as compliance with market regulations. | Date | Y | Manual input | Deal configuration screen |
    | Trader | The **person or entity responsible for executing the deal**. Ensures accountability and allows for tracking individual traders’ activity for **audit and risk management** purposes. | Dropdown | Y | Predefined list | Deal configuration screen |
    | Unit of Measure | Defines how the gas volume is measured (e.g., **MMBtu, Therms, Dekatherms**). Ensures accurate calculations for **billing, transportation, and reporting**. Different pipelines or markets may require specific units. | Dropdown | Y | Predefined list | Deal configuration screen |
    | Btu Rate | The **heat content conversion factor** for natural gas. Used to **standardize gas pricing and volume conversions** across different suppliers, pipelines, and contracts. Ensures accurate valuation of gas energy content. | Numeric | Y | Manual input or auto-calculated | Deal configuration screen |
    | [Supply Region](../../getting_started/configure_supply_region.md) | Identifies the **geographical region** from which the gas is sourced. This field is necessary for **logistics**, **regulatory compliance**, and **pricing calculations**, as gas costs vary by location due to transportation fees and supply availability. | Dropdown | Y | Predefined list | Deal configuration screen |
    | Pricing Type | Specifies whether pricing is **deal-based** or **location-based**: <br>1. **Deal-Based Pricing:** The price is set at the deal level, meaning the cost remains fixed for that particular deal regardless of location. <br>2. **Location-Based Pricing:** The price is determined by the **pipeline location** or **market hub**. This allows for **variable pricing** based on regional price fluctuations, market demand, or LDC rules. | Dropdown | Y | Predefined list | Deal configuration screen |
    | Deal Source | Specifies how the deal was created (e.g., **manually entered, imported from an external system, or generated via an API**). Helps in **data validation and troubleshooting** by tracking deal origins. | Dropdown | Y | Predefined list | Deal configuration screen |
    | Deal Status | Indicates the **current lifecycle stage** of the deal, such as **Created, Confirmed, Partially Pathed, Canceled, Active, or Scheduled**. Essential for **workflow management and tracking deal progress**. | Dropdown | Y | System-generated based on deal progress | Deal configuration screen |
    | Deal Group Type | Defines the **category under which the deal falls** (e.g., **wholesale, retail, physical, financial**). Helps in **grouping and filtering deals** based on their nature and purpose. | Dropdown | N | Predefined list | Deal configuration screen |
    | Group Identifier | A unique **grouping ID** used to link related deals together. Helps in **tracking multiple deals** that are part of a larger transaction, such as **parent-child deal structures**. | Text | N | Auto-generated or manually entered | Deal configuration screen |
    | Ext Ref ID | An **external reference identifier** used when deals are imported from **third-party trading systems or market platforms**. Helps in cross-referencing deals with external data sources. | Text | N | Manual input or auto-generated | Deal configuration screen |
    | Int Ref ID | An **internal reference ID** used within nGenue for **tracking and linking deals** across different modules. Helps in ensuring data consistency across deal management and financial reporting. | Text | N | Auto-generated | Deal configuration screen |
    | Date/Time Updated | The **timestamp of the last modification** made to the deal. Useful for **audit tracking and version control**, ensuring transparency in deal modifications. | Date & Time | N | Auto-updated | Deal configuration screen |
    | Updated By | The **user who last modified the deal**. Ensures accountability by tracking changes made by different users. Useful in audits and internal reviews. | Text | N | Auto-updated based on user actions | Deal configuration screen |
    | Date/Time Created | The **timestamp when the deal was initially created**. Used for **tracking deal history, financial reporting, and auditing purposes**. | Date & Time | Y | Auto-generated | Deal configuration screen |
    | Created By | The **user who originally created the deal**. Important for **audit trails and compliance reporting**, ensuring transparency in deal creation. | Text | Y | Auto-generated based on user login | Deal configuration screen |
    | This deal is a template | If the checkbox is checked, the deal is **saved as a template**, allowing users to quickly create similar deals in the future. This is useful for standardized contract structures that are frequently reused. | Checkbox | N | Manual selection | Deal configuration screen |

    ![transaction_info](./images/production_deal_transactiondetails.png)
    
    #### Counterparty configuration fields

    | Field | Description |
    |---|---|
    | [Counterparty](../../getting_started/counterparty/create_counterparty.md) | The **entity (supplier or customer)** with whom the deal is being made. This could be a wholesale supplier, marketer, or retail customer. Correct selection ensures accurate contract execution, billing, and risk management. | Dropdown | Y | Predefined list | Deal configuration screen |
    | [Legal entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) | The **registered business entity** of the counterparty. Some counterparties operate under multiple legal entities, so selecting the correct one ensures compliance with contracts and legal requirements. | Dropdown | Y | Predefined list | Deal configuration screen |
    | [Business unit](../../getting_started/configure_book_structure.md#step-3-add-a-business-unit) | The internal **division of the company** managing this deal. Different business units handle wholesale, retail, or trading operations. Proper selection ensures accounting and reporting accuracy. | Dropdown | Y | Predefined list | Deal configuration screen |
    | Contact | The **point of contact** for the selected counterparty. This information is useful for communication regarding contract negotiations, scheduling, and issue resolution. | String | N | Auto-populated from counterparty details | Deal configuration screen |
    | Agreement | The **contract governing the deal**. Specifies the terms and conditions, pricing structures, penalties, and obligations between the supplier and buyer. Ensures compliance and minimizes disputes. | Dropdown | N | Predefined list | Deal configuration screen |

    ![transaction_info](./images/production_deal_counterpartyconfig.png)

    
    #### Report Groupings fields

    | Field | Description |
    |---|---|
    | [Legal Entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) | The **company division** responsible for the deal. This helps in financial reporting, compliance, and taxation. | Dropdown | Y | Predefined list | Deal configuration screen |
    | [Business Unit](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) | The internal business segment handling the transaction. Used for operational control and profit/loss allocation. | Dropdown | Y | Predefined list | Deal configuration screen |
    | [Portfolio/Book](../../getting_started/configure_book_structure.md#step-4-add-a-portfolio) | The **portfolio or trading book** where the deal is recorded. This is important for risk management and financial analysis. | Dropdown | N | Predefined list | Deal configuration screen |
    | [Strategy](../../getting_started/configure_book_structure.md#step-5-add-a-strategy) | Categorizes the deal based on the company's **market strategy**, such as hedging, speculative trading, or customer supply. Helps in risk assessment and profitability tracking. | Dropdown | N | Predefined list | Deal configuration screen |
    
    ![transaction_info](./images/production_deal_reportgroupings.png)

   
    #### Deal Settings fields

    ![transaction_info](./images/production_deal_dealsettings.png)

    | Field | Description |
    |---|---|
    | Base Load Deal | If checked, the deal follows a **base load contract**, meaning a fixed quantity of gas is delivered daily/monthly. Used in long-term supply contracts for consistent gas flow. | Checkbox | N | Manual selection | Deal configuration screen |
    | Allow Scheduling | If checked, **pipeline scheduling** is enabled. Required for deals where gas deliveries need pre-approval from the pipeline operator. | Checkbox | N | Manual selection | Deal configuration screen |
    | Is Deal Locked | If checked, prevents further modifications to the deal. Used for finalized contracts that shouldn't be altered after approval. | Checkbox | N | Manual selection | Deal configuration screen |
    | Trigger Rights | If enabled, this setting allows triggering rights such as the ability to call upon specific contract options, like adjusting volumes, extending terms, or initiating optional deliveries, based on predefined conditions in the deal. It enables contract flexibility based on market conditions or counterparty agreements. | Checkbox | N | Manual selection | Deal configuration screen |
    | Production Meter Volumes | _(to be added)_  |
    | [Evergreen Deal](../evergreen_deal.md) | If checked, this enables the deal to function as an evergreen contract, which automatically renews at the end of its term unless explicitly terminated by either party. This is useful for ongoing supply arrangements without the need to re-negotiate terms each period. | Checkbox | N | Manual selection | Deal configuration screen |
    | Child Deal Allocation | Allows gas allocation to **sub-deals**. Used for dividing a large contract into smaller units for different buyers or locations. | Checkbox | N | Manual selection | Deal configuration screen |

    #### Pipeline and Location fields

    | Field | Description |
    |---|---|
    | [Pipeline](../../getting_started/configure_pipeline.md) | The **transportation system** used to move the gas from the supplier to the end user. Selecting the correct pipeline ensures proper scheduling, tracking, and delivery coordination. Pipelines have capacity constraints and require scheduling approvals, making this a critical field. | Dropdown | Y | Predefined list | Deal configuration screen |
    | [Primary Pipeline Location](../../getting_started/configure_pipeline.md#step-4-create-a-pipeline-location) | A more specific designation within the pipeline system where the gas transaction occurs. This could be a receipt point (where gas enters the pipeline) or a delivery point (where gas is delivered to the end user). This ensures accurate transportation and delivery tracking. | Dropdown | Y | Predefined list | Deal configuration screen |
    | Meter# | The **unique identifier** for the meter measuring gas flow for this deal. This ensures that actual usage data is captured for accurate billing and reconciliation. Essential for tracking consumption at a facility level. | String | Y (if 'Use meter ID' is checked) | Manual input | Deal configuration screen |
    | Use meter ID | If checked, the **meter#** field is enabled, allowing users to specify a unique meter for tracking gas flow. This is used when tracking gas consumption at specific locations is required. | Checkbox | N | Manual selection | Deal configuration screen |
    | Production Fuel Settlement |    _(to be added)_      |
    | Up ID/Name | A **unique identifier** for the upstream entity or deal. This helps in tracking related deals and transactions efficiently, especially when multiple deals are linked. | String | N | Manual input | Deal configuration screen |
    | Up K | A **reference field** used for internal tracking of upstream transactions within nGenue. Useful for linking deals with parent transactions or supplier agreements. | String | N | System-generated or manual input | Deal configuration screen |
    
    ![transaction_info](./images/production_deal_pipelinelocation.png)


    #### Autonom fields

    | Field | Description |
    |---|---|
    | Autonom Location | Specifies the **location under an Autonom agreement**, where gas transactions are managed automatically. Helps in automating scheduling and settlements based on predefined contract terms. | Dropdown | Y (if part of an Autonom deal) | Predefined list | Deal configuration screen |
    | Autonom Contract | Defines the **contract governing Autonom transactions**. Ensures that gas movement and pricing align with pre-negotiated terms, reducing manual intervention. | Dropdown | Y (if part of an Autonom deal) | Predefined list | Deal configuration screen |
    | Production Autonom  | _(to be added)_  |

    ![transaction_info](./images/production_deal_autonomfield.png)

    #### Confirmations-Outgoing fields

    | Field | Description |
    |---|---|
    | Date/Time Last Sent | Displays the **most recent date and time** when the deal confirmation was sent. This helps track the communication status between counterparties. | Date/Time | N | System-generated | Confirmations - Outgoing section |
    | Last Sent By | The **username of the person** who last sent the deal confirmation. This allows for accountability and tracking of confirmations. | String | N | System-generated | Confirmations - Outgoing section |
    | Confirmation was Sent | If checked, it indicates that the **deal confirmation was successfully sent** to the counterparty. This helps in verifying transaction status. | Checkbox | N | System-generated | Confirmations - Outgoing section |
    
    ![transaction_info](./images/production_deal_confirmationoutgoing.png)


    #### Deal Confirmation fields

    | Field | Description |
    | --- | --- |
    | Date/Time Last Confirmed | Displays the **most recent date and time** when the deal was confirmed. This ensures that the transaction is officially recorded. |
    | Confirmed By | The **name of the user** who confirmed the deal. This is important for tracking who approved and finalized the transaction. |
    | Deal Confirmation Number | A **unique identifier** assigned to each confirmed deal. The number increases sequentially with each confirmation, making it easy to track past confirmations. |
    | Deal was Confirmed | If checked, it indicates the **deal is officially confirmed.** This helps ensure that the deal is finalized and cannot be modified without further action. |

    ![transaction_info](./images/production_deal_dealconfirmation.png)

---    

### Step 3: Save the production deal

1. After entering all mandatory fields, click `Save`.
2. The system stores the deal and navigates to the **Deal Summary** tab.
3. The **Deal Summary** tab displays a high-level overview of the deal.

    ![transaction_info](./images/production_deal_dealsummary_save.png)

---

## Additional tabs in the Production Deal Capture screen

The **Production Deal Capture** screen provides multiple tabs, each serving a specific function to manage, review, and analyze a Production Deal effectively. Below is a detailed explanation of each tab and its functionality.

### Deal Summary tab

This tab provides a comprehensive summary of the deal and helps monitor deal performance across different dimensions. It includes three view options:

| Field                | Description |
|----------------------|-------------|
| Monthly Volumes      | Displays monthly volume usage for the selected year. Helps track consumption against contracted volumes on a month-by-month basis. |
| Projected Cashflow   | Shows estimated cash inflows and outflows over the deal’s duration based on pricing and consumption patterns. Useful for financial forecasting. |
| Mark to Market       | Reflects unrealized gain or loss by comparing the contracted deal price with current market prices. Helps assess financial exposure and market risk. |

![deal_summary](../images/configure_deal_18.png)

**Example usage:**

* If you want to review how much gas volume was used in **March 2025**, select **Monthly Volumes**, choose the year, and review the breakdown by month.  
* To check expected revenue or expense over the next few months, switch to **Projected Cashflow**.  
* To assess your exposure to current market fluctuations, refer to **Mark to Market**, which shows gains or losses based on market price changes.

---

### Physical Pricing tab

This tab allows users to configure pricing tiers for the deal. By default, pricing tiers are auto-generated when a Production Deal is created. Users can click **add a new tier** to configure additional pricing structures. Refer to [How to configure a pricing deal](../../pricing/configure_pricing.md).

![physical_pricing](../images/configure_deal_19.png)

---

### Deal Volumes tab

This tab provides detailed distribution of deal volumes and available volumes for billing and nominations. It contains the following sub-tabs:

| Sub-tab            | Description |
|--------------------|-------------|
| Volume by Period   | Visible only if the volume source is selected as volume by period w/ tolerance. Displays volume distribution either by month or daily, based on pricing and volume period settings. |
| View by BAV        | Displays volume details across stages: contractual quantity, planned, unscheduled, nominated, scheduled, estimated actual, actual, and best available volume (BAV). |
| Raw Data Detail | _(to be added)_ |

![deal_volume](../images/configure_deal_20.png)

Key features in **View by BAV** tab:  

* **Date Range**: specify start and end dates to filter BAV data.  
* **Load Daily Volumes**: load volume data for the defined date range.  
* **Recalculate Dailies** using dropdown options: contractual quantity (CQ), planned volumes (PV), or both CQ and PV.

![deal_volume](../images/configure_deal_21.png)

---

### Credit Exposure tab

This tab displays credit exposure for the deal, showing financial exposure against the customer’s credit limits. It helps monitor risk and ensure deal execution within approved credit lines.

![credit_exposure](../images/configure_deal_22.png)

---

### Fees tab

This tab allows users to add and manage various deal-related fees. Click **add a new deal expense** to configure fees.

| Field             | Description |
|-------------------|-------------|
| Pay/Receive type  | Indicates whether the fee is a pay or receive type. |
| Fee type          | Includes broker fee, demand, sleeve, transfer, fuel loss, margin, nom mgmt, AMA opt, pipe fee, premium. |
| Calc period       | Specifies the calculation period for the fee (daily, monthly, or one-time). |
| Calc method       | Defines whether the fee is calculated based on volume or as a flat amount. |
| Per unit price    | Editable when volume-based calculation is selected; specifies price per unit volume. |
| Amount            | Editable when flat calculation is selected; displays or allows manual entry of the total fee amount. |

![fees_tab](../images/configure_deal_23.png)


#### Supported calc period and calc method combinations

Currently, nGenue supports the following valid combinations of **calc period** and **calc method**, along with their detailed functionality:

##### ✅ True Combinations

**1. Monthly — Volume**

   * The fee is applied for the provided date range as:
      ==**Fee = Volume × Price**==
   * The calculated fee is displayed in the **Fee** section.
   * For settlements that are based on the **flow month**, the system calculates the fee as:
      ==**Volume for that flow month × Price**==

This ensures that the applied fee corresponds accurately to monthly volume-based transactions.

**2. Monthly — Flat**

   * The fee is applied for the provided date range.
   * The user directly provides the **amount**, which is displayed in the **Fee** section.
   * For settlements, the fees are reflected as:  
       ==**Amount × fee date range (in months)**==

This combination allows applying a flat amount fee for monthly periods without volume calculations.

**3. Daily — Volume**

   * The fee is applied for the provided date range as:
      ==**Fee = Volume × Price**==
   * The calculated fee is displayed in the **Fee** section.
   * For settlements based on the **flow month**, the fees are calculated as:
      ==**Volume for that flow month × Price**==

This ensures daily volume-based fees are properly accounted for during monthly settlements.

**4. One time — Flat**

   * The fee is applied for the provided date range.
   * The user directly provides the **amount**, which is displayed in the **Fee** section.
   * For settlements, if the **flow month** falls between the fee and deal date range, the fee is directly reflected in the settlement as is, with **no additional calculation performed.**

This combination is ideal for applying one-time, fixed fees without ongoing calculations.

---

##### ❌ False combinations (not supported)

**1. Daily — Flat**

This combination is not supported, as daily flat-rate fees are not calculated or displayed by the system.

**2. One time — Volume**

This combination is not supported, since applying a volume-based fee for a one-time period is not handled by the system.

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
![documents_tab](../images/configure_deal_24.png)

---

### Nominations tab

This tab displays nominations associated with the deal. When the **Production Autonom** checkbox is enabled, the system automatically generates nominations based on the nominated volumes defined in the view by BAV tab.

---

### Confirmation Compare tab

This tab allows users to compare the deal’s captured details with confirmations received from counterparties to ensure accuracy and consistency between internal and external records.

---

### Trader Intent tab

This tab captures the trader’s reasoning or strategy behind executing the deal. It is useful for audit trails and business insights, helping management and risk teams understand deal objectives and context.
![trader_intent_tab](../images/configure_deal_25.png)

---

### Activity Log tab

The Deal activity log tab provides a complete audit trail of changes made to deals, including the user who made each change and the exact date and time it occurred.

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

![activity_log_tab](../images/configure_deal_26.png)

---


## Next steps

{% include-markdown "../../variable/post_deal_activities.md" %}

---
