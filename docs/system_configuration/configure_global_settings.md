# Configure global settings

Global settings play a critical role in defining how the system behaves across different modules. It allows users to establish default values for key fields and configurations that apply application-wide. When a value is set in the **Global Settings** screen, the system automatically populates that value across all applicable screens and workflows, ensuring consistency and reducing repetitive data entry.

The **Global Settings** screen in nGenue is used to configure application-wide defaults related to billing, accounting, pricing, reporting, deal management, invoicing, operational workflows, and system behavior.

---

## Business benefits

* Reduces repetitive configuration across operational screens.  
* Standardizes system behavior and default processing rules.  
* Improves consistency across billing, pricing, accounting, and reporting workflows.  
* Centralizes configuration management for application-wide settings.  
* Supports operational efficiency through predefined defaults and validations.  

---

## Prerequisites

Before configuring global settings, ensure that:

* You have permission to add or modify records in the **Global Settings** screen.  
* Organizational requirements for billing, accounting, pricing, reporting, and operational workflows are reviewed before applying configuration changes.  
* Dependent configurations such as security roles, permissions, accounting structures, invoice formats, and billing configurations are already configured.  

---

## Procedure to configure global settings

### Step 1: Access the Global Settings screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon.  
3. Enter *Global* in the search bar.  
4. Select `Global Settings` from the results.  

     ![global_settings_search](./images/global_settings_1.png)

5. The **Global Settings** screen opens.  

     ![configure_global_settings](./images/global_settings_2.png)

6. Review the available tabs.

---

#### Company Data tab

The **Company Data** tab is used to configure organization-level information, communication settings, operational defaults, optional labels, and trading-related settings used throughout the application.


| Field | Description |
|------|-------------|
| Company Name | Enter the legal name of the organization. The system displays this value in invoices, operational reports, printed documents, customer communications, and other customer-facing outputs generated from the application. |
| Address (Line 1, Line 2) | Enter the primary mailing or physical address associated with the organization. These values are used in invoice headers, operational reporting, correspondence generation, and external-facing documentation. |
| City / State / Zip | Specify the geographic location details associated with the organization. These values are used for invoice presentation, reporting, mailing purposes, and location-specific operational processing. |
| Main Voice # | Enter the primary contact number used for customer communication and operational inquiries. This number appears on customer-facing reports and invoice documents. |
| Main Fax | Enter the fax number associated with the organization. This value is used in fax communication workflows and document transmission processes. |
| Billing Inquiries | Enter the contact information used for billing-related customer inquiries. This information is displayed in invoices and billing communication workflows. |
| Collection Responses | Enter the contact information used for collection and receivables-related communication processes. |
| Website URL | Enter the organization website address displayed in invoices, reports, customer correspondence, and other generated outputs. |
| Business Hours | Specify the standard operational support hours associated with the organization. These details may be referenced in customer communication and operational documentation. |
| Optional End User Labels (Optional ID 1, Optional ID 2) | Configure custom labels used for end user-related fields, sections, and reports. These labels allow organizations to align terminology with business-specific naming conventions. |
| Optional Facility Labels (Optional ID 3, Optional ID 4) | Configure custom labels used for facility-related fields and operational screens. |
| Optional Market Tier Labels | Configure custom terminology used for market tier classifications throughout operational workflows and reports. |
| Optional Supply Tier Labels | Configure custom terminology used for supply tier classifications throughout the application. |
| Enable 3rd Party Trading | Select this checkbox to enable third-party trading functionality within deal management workflows. When enabled, the system allows operational processing associated with third-party transaction management. |
| Data Entry Unit | Select the default unit of measure used during operational data entry workflows. This value is automatically populated in applicable operational screens unless overridden manually. |
| Supply Allocation | Configure whether supply allocation processing is handled manually or automatically during operational workflows and balancing activities. |
| Enable Network Faxing | Select this checkbox to enable network-based fax transmission functionality used during outbound communication workflows. |
| Network Fax Prefix | Specify the network prefix used when transmitting outbound fax communications through configured fax services. |
| Faxing Source Area Code | Specify the originating area code used during fax communication processing. |

![company_data](./images/global_settings_company_data.png)

---

#### Color Scheme tab

The **Color Scheme** tab is used to configure the visual appearance of the application UI and identify environments such as Production, Test, or Development through different color schemes.

| Field | Description |
|------|-------------|
| Preset Selection | Select a predefined application color theme used to control the overall appearance of the application UI. |
| Apply (Preset) | Apply the selected preset theme across the application user interface. |
| Button Style | Configure the appearance style used for application buttons throughout the UI. |
| Apply (Button Style) | Apply the selected button style configuration to the application interface. |
| Support Border Color | Configure border colors used in secondary or supporting UI sections. |
| Primary Border Color | Configure border colors used in primary working sections of the application UI. |
| Grid Active Row | Configure the highlight color used for active or selected rows within application grids. |
| Support Section Color | Configure background colors used in supporting or secondary sections of operational screens. |
| Primary Section Color | Configure background colors used in primary working sections throughout the application. |
| Grid Alternate Row | Configure alternating row colors used in grids to improve readability and data visibility. |
| Save (Advanced Configuration) | Save customized color scheme and advanced UI appearance settings. |
| Default | Restore the default color configuration settings provided by the application. |

![color_schemes](./images/global_settings_color_schemes.png)

---

#### UOM tab

The **UOM** tab is used to manage units of measure used throughout billing, pricing, forecasting, operational processing, reporting, and transaction workflows. 
In the natural gas industry, different units such as **MMBTU, Therms, CCF, and MCF** are used depending on operational or regulatory requirements. This tab provides a centralized view of all configured units and their corresponding display formats.

| Field | Description |
|------|-------------|
| ID | Review the system-generated identifier associated with the unit of measure record. |
| Code | Configure or review the internal code associated with the unit of measure used throughout operational processing. |
| Name | Specify the descriptive name of the unit of measure displayed across operational screens, reports, invoices, and transaction workflows. |
| Display Code | Configure how the unit of measure appears in invoices, reports, grids, and operational outputs. |

