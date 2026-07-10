# Configure budget billing

A parameter-driven billing component that enables fixed, predictable billing amounts based on estimated or historical consumption. This functionality helps distribute energy costs evenly over time and is implemented as a configurable billing plan within **nGenue**.

**Budget Billing** defines how consistent billing amounts are calculated, applied, and reconciled for end users. Proper configuration ensures billing stability, improved customer experience, and accurate financial reconciliation.

---

## Prerequisites

Before you configure budget billing, ensure that:

- You have permission to add or modify records in the **Budget Billing** screen.
- The [**Local Distribution Company (LDC)**](../../ldcs/ldcs_overview.md) is configured and active.
- [**LDC pool**](../../ldcs/pool_management/configure_pool_management.md), and [**end user**](../../getting_started/end_users/create_end_user.md) are configured, with Budget billing enabled for the [**End User Configuration**](../../getting_started/end_users/create_end_user.md) tab.
- Annual usage and billing term are defined for the end user.
- Applicable tax rates and billing rules are configured.

---

## Procedure to configure budget billing

### Step 1: Enable budget billing for end user

Before creating a budget bill record:

1. Navigate to **End User Configuration > Misc Settings** tab.  
2. Enable the checkbox: `Enable Budget Billing`.  
3. Enter 

    - **Annual Usage** and 
    - **Term (months)** values.  

         ![budget_billing_1](../images/budget_billing_1.png)

4. Click `Save` to store the configuration.

### Step 2: Access the Budget billing screen

1. Log in to **nGenue**.
2. Click the `Search` icon. 
3. Enter *Budget billing* in the search bar.
4. Select `Budget Billing` from the results.

    ![budget_billing_2](../images/budget_billing_2.png)

5. The **Budget Billing** screen opens.
6. The screen contains two sections:

    - **Budget Bill Query**: Filters budget billing records
    - **Budget Bill Records**: Displays billing records

         ![budget_billing_3](../images/budget_billing_3.png)

### Step 3: Configure query filters

1. The **Budget Bill Query** section lets users filter data based on specific criteria to retrieve relevant budget billing records.

    | Filter | Description |
    |---|---|
    | [LDC](../../ldcs/ldcs_overview.md) | Displays the ldc managing the billing account. Data for this dropdown is fetched from the [**LDC configuration**](../../ldcs/ldcs_configure.md) screen. Selecting an LDC filters records for that utility provider. |
    | [Pool](../../ldcs/pool_management/understand_pool_management.md) | Represents a logical grouping of end users or meters, used to filter data for a specific portfolio or region. |
    | [Rate](../../getting_started/configure_rates_tariffs.md) | Indicates the tariff type (e.g., Residential, Commercial, or Industrial). Filters records based on the selected rate schedule. |
    | Exclude Closed Budgets | A checkbox that hides closed or finalized budget billing accounts from search results. When checked, only active budget billing records are displayed. |
    | Bill Schedule | Represents the billing frequency or schedule (e.g., 1st of month, 15th of month). Filters records according to the billing cycle. |
    | Date | A date-based filter used to find records from specific billing or creation periods. |
    | Name | Allows searching budget billing records by end user name or account holder. |

2. After setting the filters, click `Load Budget Bill Records` to display matching records in the Budget bill records section for review or configuration.

     ![budget_billing_4](../images/budget_billing_4.png)

### Step 4: Create a budget billing record

1. In the **Budget Bill Records** section, click `New`.

    ![budget_billing_6](../images/budget_billing_6.png)

2. The **End User Lookup** window appears.

    ![budget_billing_7](../images/budget_billing_7.png)  

3. Search and select an end user using the **End User Lookup** screen.
4. Click `Accept`.

    ![budget_billing_8](../images/budget_billing_8.png)


### Step 5: Configure budget billing setup

The **Add/Edit budget bill setup** screen contains multiple tabs:

#### Setup tab

