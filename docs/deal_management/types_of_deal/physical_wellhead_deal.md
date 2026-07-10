# Create a physical wellhead deal

A physical wellhead deal represents an agreement for the purchase or sale of natural gas directly at the production source (wellhead). These deals typically include producer information, pricing at the wellhead, volume commitments, and gathering or transportation arrangements.

In nGenue, you create and manage physical wellhead deals through the Physical Wellhead deal capture screen. This screen allows users to define producer details, pricing mechanisms, delivery points, and operational attributes related to upstream transactions.

This guide explains how to create a physical wellhead deal and review the associated configuration options in the system.

---

## Prerequisites


{% include-markdown "../../variable/etrm_prerequisities.md" %}

---

## Procedure to create physical wellhead deal

### Step 1: Access the Deal Management screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Deal management_ in the search bar.
4. Select `Deal Management` from the results.
    
    ![deal_management](../images/configure_deal_1.png)

5. The **Deal Management** screen opens.
6. The screen contains two primary sections: <br>

   - **Deal Query** – Search and filter existing deals. <br>
   - **Deal Details** – View and configure deal information.

   For more details about these sections, see [navigating deal management screen](../navigate.md#main-content-area) article.

---   

### Step 2: Create a new physical wellhead deal

1. Click `Add Physical Well Head Deal` or press _Alt + H_.
2. The **Physical Deal Capture** screen opens.
    
    ![swap_deal_capture](./images/swap_deal_screen1.png)

#### Transaction information fields

| Field | Description |
|---|---|
| Instrument | Defines the type of deal being created. In this case, **Wellhead NG** is selected as it involves the physical delivery of natural gas. Selecting the correct instrument ensures the deal is processed under the appropriate market rules and contract terms. |
| Buy / Sell | Specifies whether the deal is a **buy** (purchase of gas) or a **sell** (sale of gas). This is crucial for financial accounting and tracking gas flow. It also determines whether the company is acquiring gas from a supplier or selling it to an end user. |
| Start Date and End Date | Defines the duration of the deal. The **start date** indicates when the deal becomes active, and the **end date** marks its expiration. Setting the correct date range ensures that contractual obligations, pricing periods, and gas deliveries align correctly. |
| Initial Volume | Specifies the **total amount of natural gas** committed under this deal. The volume is important for **scheduling deliveries**, ensuring compliance with contract terms, and forecasting supply needs. Underestimating or overestimating this value can impact financial and operational planning. |
| Volume Period | Determines whether the **initial volume** is distributed on a **daily** or **monthly** basis. This selection affects **billing calculations**, **scheduling logistics**, and **contract fulfillment**. Daily volumes are used in short-term contracts, while monthly volumes are common in long-term agreements. |
| Pricing Period | Specifies whether the **price** for the volume is set on a **daily** or **monthly** basis. This aligns with the pricing model agreed upon with the counterparty. Daily pricing is typically used for volatile markets, whereas monthly pricing provides stability. |
| Description | A brief **summary or identifier** for the deal. Helps users quickly understand the **nature, purpose, or special conditions** of the deal. Typically includes relevant details like deal type, counterparty, or special pricing conditions. |
| Trade Date | The **date when the deal was executed**. Important for **historical tracking, regulatory reporting, and risk assessment**. Trade dates impact financial reporting, as well as compliance with market regulations. |
| Trader | The **person or entity responsible for executing the deal**. Ensures accountability and allows for tracking individual traders’ activity for **audit and risk management** purposes. |
| Unit of Measure | Defines how the gas volume is measured (e.g., **MMBtu, Therms, Dekatherms**). Ensures accurate calculations for **billing, transportation, and reporting**. Different pipelines or markets may require specific units. |
| Btu Rate | The **heat content conversion factor** for natural gas. Used to **standardize gas pricing and volume conversions** across different suppliers, pipelines, and contracts. Ensures accurate valuation of gas energy content. |
| [Supply Region](../../getting_started/configure_supply_region.md) | Identifies the **geographical region** from which the gas is sourced. This field is necessary for **logistics**, **regulatory compliance**, and **pricing calculations**, as gas costs vary by location due to transportation fees and supply availability. |
| Pricing Type | Specifies whether pricing is **deal-based** or **location-based**: <br>1. **Deal-Based Pricing:** The price is set at the deal level. <br>2. **Location-Based Pricing:** The price is determined by the **pipeline location** or **market hub**. |
| Deal Source | Specifies how the deal was created (e.g., **manually entered, imported from an external system, or generated via an API**). Helps in **data validation and troubleshooting** by tracking deal origins. |
| Deal Status | Indicates the **current lifecycle stage** of the deal, such as **Created, Confirmed, Partially Pathed, Canceled, Active, or Scheduled**. Essential for **workflow management and tracking deal progress**. |
| Deal Group Type | Defines the **category under which the deal falls** (e.g., **wholesale, retail, physical, financial**). Helps in **grouping and filtering deals** based on their nature and purpose. |
| Group Identifier | A unique **grouping ID** used to link related deals together. Helps in **tracking multiple deals** that are part of a larger transaction. |
| Ext Ref ID | An **external reference identifier** used when deals are imported from **third-party trading systems or market platforms**. Helps in cross-referencing deals with external data sources. |
| Int Ref ID | An **internal reference ID** used within nGenue for **tracking and linking deals** across different modules. |
| Date/Time Updated | The **timestamp of the last modification** made to the deal. Useful for **audit tracking and version control**. |
| Updated by | The **user who last modified the deal**. Ensures accountability by tracking changes. |
| Date/Time Created | The **timestamp when the deal was initially created**. Used for **tracking deal history, financial reporting, and auditing purposes**. |
| Created By | The **user who originally created the deal**. Important for **audit trails and compliance reporting**. |
| This deal is a Template | If checked, the deal is **saved as a template**, allowing users to quickly create similar deals in the future. |


   ![transaction_info](./images/physical_wellhead_deal_transactioninfo.png)

---

#### Counterparty configuration fields

| Field | Description |
|---|---|
| [Counterparty](../../getting_started/counterparty/create_counterparty.md) | The **entity (supplier or customer)** with whom the deal is being made. |
| [Legal Entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) | The **registered business entity** of the counterparty. |
| [Business Unit](../../getting_started/configure_book_structure.md#step-3-add-a-business-unit) | The internal **division of the company** managing this deal. |
| Contact | The **point of contact** for the selected counterparty. |
| Agreement | The **contract governing the deal**. |

![transaction_info](./images/physical_wellhead_deal_counterpartyconfig.png)

---

#### Report groupings fields

| Field | Description |
|---|---|
| [Legal Entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) | The **company division** responsible for the deal. |
| [Business Unit](../../getting_started/configure_book_structure.md#step-3-add-a-business-unit) | The internal business segment handling the transaction. |
| [Portfolio/Book](../../getting_started/configure_book_structure.md#step-4-add-a-portfolio) | The **portfolio or trading book** where the deal is recorded. |
| [Strategy](../../getting_started/configure_book_structure.md#step-5-add-a-strategy) | Categorizes the deal based on the company's **market strategy**, such as hedging or speculative trading. |


![transaction_info](../types_of_deal/images/physical_wellhead_deal_reportgroupings.png)

---

#### Deal settings fields

| Field | Description |
|---|---|
| Base Load Deal | If checked, the deal follows a **base load contract**, meaning a fixed quantity of gas is delivered daily/monthly. |
| Allow Scheduling | If checked, **pipeline scheduling** is enabled. |
| Child Deal Allocation | Allows gas allocation to **sub-deals**. |
| Is Deal Locked | If checked, prevents further modifications to the deal. |
| Trigger Rights | Allows triggering rights such as adjusting volumes, extending terms, or initiating optional deliveries. |
| [Evergreen Deal](../evergreen_deal.md) | Enables automatic renewal unless terminated. |
   
![transaction_info](./images/physical_wellhead_deal_dealsettings.png)

---

#### Pipeline and location fields

| Field | Description |
|---|---|
| [Pipeline](../../getting_started/configure_pipeline.md) | The **transportation system** used to move the gas. |
| [Pipeline Location](../../getting_started/configure_pipeline.md#step-4-create-a-pipeline-location) | A specific designation within the pipeline system where the gas transaction occurs. |
| Meter # | The **unique identifier** for the meter measuring gas flow. |
| Use meter ID | Enables the **meter#** field. |

![pipeline_location](./images/physical_wellhead_deal_pipelinelocation.png)

---
    
#### Deal confirmation fields

| Field | Description |
|---|---|
| Date/time last confirmed | Displays the **most recent date and time** when the deal was confirmed. |
| Confirmed by | The **name of the user** who confirmed the deal. |
| Deal confirmation number | A **unique identifier** assigned to each confirmed deal. |
| Deal was confirmed | Indicates the **deal is officially confirmed.** |

![transaction_info](./images/physical_wellhead_deal_dealconfirmation.png)

---

### Step 3: Save the physical well head deal

1. After entering all mandatory fields, click `Save`.
2. The system stores the deal and navigates to the **Deal Summary** tab.
3. The **Deal Summary** tab displays a high-level overview of the deal.

    ![Retail_city_gate_demand](./images/physical_wellhead_deal_savedeal.png)

---

## Additional tabs in the Wellhead Physical Deal Capture screen

The Wellhead **Physical Deal Capture** screen provides multiple tabs, each serving a specific function to manage, review, and analyze a physical deal Wellhead setup effectively. Below is a detailed explanation of each tab and its functionality.

### Deal Summary tab

This tab provides a comprehensive summary of the deal and helps monitor deal performance across different dimensions. It includes three view options:

| Field                | Description |
|----------------------|-------------|
| Monthly volumes      | Displays monthly volume usage for the selected year. Helps track consumption against contracted volumes on a month-by-month basis. |
| Projected cashflow   | Shows estimated cash inflows and outflows over the deal’s duration based on pricing and consumption patterns. Useful for financial forecasting. |
| Mark to market       | Reflects unrealized gain or loss by comparing the contracted deal price with current market prices. Helps assess financial exposure and market risk. |

![deal_summary](../images/configure_deal_18.png)

**Example usage:**

* If you want to review how much gas volume was used in **March 2025**, select **Monthly volumes**, choose the year, and review the breakdown by month.  
* To check expected revenue or expense over the next few months, switch to **Projected cashflow**.  
* To assess your exposure to current market fluctuations, refer to **Mark to market**, which shows gains or losses based on market price changes.

### Physical Pricing tab

This tab allows users to configure pricing tiers for the deal. By default, pricing tiers are auto-generated when a wellhead deal is created. Users can click **add a new tier** to configure additional pricing structures. Refer to [How to configure a pricing deal](../../pricing/configure_pricing.md).

![physical_pricing](../images/configure_deal_19.png)

### Deal Volumes tab

This tab provides detailed distribution of deal volumes and available volumes for billing and nominations. It contains the following sub-tabs:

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

### Credit Exposure tab

This tab displays credit exposure for the deal, showing financial exposure against the customer’s credit limits. It helps monitor risk and ensure deal execution within approved credit lines.

![credit_exposure](../images/configure_deal_22.png)

### Fees tab

This tab allows users to add and manage various deal-related fees. Click **add a new deal expense** to configure fees.

| Field             | Description |
|-------------------|-------------|
| Pay/receive type  | Indicates whether the fee is a pay or receive type. |
| Fee type          | Includes broker fee, demand, sleeve, transfer, fuel loss, margin, nom mgmt, AMA opt, pipe fee, premium. |
| Calc period       | Specifies the calculation period for the fee (daily, monthly, or one-time). |
| Calc method       | Defines whether the fee is calculated based on volume or as a flat amount. |
| Per unit price    | Editable when volume-based calculation is selected; specifies price per unit volume. |
| Amount            | Editable when flat calculation is selected; displays or allows manual entry of the total fee amount. |

![fees_tab](../images/configure_deal_23.png)

#### Supported calc period and calc method combinations

Currently, nGenue supports the following valid combinations of **calc period** and **calc method**, along with their detailed functionality:

##### ✅ True combinations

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

### Documents tab

This tab allows users to attach documents related to the deal. Click **add new end user document** to navigate to the store customer document screen. Users can provide document description, document category, and original file name for record keeping.

![documents_tab](../images/configure_deal_24.png)

### Nominations tab

This tab displays nominations associated with the deal. When the **physical autonom** checkbox is enabled, the system automatically generates nominations based on the nominated volumes defined in the view by BAV tab.

### Confirmation Compare tab

This tab allows users to compare the deal’s captured details with confirmations received from counterparties to ensure accuracy and consistency between internal and external records.

### Trader Intent tab

This tab captures the trader’s reasoning or strategy behind executing the deal. It is useful for audit trails and business insights, helping management and risk teams understand deal objectives and context.
![trader_intent_tab](../images/configure_deal_25.png)

### Activity Log tab

The **Deal Activity Log** tab provides a complete audit trail of changes made to deals, including the user who made each change and the exact date and time it occurred.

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


## Next steps

{% include-markdown "../../variable/post_deal_activities.md" %}

---