![uom](./images/global_settings_uom.png)

---

#### File Management tab

The **File Management** tab is used to configure default storage paths, EDI processing directories, branding assets, and file-related operational behavior used throughout the application.

| Field | Description |
|------|-------------|
| Root PDF Document Storage Folder | Specify the default storage directory used for generated PDF documents such as invoices, confirmations, reports, and operational outputs. |
| Default Log Folder | Specify the directory location used for storing application log files and operational diagnostic information. |
| Root EDI Import/Export Folder | Specify the directory used during EDI import and export processing workflows. |
| Path and Filename for Letterhead Logo | Configure the file path and filename associated with the company letterhead logo used in generated documents and invoices. |
| Path and Filename for Standard Company Logo | Configure the file path associated with the standard organization logo used throughout reports and operational outputs. |
| Path and Filename for Small Company Icon | Configure the file path associated with compact company icons used within the application UI. |
| By Default, Use Logo Where Available on Reports | Select this checkbox to automatically display configured company logos within supported reports and generated documents. |
| Confirm Paths | Validate the configured storage locations and file paths before saving changes. |
| Save File Defaults | Save the configured file management settings and default storage locations. |
| Cancel File Default | Discard unsaved changes associated with file management configurations. |

![file_management](./images/global_settings_file_management.png)

The **Automated Document Distribution Definitions** section below the file path configuration is used to define default distribution behavior for invoices, confirmations, and reports.

This section:

* Defines email subject formats and distribution rules used during automated document delivery workflows.  
* Supports outbound invoice, report, and confirmation communication processes.  
* Maintains consistent document distribution formatting across the application.  

---

#### Default Values tab

The **Default Values** tab is used to configure application-wide default values automatically populated throughout operational workflows and transaction processing activities.

| Field | Description |
|------|-------------|
| Default Metering Interval | Configure the default metering interval automatically applied during operational metering workflows and facility configuration processes. |
| Report Volumes in | Configure the default unit of measure used when displaying reporting volumes throughout the application. |
| Round Volumes to | Configure the decimal precision used when calculating and displaying operational and billing-related volume values. |
| Bill Format | Configure the default invoice format used during invoice generation and billing workflows. |
| Consolidation Level | Configure the default billing consolidation level used during invoice generation workflows. |
| Line Detail Level | Configure the level of detail displayed within invoice line items and billing outputs. |
| Credit Limit | Configure the default customer credit limit automatically applied during customer onboarding workflows. |
| Credit Rating | Configure the default customer credit rating used during operational and financial processing. |
| Deal Assignment Method | Select the method used by the system to assign supply deals during operational processing. <br>**Assign Supply Deals Manually** – users manually link deals. <br> Other options may allow automated assignment based on system logic. |
| Enable Cycle Storage | Select this checkbox to enable cycle-level storage tracking functionality throughout operational workflows. |
| Enable Estimated Meter Read Billing | Select this checkbox to allow the system to generate invoices using estimated meter reads when actual consumption data is unavailable for the billing period. This setting helps prevent billing delays and supports continuous invoice generation workflows. |
| Annual Storage Percent | Configure the default annual storage percentage used during operational storage and balancing calculations. |
| Agency Requirement | Configure default agency requirement settings associated with operational and contractual workflows. |
| Default Customer Service Rep | Assign the default customer service representative automatically associated with new customer or end user records. |
| Default Sales Contract Type | Configure the default sales contract type automatically applied during contract creation workflows. |
| Default Cash Receipt Method | Configure the default cash receipt processing method used during payment processing workflows. |
| Default Facility Load Profile Calculation Method | Configure the default calculation methodology used during facility load profile calculations and forecasting workflows. |
| Enable Unpaid Invoice Hold on All New Commission Setups | Select this checkbox to automatically place commission workflows on hold when unpaid invoice conditions exist. |
| Sync Original Basis Volumes in Price Agreement to Sum of Tier Defined Quantities | Select this checkbox to synchronize original basis volumes with tier-defined quantities during price agreement processing workflows. |

![default_values](./images/global_settings_default_values.png)

---

#### Billing Formats tab

The **Billing Formats** tab allows administrators to define how invoice descriptions, billing line items, and volume representations appear on generated invoices. This configuration ensures consistency in invoice presentation across all end users and helps standardize how billing information is communicated.

By configuring these settings, organizations can control how dates, tier descriptions, and billing components (such as gas deliveries, adjustments, and cashouts) are displayed. These defaults are applied to all invoices unless specifically overridden at the price agreement or transaction level.

![billing\_formats](./images/global_settings_billing_formats.png)


##### Invoice Description Format

This section defines how descriptions are generated for invoice line items, especially for tier-based pricing.

| Field | Description |
|--------|------------|
| Ignore Tier Description – Date Format: MM/YYYY                       | Displays only the billing period in **MM/YYYY** format, ignoring any tier description. This results in simpler invoice descriptions but removes tier-level detail. |
| Ignore Tier Description – Date Format: MM/DD/YYYY through MM/DD/YYYY | Displays the full date range without tier description. Useful when exact billing periods are more important than tier details.                                     |
| Use Tier Description (if available) and Date Format MM/YYYY          | Combines tier description with a simplified date format. Provides a balance between detail and readability.                                                        |
| Use Tier Description (if available) and Date Format Mon-YYYY         | Displays tier description along with a formatted month-year (e.g., Mar-2026). This is commonly used for customer-friendly invoices.                                |
| Use Tier Description (if available) and Meter Read Date Range        | Displays tier description along with the actual meter read date range. This provides the most detailed and operationally accurate view.                            |

---

##### Billing Description Preferences

This section defines default descriptions for various billing components. These descriptions appear as line items on invoices.

