# Print supply invoices report

The supply invoices report generates and displays supplier invoices for the supply portion of billing. It compiles finalized supply charges, volumes, and settlement details for a selected production period into a clear, structured format.

The **Print Supply Invoices** screen allows users to review, export, and distribute supplier invoice documents to support accurate period-based billing, counterparty settlement, and operational recordkeeping. Billing, accounting, and settlements teams use this report to validate supply-related invoice activity and maintain consistent supplier documentation.

---

## Prerequisites

Before you print supply invoices report, ensure that:

- You have permission to add or modify records in the **Print Supply Invoices** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.

---

## Procedure to print supply invoices report

### Step 1: Access the Print Supply Invoices report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print Supply Invoices* in the search bar.
4. Select `Print Supply Invoices` from the results.

     ![print_supply_invoices_nav](../reports/images/print_supply_invoices_nav.png)

5. The **Print Supply Invoices** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    - **Production Month and Year**: Select the defined production period to ensure the report reflects the correct gas volumes, pricing, and settlement activity.

    - **Supplier/Counterparty**: Select the supplier entity associated with the supply contract to generate invoices specific to that counterparty.

          ![print_supply_invoices_screen](../reports/images/print_supply_invoices_screen.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |---------|---------|----------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the supply invoices report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure printing settings. |

     ![print_supply_invoices_options](../reports/images/print_supply_invoices_option.png)

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network options.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed supplier invoice records match the selected report criteria.
3. Click `Print` to generate the supply invoices report.
4. The supply invoices report is generated successfully.

---

## Key points

* Supply invoices reports help generate supplier-specific billing and settlement documents.
* Production month and year filters help isolate invoice activity for a selected reporting period.
* Supplier and counterparty filters help organize invoices by contractual relationships.
* Structured invoice output supports reconciliation and financial review workflows.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Supply Invoices** screen enables users to generate supplier invoice reports within **nGenue**.

By reviewing production periods, supplier details, pricing activity, and settlement information, users can support billing validation, supplier settlement, financial reconciliation, and operational recordkeeping workflows.

---