| Field | Description |
|---|---|
| End User | Displays the name of the selected customer or account automatically. This field is non-editable and is used to confirm that the record is being configured for the correct end user. The value is fetched from the **End user lookup** screen. |
| Date Range | Specifies the effective billing period for which the budget billing applies. It consists of two subfields: <br>• **Apply Budget Amount for Meter Reads Starting On or After:** The start date of the billing period. The budget billing calculation begins with this date. <br>• **Ending Before:** The end date that defines when the current budget billing period stops being active. <br>This ensures the system accurately applies the billing amount within the defined period and prevents overlapping records. |
| Amount to Bill per Meter Read | Defines the fixed amount or rate that should be billed for each meter read within the defined period. <br>This field is crucial because it determines the periodic billing amount applied to the customer’s account. <br>**Example:** If an end user consumes 500 units annually and you set `$0.20` as the amount to bill for each meter read, the system calculates total budgeted bills based on that rate. <br>This helps maintain a consistent monthly billing amount, reducing variations from fluctuating usage. |
| Apply True-up To | Indicates the meter read date to which the **true-up adjustment** applies. True-up is a process used to reconcile differences between estimated (budgeted) and actual charges once real consumption data is available. <br>This field ensures the true-up is correctly mapped to the relevant billing period, allowing accurate financial reconciliation. <br>**Example:** If the budget period ends in December, you may apply true-up to the first meter read of January. |
| Total Budget Bills | Displays the system-calculated total billing amount for the defined period. It is calculated as: <br>**Total budget bills = Annual usage × Amount to bill per meter read** <br>This field is auto-populated and cannot be edited manually. It provides an overview of the total expected charge based on the configured budget parameters. <br>**Example:** If annual usage = 500 and rate = $0.20, total budget bills = $100. |
| Actual Charges | Displays the cumulative actual charges recorded for the selected end user and billing period. The data in this field is automatically fetched from the **Actual charges tab**, which contains system-generated or imported actual meter read data. <br>This field enables comparison between forecasted and actual costs. |
| Current Balance | Represents the difference between the **Total actual charges** and **Total budget bills**. It helps determine whether the end user has overpaid or underpaid relative to actual consumption. <br>Calculated as: **Current balance = Total actual charges – Total budget bills** <br>**Example:** If actual charges are $120 and budget bills total $100, the current balance is $20, indicating an under-billed amount. |
| True-up Checkbox | A confirmation control used to indicate whether the **true-up** process for the selected budget period has been completed. <br>When checked, it confirms that actual charges have been reconciled against budgeted amounts and no further adjustments are pending. <br>This checkbox is often used during end-of-period reconciliation to finalize billing records. |

!!!info "Formula references"
    Total Budget Bills = Annual Usage × Amount per Meter Read <br>
    Current Balance = Actual Charges – Total Budget Bills


![budget_billing_9](../images/budget_billing_9.png) 

#### Budget Bill History tab

1. Displays historical budget billing records created previously for the same end user.
2. When history exists, the system automatically displays related data, such as billing periods, billed amounts, and true-up adjustments.
3. Helps users track billing adjustments and plan renewals over time.

    ![budget_billing_12](../images/budget_billing_12.png)

#### Actual Charges tab

1. Displays the actual meter read charges for the selected end user and billing period.
2. The system automatically populates the total from this tab in the **Actual Charges** column of the **Add/Edit Budget Bill Setup** pop-up window.
3. Use this tab during the true-up process to reconcile differences between budgeted and actual charges.

### Step 6: Save and manage records

Click `Accept` to save the configuration.
The record appears in the **Budget Bill Records** section.

### Step 7: View and filter records

1. After creating budget bill records, use filters such as **Date Range**, **End User**, or **Status** to narrow the results.
2. Click `Load Budget Bill Records` to refresh the data and display only matching records.
3. Review records regularly to ensure accuracy and update them as needed.

![budget_billing_12](../images/budget_billing_13.png)

### Step 7: Verify the configuration

1. Confirm that:

    - Budget billing records are created successfully.
    - Amounts are calculated correctly.
    - True-up settings are properly configured.

2. Budget billing is ready for operational use.

---

## Key points