| Field | Description |
|--------|------------|
| Daily Gas Deliveries               | Defines how daily gas delivery volumes are labeled on invoices. Example: **Gas Volume**.                |
| Period Deliveries                  | Defines the label for aggregated or metered volumes over a billing period. Example: **Metered Volume**. |
| First of Month Charge Cashout      | Defines the description used for first-of-month cashout charges.                                        |
| First of Month Credit Cashout      | Defines the description for first-of-month credit adjustments.                                          |
| Fixed Volumes / Defined Quantities | Defines how fixed or contract-defined volumes are displayed. Example: **Metered Usage**.                |
| Buybacks                           | Defines the label used for buyback transactions.                                                        |
| Prior Month Adjustment             | Defines how prior period adjustments are labeled.                                                       |
| LDC Fuel Loss                      | Defines the label used for fuel loss charges applied by the LDC.                                        |
| Estimated Price Adjustments        | Defines the description for estimated vs actual price adjustments.                                      |

---

##### Sample Descriptions

This column displays example outputs based on the configured description settings.

* Helps users preview how invoice line items will appear.
* Ensures descriptions are clear and aligned with business terminology.

---

#### Billing Settings tab

The **Billing Settings** tab allows administrators to define default behaviors and configurations for invoice generation, billing presentation, and financial processing rules. These settings directly impact how invoices are created, displayed, and managed across billing workflows.

| Field | Description |
|--------|------------|
| System Start Date | Defines the date from which billing operations begin in the system. Transactions prior to this date are typically excluded from billing processes. This impacts invoice generation, billing history, and reporting screens.|
| Default Remit To| Specifies the default remittance address displayed on invoices. This value is populated from configured remit addresses and appears in the **Generate Invoice** screen. If not set, users must manually select the remit address during invoice creation. |
| Default Wire To | Defines the default wire instruction details shown on invoices. This impacts invoice output and customer payment instructions. If not configured, wire details must be manually selected.|
| Acct Description to Print | Determines what account-related description is printed on invoices (e.g., Facility Name). This affects invoice PDF output and customer-facing billing documents. If not selected correctly, invoices may display less meaningful identifiers.|
| Account # to Print| Controls which account identifier appears on invoices. This impacts invoice documents and financial reporting outputs. If not configured, system defaults are used.|
| Pymt Terms (days) | Specifies the number of days allowed for payment. This value is used in invoice due date calculation in the **Generate Invoice** screen. |
| Grace Period (days) | Defines additional days allowed after the due date before penalties apply. This impacts late fee calculations and AR processing. |
| Print Prior Balances| When selected, previous outstanding balances are displayed on invoices. If unchecked, only current charges are shown. This impacts the **Generate Invoice** screen. |
| Print Remittance Stub | When selected, a remittance stub is included in the invoice. This helps customers return payment details. If unchecked, the stub is not printed. |
| Enable Contract Expiration Notice on Invoices | When selected, contract expiration details are displayed on invoices. If unchecked, expiration notices are not shown. |
| Enable Bar Code | When selected, a barcode is printed on invoices for scanning and processing payments. If unchecked, no barcode is generated. This is displayed in the **Generate Invoice** screen.|
| Indicate Taxed Items| When selected, taxed line items are explicitly marked on invoices. If unchecked, tax details may not be clearly distinguished.|
| Sales Price Input Limits (Min / Max)| Defines the allowable range for entering sales prices. This validation applies during **Deal Management and Pricing** screens. If values fall outside the range, the system restricts entry.|
| Allow Invoice Revisions | When selected, users can modify already generated invoices. If unchecked, invoices become locked after generation. This impacts the **Generate Invoice** screen. |
| Allow Invoice Deletions | When selected, users can delete invoices. If unchecked, invoices cannot be deleted once created. |
| Security Deposits Enabled | When selected, the system enables handling of security deposits in billing workflows. If unchecked, deposit-related features are hidden. |
| Indicate Est Prices on Bills| When selected, estimated prices are displayed on invoices. If unchecked, only actual prices are shown. |
| Allow Threshold Limit | When selected, users can define a threshold amount for billing. If unchecked, threshold-based billing controls are disabled. Impacts **billing validation and invoice generation logic**.|
| Threshold Amount| Defines the minimum billing threshold. This field is enabled only when **Allow Threshold Limit** is selected. If not set, threshold logic may not function correctly.|
| Billing Inquiry on Invoices | Controls whether billing inquiry messages are printed on invoices. |
| Default Billing Month Offset| Defines the default billing month when opening billing screens (e.g., current month minus X months). This impacts the **Generate Invoice** and **Billing** screen by pre-populating the billing period. |
| Prevent Generation of Late Fees earlier than| Restricts late fee generation before a specified number of days. This impacts late fee calculation logic in the billing calculation.|
| Standard Price Confirmation Language| Defines default legal or descriptive text used in price confirmations. This appears in **Generate Invoice** screen. |

![billing\_settings](./images/global_settings_billing_settings.png)

---

#### Deal Settings tab

The **Deal Settings** tab allows administrators to define default behaviors related to deal creation, specifically for how child deals are allocated for buy and sell transactions. These settings help standardize deal setup and reduce manual configuration during deal entry.

By enabling these options, users can ensure that commonly used deal allocation preferences are automatically applied, improving efficiency and consistency across trading workflows.

| Field | Description |
|--------|------------|
| Default Child Deal Allocation for Buys  | When selected, the system automatically enables child deal allocation for buy transactions during deal creation. This means that when a new buy deal is created, the child allocation option is pre-selected. If unchecked, users must manually enable child deal allocation for each buy deal, which may increase manual effort. |
| Default Child Deal Allocation for Sells | When selected, the system automatically enables child deal allocation for sell transactions during deal creation. This ensures that child deal structures are consistently applied to sell-side transactions. If unchecked, the option is not selected by default, and users must manually configure it during deal setup.        |

![deal\_settings](./images/global_settings_deal_settings.png)

---

#### Accounting tab

The **Accounting** tab allows administrators to define financial mappings, tax configurations, and accounting behaviors used across billing, accounts receivable (AR), and general ledger (GL) processes. These settings ensure that all financial transactions are correctly mapped to appropriate GL accounts and follow organizational accounting rules.

Most account-related dropdown fields in this section are populated from the **Chart of Accounts (COA) List** screen, ensuring consistency between operational transactions and financial reporting.

