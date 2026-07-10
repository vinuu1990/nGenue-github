# Add an end user

An **end user** represents the customer or business entity that receives natural gas service through the nGenue application. Creating an end user is a required setup step before you configure related account information, such as addresses, sales contracts, price agreements, billing preferences, cash receipts, invoices, documents, tasks, and facilities.

After the end user record is created, users can continue with downstream setup activities, including adding the end user address, configuring the sales contract, creating the price agreement, and adding facilities required for account activation.

---

## Business benefits

Configuring an end user correctly helps organizations:

- Maintain accurate customer and account information.
- Link the end user to the correct **Local Distribution Company (LDC)**, **Rate/Rider**, **Pool Account**, and billing setup.
- Support accurate contract, pricing, billing, invoice, and facility management.
- Track customer status, credit details, invoices, cash receipts, tasks, documents, supplier history, and related activities from one location.
- Improve operational visibility across sales, billing, collections, facility management, and supply processes.
- Reduce billing errors by ensuring that customer, LDC, rate, pool, credit, and payment details are configured before account activation.

---

## Prerequisites

Before creating a new end user, ensure that:

- You have permission to add or modify records in the **End User Configuration** screen.
- Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
- The required **Local Distribution Company (LDC)** is configured.
- The required **LDC Account Number**, **Rate Class**, and **Rate Rider** are configured in the **LDC** screen.
- The required **Pool Account** is configured in the **LDC Pool** screen.
- The required **Primary Rep** and **CSR** are configured in the **Employee** screen.
- The required **Consultant** is configured in the **Retail Consultant** screen.

---

## Procedure to add an end user

### Step 1: Access the End User Configuration screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *end user configuration* in the search bar.
4. Double-click `End User Configuration` from the search results to open the screen.

     ![create_end_user_1](../images/create_end_user_1.png)

---

### Step 2: Add the end user details

1. Click the `Add An End User Record` icon.

     ![add_user_record](../end_users/images/add_enduser_addicon_img.png)

2. In the **End User Information** section, enter the following details:

    | Field | Description |
    |------|-------------|
    | End User ID | Displays the system-generated unique identifier assigned to the end user for account tracking and transaction management. |
    | Name | Enter the full legal name of the end user or business entity associated with the account. |
    | Payment Information | Review payment-related details for the end user, such as payment method, terms, or payment history. |
    | LDC Acct Number | Enter the LDC account number associated with the end user to track and manage gas service. |
    | Alt1 Optional ID 1 / Alt2 Cust Num | Enter alternate customer numbers used for cross-reference, legacy tracking, or external system integration. |
    | Parent Customer (Optional) | Select the parent customer to link the end user for account, billing, and reporting purposes. |

3. In the **Sales And Service** section, enter the following details:

    | Field | Description |
    |------|-------------|
    | Primary Rep | Select the primary sales or service representative responsible for managing the end user account. |
    | CSR | Select the customer service representative responsible for customer inquiries, complaints, and service support. |
    | Consultant | Select the consultant assigned to the end user for advisory, procurement, compliance, or contract-related support. |

4. In the **Internal Organizational Information** section, enter the following details:

    | Field | Description |
    |------|-------------|
    | Acctg Group / Legal Entity | Select the accounting group or legal entity used for financial and regulatory tracking. |
    | Business Unit | Select the internal business division or unit responsible for managing the end user account. |
    | Sales Region | Select the sales region where the end user is located or managed. |
    | Default Portfolio | Select the default portfolio assigned to the end user for product, service, or pricing management. |
    | Default Strategy | Select the default sales, pricing, or contract strategy that applies to the end user account. |

    ![end_user_configure](../end_users/images/add_enduser_information.png)

---

### Step 3: Configure the General tab

1. Open the **General** tab. The **General** tab serves as a central hub for key configuration and management settings. It covers LDC information, end user management, retail billing methods, and other essential operational parameters, allowing users to view and update core system and account details in one place.

2. In the **LDC Information** section, enter the following details:

    | Field | Description |
    |------|-------------|
    | LDC | Select the LDC that delivers gas to the end user. |
    | Current Rate/Rider | Select the current rate plan or rider assigned to the end user. |
    | Default Pool Account | Select the default pool account linked to the end user gas supply. |
    | Previous Rate/Rider Prior To | Enter the previous rate plan or rider assigned before the current rate or rider. |
    | LDC Rep | Select the LDC representative assigned to manage the end user account. |

