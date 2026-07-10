# Print commissions report

The commissions report provides a detailed view of commission calculations associated with sales representatives, consultants, brokers, and agencies. This report helps accounting, settlements, management, and operations teams review calculated commission amounts, validate earnings, reconcile payment activity, and generate commission-ready documentation.

The **Print Commissions** screen allows users to generate commission reports using configurable filters such as commission month, calculation date, sales representative, LDC, consultant, and end user status. The report includes commission calculation details, historical holds, tier summaries, and facility-level information used during commission validation, payment processing, dispute resolution, and audit workflows.

---

## Prerequisites

Before you print commissions report, ensure that:

- You have permission to add or modify records in the **Print Commissions** report.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.
- Commission calculations are completed for the selected reporting period.
- Contract, pricing, and usage data are finalized before generating the report.
- Sales representative, consultant, and end user records are configured properly.

---

## Procedure to print commissions report

### Step 1: Access the Print Commissions report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print commissions* in the search bar.
4. Select `Print Commissions` from the results.

     ![print_commissions_nav](../reports/images/commissions_nav.png)

5. The **Print Commissions** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Report Version | Select the commission calculation version used to print or compare recalculated and adjusted commission runs. |
    | Description | Enter the description used as a label for the commission run and audit tracking. |
    | Filter by Commission Month | Select the commission period used to filter commissions generated during the selected month. |
    | Filter by Calculation Date | Select the calculation date range used to filter commission results. |
    | Filter by Sales Rep | Select the sales representative used to filter commissions earned by a specific sales representative. |
    | LDC | Select the Local Distribution Company used to restrict commission results to contracts associated with the selected LDC. |
    | Parent Consultant | Select the parent consultant used to filter commissions associated with the selected consultant hierarchy. |
    | End Users (Active Only) | Select the active end users used to filter commission records for the reporting period. |
    | Retail Consultant | Select the retail consultant used to filter commission records assigned to a specific consultant. |
    | Page Break Between Payee | Select this option to insert a page break between each commission payee in the generated report. |
    | Print Calculation Notes | Select this option to include detailed commission calculation notes in the report. |
    | List Commissions On Hold for Prior Months | Select this option to display commissions placed on hold for earlier reporting periods. |
    | Hide Individual Item Detail Row | Select this option to suppress line-level transaction details and display summarized commission totals only. |
    | Hide Tier Level Summary | Select this option to exclude tier-level commission summaries from the report output. |
    | Hide Facility Details | Select this option to remove facility-level details from the report output. |

     ![print_commissions](../reports/images/commissions_screen.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |------|------------|-------------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the commissions report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/show_pdf_header_icon.png) | Show Report in PDF Format | Click the `Show Report in PDF Format` icon to open the report in PDF format. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure printing settings. |

     ![print_commissions](../reports/images/commissions_options.png)

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network settings.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview, export, and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed commission records match the selected report criteria.
3. Click `Show Report in PDF Format` to open the report as a PDF document.
4. Click `Print` to generate the commissions report.

5. The commissions report is generated successfully.

---

## Key points

* Commission reports support payment validation and commission settlement workflows.
* Commission filters help isolate records by sales representative, consultant, or reporting period.
* Tier summaries and calculation notes support commission audit and dispute resolution workflows.
* PDF export supports report distribution and recordkeeping activities.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Commissions** screen enables users to generate detailed commission reports within **nGenue**.

By reviewing commission calculations, consultant activity, reporting filters, and payment-related details, users can support commission validation, payment processing, reconciliation, audit review, and operational reporting workflows.

---