| Field | Description |
|--------|------------|
| Sales GL Account                      | Select the GL account used to record sales revenue. The dropdown values are populated from the **Chart of Accounts (COA) List** screen. This account is used during invoice posting and revenue recognition. If not configured, revenue entries may fail or post incorrectly. |
| A/P State Sales Tax                   | Select the GL account for state-level sales tax payable. Values are fetched from the **COA List** screen. This is used during tax calculation and financial posting. If not set, tax liabilities may not be properly recorded.                                                |
| A/P County Sales Tax                  | Select the GL account for county-level sales tax payable. This ensures accurate regional tax accounting. If not configured, county tax reporting may be incomplete.                                                                                                           |
| A/P Local Sales Tax                   | Select the GL account for local or municipal tax payable. This is used in invoice tax breakdown and GL posting. Missing configuration may lead to incorrect tax allocation.                                                                                                   |
| A/P Other Sales Tax                   | Select the GL account for any additional or miscellaneous tax categories. Ensures flexibility in multi-jurisdiction tax handling.                                                                                                                                             |
| Accounting Closed Through             | Defines the date up to which accounting periods are closed. Transactions before this date are restricted. This impacts invoice posting, AR adjustments, and financial corrections.                                                                                            |
| Auto Apply Exact AR Matches           | When selected, the system automatically applies payments to invoices when an exact match is found. This reduces manual reconciliation in the **Cash Receipts** screen. If unchecked, users must manually match payments.                                                  |
| Allow Closed Month Re-Assign To       | When selected, users can reassign transactions to a closed accounting period. If unchecked, the system prevents reassignment to closed months, ensuring stricter financial control.                                                                                               |
| Federal Tax ID                        | Stores the organization’s federal tax identifier. This is used in financial reporting and invoice documents.                                                                                                                                                                  |
| DUNS #                                | Enter the DUNS number used for business identification. This may be used in external reporting and integrations.                                                                                                                                                              |
| Customer A/R Account                  | Select the GL account used for accounts receivable. Values are fetched from the **COA List** screen. This account is used when invoices are generated and payments are tracked. If not configured, AR entries cannot be posted correctly.                                     |
| Cash Receipt Method                   | Defines the method used for processing cash receipts (e.g., nGenue Cash Receipts). This impacts payment processing workflows.                                                                                                                                                 |
| Gas Supply COG Account                | Select the Cost of Goods (COG) account for gas supply costs. Values come from the **COA List** screen. This is used in cost accounting and margin calculations.                                                                                                               |
| Pipeline Charge COG Account           | Select the COG account for pipeline-related charges. Ensures proper cost allocation for transportation expenses.                                                                                                                                                              |
| Commission Charge COG Account         | Select the COG account for commission-related expenses. This is used in commission tracking and financial reporting. If not configured, commission costs may not be recorded accurately.                                                                                      |
| Commission Date Basis for Meter Reads | Defines how commission dates are calculated (e.g., Accounting Month/Year). This impacts commission calculation logic and reporting.                                                                                                                                           |
| Late Charges – Finance Method         | Defines how late charges are calculated (e.g., None or configured method). This impacts late fee processing.                                                                                                                                                           |
| Late Penalty                          | When selected, enables penalty-based late charges. If unchecked, penalties are not applied. This affects customer billing and overdue calculations.                                                                                                                           |
| Custom Rate                           | Defines a custom rate for late fee calculation. Used when a specific rate structure is required.                                                                                                                                                                                  |
| Minimum Late Fee                      | Defines the minimum late fee amount applied. Ensures that even small balances incur a minimum charge where applicable.                                                                                                                                                            |

![accounting_settings](./images/global_settings_accounting.png)

---

#### Monthly Init tab

The **Monthly Init** tab controls how the system prepares and initializes data for upcoming billing or operational months. It allows administrators to define how far in advance the system should anticipate volumes and tracks the last initialized period.

This configuration is critical for ensuring that future periods are ready for nominations, forecasting, billing, and deal processing.

| Field | Description |
|--------|------------|
| Let System Anticipate Volumes (months in advance) | Defines how many months ahead the system should automatically prepare or anticipate volume data. For example, if set to **3**, the system pre-initializes data for the next three months beyond the current period. <br><br>**If set correctly:** Future months are pre-created and available in nominations, forecasting, and billing screens, reducing manual effort. <br>**If set too low or not maintained:** Users may not see upcoming months in operational screens, requiring manual initialization or causing delays in scheduling and forecasting. |
| Last Monthly Initialization                       | Displays the most recent month and date when the system performed initialization. This is a system-generated reference field and cannot be edited manually. <br><br>**Usage:** Helps administrators verify whether monthly initialization has been completed. <br>**If outdated:** It indicates that the system has not initialized recent periods, which may impact billing cycles, nominations, and reporting availability.                                                                                                                                |

![monthly\_init](./images/global_settings_monthly_init.png)

**Example scenario**: Preparing for upcoming winter demand

An organization expects increased gas demand during winter months and needs to prepare contracts and nominations in advance.

* The administrator sets **Let System Anticipate Volumes = 3 months**
* If the current month is **October**, the system automatically initializes:
     * November
     * December
     * January

**Outcome:**

* Users can create deals, nominations, and forecasts for upcoming months without waiting for manual setup.
* Billing teams can prepare in advance for high-demand periods.
* Operational delays are avoided.

**If not configured properly:**

* Only the current or next month may be available.
* Users must manually initialize future months.
* This can delay deal entry, forecasting, and billing preparation.

---


#### Common Fee Descriptions tab

The **Common Fee Descriptions** tab allows administrators to define standardized fee descriptions that appear on invoice line items. These descriptions are used across the application to ensure consistency in how charges are presented to customers.

By maintaining a centralized list of fee descriptions, organizations can avoid inconsistencies in naming conventions and improve clarity in billing documents.

