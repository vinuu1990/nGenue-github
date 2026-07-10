# Print an invoice

A parameter-driven output process that enables users to filter, preview, and print invoices generated during the billing cycle. This functionality ensures that invoices are correctly formatted, validated, and delivered to end users in **nGenue**.

**Invoice Printing** defines how invoices are selected, formatted, and distributed. Proper configuration ensures accurate communication of billing data, prevents duplicate printing, and supports operational efficiency.

---

## Prerequisites

Before you print an invoice, ensure that:

- Invoice items are generated and finalized in the system.
- The correct invoice number is identified using the **Review Invoice Item Batch Details** screen.
- You have permission to access the **Print Invoice** screen.
- Relevant billing data (delivery month, end user, LDC) is available.
- Invoices generated during billing are selected accurately.


<!-- 1. Navigate to the **Review invoice item batch details** screen.  
2. Select the **end user**, **delivery month**, and any other applicable filters.  
3. The system will display the **invoice number** associated with the chosen criteria.
    ![print_invoice_3](../images/print_invoice_3.png)

This ensures that invoices generated during billing are accurately selected for printing. -->

---

## Procedure to print an invoice

### Step 1: Review invoice batch details

1. Open the `Review Invoice Item Batch Details` screen.
2. Select the **End User**, **Delivery Month**, and any other required filters.
3. Verify that the system displays the correct **Invoice Number** for the selected criteria.

     ![print_invoice_3](../images/print_invoice_3.png)

    This ensures that the system selects invoices generated during billing accurately for printing.

---

### Step 2: Access the Print invoice screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Print invoice_ in the search bar.
4. Select `Print Invoice` from the results.

     ![print_invoice_1](../images/print_invoice_1.png)

5. The **Print Invoice** screen opens.

     ![print_invoice_2](../images/print_invoice_2.png)

---

### Step 3: Configure search criteria filters

These fields help narrow down the invoices to be printed or previewed.

| Field | Description |
|-------|-------------|
| Only Print New and Unprinted Invoices | Ensures that only invoices that have not been previously printed are included in the print job. Prevents duplicate printing. |
| Set Invoice Print Date After Completion | Updates the invoice record with a “print date” once the printing process is completed, allowing tracking of when invoices were actually printed. |
| Filter by Date | Enables filtering of invoices by a specified invoice date range. |
| Invoice Date (From-To) | Defines the exact date range for invoice selection. Only invoices generated within the given range will be displayed or printed. |
| Delivery Month | Filters invoices by the delivery month and year for which the billing was generated. Useful for selecting invoices belonging to a particular billing cycle. |
| Invoice Number Range | Allows you to print invoices within a specific invoice number range. Useful for reprinting or reviewing a subset of invoices in numerical sequence. |

![print_invoice_4](../images/print_invoice_4.png)

---

### Step 4: Configure customer and organizational filters

These fields allow users to filter invoices by customer type, utility, consultant, or legal entity.

| Field | Description |
|-------|-------------|
| Select Single LDC | Filters invoices belonging to a single Local Distribution Company (LDC). Helps when invoices are associated with multiple LDCs but you want only one. |
| Select a Single Pool | Filters invoices for a specific pool of customers/contracts. A pool groups end users under a marketer or contract. |
| Select a Single Rate | Filters invoices by rate class. Useful for printing invoices that fall under a specific pricing or tariff category (e.g., industrial, commercial, residential). |
| Select a Single End User | Filters invoices for one specific end user. Allows you to preview or print invoices for a single customer instead of an entire batch. |
| Select a Single Parent | Filters invoices linked to a parent account. Useful for consolidated billing scenarios where multiple child accounts roll up to a parent. |
| Include All Related Price Master Member | Ensures invoices include all accounts tied to a specific price master member, even if not explicitly selected. |
| Parent Consultant | Filters invoices associated with a parent consultant who manages customer accounts under a hierarchy. |
| Retail Consultant | Filters invoices linked to a specific retail consultant responsible for managing customer relationships. |
| Retail Billing Method | Filters invoices by billing method (e.g., budget billing, standard billing). Helps segment invoice generation based on billing approach. |
| Legal Entity | Filters invoices tied to a specific legal entity within the organization. Useful when multiple entities operate under the same platform. |

