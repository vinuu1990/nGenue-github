# Configure counterparty contract

Counterparty contracts serve as the commercial foundation for transportation contracts, nominations, settlements, invoicing, and financial reporting. It controls legal, financial, and settlement behavior, including billing language, netting agreements, payment terms, document routing, and default contract usage.

The **Counterparty Contract** screen allows you to create and manage commercial agreements between the organization and external counterparties involved in pipeline operations.

---

## Prerequisites

Before you configure a counterparty contract, ensure that:

- You have permission to add or modify records in the **Counterparty Contract** screen  
- The [counterparty](../getting_started/counterparty/counterparty.md) record is created and active in the system
- Required [pipelines](../getting_started/configure_pipeline.md) records are configured
- Required [languages](../system_configuration/reference/contract_language.md), payment terms, and document templates are available


---

## Procedure to configure a counterparty contract

### Step 1: Access the Counterparty Contract screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _counterparty_ in the search bar.
4. Select `Counterparty Contract` from the results.

     ![counterparty_contract_1](../etrm/images/counterparty_contract_1.png)

5. The **Configure Counterparty** screen opens.
6. The screen contains two primary sections:

    - **Counterparty Contract Listing** – Search and load counterparty contracts.
    - **Counterparty Contract Details** – Create, review, or modify contract records.

     ![counterparty_contract](../counterparty_contract/images/screens_counterparty.png)

        The Counterparty Contract screen is opened and ready for configuration.
         
---

### Step 2: Load counterparty contracts

1. In the **Counterparty Contract Listing** section:

     1. Select `Counterparty Type` from the dropdown to filter and load contracts based on the counterparty’s business role:

        * **Trading Partner** – Select when the counterparty directly buys from or sells commodities to your organization.
        * **Pipeline Exchange** – Select when the counterparty represents a pipeline or exchange entity that facilitates gas transportation or title transfers.
        * **End User** – Select when the counterparty is the final consumer of the commodity.
        * **3rd Party Marketer** – Select when the counterparty markets, aggregates, or resells gas on behalf of another entity.
        * **Wholesale** – Select when the counterparty purchases gas in bulk quantities for redistribution or resale.
        * **Broker** – Select when the counterparty acts as an intermediary arranging transactions between buyers and sellers without taking ownership of the commodity.
        * **Producer** – Select when the counterparty produces or supplies gas from wells or production assets.
        * **LDC** – Select when the counterparty is a Local Distribution Company delivering gas to retail or end-use customers.
        * **Well Operator** – Select when the counterparty operates and manages gas wells or production facilities.

    2. Enter a search string if searching by contract name.
    3. Select an effective date if filtering by contract validity.
    4. Click `Load Counterparty Contract Data`.
5. The system displays matching records in the listing grid. 

    ![counterparty_contract_2](./images/counterparty_contract_2.png)

    Matching counterparty contracts are loaded and displayed in the listing grid.

---

### Step 3: Create or edit counterparty contract

1. Click `Add a Counterparty Contract Record` to create a new contract.
   **OR**  
   Select an existing record and click `Edit current Counterparty Contract`

<!-- 2. Or, select an existing record and click `Edit current Counterparty Contract`. -->
3. Click `Save` to store the configuration. 

    ![counterparty_contract_3](./images/counterparty_contract_3.png)

4. Complete the required fields in the **Counterparty Contract Details** section. The section contains multiple tabs.

#### Contract Setup tab

Configure the general contract attributes.

| Fields | Description |
| --- | --- |
| ID | System-generated unique identifier. |
| Contract Name| Name used to identify the contract in reporting and operations.|
| Supplier/Counterparty| Counterparty associated with the contract. Selected from configured records. |
| [End User](../getting_started/end_users/create_end_user.md) | Displays the associated end user, if applicable.|
| Netting Agreement For Contract | Indicates whether the contract participates in settlement netting. |
| [Pipeline](../getting_started/configure_pipeline.md) | Pipeline associated with the contract. |
| Start Date | Effective start date of the contract. |
| End Date | Expiration date of the contract. |
| Contract Number| External or legal reference number used for audit.|
| Confirm Language | Language used for confirmations and notices. |
| Invoice Language | Language used for invoice generation. |
| Use this contract as default | Marks the contract as the default when multiple contracts exist for the same counterparty and pipeline. |
| Date Created | System-generated contract creation date.|
| Created By | User who created the contract.|
| Date Updated | System-generated last modification date.|
| Updated By | User who last updated the contract. |
| ETRM ID| Identifier used for integration with an external ETRM system.|
| CRM ID | Identifier used for integration with an external CRM system. |
| GL ID| General Ledger identifier used for accounting integration and postings. |