3. In the **End User Management** section, enter the following details:

    | Field | Description |
    |------|-------------|
    | Status | Select the end user's current management status, which impacts their access to gas supply and billing. Dropdown options are given below: <br> **Prospect**: Select this if the end user is in the initial setup phase and need to be validated to activate the services. <br> **Setup/Pending**: Select this, if the account setup is pending because necessary procedures such as contract approval, LDC confirmation and related steps are still in progress. <br> **Active**: Select this if the end user is validated and activated, enrollment is complete and services are being provided currently. Billing for the end user's service will be done as per the selected billing method. <br> **Credit Hold**: Select this, if the account is temporarily suspended due to credit issues, prevents further gas supply or transactions. This status requires resolution of outstanding balances or credit approval. <br> **Terminated**: Select this if the end user's service has been permanently discontinued. No further transactions or billing will occur. |
    | Contract Status | Select the contract status that defines the progress of the end user’s contract in the enrollment process. The status impacts service activation and billing. Dropdown options are given below: <br> **Awaiting LDC Confirmation**: Select this if the supplier has submitted the enrollment request, the LDC needs to confirm the activation to initiate the services. <br> **Awaiting Credit Approval**: Select this if the contract is pending due to credit evaluation. Additional guarantees or deposits may be needed if the end user does not meet credit requirements. <br> **Awaiting Enrollment Complete**: Select this if the contract has been processed, but final enrollment procedures such as validation of meter setup, additional documentation and others are still pending. <br> **Enrollment Complete**: Select this if end user's enrollment is complete and the contract fully is executed, gas supply and billing is initiated. |
    | Default Metering Interval | Select the default metering intervals to defines the frequency at which the end user’s meter readings are recorded, which impacts how often billing and consumption tracking occur. Dropdown options are given below: <br> **Daily**: Captures meter readings daily, providing detailed consumption data for high-usage customers requiring precise tracking. <br> **Calendar Monthly**: Captures readings monthly on a fixed date, aligned with standard billing cycles. <br> **Cycle Monthly**: Captures readings on LDC-defined billing cycles rather than fixed calendar months, allowing for variable read schedules. <br> **Bill Cycle; Manage Daily**: Enables daily readings with billing on a fixed schedule, balancing detailed tracking and structured billing. |
    | Active Fac | Review the number of active facilities linked to the end user. |
    | # Facilities | Review the total number of facilities associated with the end user. |
    | Default Storage Target | Enter the default storage target assigned to the end user. |
    | Storage Target Override | Select this checkbox to override the default storage target, if required. |
    | Enable Daily Pricing | Select this checkbox to enable billing based on daily usage for the end user account. |

4. In the **Retail Billing Method And Description** section, enter the following details:

    | Field | Description |
    |------|-------------|
    | Billing Method Name | Select the billing method used to determine how invoices are generated and sent for the end user. Dropdown options are given below: <br> **Rate Ready**: A fixed rate set by the supplier, used by the LDC to calculate bills from actual usage. Ensures consistent billing but depends on correct rate setup. <br> **Bill Ready**: Supplier handles full bill calculation and LDC only delivers the invoice. This gives the supplier greater control over billing but requires strong data management. <br> **Dual Bill**: Supplier and LDC generate and send individual invoices for their respective charges, billing the customer independently. <br> **Single Bill**: A consolidated bill integrates supplier and LDC charges into a single invoice, thereby streamlining the payment process for the end user. |
    | Broker Fee Reminder | Select this checkbox to enable broker fee reminders for the account. |
    | Campaign ID | Enter the campaign ID used to associate the end user with a marketing or pricing campaign. |
    | Parent Customer Comments | Enter optional notes related to the parent customer. |

    ![end_user_general_tab](../end_users/images/end_user_general_tab.png)

---

### Step 4: Configure the Billing Settings tab