| Field | Description |
|--------|------------|
| ID                                      | System-generated unique identifier for each fee description record. This value is automatically assigned when a new record is created and is used internally by the system for reference.                                                                                                                                                                              |
| Description as Appears on Invoice Lines | Defines the exact text that will appear on invoice line items. This description is visible to customers in invoice PDFs and billing reports. <br><br>**If configured properly:** Ensures consistent and professional invoice presentation across all customers. <br>**If inconsistent or unclear:** May cause confusion for customers and impact billing transparency. |
| Add Record (+)         | Allows users to create a new fee description. Once added, it becomes available for selection in billing and pricing configurations. |
| Delete Record (-)      | Removes the selected fee description. Use with caution, as removing a description may impact historical or existing configurations. |
| Edit Record (▲) | Edit the saved record to modify any changes.                    |
| Save Record (✔)        | Saves changes made to the fee descriptions.                                                                                         |
| Cancel Record (✖)      | Discards unsaved changes.                                                                                                           |

![common_fee_descriptions](./images/global_settings_common_fee_descriptions.png)

**Example scenario**: Standardizing billing descriptions

An organization wants all invoices to use consistent terminology for charges.

* Administrator configures:

     * “Commodity Charge”
     * “Metering Fee”
     * “Balancing Charges”

**Outcome:**

* All invoices display uniform charge descriptions.
* Customers clearly understand billing components.
* Reporting becomes more standardized and easier to analyze.

**If not configured:**

* Different users may enter:

     * “Commodity Fee”
     * “Gas Charge”
     * “Usage Cost”

This leads to inconsistency and confusion in invoices and reports.

---

#### Contact Functionality tab

The **Contact Functionality** tab allows administrators to control which contact management model is used across the application. This setting determines how contact records are created, maintained, and displayed in various modules such as pipelines, customers, and reporting screens.

By selecting the appropriate option, organizations can standardize how contact information is handled and ensure compatibility with either legacy or updated contact structures.

![contact\_functionality](./images/global_settings_contact_functionality.png)

For **New Contacts** selection, the users will see the updated contact UI across all applicable screens.

* Enhanced fields and features are available.
* Better alignment with current system capabilities.

For **Old Contacts** selection, the legacy screens and structures are used.

* Limited enhancements and fewer fields may be available.
* May be required for compatibility with older configurations or data.

---

#### Task Types tab

The **Task Types** tab allows administrators to define and manage different types of tasks used across the system for operational tracking, issue management, and workflow assignments. These task types are used in modules such as customer support, billing, enrollment, deal management, and operational issue tracking.

Each task type defines how tasks are created, whether they are system-generated, and how they are assigned to users.

| Field | Description |
|--------|------------|
| Name                     | Defines the name of the task type (for example, *Contract Number Issue*, *EDI Import Issue*, *Billing Difference*). This name is displayed across task management screens and helps users identify the purpose of the task.                                                                                                                                                                           |
| System Task              | Indicates whether the task is system-generated.<br><br>**If set to "Y":** The system automatically creates this task based on specific triggers (for example, errors, validations, or workflow events). Users typically cannot manually create these tasks.<br><br>**If set to "N":** The task can be manually created by users for tracking issues or activities.                                    |
| Default Assign To        | Defines the default user to whom the task is assigned when it is created.<br><br>**If configured:** Tasks are automatically assigned to the specified user, reducing manual assignment effort.<br>**If not configured:** Tasks remain unassigned or must be manually assigned.                                                                                                                        |
| Unattended Assign Method | Defines how tasks are assigned when no specific user is available or during automated processes.<br><br>Examples:<br>**Assign to CSR** – Assigns to a customer service representative.<br>**Assign to Specific Employee** – Assigns to a predefined user.<br>**Assign to Primary Rep** – Assigns based on ownership logic.<br><br>If not configured, task assignment may require manual intervention. |
| TASKTYPEID               | System-generated unique identifier for each task type. This is used internally by the system for tracking and reference.                                                                                                                                                                                                                                                                              |
| Add Record (+)         | Allows users to create a new task type. This is used to define new categories of tasks based on business needs.  |
| Delete Record (-)      | Removes the selected task type. Use cautiously, as removing a task type may impact existing or historical tasks. |
| Edit Record (▲) | Edit the saved record to modify any changes.    |
| Save Record (✔)        | Saves any changes made to task types.                                                                            |
| Cancel Record (✖)      | Discards unsaved changes.                                                                                        |

**Example scenario**: Handling EDI import failures

An organization wants to automatically track issues when EDI files fail to import.

* A task type **“EDI Import Issue”** is configured with:

     * **System Task = Y**
     * **Default Assign To = EDI Specialist**

**Outcome:**

* When an EDI import fails, the system automatically creates a task.
* The task is assigned to the EDI specialist.
* Issue is tracked and resolved without manual intervention.

**If not configured:**

* Failures may go unnoticed.
* No automatic tracking or assignment.
* Manual monitoring is required.

---

#### Cashouts tab

The **Cashouts** tab allows administrators to control how cashout functionality is enabled within **price agreements**. Cashouts are used to settle differences between scheduled (contracted) gas volumes and actual delivered or consumed volumes.

These settings determine whether monthly and additional cashout mechanisms are available during pricing configuration and billing processes.

| Field | Description |
|--------|------------|
| Enable Monthly Cashout in PriceAgreement | When selected, the system enables monthly cashout functionality within the **Price Agreement** screen.<br><br>**If selected:**<br>- Users can configure monthly cashout terms in pricing agreements<br>- The system calculates and applies cashout adjustments during billing<br>- Cashout-related fields and options become visible in **Price Agreement** and **Billing/Invoice screens**<br><br>**If unchecked:**<br>- Monthly cashout options are not available in price agreements<br>- No automatic settlement of volume differences on a monthly basis<br>- Users may need to handle imbalances manually outside the system. |
| Enable Other Cashouts in PriceAgreement  | When selected, the system allows additional (non-monthly) cashout configurations in the **Price Agreement** screen.<br><br>**If selected:**<br>- Users can define custom or ad-hoc cashout rules beyond monthly processing<br>- Greater flexibility in handling complex settlement scenarios<br><br>**If unchecked:**<br>- Only standard monthly cashout (if enabled) is available<br>- Advanced or custom cashout configurations are restricted.                                                                                                                                                                                   |

