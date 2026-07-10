# Configure counterparty

This guide explains how to create and configure a counterparty in nGenue.

A counterparty represents an internal or external entity used across trading, settlement, invoicing, and reporting workflows. Proper configuration ensures that the counterparty is available across operational and financial workflows within the system.


---

## Prerequisites

Before you configure a counterparty, ensure that:

- You have permission to add or modify records in the **Counterparty** screen.
- If you plan to configure [Risk Limits](../counterparty/create_counterparty.md#risk-limits-tab), the required limits are created in the [Limit Type](../../etrm/configure_limit_type.md) screen.
- If you plan to upload documents, the permanent storage path is configured in the [Global Settings](../../system_configuration/configure_global_settings.md) screen.
- If you plan to configure document recipients in the [Counterparty Contract](../../counterparty_contract/configure_counterparty_contract.md) screen, contacts are created in the [Contacts](../counterparty/create_counterparty.md#contacts-tab) tab.

---

## Procedure to configure a counterparty

### Step 1: Access the Counterparty screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *counterparty* in the search bar.
4. Select `Counterparty` from results.

    ![counterparty_search](../images/counterparty_1.png)

5. The screen contains two main sections:

     - **Counterparty Selection** – Displays existing counterparty records with filter capability.
     - **Counterparty Configuration** – Allows you to create, edit, and manage counterparty details across multiple tabs.

        ![counterparty_section](../images/counterparty_2.png)

        The Counterparty screen is opened and ready for configuration.

6. Use these following action icons:

    | Icon | Description |
    |------|------------|
    | ![](../images/icons/add_record_icon.png) | Add new record |
    | ![](../images/icons/edit_record_icon.png) | Edit selected record |
    | ![](../images/icons/save_icon.png) | Save record |
    | ![](../images/icons/edit_current_icon.png) | Cancel changes |
    | ![](../images/icons/delete_icon.png) | Delete record |

---

### Step 2: Create a counterparty

1. Click `Add a Counterparty Record`.

2. Select a value in `Counterparty Types` dropdown. This is a mandatory field.
    
    A counterparty may serve multiple business functions. The selected type determines where the counterparty is used in the system. Available options include:

     - Retail Gas Supply Manager  
     - Manager  
     - Director Energy Marketing  
     - Scheduler  
     - LDC Producer  
     - Wholesale Broker  
     - 3rd Party Marketer  
     - End User  
     - Exchange  
     - Pipeline  
     - Trading Partner  

        ![counterparty_types](../images/counterparty_3.png)

3. Enter values in `Counterparty Name` and `(Abbrev)`.

    The abbreviation is used to automatically generate related external legal entities and business units.

4. Select `This is an internal counterparty` if the entity represents an internal business unit. When selected:

     - Enables intercompany transactions.  
     - Supports internal settlements.  
     - Separates internal reporting from external exposure.  

5. Select a value in `Status`:

     - Pending Approval  
     - Approved  
     - Rejected  
     - Inactive  

6. Based on the selected counterparty type, the corresponding dropdown (**End User / Pipeline / LDC**) becomes active. Select the appropriate record if applicable.

7. Click `Save`.

     ![counterparty_save](../images/counterparty_4.png)

     The counterparty is created and available for further configuration.

    !!!note
        The `CP ID` is auto-generated after saving the counterparty record.

8. After saving:

     - A default external [legal entity](../../getting_started/inbook_structure.md#legal-entity) and [business unit](../../getting_started/inbook_structure.md#business-unit) are automatically created using the abbreviation.
     - The system prompts you to open the **[Counterparty Contract](../../counterparty_contract/configure_counterparty_contract.md)** screen.
      ![counterparty_creationprompt](../images/counterparty_creationprompt.png)
     - You may [configure contracts](../../counterparty_contract/configure_counterparty_contract.md) immediately or later.

---

### Step 3: Configure additional tabs

After saving the counterparty, additional configuration tabs become available.

#### General Info tab

1. The **General Info** tab captures identifying and communication details for the counterparty.

     ![counterparty_general_info_tab](../images/counterparty_5.png)

    | Field | Description |
    |--------|------------|
    | General Contact | Add the name of the dedicated contact person who will be taking care of the counterparty. | String | Y | User input | TBA |
    | Address | Add the full address of the counterparty, including street, city, state, and postal code. | String | N | User input | TBA |
    | Voice | Add the contact number for the counterparty. | Phone number | N | User input | TBA |
    | Fax | Add the fax number of the counterparty. | Phone number | N | User input | TBA |
    | General Email | Add the primary email address for the counterparty to receive general communications and business correspondence. | Email | N | User input | TBA |
    | Default External Legal Entity | When you configure a counterparty, a default external legal entity is created using the counterparty abbreviation. For example, if a counterparty with the abbreviation **"nGenueCP"** is configured, a default external legal entity named **"nGenueCP"** will be created. | Dropdown | Y | External legal entity screen | N/A |
    | Default External Business Unit | When you configure a counterparty, a default external business unit is created using the counterparty abbreviation. For example, if a counterparty with the abbreviation **"nGenueBU"** is configured, a default external business unit named **"nGenueBU"** will be created. | Dropdown | Y | External legal entity screen | N/A |
    | Credit Rating | Add the counterparty’s credit rating to indicate its level of creditworthiness and financial reliability based on internal assessment or external rating agencies. |  
    | Default Settlement Email Recipient(s) | Enter the default settlement email recipient(s) (if required). | Email | N | User input | TBA |
    | Default Confirmation Email Recipient(s) | Enter the default confirmation email recipient(s) (if required). | Email | N | User input | TBA |
    | Duns # | DUNS # – Unique business identifier issued by Dun & Bradstreet for credit verification. |
    | Ext Ref Name | Enter the external reference name used to identify the counterparty in external systems or third-party integrations. |

2. Click `Save`.

---

#### Accounting tab

1. The accounting tab stores default financial settings. Contract-level settings override these values when defined.

     ![counterparty_general_info_tab](../images/counterparty_6.png)

    | Field | Description |
    |--------|------------|
    | Contact | Enter the name of the contact person responsible for handling accounting-related queries. | String | N | User input | N/A |
    | Terms for Accounts Payable | **Terms for Accounts Payable** (A/P) defines the payment rule used to determine when vendor invoices must be paid. It specifies how the due date is determined, and how it adjusts for non-business days when it falls on a weekend or holiday. </br>  <br> 1. **Days From Invoice Date / NEXT Bus Day**: Calculates the due date by adding the configured number of days to the invoice date and moves it to the **next business day** if it falls on a weekend or holiday. </br> <br> 2. **Day of Month / NEXT Bus Day**: Sets the due date to a **specified day of the month** and shifts it to the **next business day** if the date falls on a weekend or holiday. </br>  <br> 3. **Days From Invoice Date / PRIOR Bus Day**: Calculates the due date by adding the configured number of days to the invoice date and adjusts it to the **previous business day** if the calculated date falls on a weekend or holiday. </br>  <br> 4. **Day of Month / PRIOR Bus Day**: Sets the due date to a **specified day of the month** and adjusts it to the **previous business day** when the date falls on a weekend or holiday. </br>  <br> 5. **Latest of Due / Day of Next Month / NEXT Bus Day**: Compares the calculated due date with a **specified day in the following month**, selects the **later of the two dates**, and moves it to the **next business day** if required. </br>  <br> 6. **Latest of Due / Day of Next Month / PRIOR Bus Day**: Compares the calculated due date with a **specified day in the following month**, selects the later date, and adjusts it to the **previous business day** if it falls on a weekend or holiday. |
    | Terms for Accounts Receivable | Terms for Accounts Receivable (A/R) defines the payment rule used to determine when customer invoices become due. It specifies how the due date is calculated and how it adjusts for non-business days when the date falls on a weekend or holiday. </br>  <br> 1. **Days From Invoice Date / NEXT Bus Day**: Calculates the due date by adding the configured number of days to the invoice date and moves it to the **next business day** if needed. </br>  <br> 2. **Day of Month / NEXT Bus Day**: Sets the due date to a specific day of the month and shifts it to the **next business day** if the date is not a business day. </br>  <br> 3. **Days From Invoice Date / PRIOR Bus Day**: Calculates the due date by adding the configured number of days to the invoice date and adjusts it to the **previous business day** if needed. </br>  <br> 4. **Day of Month / PRIOR Bus Day**: Sets the due date to a **specific day of the month** and moves it to the **previous business day** if the date is not a business day. </br>  <br> 5. **Latest of Due / Day of Next Month / NEXT Bus Day**: Selects the **later date** between the calculated due date and a specified day in the next month, then moves it to the **next business day** if needed. </br>  <br> 6. **Latest of Due / Day of Next Month / PRIOR Bus Day**: Selects the **later date** between the calculated due date and a specified day in the next month, then adjusts it to the **previous business day** if needed. |
    | Terms Of Account Payable/Receivable And Days | Defines the payment terms for payables and receivables, specifying when payments are due based on the selected combination. If terms are defined in the **[Counterparty Contract](../../counterparty_contract/configure_counterparty_contract.md)** screen, those settings will override this field. | Dropdown | N | TBA | N/A |
    | [General Ledger Vendor Link](../../system_configuration/configure_chart_of_accounts.md) | Links the counterparty to their general ledger (GL) accounting system by providing a vendor reference. | String | N | User input | N/A |
    | General Voice | Enter the primary contact number of the person responsible for accounting-related communications. | Phone number | N | User input | N/A |
    | Fax | Enter the fax number of the person responsible for accounting-related communications. | Phone number | N | User input | N/A |
    | General Email | Enter the email address of the person handling accounting-related communications for the counterparty. | Email | N | User input | N/A |
    | Customer Number | An optional identifier used to map the counterparty to an external third-party system. | String | N | User input | N/A |
    | Vendor Number | An optional identifier used to map the counterparty to an external third-party system. | String | N | User input | N/A |
    | GL Default Expense Account | Default General Ledger account the system uses to record expenses generated from payable transactions. |
    | GL Default A/P Account | Default General Ledger account the system uses to record Accounts Payable liabilities for vendor invoices. |
    | GL Default A/R Account | Default General Ledger account the system uses to record Accounts Receivable balances for customer invoices. |
    | Days | Defines the number of days added to the invoice date to calculate the payment due date. |
    | Day of Next Month | Specifies the day of the following month the system uses when calculating the invoice due date. |
    | [Credit Limit](../../etrm/configure_limit_type.md) | This optional field allows you to specify the maximum credit limit allocated to the counterparty. | Decimal | N | Indices/Curve values screen | N/A |
    | Credit Rating | Credit rating to indicate its level of creditworthiness and financial reliability based on internal assessment or external rating agencies. |
    | Default Margin | Percentage or amount applied to transactions with the counterparty. |
    | Last Reviewed on | Date when the counterparty’s credit or financial details were last reviewed. |
    | SIC Code | Standard Industrial Classification (SIC) code that identifies the counterparty’s primary industry sector. |
    | NIACS | North American Industry Classification System (NAICS) code that classifies the counterparty’s business activity. |
    | Office | Office or Branch associated with the counterparty for accounting or operational purposes. |
    | Industry Title | Represents the counterparty’s business sector. |


2. Click `Save`.

---

#### Contacts tab

1. The contacts tab defines individuals associated with the counterparty.

     ![counterparty_general_info_tab](../images/counterparty_7.png)

2. To add a new contact;
     1. Click `Add New Contact`.
     2. Enter required contact details.

        | Fields | Description |
        |--------|------------|
        | Name (First Name, Middle Name, Last Name, And Title) | Enter the contact person’s full name, including first name, middle name, last name, and title. | String | N (only first name is mandatory) | N/A | Deal Creation |
        | Contact Details (Phone Voice, Phone Cell, Phone Fax, E-Mail) | Enter the contact person’s communication details, including phone, mobile, fax, and email address. | Phone number, Email | N (only email address is mandatory) | N/A | N/A |
        | [Contract Roles](../../system_configuration/reference/contacts_roles_type.md) | Assign the contact’s role or responsibility for the counterparty, such as billing, operations, or primary account contact.|
        | Address | Enter the complete address of the contact person for the counterparty, including street, city, state, and postal code. | String | Y | N/A | N/A |
        | Document Distribution | Select how the system distributes documents to the contact, such as by email or printed copy (PO or Email) by clicking on the `checkbox`. | Checkbox | Y | N/A | TBA |
        | Notes | Add additional information or comments related to the contact. | String | Y | N/A | N/A |

     3. Click `OK`.

3. After saving, the system may prompt you to update `Contract Role`. 

    If you choose **Yes**, this will open the [Contact Role](../../system_configuration/reference/contacts_roles_type.md) screen. Remember that this screen can be accessed at any time from the button at the top of the screen.

    ![counterparty_contact_roles](../images/counterparty_contactroles.png)

4. Available roles include:
     * Accounting – General
     * Accounting – Settlements
     * End user – OMO/OFO
     * Wholesale – Trader
     * Wholesale – Scheduler
     * End user – Billing
     * End user – Contracts
     * Wholesale – Confirms
     * Broker – Commissions
     * End user – Account Activity 

         ![counterparty_record_selection](../images/counterparty_recordselection.png)

---

#### Risk Limits tab

1. The **Risk Limits** tab defines exposure limits for trading and reporting.

    !!!note
        To configure a **Risk Limit**, you must first set up the **Limit** on the **[Limit Type](../../etrm/configure_limit_type.md)** configuration screen.

2. To add, edit or remove a **Risk Limit** for the counterparty, right-click anywhere on the page to use one of the following options:
     1. Add risk
     2. Edit risk
     3. Delete risk

3. To add a **Risk Limit**:
    1. Right-click and select `Add Risk` inside the grid.
    2. Enter required fields in the **Limit Entry** screen.

        | Field | Description | 
        |--------|------------|
        | Counterparty | Displays the counterparty for which the risk limit is to be configured. | String | Y | Auto-generated | N/A |
        | [Limit](../../etrm/configure_limit_type.md) | Select the limit type from the dropdown based on previously configured limit entity types. | Dropdown | Y | Limit type screen | N/A |
        | Value | Enter the risk value to be set for the selected counterparty. | Decimal | Y | N/A | Counterparty credit screen |
        | Currency | Select the currency for the risk limit from the dropdown. | Currency | Y | N/A | Counterparty credit screen |
        | [UOM](../../prospect_quote_engine/reference/uom_conversion.md) | Select the appropriate unit of measurement from the dropdown. | Dropdown | Y | Global settings > UOM tab | TBA |
        | Effective From/ Through | Enter the start and end dates during which the risk limit will remain effective. | Date | Y | N/A | N/A |
        | Note | Add any additional notes if required. | String | Y | N/A | N/A |
        | Modified By | Displays the name of the user who last modified the risk limit. | String | Y | Auto-generated | N/A |
        | Date Modified | Displays the date when the risk limit was last modified. | Date | Y | Auto-generated | N/A |

         ![counterparty_general_info_tab](../images/counterparty_8.png)

    3. Click `Accept`.

4. [Risk limits](../counterparty/create_counterparty.md#risk-limits-tab) control financial exposure and credit monitoring within the system.

---

#### Default Broker Fees tab

1. The **Default Broker Fees** tab defines broker compensation structures.

    <!-- ![counterparty_general_info_tab](../images/counterparty_9.png) -->
     ![counterparty_general_info_tab](../images/counterparty_9.1.png)    

2. To add a new broker fee entry;
    1. Click `Add New broker Fee`.
    2. Enter the details.
       
        | Field | Description |
        |--------|------------|
        | Instrument | Represents the financial instrument associated with the transaction, such as futures, options, swaps, or other tradeable securities. This defines the nature of the transaction and its applicable terms. | String | Y | TBA | N/A |
        | [Broker](../end_users/create_end_user.md) | Select a broker associated with counterparties from the dropdown. Brokers facilitate transactions between counterparties and may charge fees based on predefined agreements. | Dropdown | Y | Broker counter | TBA |
        | Counterparty | The counterparty involved in the transaction. This is the entity on the other side of the trade, which could be a customer, supplier, or financial institution. | String | Y | Counterparty | TBA |
        | Start And End Date | Defines the validity period for the agreement. The start date marks when the contract or trade becomes active, and the end date determines when it expires or is no longer valid. | Date | Y | N/A | TBA |
        | Use Aggreg | Indicates whether aggregation is applied for the transaction. If enabled, multiple transactions may be combined for reporting or fee calculation purposes. | Boolean | Y | TBA | TBA |
        | Flat Fee | A fixed fee applied regardless of transaction volume. This fee remains constant irrespective of the number of units traded or the size of the deal. | Decimal | N | N/A | N/A |
        | Rate Per Unit | The fee calculated based on the number of units transacted. This dynamic fee varies depending on the transaction volume and the agreed-upon rate structure. | Decimal | N | N/A | N/A |
        | Adder Type | Select a pricing adjustment type for broker fees from the dropdown. This allows users to apply specific pricing rules, such as percentage-based markups, flat additions, or other adjustments. | Dropdown | Y | Pricing adder type screen | TBA |
        | EFT Acct | The electronic funds transfer (EFT) account used for transactions. This is the bank account or payment processing account designated for handling payments between parties. | String | Y | TBA | TBA |
        | Tiered | Indicates whether tiered pricing applies. Tiered pricing structures allow different rates or fees depending on transaction volume, ensuring that higher volumes may qualify for lower rates. | Boolean | N | N/A | TBA |
        | Tier 1 High | The upper limit for Tier 1 pricing. If a transaction falls within this range, it will be charged at the Tier 1 rate. This is typically the lowest pricing tier. | Decimal | N | N/A | TBA |
        | Tier 2 High | The upper limit for Tier 2 pricing. Transactions exceeding the Tier 1 limit but within this range will be charged at the Tier 2 rate, which may differ from Tier 1 pricing. | Decimal | N | N/A | TBA |

    3. Click `Save`.

---

#### Legal Entities tab

1. The **Legal Entities** tab displays the linked external legal entity and business unit.

    ![counterparty_general_info_tab](../images/counterparty_10.png)

    !!!note
        It is not recommended to update the settings on the **Legal Entities** tab after initial setup.

2. You may create additional legal entities using `Add New Legal Entity`.
3. Enter all the required details as listed in the table below:

    | Field | Description | 
    |--------|------------|
    | ID | A unique identifier that is auto-generated when a new legal entity is created. This ID is used for system tracking and reference purposes. | Integer | Y | Auto-populated | N/A |  
    | Counterparty | Select the counterparty from the dropdown for which you wish to set up a legal entity. A counterparty represents a business entity involved in financial or contractual transactions. | Dropdown | Y | Counterparty | N/A |
    | Is a Parent Legal Entity | Selecting this checkbox designates the newly configured legal entity as a **parent entity**, meaning it will not be assigned under any other parent entity. When selected, the **Parent legal entity** dropdown will be disabled. | Checkbox | Y | N/A | If selected, it appears as a **Parent legal entity** in the **Parent legal entity** dropdown. |
    | [Parent Legal Entity](../configure_book_structure.md#step-2-create-a-legal-entity) | Select the **parent legal entity** under which the new legal entity will be structured. This field helps in organizing hierarchical relationships between legal entities. If the **Is a parent legal entity** checkbox is selected, this dropdown will be disabled. | Dropdown | Y | Parent legal entity records from **Ext. legal entity** | N/A |
    | [Legal Entity Name](../configure_book_structure.md#step-2-create-a-legal-entity) | Enter the full name of the legal entity being configured. This name should match official business records and be used consistently in documentation and reporting. | String | Y | N/A | Counterparty creation |
    | Code | Assign an abbreviation or short code for the legal entity. This helps in easy identification and quick reference. For example, if the legal entity name is **"nGenue Legal Entity,"** the code could be **"NLE."** | String | Y | N/A | Counterparty creation |
    | Settlement Recipient(s) | Enter the default recipient(s) for settlement-related reports and notifications. This ensures that key stakeholders receive financial reconciliation details on time. | String | N | N/A | N/A |
    | Confirmation Recipient | Specify the individual(s) or entity(ies) who will receive contract confirmation reports by default. This helps in maintaining an accurate record of agreements and communications. | String | N | N/A | N/A |

4. Click `Save` to configure a legal entity.

---

#### Credit Ratings tab

1. The **Credit Rating** tab tracks credit agency ratings over time.

    ![counterparty_general_info_tab](../images/counterparty_11.png)

2. To add a new credit rating;  
    1. Click `Add New Credit Rating`.
    2. Enter rating details.

        | Field | Description |
        |--------|------------|
        |Supplier |Select the supplier.|
        | Rating Agency Ratings | Select the name of the rating agency from the dropdown list. Rating agencies assess the financial strength and creditworthiness of counterparties. | Dropdown | Y | Fetched from a stored procedure | N/A |
        | Rating Start Date | Enter the date when the rating becomes effective. This determines the validity period of the assigned rating. | Date | Y | N/A | N/A |
        | Rating End Date | Enter the date when the rating expires or is no longer applicable. This ensures ratings remain current and valid. | Date | Y | N/A | N/A |
        | Rating Code | This field is auto-generated once a rating agency is selected from the **Rating agency ratings** dropdown. It provides a unique identifier for the assigned rating. | String | Y | Auto-generated | N/A |
        | Agency Name | This field is auto-generated upon selecting a rating agency from the **Rating agency ratings** dropdown. It displays the full name of the agency issuing the rating. | String | Y | Auto-generated | N/A |
        | Agency Code | This field is auto-generated upon selecting a rating agency from the **Rating agency ratings** dropdown. It provides a system-generated unique code that identifies the rating agency. | String | Y | Auto-generated | N/A |

    3. Click `Save` to save the credit ratings and preview the changes on the same screen.

---

#### Documents tab

The **Documents** tab store contracts and related documentation.

![counterparty_general_info_tab](../images/counterparty_12.png)

!!!note
    Before uploading a document, you must first configure the permanent storage path in the [Global settings](../../system_configuration/configure_global_settings.md) screen. This ensures that users can access and upload files from their local system successfully.

To link saved documents to the counterparty:

1. Click `Add`.
2. Upload document and enter details in the **Store Customer Document** screen.

    | Field Name | Description |
    |------------|------------|
    | Pipeline Contract | This field auto-populates based on the counterparty selected. It links the contract to the corresponding pipeline entity. | String | Y | Counterparty screen | N/A |
    | Document Description | Enter any relevant details about the document. This field allows users to add additional context or remarks regarding the document. | String | N | User input | N/A |
    | Document Category | Choose the type of document from the dropdown: <br>1. Broker document <br>2. Pipeline document <br>3. Consultant document <br>4. Employee document <br>5. Counterparty <br>6. Miscellaneous <br>7. Well operator agreement <br>8. LDC document. | Dropdown | Y | Hard-coded | N/A |
    | Original File Name | Click the **...** button to browse and select a file from the local system. The selected file must be stored in the configured directory, which can be managed in the [Global Settings](../../system_configuration/configure_global_settings.md) module. | File | Y | Path configured in the Global settings screen | N/A |
    | Added By / Added Date / Permanent Storage Path / Stored File Name | This field auto-populates with details of the user who uploaded the document, the date of upload, the system-generated storage path, and the stored file name. | String | Y | Auto-generated | N/A |

3. Click `Accept`.

---

#### Counterparty Contracts tab

The **Counterparty Contracts** tab lists all contracts associated with the counterparty.

![counterparty_general_info_tab](../images/counterparty_13.png)

View or configure contracts.

1. Click `Add` or edit existing record.
2. Configure details in the **[Counterparty Contract](../../counterparty_contract/configure_counterparty_contract.md)** screen.

<!-- To configure a contract:
    1. Click `Add`.
    2. Or, select an existing record and edit.

3. This opens the **[Counterparty Contract](../../counterparty_contract/configure_counterparty_contract.md)** screen for detailed commercial configuration. -->

---

## Key points

- A counterparty represents any entity involved in operational and financial workflows  
- Counterparty configuration enables trading, settlement, and reporting processes  
- Additional tabs become available after saving the counterparty  
- Each tab supports a specific function such as accounting, risk limits, or contacts  
- Proper configuration ensures accurate financial tracking and system integration  

----

## Summary

The **Counterparty** screen defines the commercial identity of an entity in nGenue.

Proper configuration ensures:

- Accurate deal execution  
- Credit and exposure monitoring  
- Settlement and invoicing alignment  
- Broker fee management  
- Document tracking  
- Integration with external systems  

A fully configured counterparty is available across trading, scheduling, settlement, and reporting workflows.

---