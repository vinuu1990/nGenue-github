# Configure ldc pool

**LDC pool configuration** plays an important role in the retail setup process. It improves operational efficiency and ensures accurate billing. The system uses it to link accounts with specific pooling rules, default values, and delivery parameters. Properly configured pools help track and bill gas usage correctly, in line with the LDC’s operational and contractual requirements.

The **LDC Pool (LDC Configuration)** screen lets you create and manage gas pools that group customer accounts under a shared delivery, balancing, and billing structure. Proper configuration ensures accurate gas allocation, nomination, billing, and operational control within **nGenue**.

---

## Prerequisites

Before configuring an LDC pool, ensure that:

- You have permission to add or modify records in the **LDC Pool** screen.
- The [LDC](../ldcs_configure.md) is already created.  
- Required [pipelines](../../getting_started/configure_pipeline.md#step-2-create-a-pipeline-record) and [pipeline locations](../../getting_started/configure_pipeline.md#step-4-create-a-pipeline-location) are configured.  
- [Rates, charges, and billing rules](../../getting_started/configure_rates_tariffs.md) and related master data are configured.

---

## Procedure to configure LDC pool

### Step 1: Access the LDC pool screen

1. Log in to **nGenue**.  
2. Click the `Search` icon.  
3. Enter *LDC Pool* in the search bar.  
4. Select `LDC Pool` from the results.

     ![pool_management_1](../images/pool_management_1.png)

5. The **LDC Pool** screen opens.
6. The screen contains two main sections:

     * **Pool Selection**: Displays existing pool records for the selected LDC.
     * **Pool Details**: Allows users to create, update, and manage pool configuration.

         ![pool_management_2](../images/pool_management_2.png)
   
---

### Step 2: Create a pool record

1. In the **Pool Details** section, click `Add`.

     ![pool_management_3](../images/pool_management_3.png)

2. Enter the required pool details.

    | Field                   | Description                                                                     |
    | ----------------------- | ------------------------------------------------------------------------------- |
    | Pool ID                 | System-generated identifier for the pool.                                       |
    | LDC                     | LDC associated with the pool.                                                   |
    | Primary Pipeline        | Main pipeline used for delivery and transportation.                             |
    | Pipeline Location       | Pipeline location associated with the pool.                                     |
    | Account Number          | Account number assigned to the pool.                                            |
    | Account Suffix          | Additional account identifier, if applicable.                                   |
    | Description             | Description of the pool.                                                        |
    | Primary City Gate       | City gate associated with the pool, if applicable.                              |
    | Internally Defined Pool | Shows whether the pool is managed internally rather than defined by the LDC.    |
    | Pool Is Active          | Makes the pool available for operational use.                                   |
    | Marketer                | Marketer responsible for the pool.                                              |
    | Supply Aggregation      | Defines supply aggregation behavior for the pool.                               |


    ![pool_management_4](../images/pool_management_4.png)

3. Confirm the basic pool details are accurate before you configure the tabs.

---

!!!info
     The LDC pool details screen has multiple tabs. Each tab captures specific information needed to manage an LDC pool in the system. These tabs define operational, financial, compliance, and supply aggregation details. They help ensure smooth gas distribution, proper balancing, and accurate reporting.

Here’s an explanation of each tab:

---

#### Pooling Rules tab

This tab allows users to set the rules for how gas is pooled and allocated within the LDC. It includes settings for balancing, nomination procedures, and aggregation methods.

These settings help deliver gas efficiently to all customers in the pool while meeting regulatory and contractual requirements.

| Field | Description |
|------------|------------|
| Pool Nomination Calculation Method | Determines the method used to calculate nominations for the pool. Options include: manual input, where the user manually enters nomination values; member nomination sum, where the pool nomination is automatically calculated as the sum of all member nominations; and multi-point daily input, which allows users to allocate nominations to multiple points within the pool daily. The selected method directly impacts how supply is allocated and scheduled. |
| Set Pool Nom to Match Sum of Member Noms | When enabled, the total pool nomination value is automatically set to match the combined total of all individual member nominations. This ensures the pool’s total gas volume equals the sum of its members’ inputs. It helps maintain balance and prevent discrepancies. |
| Enable Automated Multi-Point MDQ Allocation | Automates the allocation of the maximum daily quantity (MDQ) across multiple points within the pool. This feature is useful when a pool receives gas from various sources, ensuring that the available MDQ is distributed efficiently without manual intervention. |
| This Pool Uses Cycle Billing | Activates cycle-based billing, where charges are calculated at predefined intervals (e.g., monthly, biweekly) instead of on a per-transaction basis. This ensures consistency in invoicing and aligns with utility or supplier billing practices. |
| This Pool Requires EDI Enrollment of Facilities | Specifies whether electronic data interchange (EDI) enrollment is required for the facilities associated with this pool. EDI automates communication between the system and external entities (e.g., LDCs, suppliers), streamlining data exchange, compliance, and billing processes. |
| Calendar Conversion Method For Cycle Reads | Defines how cycle meter readings are converted for billing and balancing purposes. This is important for LDCs that operate on different cycle schedules and need to standardize readings to ensure accurate calculations. |
| Penalties Are Assigned to Pool (Not to Members) | When enabled, the system applies penalties for imbalances, non-compliance, or contract breaches at the pool level instead of assigning them to individual members. This supports centralized penalty management. |
| Pool Owns Bank Volumes | Indicates whether the pool itself holds and manages banked gas volumes. If enabled, the pool has the authority to store excess gas and use it for future needs, ensuring better supply flexibility. |
| End Users Owns Daily Imbalance | Determines if end users are responsible for managing daily imbalances within the pool rather than the pool administrator. This setting affects how imbalance charges are assigned and managed. |
| Allow Inter-Pool Bank Trade | Enables the ability to transfer or trade banked volumes between different pools. This helps optimize gas storage management and allows for strategic trading between pools. |
| Allow Pooling Activity to be Prorated to Members | When enabled, pooling activity such as imbalances and trades is proportionally distributed among pool members based on predefined allocation rules. This ensures fair distribution based on participation levels. |
| Allow Members to Reallocate Deliveries | Grants pool members the ability to redistribute gas deliveries among themselves to optimize supply distribution and balance within the pool. |
| Allow Members to Trade | Permits members to engage in gas trades within the pool. This allows for internal balancing and flexibility in supply management. |
| Allow Members to Trade Outside of Pool | Grants members permission to trade gas outside of their designated pool, providing additional flexibility in managing supply contracts. |
| Pool Peak Months | Defines the peak demand period for the pool, typically covering multiple months, ensuring better gas procurement and planning. |
| Pool Owned Storage Target % Group | Sets a percentage target for storage allocation within the pool, defining how much gas should be reserved in storage facilities. |
| Enable Daily LDC Determined Min/Max | Allows the local distribution company (LDC) to set daily minimum and maximum limits for the pool, ensuring better control over supply and demand variations. |
| Month-End Tolerance Calculation | Specifies how month-end tolerances are calculated, determining whether overages or shortages are carried forward, adjusted, or penalized. |
| Peak Tolerance | Defines the acceptable percentage tolerance for gas supply during peak demand periods, ensuring operational flexibility while maintaining compliance. |
| Off Peak Tolerance | Sets the acceptable percentage tolerance for gas supply outside of peak periods, allowing for balanced allocations. |

![pool_management_5](../images/pool_management_5.png)

---

#### Billing Rules tab

This section is used to configure billing-related parameters, including rate structures, calculation methods, and invoicing cycles. It ensures that billing is aligned with contractual agreements and regulatory guidelines, preventing discrepancies in customer invoices and revenue collection.

| Field | Description |
|------------|------------|
| Pricing agreements for members are applied to | Determines how pricing agreements are applied to pool members. Options include: <br> **City Gate Delivery**: Pricing is applied at the city gate level, based on gas delivered into the distribution system before downstream losses or consumption. <br> **Burner Tip Delivery**: Pricing is applied at the end-user consumption point, reflecting total delivered gas including transportation and distribution effects. <br> **Net Usage**: Pricing is applied based on actual net gas consumption after accounting for losses, adjustments, and imbalances. The selection affects cost calculations and billing methodologies. |
| Automated Nominating | Allows the system to automatically adjust nominations to match expected gas usage. If enabled, nominations are generated without manual input. |
| Automatically Force Nominations to equal Net Usage | When selected, the system ensures that the nominated gas volume matches the expected net usage, reducing discrepancies between supply and demand. |
| Force Nom To | Defines whether forced nominations should be directed to **City Gate** or **Burner Tip**. This impacts how gas is allocated within the system. |
| Billing Start - End Dates | Determines how billing periods are calculated. Options include; <br> **None - Display Month Only**: Displays billing using only the month label without defined start and end dates. <br> **Use Calendar Month**: Calculates billing periods based on standard calendar months (1st to last day of the month). <br> **Pull from LDC Pool Invoice**: Derives billing start and end dates directly from the LDC pool invoice configuration. <br> This setting ensures alignment with invoicing cycles. |
| Cash Out Options | Allows configuration of cash-out processes for pool members. <br> If **Enable Cashouts** is selected, additional fields become available for defining entity selection, frequency, and tolerance values. |
| Cash out Entity | Specifies which entity (such as an LDC or marketer) is responsible for handling cash-outs in case of excess or shortage of gas supply. |
| Cash out Frequency | Defines how often cash-outs occur, such as monthly or based on a predefined tolerance level. This impacts financial settlements between pool participants. |
| Daily Tolerance Value | Sets the acceptable tolerance level for daily gas imbalances before triggering cash-out adjustments. |
| LDC Charge - Over | Specifies the charge applied by the LDC when gas supply exceeds the agreed-upon limits. This ensures compliance with contractual agreements. |
| LDC Charge - Under | Defines the charge imposed by the LDC when gas supply falls below the required level, helping to manage shortfalls efficiently. |
| By Default, Buy Back margins are tax-exempt for pool members | If selected, buy-back margins (revenues generated from gas buybacks) are considered tax-exempt for pool members, ensuring accurate tax calculations. |
| Adjust Billing Display to LDC Method by | Allows users to shift the billing display date based on LDC requirements. The adjustment is defined in days to align with the LDC’s billing schedule. |
| By Default, Prevent End Users from receiving collection letters | When enabled, prevents end users from receiving automated collection letters in case of non-payment, reducing customer disputes. |
| LDC Commodity Costs for this pool are based on index | Allows users to select an index-based pricing model for LDC commodity costs, ensuring dynamic cost adjustments based on market fluctuations. |
| Default Marketer Agency and Billing Authorization | Defines how marketer agencies handle billing. Options include; <br> **None**: No marketer billing authorization is assigned, and billing responsibilities remain with the default system configuration. <br> **Authorized Agent**: The marketer is authorized to act on behalf of the LDC for billing and related financial processes. <br> **Receive LDC Bills Only**: The marketer only receives LDC-issued bills without handling invoicing or payment processing. <br> **Pay LDC Bills; Add to Invoice**: The marketer pays LDC bills and includes the charges in customer invoices for recovery. <br> **Billed by LDC; Marketer Generates**: The LDC issues bills, and the marketer generates corresponding customer invoices. <br> **Consolidated G&E Bill**: Gas and electricity charges are combined into a single consolidated bill for customers. <br> **Billed by LDC; LDC Generates**: The LDC issues bills and also generates the final customer invoices directly. <br> <br> Each option determines who is responsible for invoicing and payment collection. |

![pool_management_6](../images/pool_management_6.png)

---

#### Default Values tab

This section stores default values that automatically fill in fields during LDC pool setup. These defaults keep data consistent and reduce manual work when you configure the pool.

| Field | Description |
|------------|------------|
| Bill Format | Defines the format in which bills will be generated and presented to end users. The selection affects how invoices appear and are distributed. |
| Show Prior Balances On Invoice | When enabled, previous outstanding balances will be displayed on the invoice to provide visibility into past due amounts. |
| Validate Defaults | A validation button that checks whether the default settings are correctly configured based on system rules and requirements. |
| Consolidation Level | Determines how invoices are consolidated. Options include **End User**, meaning each user receives an individual invoice, or other available consolidation methods. |
| Line Detail Level | Specifies how invoice line items are displayed. Options include; <br> **All Facilities on one Page**, meaning all facility-related charges are grouped into a single invoice page. |
| Report Volumes In | Defines the unit of measure (e.g., MMBtu, Therms, or Cubic Feet) used for reporting gas volumes in invoices and reports. |
| Round Volumes To | Sets the decimal precision for reported gas volumes, ensuring standardized rounding (e.g., to 2 decimal places). |
| Forecast Method | Specifies how gas demand is forecasted. Options include methods such as **Daily Profile - Using Degree Day Data**, which considers temperature variations to predict consumption. |
| Customer Service Rep | Assigns a default customer service representative responsible for handling inquiries and managing accounts. |
| Initial Contract Status | Defines the default status of newly created contracts, such as **Pending**, **Active**, or **Under Review**. |
| Meter Read Interval | Sets the frequency at which meter readings are taken (e.g., monthly, bi-monthly) for accurate billing and forecasting. |
| Initial EDI Enrollment Status | Determines the default enrollment status for Electronic Data Interchange (EDI) transactions, which facilitate automated data exchange with utilities and suppliers. |
| Enable Estimated Meter Reads | Allows estimated meter readings when actual reads are unavailable, ensuring continuous billing even if meter data is missing. |
| Enable Financial Storage | Enables the ability to store financial transactions or balances over time for accounting and reporting purposes. |
| Annual Percent | Specifies the percentage rate applied for financial storage calculations, influencing interest accruals or adjustments. |
| Weather Zone | Defines the default weather zone for gas consumption forecasting, ensuring accurate demand predictions based on climatic conditions. |
| Cash Receipt Method | Determines how cash receipts are processed. Options include methods such as **Match Payments to Specific Invoices**, ensuring payments are allocated correctly. |
| Deposit Required | When enabled, requires customers to provide a deposit before initiating service, reducing financial risk. |
| Remit to | Defines the default recipient (bank or entity) where payments should be remitted. |
| Wire to | Specifies the banking details for wire transfers, ensuring correct routing of electronic payments. |
| Form of Payment | Defines the default payment method for customers, such as **Cheque**, **Electronic Transfer**, or **Credit Card**. |
| Payment Terms | Sets the default payment terms (e.g., **20 Days from Invoice Date**), indicating when payments are due. |
| Min Days | Specifies the minimum number of days allowed before payments are considered overdue. |
| Pricing Product | Defines the default pricing product applied to transactions, ensuring consistency in cost calculations. |
| Retail Billing Method | Determines how retail billing is managed. Options include **Rate Ready**, where prices are pre-determined before billing. |
| Late Charges - Finance Method | Defines the method used to calculate finance charges for late payments. Options include; <br> **None**: No finance charges are applied for late payments. <br> **Fixed Rate**: Applies a predefined fixed percentage or amount as finance charges on overdue payments.  <br> **Custom APR**: Applies finance charges using a user-defined annual percentage rate (APR) for late payments. |
| Enable Late Fee | When enabled, applies a late fee to overdue invoices. |
| Stop Late Fees | Specifies the number of days after an account is sent to collections when late fees should no longer be applied. |
| Defined Rate | Sets a predefined rate for calculating finance charges on overdue payments. |
| Minimum Late Fee | Specifies the minimum fee applied for late payments, ensuring a baseline charge regardless of outstanding balance. |
| Custom APR | Allows users to set a custom annual percentage rate (APR) for calculating finance charges. |
| Account Number | Specifies the general ledger (GL) account number associated with financial transactions. |

![pool_management_7](../images/pool_management_7.png)

---

#### MDQ/MDN Calculations tab

This tab lets users set up calculations for Maximum Daily Quantity (MDQ) and Maximum Daily Nomination (MDN). These values define the daily limits for gas nominations in a pool.

They help ensure supply planning stays within operational and contractual limits.

| Field | Description |
|------------|------------|
| MDQ Calculation Method - Calculation Method | Specifies the method used to determine the maximum daily quantity (MDQ) for the pool. The available options include; <br> **Sum of Member Variable**: Calculates MDQ by summing specific variables of pool members. <br> **Fixed Volume**: Assigns a predefined fixed volume as MDQ. <br> **Percentage of a Variable**: Calculates MDQ as a percentage of a selected variable. |
| MDQ is Calculated | Indicates whether the MDQ value is computed automatically based on the selected calculation method or if it requires manual input. If enabled, the system will determine the MDQ dynamically. |
| MDQ Rounding Method | Defines how the MDQ value should be rounded to ensure consistency in calculations. The rounding method determines whether values are rounded up, down, or to the nearest whole number or decimal. |
| MDQ Rounding Unit | Specifies the level of precision for rounding MDQ values. Options may include; <br> **None**: No rounding is applied. <br> **Whole Number**: Rounds to the nearest whole unit. <br> **Decimal Precision**: Rounds to a specific decimal place. |
| Percentage of | If the **Percentage of a Variable** option is selected in the MDQ calculation method, this field allows the user to choose the variable to be used as the base for percentage calculations. The MDQ will be determined as a percentage of the selected variable's value. |
| Sum of | If the **Sum of Member Variables** method is selected, this field specifies which variables will be summed to derive the total MDQ. The selected variables from individual members in the pool contribute to the final MDQ value. |
| MDQ is in Effect | Determines when the calculated MDQ value is applied within the system. The available options include; <br> **Peak Only**: MDQ applies only during peak periods. <br> **Off-Peak Only**: MDQ applies only during off-peak periods. <br> **Always**: MDQ applies at all times. |
| MDN Calculation Method - Calculation Method | Specifies the method used to calculate the minimum daily nomination (MDN) for the pool. The available options include; <br> **Fixed Volume**: Sets a predefined minimum volume. <br> **Percentage of a Variable** : Calculates MDN as a percentage of a selected variable. <br> **Sum of Member Variables**: Adds up values from pool members to determine MDN. <br> **Manual Daily Input**: Require users to enter the MDN manually. <br> **This Pool has no MDNs**: Indicates that MDNs are not applicable for this pool. |
| MDN Is Calculated | Indicates whether the MDN value is calculated automatically by the system based on the selected method or if it must be manually entered by the user. If enabled, MDN is dynamically determined. |
| MDN Rounding Method | Defines how the MDN value should be rounded to maintain consistency. It ensures uniformity in calculations by rounding up, down, or to a specific decimal place, depending on the selected rounding method. |
| MDN Rounding Unit | Determines the unit in which MDN values are rounded. Options include; **None**: No rounding. <br> **Whole Number**: Rounds to the nearest whole unit. <br> **Decimal Precision**: Rounds to a specific number of decimal places. |
| Sum of | If the **Sum of Member Variables** method is selected for MDN, this field specifies which variables from individual pool members are summed to determine the final MDN value. |
| MDN is in Effect | Defines the period during which the MDN value is applicable. Options include; <br> **Peak Only**: MDN applies during peak periods. <br> **Off-Peak Only**: MDN applies during off-peak periods. <br> **Always**: MDN is in effect at all times. |

![pool_management_8](../images/pool_management_8.png)

---

#### Storage Definition tab

This section lets users set gas storage parameters, such as injection and withdrawal rates, storage capacity limits, and contract obligations for stored gas.

Proper storage management helps maintain reliable supply and reduces the impact of price changes.

| Field | Description |
|------------|------------|
| Storage Allowance Calculation Method - Calculation Method | Defines the method used to calculate the storage allowance for the pool. Options include **Percentage of a Variable** (storage is allocated based on a percentage of a selected variable) and **Sum of Member Variables** (storage is determined by summing specific variables from pool members). |
| Percentage (i.e., 10.00%) | If the **Percentage of a Variable** method is selected, this field specifies the percentage used to determine the storage allowance. For example, entering **10.00%** means storage is set at 10% of the selected variable. |
| Percentage of | If the **Percentage of a Variable** method is chosen, this field allows the user to select the base variable from which the percentage will be calculated. The storage allowance will be derived from this variable. |
| Sum of | If the **Sum of Member Variables** method is selected, this field allows users to define which variables from pool members should be summed to determine the total storage allocation. |
| Storage is Enforced | Specifies whether the storage enforcement applies on a **Daily** or **Monthly** basis. <br> **Daily enforcement** means storage limits are monitored daily, while **Monthly enforcement** applies aggregated storage limits over the entire month. |
| Critical Day Limitations - Short | Defines the short-term storage limitations that apply during critical demand days. This may represent restrictions on storage withdrawals or injections during peak periods. |
| Critical Day Limitations - Long | Specifies long-term storage limitations that apply over an extended duration. This may include seasonal or monthly storage constraints to ensure supply reliability. |

![pool_management_9](../images/pool_management_9.png)

---

#### Churn Rates/Forecasting tab

This tab helps analyze customer retention and predict future churn in the LDC pool. Users can set churn percentages, review past data, and use forecasting models to predict changes in customer demand.

This supports proactive planning of supply strategies.

| Field                 | Description |
|-----------------------------|-------------|
| Start Year        | Allows users to set the range of years for churn and forecasting analysis. Selecting a wider range provides a broader trend analysis, but too large a range might include outdated data that may not reflect current conditions. |
| Average Weather Factors       | Enables users to input heating and cooling adjustment factors to account for seasonal variations in gas demand. These values impact forecast accuracy, as extreme weather conditions can cause unexpected demand spikes or declines. |
| LDC       | Specifies the Local Distribution Company (LDC) associated with the pool. This is required to link the pool data to the correct LDC, ensuring accurate forecasting and churn rate calculations. |
| Pool Name                   | Displays the name of the gas pool. This helps in identifying the group of customers managed under the same delivery and balancing conditions. |
| Pool Account                | Represents the account number assigned to the pool. Required for tracking and managing transactions related to the pool. |
| Year                        | Specifies the year for which churn rates and forecasts are being calculated. This allows users to review historical churn trends and project future customer movement. |
| Month                       | Defines the specific month within the selected year. This is important for month-over-month churn analysis and forecasting. |
| Growth/Churn (Year Over Year %) | Indicates the percentage of customer growth or churn compared to the previous year. A positive value suggests growth, while a negative value indicates customer attrition. Useful for understanding customer retention and identifying risk factors affecting pool stability. |
| Actual Churn                | Represents the actual churn percentage recorded in the system. This is used to compare forecasted and real-world data, ensuring the forecasting model's accuracy. |
| Forecast Notes              | Allows users to enter notes related to churn rate forecasting. Useful for adding context to changes, such as market conditions or policy changes affecting churn rates. |
| FORECAST_LAST_UPDATED       | Displays the last updated timestamp for the forecast data. This ensures users work with the most recent data for accurate decision-making. |
| FORECAST_LAST_UPDATED_BY    | Shows the username of the individual who last updated the forecast. Helps in tracking modifications and ensuring accountability. |

![pool_management_10](../images/pool_management_10.png)

!!! note "Note"
    1. Selecting an inappropriate LDC may lead to inaccurate forecasting results.
    2. Churn rates should be monitored closely, especially if a pool has a high attrition rate, to take preventive actions.
    3. Historical data should be analyzed alongside forecasts to ensure reliability in business planning.

---

#### BTU Rates tab

This tab defines the British Thermal Unit (BTU) conversion rates used to measure the energy content of gas.

Natural gas is measured by volume but billed based on energy, so accurate BTU rates are important for correct billing and contract compliance.

---

#### Fuel Loss Rates tab

This section records the percentage of gas lost during transport and distribution. Users can set fuel loss calculations to adjust supply volumes.

This ensures end users receive the contracted energy amount after accounting for transportation losses.

---

#### Delivery Points tab

This tab defines the physical delivery locations for gas supplied to the LDC or its customers.

It includes pipeline interconnections, city gates, and other receipt or delivery points. This helps track gas supply and logistics clearly.

---

#### Retail Demand Pools tab

This section groups retail customers with similar demand patterns into pools. This improves forecasting and procurement efficiency.

Proper setup of demand pools helps manage supply commitments and optimize purchasing strategies.

---

#### Members (Active) tab

This tab shows all active customers or accounts linked to the LDC pool.

Users can manage pool memberships, update customer details, and ensure accurate allocation of supply and costs.

---

### Step 3: Save the pool configuration

1. Review all required fields and tab settings.
2. Click `Save`.

---

### Step 4: Verify pool configuration

1. Confirm that the pool appears in the **Pool Selection** section.
2. Confirm that the pool is marked as active.
3. Verify that required tabs are configured based on business requirements.
4. Confirm that billing, balancing, MDQ/MDN, and storage settings are accurate.

---

## Key points

- The **LDC** must be configured before creating a pool.
- Pooling rules control nomination, imbalance, trading, and balancing behavior.
- Billing rules determine how pool members are invoiced and cashouts are handled.
- MDQ and MDN settings define operational quantity limits.
- Storage settings help manage supply reliability and critical day constraints.
- Additional tabs such as BTU rates, fuel loss rates, delivery points, and members should be configured as required.

---

## Summary

The **LDC Pool** screen provides a centralized configuration workspace for managing pool-level delivery, balancing, billing, and operational rules.

By configuring pool details, pooling rules, billing rules, default values, MDQ/MDN calculations, storage definitions, and related tabs, users can ensure accurate gas allocation, billing consistency, operational control, and financial integrity across LDC pool operations.

---