1. Open the **Billing Settings** tab.
2. Enter the following billing details:

    | Field | Description |
    |------|-------------|
    | Bill Format | Select the bill format. The selected option determines how charges, usage details, and line items appear on the invoice. Available drop-down options are given below: <br> **Format v19 A - simple list by name** <br> **Format v19 B - grouped by marketer and LDC charges** <br> **Format v19 C - contract summary** <br> **Format v19 D - daily volume from metered usage**<br> **Format v19 E - single facility invoice** <br> **Format v19 F- multi facility invoice** |
    | Line Detail Level | Select the detail level of invoice line items, affecting how usage, fees, and adjustments are displayed. Options include **end user**, **all facilities on a single page**, or **separate page for each facility**. <br> In case of availability of contacts, If a separate page is selected for each facility, the facility-level contact will be included in the invoice. If all facilities are included on a single page or the end user is selected, the end user-level contact will be included in the invoice. |
    | Billing hold | Specify the period during which invoice generation is temporarily paused, provides time for billing adjustments or corrections before finalization. |
    | Message on Invoice | Enter the message that should appear on the customer invoice. |
    | Recurring PO # | Enter the purchase order number to include on recurring invoices. |
    | Report Volumes In | Choose the unit of measurement for reporting gas volumes on the invoice. Options may include **Therms**, **Dekatherms (Dth)**, **MCF**,  **Cubic Feet (CCF)**, or **MMBtu**. Selecting the correct unit ensures compliance with contracts and industry standards. |
    | Use Alternate Billing Entity | Select this option to issue invoices through a different billing entity. |
    | Round Volumes To | Choose the round volumes to define how gas volumes are rounded for billing. Options include rounding to **whole numbers**, **one decimal** place, or **two decimal** places. This ensures consistency and reduces minor discrepancies in invoice calculations. |

3. Configure the following invoice printing options:

    | Field | Description |
    |------|-------------|
    | Print Prior Balances | Select this checkbox to include unpaid balances from previous billing periods on the invoice. |
    | Don't Print With Controller | Select this checkbox to prevent automatic invoice printing through the controller system. |
    | Print Summary Page For Multi-Facility Invoices | Select this checkbox to include a summary page for invoices covering multiple facilities. |
    | Bundle LDC Charges Onto 1 Line | Select this checkbox to combine LDC charges into a single invoice line item. |

4. Configure the following billing line item options:

    - **Hold Bills Until All Facilities Have Volumes**: Select this checkbox to delay invoice generation until all linked facilities have reported meter readings.
    - **Suppress nGenue Generated 3rd Party Charges**: Select this checkbox to hide third-party charges automatically generated by the system.

5. Enter the following credit details:

    | Field | Description |
    |------|-------------|
    | Credit Limit | Enter the maximum credit limit allowed for the end user. |
    | Credit Rating | Choose the credit rating of the end user based on set criteria. Ratings like **low**, **medium**, or **high** can affect payment terms and eligibility for credit-based transactions. |
    | Default Margin | Enter the default margin percentage applied to the end user charges. |
    | Last Reviewed On | Enter the date when the end user credit details were last reviewed. |
    | SIC Code | Select the Standard Industrial Classification code for the end user industry. |
    | NAICS | Enter the North American Industry Classification System code for regulatory or reporting purposes. |
    | Office | Select or enter the office responsible for managing the end user account. |
    | Industry Title | Enter the industry category associated with the end user. |
    | Credit Status | Select the current credit qualification of the end user. Options include: <br> **Credit_Qualified Manual**: Credit approval granted through manual assessment. <br> **Qualified**: Credit approval granted automatically based on criteria. <br> **Rejected**: Credit application declined. <br> **Review**: Credit status is currently under evaluation <br> **Expired**: Previously approved credit status has expired. |
    | Credit Expiration Date | Enter the date when the credit approval expires. |

     ![end_user_billing_settings_tab](images/end_user_7.png)

---

### Step 5: Configure the A/R (Accounts Receivable) tab

1. Open the **A/R** tab. 
    
    The **A/R** tab provides a detailed view of all outstanding amounts owed by end users. It allows users to track invoices, payments, and balances, helping manage collections, monitor cash flow, and maintain accurate financial records.

