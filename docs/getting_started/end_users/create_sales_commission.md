# Configure and manage sales commissions

Sales commissions are used to compensate sales representatives and consultants for acquiring, managing, and maintaining customer relationships that generate revenue for the organization. Commission structures help align sales performance with business objectives by rewarding individuals based on customer contracts, pricing agreements, volumes, margins, or other predefined business metrics.

Accurate commission management is essential for financial transparency, compensation planning, accounting reconciliation, and audit compliance. By automating commission calculations, organizations can reduce manual effort, ensure consistent application of commission rules, and improve visibility into sales-related expenses.

The **Sales Commission** screen allows users to configure commission rules for end users, define commission calculation methods, assign commission recipients, manage effective periods, and review historical commission calculations. Once configured, commission records can be used during commission calculation, settlement, reporting, and accounting processes.

---

## Business benefits

Using the **Sales Commission** screen helps organizations:

- Automate commission calculations using predefined business rules.
- Standardize commission structures across customer accounts.
- Improve accuracy of sales representative and consultant compensation.
- Support commission auditing and compliance requirements.
- Reduce manual commission administration activities.
- Improve visibility into commission-related expenses.
- Provide historical tracking of commission calculations and payouts.

---

## Prerequisites

Before working on the **Sales Commission** screen, ensure that:

- You have permission to add or modify records in the **Sales Commission** screen.
- Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
- The required [End User](../../getting_started/end_users/create_end_user.md), sales representative, and retail consultant records are configured.
- Relevant price agreements exist if commissions are tied to pricing structures.
- Commission calculation requirements and business rules have been defined.
- The appropriate commission recipients have been identified.

---

## Procedure to configure and manage sales commissions

### Step 1: Access the Sales Commission screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *end user configuration* in the search bar.
4. Double-click `End User Configuration` from the search results to open the screen.

      ![create_end_user_1](../images/create_end_user_1.png)

5. Click the `Sales Commission` icon.

      ![navigate_sales_commission](../end_users/images/sales_commision_icon.png)

6. The **Sales Commission** screen contains the following sections:

      - **End User Selection**: Allows users to select an end user and review existing commission records associated with that customer.
      - **Commission Setup**: Allows users to create, modify, and maintain commission configuration records used during commission calculations.

           ![add_sales_commission](../end_users/images/add_sales_commision.png)

---

### Step 2: Create a sales commission record

1. Click the `Add A Sales Commission Record` icon.

2. In the **Commission Setup** section, enter the required information.

     | Field | Description |
     | --- | --- |
     | ID | Displays the unique identifier assigned to the sales commission record. |
     | Commission Effective (From And To) | Select the start date and end date that define the period during which the commission configuration remains active. |
     | Payee Type | Select the commission recipient type. Options include:<br><br> **Inside Employee**: Commissions are paid to an internal employee of the organization.<br> **Outside Consultant**: Commissions are paid to an external consultant or third-party sales organization. |
     | Sales Channel | Select the channel through which the customer relationship or transaction was established. Options include:<br><br> **Direct Sales**: Customer acquisition occurred through internal sales activities.<br> **Consultant**: Customer acquisition occurred through an external consultant or broker relationship. |
     | Internal Sales Representative | Select the internal sales representative eligible to receive the commission. |
     | Retail Consultant | Select the external consultant eligible to receive the commission. |
     | Enable Hold For Non-Payment Of Invoice | Select this option to prevent commission payments when customer invoices remain unpaid. This helps reduce commission exposure on delinquent accounts. |
     | Effective For Price Agreement | Select the price agreement to which the commission configuration applies. The commission becomes active only when the selected agreement is used. |
     | Effective For Specific Tier | Select the pricing tier or volume tier to which the commission applies. This option allows commission calculations to vary across different pricing structures. |

---

### Step 3: Configure the Standard Calculation Variables tab

1. Open the **Standard Calculation Variables** tab. You will define here how the commission amount is computed. These options allow organizations to support different sales structures and business models. 

