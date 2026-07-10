# Retail invoice approval
 
A parameter-driven billing process that creates customer-ready invoices based on validated billing items, pricing rules, and tax configurations. This functionality enables users to generate, validate, and manage invoices efficiently within **nGenue**.

**Invoice Generation** defines how invoices are filtered, validated, and produced for customers. Proper configuration ensures billing accuracy, compliance, and seamless communication between billing, finance, and customer service teams.
 
---
 
## Prerequisites

Before you configure invoice generation, ensure that:

- You have permission to add or modify records in the **Generate Invoice** screen.
- The [LDC](../../ldcs/ldcs_configure.md) setup is complete with rate structures and charge definitions.
- The billing cycle for the selected delivery month is processed.
- [Facilities](../../facility_management/add_facility.md), [end users](../../getting_started/end_users/create_end_user.md), and [parent customers](../../getting_started/end_users/add_parent_customer.md) and parent customers are active and properly mapped.
- [Tax Rules](../../ldcs/ldc_sales_tax_definition.md) are configured for accurate invoice calculations.

---
 
## Procedure to configure invoice generation

---

### Step 1: Access the Generate invoice screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Generate Invoice_ in the search bar.
4. Select `Generate Invoice` from the results.

    ![retail_invoice_approval](../../system_configuration/images/retail_invoice_approval_1.png)

5. The **Generate Invoice** screen opens.
6. The screen has two sections: 

     - **Invoice Filtering Options**: Provides a set of filters that allow users to load and narrow down invoices based on specific billing, customer, date, or LDC criteria.
     - **Invoice Approval List**: Displays the loaded invoices and their detailed attributes, enabling users to review, validate, and update invoice statuses before approval. <br>
         ![retail_invoice_approval](../../system_configuration/images/retail_invoice_approval_2.png)
 
---

### Step 2: Load the invoice approval list
 
1. Enable and select the following required fields available in the Invoice filtering options section to print invoices for the following search criteria:
 
    | Field       | Description   |
    | ---------------------------- | ----------------------------------------------------------------------------------------- |
    | Invoice date range       | Filters invoices by their issue date for a specific billing cycle or batch run.           |
    | Delivery month           | Filters invoices by the gas delivery period billed.   |
    | Invoice number range     | Loads invoices that fall within a specific invoice number sequence.           |
    | Update invoice status to | Sets the new status (Approved, Ready to Send, Posted) for selected invoices.  |
    | LDC          | Filters by Local Distribution Company to view invoices tied to a specific utility region. |
    | LDC pool     | Filters invoices by the LDC’s designated pool or allocation category.         |
    | Rate class   | Filters invoices by the assigned billing rate class.  |
    | Legal entity | Filters invoices based on the issuing legal entity.   |
    | Parent customer          | Filters by the umbrella or corporate customer linked to end users.|
    | Select a single end user | Restricts the query to one end user for focused review.           |
    | Filter by status         | Filters invoices by their current processing status.  |
    | Customer search str      | Searches invoices using a customer name, ID, or keyword.          |
    | Retail billing method    | Filters based on the billing method such as actual, estimated, or budget billing.         |

 
2. Click `Preview` to load invoices.

---
 
### Step 3: View invoice approval list
 
1. After completing the query, the available column fields in the **Invoice Approval** section are listed in table below:
 
    | Field      | Description          |
    | ---------------------------- | ------------------------------------------------------------------------ |
    | Invoice Status           | Shows the invoice's processing state such as Pending, Approved, or Sent. |
    | Invoice #    | Unique invoice identifier used for reference and tracking.   |
    | Invoice Amount   | Total billed amount including charges, fees, and taxes.      |
    | Invoice Date | Date the invoice was created.        |
    | Due Date     | Required payment due date for the customer.      |
    | Created By   | User or system process that generated the invoice.           |
    | Paid Amount  | Amount the customer has already paid.|
    | End User     | The specific location or customer account receiving service. |
    | Parent Customer          | The high-level customer associated with one or more end users.           |
    | Facility Name | The facility tied to the delivered service.      |
    | LDC          | Local Distribution Company responsible for delivery.         |
    | LDC Pool     | The LDC pool associated with the billing.        |
    | Rate Class   | Rate structure applied to determine charges.     |
    | Legal Entity | The issuing business entity for the invoice.     |
    | EU_ID        | Internal identifier for the end user.|
    | Facility_ID  | Identifier for the facility linked to the invoice.           |
    | Customer_ID  | Identifier for the customer record.  |
    | LDC_ID       | Internal system ID for the LDC.      |
    | Retail_billing_status_ID | Internal status code for billing workflow.       |
    | Format_name  | The invoice template used for generating the document.       |
    | Report_suffix| Additional suffix used for file naming or report tracking.   |
    | Budget billing setup ID  | Identifier linking the invoice to budget billing configuration.          |
    | Is_block_delete          | Indicates whether invoice deletion is restricted.|
    | Is_block_edit| Indicates whether invoice editing is restricted. |
    | Is_allow_send| Indicates whether the invoice is eligible to be sent to the customer.    |

    ![retail_invoice_approval](../../system_configuration/images/retail_invoice_approval_3.png)
 
2. The GL Preview shows the accounting entries associated with each invoice:
 
    | Field | Description  |
    | --------------------- | ---------------------------------------------------------------------------- |
    | Counterparty      | Entity linked to the GL transaction, usually the billed customer.|
    | Invoice Date      | Billing date used for financial period classification.           |
    | Invoice Due Date  | Date used for receivables aging calculations.        |
    | Counterparty Code | Accounting reference code for the counterparty.      |
    | Invoice Number    | Associates the GL entry with its corresponding invoice.          |
    | Delivery Month    | Represents the period during which gas or service was delivered. |
    | Transaction Type  | Indicates whether the GL entry represents a charge, credit, fee, or tax.     |
    | Line Description  | Narrative description used in accounting and audit reports.      |
    | Invoice Total     | Full amount represented by this invoice within the GL.           |
    | Debit | Debit amount posted to the GL account.   |
    | Credit| Credit amount posted to the GL account.  |
    | Account           | GL account where the transaction is recorded.        |
    | Customer_ID       | Accounting system identifier for the customer.       |
    | EU_ID | Identifies the end user tied to the transaction.     |
    | Tax Type ID       | Identifies the tax category applied to the transaction.          |
    | Item Type ID      | Defines the billing item or component type.          |
    | GL Acct ID        | Internal ID mapping to the accounting GL account.    |
    | State ID          | Numeric code representing the state jurisdiction.    |
    | State | Full state name tied to tax and regulatory reporting.|
    | JE_Imbalance      | Indicates whether the journal entry balances; non-zero values signal errors. |

    ![retail_invoice_approval](../../system_configuration/images/retail_invoice_approval_3.png)

---

### Step 8: Verify the configuration

1. Confirm that:
    - Invoices are generated successfully
    - No validation errors remain
    - Billing data aligns with expected results

2. Proceed to:
    - Review invoice items
    - Print or export invoices

---

## Key points

- Generates invoices from validated billing data.
- Supports flexible filtering and targeting.
- Includes validation to prevent errors.
- Handles both current and outstanding charges.
- Enables batch processing and tracking.

---
 
## Summary

The **Generate Invoice** process enables you to create accurate and compliant invoices within **nGenue**.

By configuring parameters, validating data, and reviewing outputs, you ensure reliable billing, improved efficiency, and seamless financial operations.

---
 