2. In the **Payment Processing** section, enter the following details:

    | Field | Description |
    |------|-------------|
    | Mail Checks To | Select the mailing address where physical checks should be sent. |
    | Wire Funds To | Select the bank account used for wire transfer payments. |
    | A/R Acct | Enter the accounts receivable account used to record payments. |
    | Sales Acct | Enter the sales account associated with the end user. |
    | Security Deposit Required | Select this checkbox if a security deposit is required before service activation. |
    | Deposit Amount | Enter the required security deposit amount. |
    | Date Received | Enter the date when the security deposit was received. |
    | Re-Apply Cash Receipts | Use this option to reapply previously recorded cash receipts for adjustments or corrections. |
    | Payment Terms | Select the payment terms used to calculate invoice due dates. |
    | Min Days | Enter the minimum number of days allowed for payment. |
    | Cash Receipt Method | Select how payments are applied, options include matching to specific invoices or applying to oldest invoice(s). Proper selection ensures accurate payment allocation. |
    | Form Of Payment | Select the payment methods that is authorized to use such as check, cash, wire transfer, Electronic Funds Transfer (EFT), ACH, credit card, or LDC AR purchase which directly impact transaction processing and reconciliation. |

3. In the **Late Charges And Collections** section, enter the following details:

    | Field | Description |
    |------|-------------|
    | Finance Method | Select the method used to calculate late payment charges. |
    | Late Penalty | Select this checkbox to apply late fees to overdue invoices. |
    | In Collections | Select this checkbox if the end user account is under collections. |
    | Date Referred | Enter the date when the account was referred to collections. |
    | Waive Fees (Days After Referral) | Enter the number of days after referral when late fees may be waived. |
    | Custom APR | Enter the annual percentage rate used for late payment penalties. |
    | Minimum Late Fee | Enter the minimum late fee that should be charged. |
    | Block All Collection Letters | Select this checkbox to prevent automatic collection notices from being sent. |
    | Stop All Late Fee Calculation | Select this checkbox to stop automatic late fee calculation. |

    ![end_user_a/r_tab](images/end_user_8.png)

---

### Step 6: Configure the Misc Settings tab

1. Open the **Misc Settings** tab.
    
    The **Misc Settings** tab centralizes end-user management, allowing configuration of identifiers, storage options, and flexible billing methods such as estimated reads and budget billing. It also governs participation in supply transactions and tracks annual usage forecasts with margins and terms. Additional options support self-nominated supply sources and consistent facility charge handling, ensuring efficient and precise operational control.

2. Enter the following details:

    | Field | Description |
    |------|-------------|
    | Short Name | Enter a short internal identifier for the end user. |
    | Enable Cycle/Financial Storage | Select this checkbox to enable cycle-based or financial storage programs for the end user. |
    | Annual Storage Percent | Enter the annual storage percentage allocated to the end user. Enabled only if **Enable Cycle/Financial Storage** field is selected. |
    | Enable Estimated Meter Read Billing | Select this checkbox to allow billing based on estimated meter readings when actual readings are unavailable. |
    | End User Is Allowed To Participate In Supply Transactions | Select this checkbox to allow the end user to participate in supply transactions. |
    | Enable Budget Billing | Select this checkbox to enable fixed-amount billing based on estimated annual usage. |

3. In the **Initial Sales Forecast** section, enter the following details:

    | Field | Description |
    |------|-------------|
    | Annual Usage | Enter the estimated annual usage for supply forecasting. |
    | Margin | Enter the margin applied to the end user usage. |
    | Start Date | Enter the start date of the sales forecast. |
    | Term (Months) | Enter the forecast period, usually 12 months for annual projections. |

4. Configure the following additional settings, if required:

    - **Self-Nominating**: Select this checkbox to allow the end user to choose supply sources instead of using default allocations.
    - **Block Facility Proration**: Select this checkbox to prevent facility charge proration.

---

### Step 7: Configure the Price Agreements tab

1. The **Price Agreements** tab displays price agreements associated with the selected end user. These agreements define current and future pricing terms and are configured in the **Price Agreement** screen.