![cashouts](./images/global_settings_cashouts.png)

**Example scenario**: Handling volume imbalance settlement

An organization wants to automatically settle differences between contracted and actual gas usage each month.

Administrator enables the **Monthly Cashout in PriceAgreement** checkbox.

**Outcome:**

* Price agreements include cashout terms.
* During billing, the system calculates differences between scheduled and actual volumes.
* Financial adjustments are automatically applied in invoices.

**If not enabled:**

* No automatic adjustment for volume differences.
* Users must manually calculate and apply corrections.
* Increased risk of billing inaccuracies.

---

#### Event Types tab

The **Event Types** tab allows administrators to define and manage different types of events used across the system for tracking customer interactions, operational activities, and system-generated notifications.

Event types act as standardized categories that help classify activities such as customer communications, billing inquiries, collections, notifications, and operational updates. These are commonly used in customer management, activity tracking, reporting, and audit trails.


| Field | Description |
|--------|------------|
| Event Name    | Defines the name of the event type (for example, *Billing Question*, *Customer Complaint*, *EDI Activity*, *Invoice Emailed to Customer*). This name is displayed in activity logs, customer records, and reporting screens. <br><br>**If configured properly:** Ensures consistent classification of events across the system. <br>**If inconsistent:** May lead to confusion in reporting and activity tracking. |
| Event Type ID | System-generated unique identifier for each event type. This value is used internally by the system to track and reference events across modules.                                                                                                                                                                                                                                                                  |
| Add (+)    | Allows users to create a new event type. This is used to define new categories of events based on business needs.               |
| Delete (-) | Removes the selected event type. Use cautiously, as deleting an event type may impact historical activity records or reporting. |
| Save (✔)   | Saves changes made to event types.                                                                                              |
| Cancel (✖) | Discards unsaved changes.                                                                                                       |

![event\_types](./images/global_settings_event_types.png)

**Example scenario**: Tracking customer billing inquiries

An organization wants to track all customer-related billing questions.

* Administrator defines an event type: **“Billing Question”**.

**Outcome:**

* When users log customer interactions, they select this event type.
* All billing-related inquiries are categorized consistently.
* Reports can easily filter and analyze billing issues.

**If not configured:**

* Users may log events with inconsistent names (e.g., *Billing Issue*, *Invoice Query*).
* Difficult to generate accurate reports.
* Reduced visibility into customer concerns.

---

#### Required Data Points tab

The **Required Data Points** tab allows administrators to enforce mandatory field selections across key business processes such as **end user setup, supply deals, and price agreements**. These settings ensure that critical business attributes are always captured, improving data completeness, reporting accuracy, and operational consistency.

By enabling these options, the system validates user input and prevents saving records unless the required fields are populated.

| Field | Description |
|--------|------------|
| Business Unit Selection is Required for End Users and Supply Deals        | When selected, users must select a **Business Unit** while creating or updating **End Users** and **Supply Deals**.<br><br>**If selected:** The system prevents saving records without a Business Unit. This ensures proper organizational mapping and financial reporting.<br>**If unchecked:** Business Unit becomes optional, which may lead to incomplete reporting and lack of segmentation in financial and operational data.                                                            |
| Sales Area Selection is Required for End Users                            | When selected, users must assign a **Sales Area** when creating or editing End Users.<br><br>**If selected:** Ensures that all customers are categorized under a defined sales structure, supporting reporting and performance tracking.<br>**If unchecked:** Sales Area can be skipped, which may lead to gaps in sales analytics and territory-based reporting.                                                                                                                              |
| Supply Region Selection is Required for Supply Deals and Price Agreements | When selected, users must select a **Supply Region** in **Supply Deals** and **Price Agreements**.<br><br>**If selected:** Ensures that all deals are geographically or operationally categorized, supporting pricing logic and reporting.<br>**If unchecked:** Supply Region becomes optional, which may affect supply analysis and regional reporting.                                                                                                                                       |
| Strategy Selection is Required for Supply Deals and Price Agreements      | When selected, users must select a **Strategy** while creating supply deals and price agreements.<br><br>**If selected:** Enforces classification of deals based on business strategy (e.g., hedging, fixed, index-based), improving analytical and reporting capabilities.<br>**If unchecked:** Strategy selection is optional, which may reduce visibility into deal categorization.                                                                                                         |
| Portfolio Selection is Required for Supply Deals and Price Agreements     | When selected, users must assign a **Portfolio** to supply deals and price agreements.<br><br>**If selected:** Ensures that deals are grouped under defined portfolios, supporting portfolio-level reporting and risk management.<br>**If unchecked:** Portfolio assignment becomes optional, potentially impacting portfolio tracking and exposure analysis.                                                                                                                                  |
| Enable Mark to Market Capabilities                                        | When selected, the system enables **Mark-to-Market (MTM)** functionality for valuation and risk analysis.<br><br>**If selected:**<br>- Each **delivery point** requires selection of a market curve<br>- Each **receipt point** requires selection of a market curve<br>- MTM calculations become available in pricing, exposure, and reporting screens<br><br>**If unchecked:**<br>- Market curve selection is not enforced<br>- MTM calculations and valuation features may not be available |

![required\_data\_points](./images/global_settings_required_data_points.png)

**Example Scenario**: Enforcing portfolio-based deal tracking

An organization wants to ensure that all deals are tracked under specific portfolios for risk management.

* Administrator enables **Portfolio Selection is Required**

**Outcome:**

* Users must select a portfolio when creating deals.
* All deals are properly categorized.
* Portfolio-level exposure and reporting become accurate.

**If not enabled:**

* Deals may be created without portfolio assignment.
* Portfolio reporting becomes incomplete.
* Risk analysis may be inaccurate.

---

#### Custom Lookups tab

The **Custom Lookups** tab allows administrators to define custom lookup categories and values that can be used across the application. These lookups provide flexibility to introduce business-specific classifications without requiring system changes.