---

#### Legal and Payment Terms tab

Defines billing, settlement, and payment processing rules.

| Fields | Description |
| --- | --- |
| Legal Address| Official legal address used on invoices and confirmations. |
| Collection Address | Address for payment or remittance communication. |
| Settlement Bank (A/P)| Bank used for Accounts Payable settlements when paying the counterparty.|
| ABA #| Bank routing number used for electronic transfers.|
| Account| Bank account number used for settlement payments or receipts. |
| Terms Type (A/P) | **Terms Type (A/P)** represents the **Accounts Payable**, a payment rule that determines when an invoice becomes due. It defines how the system calculates the invoice due date and specifies how the date is adjusted when it falls on a non-business day, ensuring payments follow the configured business-day conventions. </br> <br> 1. **Days From Invoice Date / NEXT Bus Day**: Calculates the due date by adding the configured number of days to the invoice date and moves it to the **next business day** if it falls on a weekend or holiday. </br> <br> 2. **Day of Month / NEXT Bus Day**: Sets the due date to a **specified day of the month** and shifts it to the **next business day** if the date falls on a weekend or holiday. </br> <br> 3. **Days From Invoice Date / PRIOR Bus Day**: Calculates the due date by adding the configured number of days to the invoice date and adjusts it to the **previous business day** if the calculated date falls on a weekend or holiday. </br> <br> 4. **Day of Month / PRIOR Bus Day**: Sets the due date to a **specified day of the month** and adjusts it to the **previous business day** when the date falls on a weekend or holiday. </br> <br> 5. **Latest of Due / Day of Next Month / NEXT Bus Day**: Compares the calculated due date with a **specified day in the following month**, selects the **later of the two dates**, and moves it to the **next business day** if required. </br> <br> 6. **Latest of Due / Day of Next Month / PRIOR Bus Day**: Compares the calculated due date with a **specified day in the following month**, selects the later date, and adjusts it to the **previous business day** if it falls on a weekend or holiday. |
| Days (A/P) | Number of days used to calculate payable due dates.|
| Day of Next Month (A/P)| Indicates whether payment is due on a specific day of the following month. |
| Terms Type (A/R) | **Terms Type (A/R)** represents the **Accounts Receivable**, a payment rule that determines when a customer invoice becomes due. It defines how the system calculates the invoice due date and how the date is adjusted when it falls on a non-business day, ensuring receivables follow the configured business-day conventions. </br> <br> 1. **Days From Invoice Date / NEXT Bus Day**: Calculates the due date by adding the configured number of days to the invoice date and moves it to the **next business day** if needed. </br> <br> 2. **Day of Month / NEXT Bus Day**: Sets the due date to a specific day of the month and shifts it to the **next business day** if the date is not a business day. </br> <br> 3. **Days From Invoice Date / PRIOR Bus Day**: Calculates the due date by adding the configured number of days to the invoice date and adjusts it to the **previous business day** if needed. </br> <br> 4. **Day of Month / PRIOR Bus Day**: Sets the due date to a **specific day of the month** and moves it to the **previous business day** if the date is not a business day. </br> <br> 5. **Latest of Due / Day of Next Month / NEXT Bus Day**: Selects the **later date** between the calculated due date and a specified day in the next month, then moves it to the **next business day** if needed. </br> <br> 6. **Latest of Due / Day of Next Month / PRIOR Bus Day**: Selects the **later date** between the calculated due date and a specified day in the next month, then adjusts it to the **previous business day** if needed. |
| Days (A/R) | Number of days used to calculate receivable due dates.|
| Day of Next Month (A/R)| Indicates whether receivable payment is due on a specific day of the following month. |
| Wiring Instructions – Pay| Bank wiring instructions used when sending payments. |
| Wiring Instructions – Receive| Bank wiring instructions used when receiving payments. |
| Send Confirm To Counterparty | Automatically sends confirmation documents to the counterparty. |
| Send Confirm to Counterparty only for Buy deals| Sends confirmations only for buy transactions. |
| Send confirm to Counterparty only for Sell deals | Sends confirmations only for sell transactions.|
| Generate one invoice per pipeline| Generates separate invoices for each associated pipeline.|

 ![counterparty_contract_4](./images/counterparty_contract_4.png)

