# Generate an invoice

A parameter-driven billing process that creates customer-ready invoices based on validated billing items, pricing rules, and tax configurations. This functionality enables users to generate, validate, and manage invoices efficiently within **nGenue**.

**Invoice Generation** defines how invoices are filtered, validated, and produced for customers. Proper configuration ensures billing accuracy, compliance, and seamless communication between billing, finance, and customer service teams.

The **Generate Invoices** screen lets billing analysts generate invoices using configurable parameters such as **LDC**, **pool**, **rate**, **marketer**, **end user**, or **parent customer**.

---

## Prerequisites

Before you generate an invoice, ensure that:

- You have permission to add or modify records in the **Generate Invoice** screen.
- The [**LDC setup**](../../ldcs/ldcs_configure.md) is complete with rate structures and charge definitions.
- The billing cycle for the selected delivery month is processed.
- [Facilities](../../facility_management/add_facility.md), [end users](../../getting_started/end_users/create_end_user.md), and [parent customers](../../getting_started/end_users/add_parent_customer.md) are active and properly mapped.
- [Tax Rules](../../ldcs/ldc_sales_tax_definition.md) are configured for accurate invoice calculations.

---

## Procedure to generate an invoice

### Step 1: Access the Generate invoice screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Generate Invoice_ in the search bar.
4. Select `Generate Invoice` from the results.

     ![generate_invoice_1](../images/generate_invoice_1.png)

5. The **Generate Invoice** screen opens.

     ![generate_invoice_2](../images/generate_invoice_2.png)


### Step 2: Configure invoice parameters

Use the **Generate Invoices** screen to create invoices for end users after validating billing items successfully. This screen provides filters and options that control how the system generates invoices, which customers receive them, and which details they include.

Define the scope of invoice generation:

| Field | Description |
|-------|-------------|
| Select Single LDC | Choose the local distribution company (LDC) for which invoices should be generated. This is a primary filter. If left blank, invoices will be generated for all available LDCs. |
| Select a Single Pool | Filters invoices for customers associated with a specific pool within the selected LDC. Useful for targeted invoice generation. |
| Select a Single Rate | Restricts invoice generation to customers under a specific rate or tariff class. Helpful when invoices need to be prepared based on regulatory rates. |
| Legal Entity | Option to filter invoice generation based on a legal entity within the organization. |
| Select a Single End User | Generates invoices for only one specific end user. Typically used for testing, spot-checking, or resolving invoice errors. |
| Select a Single Parent | Restricts invoice generation to a parent customer account and its associated child accounts. |
| Select a Single Marketer | Filters invoice generation for a specific marketer (useful when multiple marketers are associated with the same LDC). |
| Meter Reads Between | Allows users to define a start and end date range for meter reads to be considered during invoice generation. This ensures that invoices reflect only usage within the selected date range. |

![generate_invoice_3](../images/generate_invoice_3.png)

### Step 3: Configure invoice settings

These options define the invoice date, billing period, and rules for including charges in invoices.

| Field | Description |
|-------|-------------|
| Invoice Date | The date that will appear on the generated invoice. Typically represents the invoice issue date. |
| Delivery Month – Year | Defines the billing period (month and year) for which invoices are being generated. |
| Invoice This Month’s Items Only | Restricts invoice content to billing items created for the current delivery month only. |
| Invoice This and All Previous Month’s Unbilled | Includes both the current month’s billing items and any previous unbilled charges, ensuring customers are not missing older charges. |
| Apply to Batch | Assigns invoice generation to a specific batch. If unchecked, the system automatically generates a new batch. |
| Use 1-Click for Single End User Preview | Enables quick preview for one end user’s invoice before running full invoice generation. Helpful for testing and validation. |

![generate_invoice_4](../images/generate_invoice_4.png)

### Step 4: Select customer type

These radio button options determine which customer group invoices are generated for.

| Option | Description |
|--------|-------------|
| Generate Non-Budget Bill Customers | Generates invoices only for customers who are not enrolled in budget billing plans (i.e., customers billed on actual usage). |
| Generate Budget Bill Customers | Generates invoices for customers enrolled in budget billing plans (i.e., customers billed based on average or pre-determined amounts). |

![generate_invoice_5](../images/generate_invoice_5.png)

### Step 5: Apply invoice filtering rules

Use **Limit Invoices to Minimum Requirements** to control invoice generation:

- Ensures invoices are created only when selected charge types exist.
- Prevents empty or unnecessary invoices.

Select this `checkbox` to restrict invoice generation to customers who meet specific charge criteria. When selected, the system generates an invoice only if at least one of the selected item types exists in the customer’s billing data.

Available charge categories include current delivery, prepayment, fixed fee, PMA, miscellaneous daily charge, prepaid storage credit, and pool-based LDC charges. At least one selected charge category must exist for the system to generate the invoice.

![generate_invoice_6](../images/generate_invoice_6.png)

### Step 6: Validate invoice data

This section manages validation, invoice generation, and progress tracking.

| Field | Description |
|-------|-------------|
| Validation | Runs a pre-check to confirm billing items are complete and valid before invoice generation. Displays results in the estimated invoice generation results panel. |
| Validate and Preview | Runs validation and immediately displays a preview of the invoices that would be generated. |
| Generate Invoices | Starts the invoice generation process for the selected parameters. A background process runs, and the user can continue working while it completes. |
| View Progress | Displays real-time progress of the invoice generation job. |

![generate_invoice_7](../images/generate_invoice_7.png)

### Step 7: Estimated invoice generation results

This panel provides an overview of the expected results after validation.

| Field | Description |
|-------|-------------|
| Number of New Invoices | Displays how many new invoices will be generated. |
| Item Details to Bill | Shows the total number of billing items that will be included in the invoices. |
| Total to be Invoiced | Displays the total dollar amount of all invoices to be generated. |
| Sales Taxes | Indicates whether sales tax calculations have been applied. Displays “Not yet generated” until the process is complete. |
| Invoice Errors | Shows the number of errors detected during validation or generation. If greater than zero, the process must be reviewed before final invoice creation. |

![generate_invoice_8](../images/generate_invoice_8.png)

### Step 8: Validate and generate invoice

1. Enter the required fields, such as **Delivery month**, **LDC** and any optional fields, such as **Pool** or **Marketer**. 
2. Click `Validate`. The system runs a pre-validation check and displays the following confirmation message:

    > *“Statistics successfully completed”*  

3. Click `Generate Invoices` to start the invoice generation process. The system displays the following message:
     
    > *“This process is running in a separate thread. You may continue other work while it completes.”*  

4. After the process completes, the system displays a confirmation message:
    
    > *“Invoice generation process completed at [timestamp]”*  

5. The system redirects you to the [**Review invoice item batch**](../invoice_generation/review_invoice_batch.md) screen, where you can review, print, or export the generated invoices.

This step completes the billing cycle and helps ensure consistent customer communication and accounting processes.

---

### Step 9: Verify the configuration

1. Confirm that:

    - Invoices are generated successfully.
    - No validation errors remain.
    - Billing data aligns with expected results.

2. Proceed to:

    - Review invoice items.
    - Print or export invoices.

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