![print_invoice_5](../images/print_invoice_5.png)

---

### Step 5: Configure print and formatting options

These fields control how invoices will appear when printed.

| Field | Description |
|-------|-------------|
| Optional Remittance Account ID | Dropdown to select an alternative remittance account ID that should appear on invoices for payment purposes. |
| Include Letterhead Logo | When checked, the invoice is printed with the company’s letterhead/logo. Unchecking may be useful for draft or internal copies. |
| Suppress all Multi-Facility Sum Pages | Suppresses the summary page that lists totals across multiple facilities. This is helpful when detailed invoices per facility are sufficient. |
| Suppress Duplicate Label on reprints | Removes the “Duplicate” watermark/label when reprinting invoices. Ensures reprints look identical to originals if required for official use. |
| Standard Customers / Budget Bill only | Radio button that lets you choose whether to print invoices for standard customers (regular billing) or only budget bill customers (equalized monthly billing). |
| Delivery Method | Allows filtering invoices by delivery method (e.g., email, print, electronic file). Determines how the invoice is distributed to the end user. |

![print_invoice_6](../images/print_invoice_6.png)

---

### Step 6: Preview invoice list

This section displays a list of invoices that match the selected filters and allows users to review details before printing.

| Field | Description |
|-------|-------------|
| Display invoice list that will print | Button that generates and displays the list of invoices matching the selected filters. |
| # Invoices to Print | Shows the total number of invoices that will be printed based on the selected filters. |
| Total to be Printed | Displays the combined invoice amount of all invoices selected for printing. |
| Sales Taxes | Displays the total sales tax amount across all invoices to be printed. |

![print_invoice_7](../images/print_invoice_7.png)

---

### Step 7: Review invoice details

When invoices are displayed, the following fields appear in the preview grid:

| Field | Description |
|-------|-------------|
| Invoice Format | Defines the template or layout used to generate the invoice (RDL format). Different formats may group or display charges differently. |
| LDC | The Local Distribution Company associated with the invoice. |
| Invoice # | Unique number assigned to each invoice for tracking and reference. |
| Invoice Date | The official date on which the invoice was generated. |
| Generation Date | The system date on which the invoice was created. May differ from the invoice date. |
| Invoice Total | The total amount due on the invoice, including charges and taxes. |
| Due Date | The payment due date specified on the invoice. |
| End User | The customer or account name associated with the invoice. |
| Facility | The facility or service location tied to the invoice. |
| City & State | The geographical details (city and state) of the end user facility receiving the invoice. |

---

### Step 8: Print or preview invoices

In the **Print invoice (billing)** screen, follow these steps:  

1. Select the `Delivery Month`, `LDC` and any additional filters if required.  
2. Click `Display invoice list that will print`. 
3. The system populates the lower section of the screen with matching invoices and displays key details such as invoice format, LDC, invoice number, invoice date, total amount due, end user, facility, city, and state.
4. Click the `Print Preview` icon in the top toolbar.

    - The system displays the invoice in PDF format, which you can download if needed.
    - The invoice opens in a browser window for review.

         ![print_invoice_8](../images/print_invoice_8.png)

5. After reviewing the preview, users can print invoices individually or in batches.

    - This step completes the invoice lifecycle and ensures that billing information is formally delivered to end users.

---

### Step 9: Verify the configuration

1. Confirm that:
    - Correct invoices are selected.
    - Formatting and layout are accurate.
    - No duplicate or missing invoices exist.

2. Invoice printing is complete and ready for distribution.

---

## Key points

- Ensures accurate invoice selection and printing.
- Prevents duplicate invoice generation.
- Supports flexible filtering and formatting.
- Enables preview before final printing.
- Improves billing communication and efficiency.

---

## Summary

The **Print Invoice** process enables you to generate and distribute invoices efficiently within **nGenue**.

By configuring filters, previewing results, and validating output, you ensure accurate invoice delivery, maintain consistency, and enhance operational efficiency.