2. Configure the commission calculation parameters.

     | Field | Description |
     | --- | --- |
     | Commission Rate Calculation Type | Select the method used to calculate commissions. Options include:<br><br> **Flat Monthly Amount**: Pays a fixed commission amount each month regardless of volume or revenue.<br> **Simple Rate Times Variable**: Calculates commissions by multiplying a predefined rate by a selected volume or quantity variable.<br> **Percentage Of Variable**: Calculates commissions as a percentage of revenue, margin, price, or another selected business variable.<br> **Tier Level Instructions**: Calculates commissions using predefined tier structures based on volume, pricing, or margin thresholds. |
     | Per Unit (0.01 Cent) | Enter the commission amount paid per unit of volume. The value is expressed in hundredths of a cent and is multiplied by the selected commission variable. |
     | UOM | Select the unit of measure used when calculating volume-based commissions. Options may include:<br><br> **MM-CG**<br> **Therm-CG**<br> **MCF-CG**<br> **CCF-CG**<br> **Therm-BT**<br> **MM-BT** |
     | Margin Rate | Enter the margin rate used when commissions are calculated based on profitability rather than volume. |
     | Commission % | Enter the percentage used to calculate commissions from the selected business variable. |
     | Commission Multiplier | Select the business metric used to calculate commissions. Options include:<br><br> **Not Applicable**: No multiplier is applied.<br> **Daily Metered Volume**: Uses daily metered consumption volumes.<br> **Cycle Read Volume**: Uses cycle-based meter read volumes.<br> **Actual Billed Commodity**: Uses billed commodity quantities.<br> **Actual Billed Commodity Plus Fuel**: Uses commodity and fuel quantities billed to the customer.<br> **Daily Nominations**: Uses nominated daily quantities.<br> **Daily Original Nominations**: Uses original nomination quantities before adjustments.<br> **Contract Quantity**: Uses contracted volumes.<br> **Markup/Adder**: Uses pricing markups or adders.<br> **Sales Price Less Transfer Price**: Uses margin between sales price and transfer price. |
     | Calculation Procedure | Select the calculation method used to process commissions. Options may include:<br><br> **LSP_Commission_Calc_UGI**: Applies the UGI-specific commission calculation logic.<br> **LSP_Commission_Calc_Synder**: Applies the Synder-specific commission calculation logic. |

3. Review the configured commission variables to ensure they align with the organization's commission policies.

---

### Step 4: Save the sales commission record

1. Click the `Save Changes To Current Sales Commission` icon.

     ![save_sales_commission](../end_users/images/save_sales_commission.png)

2. Verify that the commission record is saved successfully.

After saving, the commission configuration becomes available for commission calculations performed against the selected end user and applicable date range.

---

### Step 5: Review the History tab

1. Open the **History** tab.

2. Review previously calculated commission records associated with the selected commission setup.

3. The **History** tab contains the following information:

     | Field | Description |
     | --- | --- |
     | Commission ID | Displays the unique identifier assigned to the commission record. |
     | Mo | Displays the month associated with the commission calculation. |
     | Year | Displays the year associated with the commission calculation. |
     | Amount | Displays the calculated commission amount. |
     | Description | Displays additional information associated with the commission record. |
     | Year_Mo_Str | Displays the combined year and month value used for reporting purposes. |
     | Representative ID | Displays the identifier of the sales representative receiving the commission. |
     | Volume | Displays the total volume used during the commission calculation. |
     | Sales Price | Displays the sales price used during the commission calculation. |
     | Cost | Displays the cost value used when calculating margins and commissions. |
     | Commission Rate | Displays the commission rate applied during the calculation. |
     | Calculation Type | Displays the commission calculation method used to generate the record. |
     | End User (EU) ID | Displays the identifier of the associated end user. |
     | Commission Setup ID | Displays the identifier of the commission setup record used for the calculation. |
     | Calculation Notes | Displays additional information regarding the commission calculation process. |
     | Date Calculated | Displays the date on which the commission was calculated. |
     | Price ID | Displays the associated price agreement identifier. |
     | Market Tier ID | Displays the market tier used during the commission calculation. |
     | Exported | Indicates whether the commission record has been exported to an external accounting or reporting system. |
     | Exported Date | Displays the date on which the commission record was exported. |

4. Review historical commission information to verify commission calculations and support audit activities.

---

## Available icons

The following icons are available in the **Sales Commission** screen:

| Icon | Description |
| --- | --- |
| ![alt text](../images/icons/add_record_icon.png) | Add a sales commission record. |
| ![alt text](../images/icons/edit_record_icon.png) | Edit the selected sales commission record. |
| ![alt text](../images/icons/save_icon.png) | Save changes to the current sales commission record. |
| ![alt text](../images/icons/edit_current_icon.png) | Cancel changes made to the current sales commission record. |
| ![alt text](../images/icons/delete_icon.png) | Delete the selected sales commission record. |

---

## Key points

- Sales commission records define how commissions are calculated and paid.
- Commission configurations can be associated with specific end users, price agreements, and pricing tiers.
- Multiple commission calculation methods are supported to accommodate different business models.
- Commission multipliers allow calculations to be based on volume, margin, pricing, nominations, or contract quantities.
- Historical commission information is available through the **History** tab.
- Saved commission configurations are used during commission calculation, settlement, reporting, and accounting processes.

---

## Summary

The **Sales Commission** screen provides a centralized location for configuring, managing, and reviewing commission rules associated with customer accounts. By defining commission recipients, calculation methods, pricing relationships, and business variables, organizations can automate commission processing while maintaining consistency, transparency, and auditability across commission-related activities.

---