2. Enter the following details:

    | Field | Description |
    |------|-------------|
    | Price Method | Displays the method used to calculate the price, such as commodity pricing, recurring fee, fixed pricing, index-based pricing, or other configured pricing methods. |
    | Start | Displays the start date when the pricing term becomes active. |
    | End | Displays the end date when the pricing term expires. |
    | Months | Displays the total number of months covered by the pricing term. |
    | Tier 1 Pricing | Displays the base price applied to the first defined volume tier. |
    | Tiers | Displays the number of pricing tiers defined in the agreement. |
    | Contract Quantity | Displays the total agreed quantity under the contract. |
    | Cashout | Indicates whether volume deviations are settled financially. |
    | WASP | Displays the weighted average selling price over the contract period. |
    | Contract MDQ | Displays the maximum daily quantity allowed under the contract. |
    | Defined Quantity | Displays the quantity explicitly defined in the contract. |
    | Fixed Quantity | Displays the quantity that remains fixed under the agreement. |
    | Floating Quantity | Displays the quantity that varies based on indices, market prices, or external factors. |
    | Month Year | Displays the month and year related to the pricing or contract term. |
    | Master Agreement | Displays the master agreement defined for a group of end users. |
    | Master Agreement # | Displays the unique identifier assigned to the master agreement. |
    | Agreement Description | Displays the summary or purpose of the agreement. |
    | Estimated Market Sensitive | Indicates whether the price is expected to be sensitive to market fluctuations. |
    | End User ID | Displays the identifier of the end user associated with the price agreement. |
    | Price ID | Displays the unique identifier assigned to the pricing record. |
    | Price Master ID | Displays the identifier that links the record to the central price master list. |
    | Business ID | Displays the business unit responsible for the pricing agreement. |
    | Strategy ID | Displays the trading strategy applied to the agreement. |
    | Portfolio ID | Displays the portfolio associated with the agreement. |
    | Supply Region ID | Displays the system-generated identifier for the supply region. |
    | Rate Code | Displays the rate code applied to the price agreement. |
    | Execution Date | Displays the date when the pricing terms were agreed or became effective. |

---

### Step 8: Review the Activity Log tab

1. Open the **Activity Log** tab.

    The **Activity log** tab provides a comprehensive view of all actions and events within the system. It allows users to track, review, and manage activities in real time, including who performed each action, when it occurred, and relevant details. This tab helps ensure transparency, accountability, and easy auditing of all recorded events.

2. Review the actions and events recorded for the end user.

    | Field | Description |
    |------|-------------|
    | Refresh | Click the `Refresh` icon to reload the activity log and display the most recent events. |
    | Add Event | Click the `Add Event` icon to create a new entry in the activity log. |
    | Edit Event | Click the `Edit Event` icon to modify an existing event entry. |
    | Show Full Activity Details | Select the `Show Full Activity Details` checkbox to display complete details for each event in the log. |

3. Review the following activity line item details:

    | Field | Description |
    |------|-------------|
    | Facility | Displays the official name or description of the facility associated with the activity. |
    | Activity Date/Time | Displays the date and timestamp when the activity was logged. |
    | Activity | Displays the action or event recorded in the log. |
    | User Name | Displays the name of the user who logged the activity. |
    | Activity Source | Displays the source from where the activity was logged. |
    | ID | Displays the unique identifier for the activity record. |
    | End User Name | Displays the name of the end user associated with the activity record. |
    | End User ID | Displays the unique identifier for the associated end user. |
    | Facility ID | Displays the unique identifier for the associated facility. |
    | Activity ID | Displays the unique identifier for the activity record. |
    | Employee ID | Displays the unique identifier for the associated employee. |
    | Event Type ID | Displays the identifier assigned to the specific event type. |
    | Customer ID | Displays the unique identifier for the customer account. |

4. To add an event, click the `Add Event` icon.
5. In the **End User Event** pop-up window, enter the following event information:

    | Field | Description |
    |------|-------------|
    | End User | Select the end user linked to the event. |
    | Account Number | Enter the account number associated with the event. |
    | Customer (Optional) | Enter the customer or end user name associated with the event. |
    | Event Date And Time | Enter the date and time when the event was created or recorded. |
    | Created By | Enter or review the user responsible for creating the event. |
    | Event Type | Select the category of the event to describe the nature or purpose of the recorded activity. |
    | Facility (Optional) | Select the facility linked to the event, if applicable. |

