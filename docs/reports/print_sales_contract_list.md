# Print sales contract list report

The sales contract list report provides a consolidated view of sales contracts in the system, filtered by business, customer, contract, and date criteria. Sales, contract administration, and management teams use this report to review active and inactive contracts, monitor coverage, track expirations, and support audits or operational reviews.

The **Print Sales Contract List** screen helps users identify contracts by LDC, Pool, Rate/Rider, contract type, status, and assigned representatives. Teams use this report for contract lifecycle management, renewal planning, and validating contract data across customers and facilities.

---

## Prerequisites

Before you print sales contract list report, ensure that:

- You have permission to add or modify records in the **Print Sales Contract List** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.

---

## Procedure to print sales contract list report

### Step 1: Access the Print Sales Contract List report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print sales contract list* in the search bar.
4. Select `Print Sales Contract List` from the results.

     ![print_sales_contract_list_nav](../reports/images/sales_contract_list_nav.png)

5. The **Print Sales Contract List** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | LDC | Select the Local Distribution Company used to restrict the report to contracts associated with the selected utility. |
    | Pool | Select the pool used to limit the report to contracts priced or delivered under the selected pool. |
    | Rate/Rider | Select the rate schedule or rider used to include contracts assigned to the selected rate structure. |
    | Acct Group | Select the account group used to filter contracts associated with a specific customer group. |
    | Primary Rep | Select the primary sales representative used to filter contracts assigned to the selected representative. |
    | Customer Service Rep | Select the customer service representative used to filter supported contract records. |
    | Contract Types | Select the contract type used to filter contract records included in the report. |
    | Contract Status | Select the contract status used to display active, expired, pending, or terminated contracts. |
    | Date Filter | Select the date filter option used to retrieve contracts. Available options include: **All Dates**, **Contracts Covering Specific Date**, and **Contracts Expiring Between**. |
    | List Active End Users Only | Select this option to include contracts associated with active end users only. |
    | Exclude Auto Renewals | Select this option to exclude contracts configured for automatic renewal. |
    | Create tasks for expiring contracts | Select this option to automatically create follow-up tasks for contracts nearing expiration. |

3. These filters determine the contract records included in the report.

     ![print_sales_contract_list](../reports/images/sales_contract_list_options.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |------|------------|-------------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the sales contract list report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/show_pdf_header_icon.png) | Show Report in PDF Format | Click the `Show Report in PDF Format` icon to open the report in PDF format for viewing, saving, or sharing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure printing settings. |

     ![print_sales_contract_list](../reports/images/sales_contract_list_screen.png)

2. Click `PrinterSetup` to configure printer settings such as printer name, paper size, orientation, properties, and network options.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview, export, and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed contract records match the selected report criteria.
3. Click `Show Report in PDF Format` to open the report as a PDF document.
4. Click `Print` to generate the sales contract list report.

5. The sales contract list report is generated successfully.

---

## Key points

* Sales contract list reports support contract lifecycle and renewal management workflows.
* Contract status and date filters help identify active, pending, expired, and terminating contracts.
* Representative filters support sales and customer service reporting requirements.
* Auto-renewal exclusions help isolate manually managed contract records.
* PDF export supports report distribution and operational recordkeeping activities.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Sales Contract List** screen enables users to generate structured sales contract reports within **nGenue**.

By reviewing contract assignments, contract status, expiration criteria, and representative relationships, users can support operational review, contract validation, renewal planning, audit preparation, and reporting workflows.

---