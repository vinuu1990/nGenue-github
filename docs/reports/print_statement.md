# Print statement report

A statement is a formal report summarizing customer billing activity for a selected period. The statement report allows operations, billing, and finance teams to review charges, payments, balances, and transactions for customers and facilities.

The **Print Statement** screen allows users to generate statement reports after finalizing pricing, pools, and rate schedules for the billing period. Teams use this report to support invoicing, internal reconciliation, agency reporting, and audit workflows. Filters in the **Report Options** section control which customers, facilities, and transactions appear in the report output.

---

## Prerequisites

Before you print statement report, ensure that:

- You have permission to add or modify records in the **Print Statement** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.

---

## Procedure to print statement report

### Step 1: Access the Print Statement report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print statement* in the search bar.
4. Select `Print Statement` from the results.

     ![print_statement_nav](../reports/images/statement_nav.png)

5. The **Print Statement** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

     | Field | Description |
     |--------|-------------|
     | Date Range | Select the billing period used to retrieve applicable charges, payments, and balances within the selected range. |
     | Restrict to Single Parent Customer | Select the parent customer used to limit the report to associated accounts and facilities. |
     | End Users (Active Only) | Select this option to include only active end users during the selected reporting period. |
     | Facility (Active Only) | Select this option to include only active facilities during the selected reporting period. |
     | Restrict by Agency Requirement | Select the agency requirement used to filter contracts, data, or records that meet specific organizational or external agency criteria. |

3. Available agency requirement options include:

     - **Authorized Agent**
     - **Receive LDC Bills only**
     - **Pay LDC Bills; Add to Invoice**
     - **Billed by LDC; Marketer Generates**
     - **Consolidated G&E Bill**
     - **Billed by LDC; LDC Generates**

4. These filters determine the statement records included in the report.

     ![print_statement](../reports/images/statement_screen.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |------|------------|-------------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the statement report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the statement report before printing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `PrinterSetup` icon to configure printing settings. |

     ![print_statement](../reports/images/print_statement_report.png)

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network options.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed statement records match the selected report criteria.
3. Click `Print` to generate the statement report.
4. The statement report is generated successfully.

---

## Key points

* Statement reports provide a consolidated view of customer billing activity.
* Date range and customer filters help isolate billing records for the selected reporting period.
* Agency requirement filters support operational and regulatory reporting workflows.
* Facility and end user filters help validate customer and billing assignments.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Statement** screen enables users to generate customer billing statement reports within **nGenue**.

By reviewing billing activity, balances, customer filters, and agency requirements, users can support invoicing, reconciliation, operational reporting, audit preparation, and customer communication workflows.

---