Custom lookups are commonly used to populate dropdown fields in various screens such as pricing, pipeline configuration, reporting, and deal management, enabling users to select standardized values instead of entering free-text data.

| Fields | Description |
|--------|------------|
| ID               | System-generated unique identifier for each lookup type. This value is used internally by the system to manage and reference lookup configurations.                                                                                                                                                                                                                           |
| Lookup Type      | Defines the name of the lookup category (for example, *EKA Location*). This acts as a grouping mechanism under which multiple lookup values can be defined. <br><br>**If configured properly:** Users can select standardized values from dropdowns across relevant screens. <br>**If not defined:** Users may need to manually enter values, leading to inconsistencies.     |
| Lookup Values    | Represents the number of values configured under the lookup type. These values are managed within the lookup configuration and are used in dropdown selections across the system. <br><br>**If values are defined:** They appear as selectable options in applicable fields.<br>**If not defined:** The lookup type exists but cannot be effectively used in the application. |
| Integration Link | Used to associate the lookup type with external systems or integrations (if applicable). This helps map internal lookup values with external identifiers. <br><br>**If configured:** Supports seamless data exchange with integrated systems.<br>**If not configured:** Lookup remains internal to the application without external mapping.                                  |
| Add (+)         | Allows users to create a new lookup type. After creation, lookup values can be added under this type.                |
| Delete (-)      | Removes the selected lookup type. Use cautiously, as deleting a lookup may impact fields where it is currently used. |
| Edit (▲) | Edit the existing record.                           |
| Save (✔)        | Saves changes made to lookup configurations.                                                                         |
| Cancel (✖)      | Discards unsaved changes.                                                                                            |
| Refresh (⟳)     | Reloads the lookup list to reflect the latest updates.                                                               |

![custom\_lookups](./images/global_settings_custom_lookups.png)


**Example scenario**: Standardizing location references

An organization wants to standardize how external location identifiers are used.

* Administrator creates a lookup type: **EKA Location**
* Adds predefined lookup values under this category

**Outcome:**

* Users select locations from a dropdown instead of typing manually.
* Consistency is maintained across pricing and reporting.
* Integration with external systems becomes easier.

**If not configured:**

* Users manually enter location names.
* Variations in naming occur (e.g., *NY Hub*, *New York Hub*).
* Reporting and integrations become inconsistent.

---

#### AR Statistics tab

The **AR Statistics** tab allows administrators to configure how **Accounts Receivable (AR)** performance metrics are calculated and displayed within the system. These statistics are used to evaluate customer payment behavior, credit risk, and overall financial health.

The configuration includes key calculation parameters and a list of statistical metrics that are used in credit analysis, customer evaluation, collections, and reporting.

---

##### Statistical Calculation Variables

| Field | Description |
|--------|------------|
| Risk Tolerance Level             | Defines the threshold used to evaluate invoice aging and risk scoring.<br><br>For example, a value of **1.5** means an invoice is considered at risk when its age exceeds **1.5 times the payment terms**.<br><br>**If set appropriately:** Helps accurately classify customer risk levels.<br>**If set too low or high:** May incorrectly flag customers as high or low risk, impacting credit decisions. |
| Months to Include in Calculation | Specifies the number of historical months considered when calculating AR statistics.<br><br>**If set to 12:** The system evaluates one year of historical data.<br>**If set lower:** Analysis is based on a shorter timeframe, which may not reflect long-term trends.<br>**If set higher:** Provides a broader view but may dilute recent behavior patterns.                                              |

---

##### AR Statistics grid