----

#### Contract Default Usage tab

Typically includes enabling the contract for specific functional areas.

----

#### Document Recipients tab

Defines recipients for confirmations, settlements, and invoices.

| Fields | Description |
| --- | --- |
| Contact| Recipient name or department. |
| Settle | Sends settlement-related documents (invoices, statements) to the contact when selected. |
| Confirm| Sends confirmation documents to this contact. | 
| Contact’s Email| Email address used for document delivery. |
| COUNTERPARTY_CONTRACT_RECIPIENT_ID | System-generated identifier for the recipient record. |

----

#### Documents tab

Used to upload and manage contract-related documentation such as agreements and amendments.

To upload a document:
 
1. Click `Add New Document`
2. Enter required details
3. Upload the file
3. Click `Accept` to save.

    | Fields | Description |
    | ------- | --------- |
    | Pipeline Contract      | Displays the associated counterparty contract. Auto-generated. |
    | Facility               | Displays the associated facility. Auto-generated.          |
    | Document Description   | Description of the uploaded document.    |
    | Document Category      | Classification of the document (Broker document, Prospects document, Counterparty, etc.). |
    | Original File Name     | Upload file using the ellipsis (...). Supported formats: `.doc`, `.docx`, `.pdf`, `.xlx`. Displays selected file name after upload.|
    | Added By               | Displays the user uploading the document.    |
    | Permanent Storage Path | Displays the configured storage location.    |
    | Stored File Name       | Displays the internal system file name.      |

5. Return to the **Counterparty Contract > Documents** tab.

    | Fields | Description |
    | --- | --- |
    | Doc ID | System-generated unique identifier for the stored document. |
    | Doc Name | Shows the document name entered during upload. |
    | Original File Name | Displays the original file name of the uploaded document. |
    | Permanent Storage Path | Displays the file system location where the document is permanently stored. |
    | Added By | Displays the user who uploaded the document.|
    | Datetime Added | Displays the date and time when the document was uploaded.|
    | Doc Category | Specifies the document classification (e.g., Counterparty). |
    | BROKER_ID| Identifier associated with a broker, if applicable. |
    | PROSPECT_ENDUSER_ID| Identifier used when the document is related to a prospective end user. |
    | PROSPECT_FACILITY_ID | Identifier used when the document is related to a prospective facility. |
    | PIPELINE_ID |  Identifier associated with the related pipeline.      |
    | SUPPLIER_ID |  Identifier associated with the related supplier or counterparty.      |
    | OUTSIDE_CONSULTANT_ID |  Identifier associated with an outside consultant, if applicable.      |
    | EMPLOYEE_ID |  Identifier associated with an employee, if applicable.      |
    | EU-ID |    Identifier associated with the related end user.          |
    | FACILITY_ID |   Identifier associated with the related facility.     |

    The counterparty contract is created or updated successfully.

### Step 4: Verify the configuration

After you save the record:

1. Return to the **Counterparty Contract Listing** section.
2. Click `Load Counterparty Contract` data.
3. Confirm that the saved contract appears in the listing grid.
4. Select the contract to verify that all details are saved correctly.

---

## Key points
 
- Counterparty contracts are required for settlement and invoicing.
- Contract dates must align with related transport and pipeline contracts.
- Only one contract can be marked as default per counterparty per pipeline.
- Integration fields (ETRM ID, CRM ID, GL ID) support reconciliation.
- Expired contracts cannot be used for new operational transactions.

---

## Summary

The **Counterparty Contract** screen defines the commercial and financial framework for pipeline counterparties. By configuring legal terms, payment rules, document routing, and integration references, the system ensures accurate settlement, invoicing, and compliance across operations.
 
Proper configuration enables seamless coordination between operational workflows and financial systems within nGenue.

---