6. In the **Memo** section, enter additional notes or comments that provide context or clarification about the event.

7. In the **Credit And Collections Info** section, enter the following details:

    | Field | Description |
    |------|-------------|
    | Current Balance | Enter or review the current balance. |
    | Credit Limit | Enter or review the credit limit. |
    | Collections Contact | Enter the collections contact. |
    | Voice | Enter the voice phone number. |
    | Fax | Enter the fax number. |
    | E-mail | Enter the email address. |

8. Review the **Event Detail** section to track task detail records, descriptions, task owners, created dates, volume details, contacts, and related event context.

---

### Step 9: Review the Invoices tab

1. Open the **Invoices** tab. Upon completion of billing, the system generates an invoice through the **Generate invoice** screen and securely stores it for convenient future access.
2. Review invoices generated for the selected end user.
3. Double-click an invoice record to open the **End User Invoice Inquiry** screen and view invoice details.

    | Field | Description |
    |------|-------------|
    | Invoice # | Displays the unique invoice number assigned to the invoice. |
    | Date | Displays the invoice issue date. |
    | Due Date | Displays the date by which payment is expected. |
    | Total | Displays the total billing amount on the invoice, including taxes, fees, and all applicable charges. |
    | Paid | Displays the amount paid against the invoice. |
    | Balance | Displays the amount that remains after payment is deducted from the total invoiced amount. |
    | Days | Displays the remaining credit balance after application. |
    | Days For Payoff | Displays the number of days from due date to full payoff. |
    | Paid Date | Displays the date when the invoice was fully paid. |
    | Checks Used | Displays the check numbers or payment methods applied to settle the invoice. |
    | Facility If Applicable | Displays the facility related to the invoice, if applicable. |
    | Budget Bill Setup ID | Displays the identifier that links the invoice to the budget billing setup record. |
    | Budget Amount | Displays the agreed budgeted amount for the billing cycle. |
    | Images | Displays links or references to scanned documents, supporting files, or images attached to the invoice. |
    | LDC Uploaded | Indicates whether related LDC billing data has been uploaded for processing. |
    | Allow Export | Indicates whether the invoice data is eligible to be exported to external systems. |
    | LDC Rebills | Displays the number of rebill cycles or adjustments related to LDC charges associated with the invoice. |
    | Facility ID | Displays the unique identifier of the facility tied to billing for facility-level tracking. |
    | Print Date | Displays the date when the invoice was printed or prepared for physical distribution. |
    | End User ID | Displays the identifier for the end user. |
    | Budget Start | Displays the start date of the budget period applicable to the invoice. |
    | Budget End | Displays the end date of the budget period applicable to the invoice. |
    | Transfer Code | Displays the identifier that represents the type of transfer or transaction related to the invoice. |
    | Facility Account | Displays the account associated with the facility for accounting and cost allocation purposes. |

---

### Step 10: Review the Cash Receipts tab

1. Open the **Cash Receipts** tab.
2. Review payments created through the **Cash Receipt** screen and linked to the selected end user.

    | Field | Description |
    |------|-------------|
    | Facility If Used | Displays the facility involved in the receipt, if applicable. |
    | Entry Batch | Displays the reference number of the data entry batch. |
    | Check Number | Displays the payment check number associated with the cash receipt. |
    | Receipt Date | Displays the date when the receipt was processed or issued. |
    | Amount | Displays the billing amount of the receipt. |
    | Amount Applied | Displays the portion of the receipt amount applied to outstanding balances. |
    | Open Credit | Displays the remaining credit balance after application. |
    | Detail Count | Displays the number of detailed line items in the receipt. |
    | Receipt ID | Displays the unique identifier assigned to the receipt record. |

---

### Step 11: Review the Facilities tab

1. Open the **Facilities** tab.

    The **Facilities** tab displays all facilities and their associated details for a specific end user. Facilities can be configured in the **Facility** screen by adding them to the end user, enabling streamlined management and quick access to all services assigned to that user.