| Field | Description |
|--------|------------|
| Abbrev           | Short code representing the AR metric (for example, *Balance*, *Avg Days*, *Risk Rate*). Used in reports and internal calculations.                                                                                                                                               |
| Description      | Defines what the metric represents (for example, *Average # of days to pay invoices*). Helps users understand each statistical measure.                                                                                                                                           |
| Reserved         | Indicates whether the metric is system-defined.<br><br>**If "Y":** The metric is reserved and cannot be modified or deleted.<br>**If "N":** The metric can be customized (if allowed by the system).                                                                              |
| Display in Inset | Determines whether the metric is displayed in summary or inset views within AR and customer screens.<br><br>**If selected (Y):** Metric appears in dashboards or summary panels.<br>**If not selected:** Metric is hidden from quick views but may still be used in calculations. |
| Display Order    | Controls the sequence in which metrics are displayed in UI and reports. Lower numbers appear first.                                                                                                                                                                               |
| ID               | System-generated unique identifier for each metric. Used internally for tracking and processing.                                                                                                                                                                                  |

![ar\_statistics](./images/global_settings_ar_statistics.png)

**Example scenario**: Identifying high-risk customers

An organization wants to identify customers who frequently delay payments.

* Administrator sets:

     * **Risk Tolerance Level = 1.5**
     * **Months to Include = 12**

**Outcome:**

* System evaluates invoices over the past year
* Customers exceeding payment thresholds are flagged
* AR team prioritizes collections for high-risk customers

**If not configured properly:**

* High-risk customers may not be identified
* Delayed payments may go unnoticed
* Financial exposure increases

---

#### Custom Data Fields tab

The **Custom Data Fields** tab allows administrators to define additional, user-specific fields that can be attached to various entities within the application (such as **Legal Entity, End User, Deals, or other master records**). These fields provide flexibility to capture business-specific information that is not available in standard system fields.

By configuring custom data fields, organizations can extend the application to meet unique reporting, integration, and operational requirements.

| Field | Description |
|--------|------------|
| Active                     | Indicates whether the custom field is enabled for use.<br><br>**If selected:** The field is visible and available in the Legal Entity screens.<br>**If unchecked:** The field is hidden and cannot be used in data entry or reporting.                                   |
| Caption                    | Defines the display name of the custom field (for example, *LE*). This label appears on screens where the field is used.<br><br>**If configured clearly:** Improves usability and understanding for end users.<br>**If unclear:** May lead to confusion during data entry. |
| Data Type                  | Specifies the type of data the field will store (for example, *String, Number, Date*).<br><br>**If selected correctly:** Ensures proper validation and formatting.<br>**If incorrect:** May cause data entry errors or inconsistencies.                                    |
| Entity                     | Defines the entity to which the custom field is linked (for example, *Legal Entity*).<br><br>**If configured:** The field appears in the corresponding entity screen.<br>**If not aligned correctly:** The field may not appear where expected.                            |
| Import Header              | Specifies the column name used during data import processes.<br><br>**If configured:** Enables mapping of imported data to this custom field.<br>**If not configured:** The field may not be populated during bulk imports.                                                |
| Display Order              | Determines the position of the field in the UI.<br><br>**Lower values:** Appear higher in the screen.<br>**Higher values:** Appear lower in the layout.                                                                                                                    |
| LDC_SPECIFIC_ID_STR        | Used for mapping the custom field with LDC-specific identifiers (if applicable). This supports integration or utility-specific configurations.                                                                                                                             |
| SYSTEM_CUSTOM_ATTRIBUTE_ID | System-generated identifier used internally to track and manage the custom field.                                                                                                                                                                                          |
| Add (+)    | Allows users to create a new custom data field.                                                  |
| Delete (-) | Removes the selected custom field. Use cautiously, as this may impact existing data and reports. |
| Save (✔)   | Saves changes made to custom data fields.                                                        |
| Cancel (✖) | Discards unsaved changes.                                                                        |

![custom_data_fields](./images/global_settings_custom_data_fields.png)

**Example scenario**: Capturing additional legal entity identifier.

An organization needs to track an internal code for each legal entity.

* Administrator creates a custom field:

  * **Caption:** LE Code
  * **Data Type:** String
  * **Entity:** Legal Entity

**Outcome:**

* Field appears in the **Internal Book Structure > Legal Entity** section.
* Users can capture additional identifiers.
* Data can be used in reports and integrations.

**If not configured:**

* Users may store this data externally.
* Lack of centralized tracking.
* Reduced reporting capability.

---

#### Invoice Items tab

The **Invoice Items** tab allows administrators to define and control how different billing line items appear and behave in invoices. These configurations determine how charges such as delivery, storage, fees, and adjustments are categorized, displayed, and processed during invoice generation.


The grid in this tab displays all configured invoice item types along with their properties such as print order, tax applicability, export behavior, and invoice section mapping.

To manage detailed configurations, click **Item Type Definitions**. Clicking **Item Type Definitions** opens a separate configuration screen where you can create, modify, or delete invoice item types.

This popup screen provides full control over how each billing item behaves across the system.

| Field | Description |
|--------|------------|
| Print Order          | Defines the sequence in which invoice items appear on the invoice.<br><br>**Lower value:** appears first.<br>**Higher value:** appears later.                                                           |
| Reserved             | Indicates whether the invoice item is system-reserved.<br><br>**If selected:** The item is protected and may not be editable or deletable.<br>**If unchecked:** The item can be modified.               |
| Taxable              | Determines whether the invoice item is subject to tax.<br><br>**If selected:** Tax is applied during invoice generation.<br>**If unchecked:** No tax is calculated for this item.                       |
| Name                 | Displays the name of the invoice item (for example, *Current Delivery, Prepayment, Fixed Fee*).                                                                                                         |
| Exportable           | Indicates whether the invoice item is included in export processes (such as accounting or external systems).                                                                                            |
| Export Code          | Defines the code used when exporting invoice data to external systems. This helps map invoice items to external accounting structures.                                                                  |
| Show Facility Name   | Controls whether the facility name is displayed alongside the invoice line item.<br><br>**If selected:** Facility details appear in invoice lines.<br>**If unchecked:** Facility information is hidden. |
| Invoice Section      | Determines the section of the invoice where the item is grouped (for example, delivery, charges, adjustments).                                                                                          |
| Block Auto Reversals | Controls whether automatic reversals are restricted for this item.<br><br>**If selected:** System will not auto-reverse transactions for this item.<br>**If unchecked:** Auto-reversal is allowed.      |
| Add (+)               | Adds a new invoice item type.                              |
| Delete (-)            | Removes the selected invoice item type.                    |
| Save (✔)              | Saves changes made to invoice items.                       |
| Cancel (✖)            | Discards unsaved changes.                                  |

![invoice\_items](./images/global_settings_invoice_items.png)

**Example scenario**: Configuring a new billing charge

An organization introduces a new charge called *Pipeline Maintenance Fee*.

1. Open **Item Type Definitions**
2. Add a new record:

     * **Name:** Pipeline Maintenance Fee
     * **Taxable:** Yes
     * **Exportable:** Yes
     * **Invoice Section:** Charges

**Outcome**:

* The new charge appears in invoices.
* Tax is applied automatically.
* Charge is included in accounting exports.

**If not configured properly**:

* Charge may not appear in invoices.
* Tax may not be applied.
* Financial exports may be incomplete.

---

### Step 2: Save and apply changes

1. After updating the required settings, click the **Save** button to apply the changes.  
2. A confirmation message will appear to indicate that the settings were successfully updated.  

---

### Step 3: Validate the configuration

1. Navigate to the screens or tabs impacted by the updated global settings to confirm that the changes are reflected as expected.  
2. If adjustments are needed, return to the **Global Settings** screen and modify the configuration accordingly.

---

## Key points

* Global settings control application-wide behavior and operational defaults.  
* Changes made in global settings can impact multiple modules simultaneously.  
* Default values reduce repetitive configuration and improve operational consistency.  
* Billing, accounting, pricing, and reporting workflows depend on global configuration settings.  
* File paths, invoice settings, and accounting configurations should be reviewed carefully before saving changes.  
* Proper validation should be performed after updating global settings.  
* Security permissions should be verified before allowing access to global configuration functionality.  

---

## Summary

Global settings are used to configure centralized application-wide defaults, operational behaviors, billing settings, accounting rules, reporting preferences, and workflow configurations.

The **Global Settings** screen in nGenue supports this process by providing a centralized location for managing system-wide configuration behavior and operational standards.

---