- Provides predictable billing for customers.
- Uses historical or estimated consumption.
- Supports reconciliation through true-up.
- Improves billing consistency and transparency.
- Reduces billing fluctuations.

---

## Summary

The **Budget Billing** configuration enables you to create consistent and manageable billing plans within **nGenue**.

By distributing costs evenly and reconciling differences through true-up, you ensure accurate billing, improved customer satisfaction, and efficient financial management.

---

<!-- 

    Once filters are set, click on **Load budget bill records** to display matching records in the **Budget bill records** section for review or configuration.

    #### Budget bill records section

    The **Budget bill records** section displays the budget billing records that match the selected filters. Each record corresponds to a specific **end user**, **billing period**, and **budget amount** configuration.
    ![budget_billing_5](../images/budget_billing_5.png)


### Step 3: Create a new budget bill record

1. Open the **Budget billing** screen.  
2. In the **Budget bill records** section, click **New**.
    
3. The **End user lookup** window appears.
4. In the **End user lookup** screen, use the **End user query** section to search for an end user.  
5. Available search parameters include:  
    * Invoice number  
    * End user name  
    * Account number  
    * LDC account number
    * End user ID and more..

6. Select the **Search by** option, enter a value, and click **Search**.
    
7. The **End user results** section displays all matching records.  
8. Select the desired end user and click **Accept** to proceed.
    

### Step 4: Add or edit budget bill setup

After selecting the end user, the **Add/Edit budget bill setup** screen appears.
 

This screen contains three tabs:

**a. Setup tab**

The **Setup tab** defines the parameters for the selected end user’s budget billing plan.




!!!note "Formula references:"
    * **Total budget bills = Annual usage × Amount to bill for each meter read**  
    * **Current balance = Total actual charges – Total budget bills**

After entering all required details, click **Accept** to save the record. 
![budget_billing_10](../images/budget_billing_10.png) <br>

The newly created budget bill record appears in the **Budget bill records** section.
![budget_billing_11](../images/budget_billing_11.png)

**b. Budget bill history tab**

The **Budget bill history** tab;

1. Displays historical data of previously created budget bill records for the same end user.  
1. When history exists, the related data (e.g., billing periods, billed amounts, true-up adjustments) is automatically displayed.  
1. Helps track the evolution of billing adjustments and plan renewals.
    ![budget_billing_12](../images/budget_billing_12.png)

**c. Actual charges tab**

The **Actual charges** tab;

1. Displays the actual meter read charges for the selected end user and billing period.  
1. The total from this tab is automatically populated in the **Actual charges** column of the **Add/Edit budget bill setup** popup window.  
1. Used during the **true-up** process to reconcile differences between **budgeted** and **actual** charges.


### Step 5: Viewing and filtering records

1. Once budget bill records are created, use available filters such as **Date range**, **End user**, or **Status** to narrow results.  
1. Click **Load budget bill records** to refresh and display only relevant records.
    
1. Review records periodically for accuracy and update as required.

---

## Example scenario

**Example:**

* **Annual usage**: **`500`** (defined in the [**End user configuration**](../../getting_started/end_users/create_end_user.md) screen)  
* Amount to bill per meter read: **`$0.20`** (entered in the **Add/Edit budget billing setup** screen)  

**Calculation:**

* **`Total budget bills = 500 × 0.20 = $100`**  

This value is auto-calculated and displayed in the **Total budget bills** column.  
As actual charges are recorded, the **Current balance** field reflects the difference between **Total actual charges** and **Total budget bills**.

---

## Summary

The **Budget billing** screen in nGenue enables utilities to create, manage, and monitor predictable monthly billing plans for customers.  

By configuring budget billing correctly, users can:

- Provide consistent and manageable billing amounts for end users.  
- Improve cash flow predictability for utilities.  
- Ensure transparency and reduce billing-related disputes.  
- Simplify true-up and reconciliation processes at the end of each billing period.  

Regular monitoring, data validation, and timely reconciliation help maintain the accuracy and reliability of budget billing operations in nGenue.

--- -->
