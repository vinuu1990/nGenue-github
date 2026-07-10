# Print invoice details report

The invoice details report provides a detailed view of invoice-level billing activity for a selected reporting period. This report helps billing, accounting, settlements, and customer service teams review itemized invoice components, validate applied rates, reconcile charges, and verify invoice accuracy against LDC data and contractual pricing terms.

The **Print Invoice Details** screen allows users to generate detailed invoice reports using configurable filters such as LDC, Pool, Tariff, Parent account, End User, Invoice Item Type, payment method, and delivery month. This report supports billing validation, financial reconciliation, audit preparation, and operational review workflows.

---

## Prerequisites

Before you print invoice details report, ensure that:

- You have permission to add or modify records in the **Print Invoice Details** report.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.
- Invoice, settlement, and billing records exist for the selected reporting period.
- LDC, Pool, Tariff, and End User configurations are available in the system.
- Invoice item types and payment methods are configured properly.

---

## Procedure to print invoice details report

### Step 1: Access the Print Invoice Details report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Invoice details* in the search bar.
4. Select `Print Invoice Details` from the results.

     ![print_invoice_details_1](./images/invoice_details_1.png)

5. The **Print Invoice Details** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |  
    |--------|-------------|
    | LDC  | Select the LDC to narrow the report to a specific utility.   |
    | Filter by Pool  | Choose a pool to display invoices associated with that pool only.   |
    | Filter by Tariff  | Select a tariff to limit results to invoices under that pricing structure.  |
    | Parent  | Filter invoices by parent account.   |
    | End Users (Active only)  |  Display invoices for active end users only.  |
    | Facilities (Active only)  | Show invoices related to active facilities only.   |
    |  <div style="vertical-align: top;">Filter by Invoice Item Type</div>  |  Select specific invoice item types to include in the report.<ol><li>**Current Delivery**: Displays current delivery charges for the billing period.</li><li>**Prepayment**: Applies customer prepayments to the invoice.</li><li>**Fixed Fee**: Adds fixed recurring service fees.</li><li>**PMA**: Calculates and displays Pipeline Management Agreement (PMA) charges.</li><li>**PMA-Est Price**: Applies estimated pricing for PMA calculations.</li><li>**Misc Daily Charge**: Includes additional daily operational charges.</li><li>**Prepaid Storage Credit**: Applies available storage credits.</li> <li>**Pool Based LDC Charges**: Calculates Local Distribution Company (LDC) charges based on pool allocations.</li> <li>**Rate Based LDC Charges**: Computes LDC charges using contract rates.</li> <li>**Manual Pipeline Charges**: Allows you to enter and adjust pipeline-related charges manually.</li> <li>**End User Trades**: Reflects trade transactions tied to end users.</li> <li>**Storage**: Displays storage service charges.</li> <li>**Misc Message**: Prints general invoice-level messages.</li> <li>**Misc Message-No Facility**: Prints messages not tied to a specific facility.</li> <li>**Miscellaneous LDC Charges**: Adds additional LDC-related charges.</li> <li>**Prior Period County Taxes**: Applies outstanding county taxes from previous periods.</li> <li>**Manual Correction**: Enables manual financial adjustments.</li> <li>**Prior Period StateTaxes**: Applies unpaid state taxes from prior billing cycles.</li> <li>**ST Tax**: Calculates current state tax.</li> <li>**CO Tax**: Calculates current county tax.</li> <li>**Local Tax**: Calculates applicable local tax.</li> <li>**School Fee**: Adds school-related regulatory fees.</li> <li>**ST Tax - Pass Through**: Passes state tax directly to the customer.</li> <li>**CO Tax - Pass Through**: Passes county tax directly to the customer.</li> <li>**Local Tax - Pass Through**: Passes local tax directly to the customer.</li> <li>**Other Tax - Pass Through**: Passes other applicable taxes through to the customer.</li> <li>**Tax Adjustment**: Adjusts calculated tax amounts as needed.</li> <li>**PMA - Pass Through**: Passes PMA-related charges to the customer.</li> <li>**Late Charges**: Applies late payment penalties.</li> <li>**Early Termination Fee**: Calculates contract termination penalties.</li><li>**Commodity Adjustment**: Adjusts commodity pricing differences.</li><li>**Pass Through - Non Tax**: Passes non-tax charges directly to the customer.</li></ol>
    | Invoices Dated Between |  Define a date range to display invoices issued within that period.  |
    | Invoice Due Dates Between |  Filter invoices based on their due date range.  |
    | Invoices Uploaded to LDC Between  |  View invoices uploaded to the LDC within the selected date range.  |
    | Invoices Attached to LDC Reads Between  | Display invoices linked to LDC meter reads within a specified timeframe.   |
    | Volumes Read During Calendar Month Between |  Filter invoices by meter read volumes recorded during a selected calendar month range.  |
    | Pay Method  |  Select the payment method to filter invoices accordingly. <ol><li>**Cash**: Select this option when the invoice payment is made in cash.</li> <li>**Wire Transfer**: Choose this for payments completed through a bank wire transfer.</li> <li>**Electronic Funds Transfer (EFT)**: Use this option when the payment is processed electronically between bank accounts.</li> <li>**Credit Card**: Select this when the invoice is paid using a credit card.</li> <li>**ACH**: Choose this option for payments processed through the Automated Clearing House network.</li></ol> |
    | Delivery Month   |   Choose a delivery month to display invoices for that billing cycle.  |    
    | Actual Meter Reads Only | Enable this option to include only invoices based on actual meter readings.   |
    | Show Extended LDC Upload Details   |  Enable this option to display additional LDC upload information in the report.  |

3. These filters help define the invoice records included in the report.

     ![print_invoice_details_2](./images/invoice_details_2.png)

---

### Step 3: Configure report detail options

1. In the **Report Options** section, configure the required report detail options.

2. Complete the required detail options available in the table below:

    | Field | Description |  
    |--------|-------------|
    | Show Pool and LDC Totals | Display summarized totals for each Pool and Local Distribution Company (LDC) in the report.   |
    | Show End User Totals | Include total amounts calculated for each End User. |
    | Show Facility Totals | Present aggregated totals for each Facility. |
    | Show Invoice Totals | Display overall totals for each Invoice. |
    | Show Billing Item Details | Print detailed line items for all billing components included in the invoice. |

    ![print_invoice_details_3](./images/invoice_details_3.png)

3. Additional detail options increase report granularity and may increase processing time.

---

### Step 4: Preview and print the report

1. Review the selected report filters and detail options.
2. Use the available report actions:

     * `Print` - Send the report directly to the configured printer.
     * `Print Preview` - Open the report in preview mode before printing.
     * `Print Setup` - Open printer configuration settings.

        ![print_invoice_details_4](./images/invoice_details_4.png)

3. Click `Print Setup` to configure printer settings if required.
4. Click `Print Preview` to review the report output.
5. Click `Print` to generate the invoice details report.

6. The invoice details report is generated successfully.


!!! note
    When `Print` or `Print Preview` is selected, the report opens in a new window for review and printing.

---

## Key points

* Invoice detail reports support billing validation and reconciliation workflows.
* Invoice item type filtering helps isolate specific billing components.
* Payment method filtering supports receivables and cash flow analysis.
* Delivery month and actual meter read filters help validate finalized billing activity.
* Additional detail options increase report granularity and processing time.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Invoice Details** screen enables users to generate detailed invoice-level billing reports within **nGenue**.

By reviewing invoice charges, rates, taxes, payment methods, and billing components, users can support billing validation, financial reconciliation, audit preparation, and customer support workflows.

---