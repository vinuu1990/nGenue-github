# Print retail price confirmation report for multiple months

The retail price confirmation report for multiple months provides a consolidated view of retail pricing across multiple months for selected Local Distribution Companies (LDCs), rates, pools, and end users. This report helps billing, settlements, accounting, and management teams validate pricing structures, confirm approved rate schedules, and review pricing consistency across extended reporting periods.

The **Print Retail Price Confirmation - Multi-month** screen allows users to generate multi-period retail pricing reports using configurable filters such as LDC, Rate/Rider, Pool, pricing tiers, date filters, and delivery points. The report includes fixed and index-based pricing tiers, effective date ranges, volume information, and pricing summaries used during billing validation, reconciliation, regulatory review, and customer communication workflows.

The report can be printed or exported in **nGenue** or **GISB** format for internal validation, compliance reporting, or customer communication.

---

## Prerequisites

Before you print retail price confirmation report for multiple months, ensure that:

- You have permission to add or modify records in the **Print Retail Price Confirmation - Multi-month** report.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.
- Price agreements, [LDC](../ldcs/ldcs_configure.md), [Pool](../ldcs/pool_management/configure_pool_management.md), and [End Users](../getting_started/end_users/create_end_user.md) are configured in the system.
- Retail pricing records and rate schedules exist for the selected reporting period.
- Fixed and index pricing tiers are configured properly.

---

## Procedure to print retail price confirmation report for multiple months

### Step 1: Access the Print Retail Price Confirmation - Multi-month report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print retail price confirmation - Multi-month* in the search bar.
4. Select `Print Retail Price Confirmation - Multi-month` from the results.

     ![print_retail_price_confirmation_multi_month_nav](../reports/images/retail_price_multi.png)

5. The **Print Retail Price Confirmation - Multi-month** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, select the required report format:

    - `nGenue`
    - `GISB`

2. Complete the required report fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | LDC | Select the Local Distribution Company used to retrieve pricing records for the report. |
    | Rate/Rider | Select the applicable rate or rider used to determine pricing tiers and charges included in the report. |
    | Pool | Select the pool used to filter related volumes and pricing tiers. |
    | End Users (Active Only) | Select this option to include only active end users for the reporting period. |
    | Date Range Filter | Select the date filter used to define the reporting scope. Available options include: <br> a. **No Date Filter**, <br> b. **Price Agreement**, and <br> c. **Date of Price Lock-In**. |
    | Print Letterhead Logo | Select this option to include the organization letterhead logo in the report output. |
    | List Fixed Tiers | Select this option to display fixed-rate pricing tiers in the report. |
    | List Index Tiers | Select this option to display index-based pricing tiers in the report. |
    | Who Is the Signor on the Contract | Enter the authorized signatory name displayed in the contract section. |
    | Signature Date | Enter the signature date displayed with the contract signatory details. |
    | Additional Delivery Points (Other Than LDC) | Select additional delivery points included in the report. |
    | Optional Footer Message | Enter a custom footer message displayed in the printed report or PDF output. |

3. These filters determine the pricing records and reporting scope included in the report.

     ![print_retail_price_confirmation_multi_month](../reports/images/retail_price_multi_rep.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |------|------------|-------------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the retail price confirmation report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure printing settings. |

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network settings.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed pricing details match the selected report criteria.
3. Click `Print` to generate the retail price confirmation report.

4. The retail price confirmation report is generated successfully.

---

## Key points

* Multi-month retail price confirmation reports support pricing validation across extended reporting periods.
* Fixed and index pricing tiers help validate pricing structures and billing calculations.
* Date range filtering supports contract review and pricing reconciliation workflows.
* `GISB` and `nGenue` formats support operational and regulatory reporting requirements.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Retail Price Confirmation - Multi-month** screen enables users to generate consolidated multi-period retail pricing reports within **nGenue**.

By reviewing pricing tiers, effective dates, delivery points, and pricing summaries, users can support billing validation, reconciliation, regulatory reporting, and customer communication workflows.

---