2. Review facilities associated with the selected end user.

    | Field | Description |
    |------|-------------|
    | Facility | Displays the official name or description of the facility. |
    | LDC Account Number | Displays the account number assigned by the Local Distribution Company (LDC) for utility services. |
    | Street Address | Displays the full physical address where the facility is located. |
    | Facility Optional ID 1 | Displays the user-defined optional identifier for additional facility reference. |
    | Facility Optional ID 2 | Displays the secondary user-defined optional identifier for additional facility reference. |
    | Status | Displays the current operational state of the facility. |
    | Meters | Displays the total count of utility meters installed at the facility, regardless of operational status. |
    | Active Meters | Displays the number of utility meters that are currently operational and actively recording data. |
    | Facility ID | Displays the system-generated unique identifier assigned to the facility for internal tracking. |
    | Pool Start Date | Displays the start date of the pooling period for the facility. |
    | Pool End Date | Displays the end date of the pooling period for the facility and marks the facility exit from the pool or billing group. |

---

### Step 12: Add or review documents in the Documents tab

1. Open the **Documents** tab.
2. Review documents associated with the end user, such as contracts, agreements, certificates, and supporting files.
3. To add a document, click the `Add Document` icon.
4. Enter the following document details:

    | Field | Description |
    |------|-------------|
    | End User | Select the end user associated with the document. |
    | Facility | Select the facility linked to the end user. |
    | Document Description | Enter a brief description of the document contents or purpose. |
    | Document Category | Select the document type. Options may include: <br><br> **Sales Tax Certificate**: Stores sales tax exemption or tax-related certificates. <br> **Collections**: Stores collection-related documents or supporting communication. <br> **End User Contract**: Stores contract documents associated with the end user. <br> **Pipeline Document**: Stores pipeline-related documents or supporting operational records. |
    | Original File Name | Displays the original file name of the document from the local system. |
    | Added By | Enter or review the user who is uploading the document. |
    | Permanent Storage Path | Enter or review the configured permanent storage location, as defined in the **Global Settings** screen. |
    | Stored File Name | Enter the file name used to store the document in the system. |

5. Click `Accept` to store the customer document.
6. Click `Cancel` to discard the document upload.

---

### Step 13: Review the Supplier History tab

1. Open the **Supplier History** tab.

    The **Supplier history** tab displays the details of suppliers or marketers associated with the end user, maintaining a record of all relevant information for reference and management. 

2. Review supplier or marketer history associated with the selected end user.

    | Field | Description |
    |------|-------------|
    | End User Name | Displays the full name of the end user receiving the service. |
    | Marketer Name | Displays the full name of the marketer or supplier managing the end user account. |
    | Marketer | Displays the official name of the marketer or supplier entity. |
    | Begin Date | Displays the start date of the service or contract period with the marketer or supplier. |
    | End Date | Displays the end date of the service or contract period with the supplier. |
    | Marketer ID | Displays the unique identifier assigned to the supplier for system tracking. |

---

### Step 14: Review the Quotes tab

1. Open the **Quotes** tab.

2. Review quote details created in the **Quote Engine** screen and associated with the selected end user.

    | Field | Description |
    |------|-------------|
    | Internal Quote ID | Displays the unique internal identifier assigned to the quote. |
    | Accepted | Indicates whether the quote was accepted. |
    | Quoted Terms/Prices | Displays the terms and pricing originally proposed in the quote. |
    | Original WACOG Terms/Prices | Displays the initial Wholesale Average Cost of Gas (WACOG) terms and pricing at the time of quoting. |
    | Estimated Flow Date | Displays the estimated date when the service or commodity flow is scheduled to begin. |
    | Quote Date | Displays the date when the quote was created or issued. |
    | Expires On | Displays the expiration date of the quote. |
    | Accepted Date | Displays the date when the quote was accepted by the end user. |
    | Accepted Price | Displays the final agreed price from the accepted quote. |
    | Accepted Terms | Displays the final agreed contractual term from the accepted quote. |
    | Accepted Flow Date | Displays the scheduled start date for service or commodity flow based on the accepted quote. |
    | Report Version | Displays the version number of the report or document related to the quote. |
    | Date Created | Displays the date when the quote record was created in the system. |
    | Created By | Displays the name or ID of the user who created the quote record. |
    | Quote # | Displays the system-generated quote number for reference. |
    | Signor | Displays the name of the person or entity who signed the quote agreement. |
    | Signed Date | Displays the date when the quote was officially signed. |
    | Sent Date | Displays the date when the quote was sent to the prospect end user. |
    | PDF File Path | Displays the file path location of the PDF-formatted quote document. |
    | Overridden | Indicates that quote terms or prices have been manually overridden. |
    | Booked By | Displays the name or ID of the prospect end user who finalized or booked the quote. |
    | Accepted Adder | Displays the additional price component accepted as part of the final quote. |
    | Prospect End User | Displays the name of the prospect end user being quoted. |
    | Pricing Group String | Displays the category or group for pricing. |
    | Prospect Quote WACOG ID | Displays the identifier linking to the WACOG quote for the prospect. |
    | Accepted Variable Index ID | Displays the identifier of the variable pricing index accepted in the quote. |
    | Prospect End User ID | Displays the unique identifier for the prospect end user. |
    | Accepted LDC Pricing Group ID | Displays the identifier of the LDC pricing group accepted in the quote. |
    | End Date | Displays the end date of the service agreement or quote validity. |
    | Display Code | Displays the identifier shown for a specific quote record. |

