# Print sales taxes report

In natural gas operations, tracking and reporting sales taxes is essential for regulatory compliance, accurate invoicing, and financial reporting. Sales tax reporting helps ensure that tax amounts calculated on customer invoices align with jurisdictional rules and tax rates. Without clear tax visibility, organizations risk filing errors, audit exposure, incorrect remittances, or customer billing disputes.

The **Print Sales Taxes** screen provides a structured way to review sales tax amounts applied to invoices for a selected reporting period. Billing, tax, accounting, and compliance teams use this report to validate calculated taxes, reconcile invoice-level tax details, and support accurate tax filing workflows.

---

## Prerequisites

Before you print sales taxes report, ensure that:

- You have permission to add or modify records in the **Print Sales Taxes** screen.

---

## Procedure to print sales taxes report

### Step 1: Access the Print Sales Taxes screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Sales taxes* in the search bar.
4. Select `Print Sales Taxes` from the results.

     ![print_sales_taxes_1](./images/sales_taxes_1.png)

5. The **Print Sales Taxes** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required sales tax filters and reporting options.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Sales Tax Report Type | Select the report layout used to organize tax data. Available options include: <ol><li>**Vertical by State/County/City**: View tax details grouped vertically by state, county, and city.</li> <li>**Pivoted by Invoice with Tax Columns**: Display invoice-level data with taxes shown as separate columns. </li> <li>**Vertical by Jurisdiction Type**: Organize tax data vertically based on jurisdiction type.</li></ol> |
    | Tax Period | Select the reporting period used to retrieve invoice tax records. Available options include: <ol><li>**Delivery Month**: Filter transactions based on delivery month. </li> <li>**Invoice Date**: Filter transactions by invoice dates. </li> <li>**Invoice Print Date**; Filter transactions by the date the invoice was printed.</li></ol> |
    | Report for Taxing Jurisdiction Type | Select the jurisdiction grouping used to organize tax records. The system enables this field only when you select **Sales Tax Report Type** as **Vertical by Jurisdiction Type**, which then allows you to choose County or Local from the dropdown list. <ol><li> **County**: Generate the report grouped by county jurisdictions. </li> <li> **Local**: Generate the report grouped by local jurisdictions. </li> </ol> |
    | LDC | Select the Local Distribution Company used to retrieve jurisdiction-based tax records. |
    | State | Select the state used to filter state-level tax records. |
    | County | Select the county used to filter county-level tax records. |
    | City | Select the city used to filter city-level tax records. |
    | Summarize By Jurisdiction | Select the jurisdiction used to summarize tax records within the report. |
    | Filter by Tax Type(s) | Select one or more tax types used to narrow the report output. |

3. Review the selected jurisdictions and filters before generating the report.

     ![print_sales_taxes_2](./images/sales_taxes_2.png)

---

### Step 3: Preview and print the report

1. Review the selected filters and reporting options.
2. Use the available report actions:

     * `Print` - Send the report directly to the configured printer.
     * `Print Preview` - Open the report in preview mode before printing.
     * `Print Setup` - Open printer configuration settings.

          ![print_sales_taxes_3](./images/sales_taxes_3.png)

3. Confirm the report output before final distribution.

!!! note
    When `Print` or `Print Preview` is selected, the report opens in a new window for review before printing.

---

## Key points

* Tax period filters determine which invoice tax records are included in the report.
* Report layout options control how tax data is organized and displayed.
* Jurisdiction filters help narrow tax reporting to specific tax authorities.
* Tax type filters support focused tax validation and reconciliation workflows.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Sales Taxes** screen enables users to review and validate sales tax amounts applied to customer invoices within **nGenue**.

By organizing tax records by jurisdiction, invoice period, and tax type, users can support tax reconciliation, compliance validation, audit readiness, and accurate tax reporting workflows.

---