---

### Step 15: Review the Tasks tab

1. Open the **Tasks** tab.
2. Review open, closed, and assigned tasks associated with the selected end user.

    | Field | Description |
    |------|-------------|
    | Task ID | Displays the system-generated unique identifier for the task record. |
    | Date Created | Displays the date when the task was initially logged. |
    | Date Due | Displays the date by which the task must be completed. |
    | Task Type | Displays the type of logged task. |
    | First Owner | Displays the original owner or user who created or assigned the task. |
    | Current Owner | Displays the user currently accountable for task completion. |
    | Task Description | Displays a brief explanation of the task purpose and related actions. |
    | Task Notes | Displays additional comments or details relevant to the task. |
    | Task On Hold | Indicates whether the task is temporarily paused or awaiting input before continuing. |
    | Task Closed | Indicates whether the task is complete or incomplete. |
    | Date Closed | Displays the date when the task status changed to closed. |
    | Urgency Level | Displays the priority of the task. |
    | Source | Displays where the task was sourced from. |
    | Source ID | Displays the unique identifier for the source from where the task was logged. |
    | Date Last Updated | Displays the date when recent modifications were made to the task record. |
    | Last Updated By | Displays the user who made the most recent update to the task record. |

---

### Step 16: Save the end user record

1. Review all entered details.
2. Click `Save` to save the end user record.

---

## Key points

- An end user must be created before configuring addresses, sales contracts, price agreements, and facilities.
- The **LDC**, **Rate/Rider**, **Pool Account**, **Primary Rep**, **CSR**, and **Consultant** must be configured before completing the end user setup.
- The **General** tab controls core LDC, account status, contract status, billing method, and operational settings.
- The **Billing Settings** tab controls invoice formatting, billing holds, invoice messages, credit details, and billing preferences.
- The **A/R** tab controls payment processing, security deposits, payment terms, late fees, and collections settings.
- The **Misc Settings** tab controls storage, estimated billing, budget billing, supply transaction participation, and sales forecast details.
- The **Price Agreements** tab displays pricing terms and contract-related pricing information configured for the end user.
- The **Activity Log** tab helps track user actions, events, and audit-related information for the end user.
- The **Invoices** and **Cash Receipts** tabs help users review billing and payment history.
- The **Facilities** tab displays facilities associated with the end user.
- The **Documents** tab stores contracts, certificates, agreements, and supporting documents.
- The **Supplier History** tab displays marketer or supplier history associated with the end user.
- The **Quotes** tab displays quote details created in the **Quote Engine** screen.
- The **Tasks** tab displays open, closed, and assigned tasks associated with the end user.
- After saving the end user record, continue with address setup, sales contract setup, price agreement setup, and facility configuration.

---

## Summary

The **End User Configuration** screen allows users to create and maintain customer account details in nGenue. A properly configured end user record supports accurate LDC assignment, rate setup, billing preferences, credit tracking, payment processing, document management, quote tracking, facility setup, and downstream operational workflows.

After the end user record is saved, users can continue with related setup activities, including adding the end user address, configuring the sales contract, creating the price agreement, and adding facilities required for account activation.

---