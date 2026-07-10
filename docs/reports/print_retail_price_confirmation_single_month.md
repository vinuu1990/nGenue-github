# Print retail price confirmation report for a single month

The retail price confirmation report for a single month provides a detailed summary of retail pricing applied to end-user accounts for a selected month. This report helps billing, settlements, accounting, and customer service teams validate retail pricing, confirm contracted or index-based rates, and review pricing calculations before invoice generation.

The **Print Retail Price Confirmation (1 Month)** screen allows users to generate pricing confirmation reports using configurable filters such as LDC, rate, pool, end user status, pricing detail options, and delivery volume sources. The report includes confirmed monthly pricing, rate details, delivery volumes, pricing methods, and calculation breakdowns used during billing validation and operational review workflows.

This report is typically used before monthly invoicing cycles to validate pricing and confirm that all rates and calculations are accurate before billing execution.

---

## Prerequisites

Before you print retail price confirmation report for a single month, ensure that:

- You have permission to add or modify records in the **Print Retail Price Confirmation (1 Month)** report.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.
- [LDC](../ldcs/ldcs_configure.md), [Pool](../ldcs/pool_management/configure_pool_management.md), [Rate](../getting_started/end_users/add_price_agreement.md), and pricing configurations are finalized for the selected reporting period.
- Retail pricing agreements and delivery volume records exist for the selected month.
- Delivery volume calculation methods are configured properly.

---

## Procedure to print retail price confirmation report for a single month

### Step 1: Access the Print Retail Price Confirmation report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print retail price confirmation* in the search bar.
4. Select `Print Retail Price Confirmation (1 Month)` from the results.

     ![print_retail_price_confirmation_single_month_nav](../reports/images/retail_price_single.png)

5. The **Print Retail Price Confirmation (1 Month)** screen opens.

     ![print_retail_price_confirmation_single_month](../reports/images/retail_price_single_screen.png)

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required operational fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Delivery Month | Select the delivery month used to retrieve retail pricing records. |
    | Year | Select the reporting year associated with the selected delivery month. |
    | Select Single LDC | Select the Local Distribution Company used to filter customers and pricing records. |
    | Select a Single Rate | Select the rate schedule or tariff used to filter report records. |
    | Select a Single Pool | Select the gas pool used for pricing calculations in the generated report. |
    | End Users (Active Only) | Select this option to include only active end users for the selected reporting period. |
    | Show Price Calculation Details | Select this option to display detailed pricing calculation components in the report output. |
    | Include Letterhead Logo | Select this option to include the organization letterhead logo in the generated report. |
    | Print Distribution Reports Only | Select this option to generate only distribution-related price confirmation records. |
    | Send Report Directly to PDF | Select this option to generate the report directly in PDF format without previewing the report. |

3. Configure the required delivery volume source options available below:

    | Field | Description |
    |--------|-------------|
    | Original FOM Nomination | Select this option to use First-of-Month nominated quantities for delivery volume calculations. |
    | Actual Nomination | Select this option to use confirmed actual nomination volumes for pricing calculations. |
    | City Gate Delivery | Select this option to use city gate delivery quantities for settlement and cost validation. |
    | FOM Weighted Average | Select this option to calculate pricing using weighted average First-of-Month delivery volumes. |

4. These filters and delivery volume options determine the pricing records included in the report.

     ![print_retail_price_confirmation_single_month](../reports/images/retail_price_single_details.png)

---

### Step 3: Configure print and distribution settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |------|------------|-------------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the retail price confirmation report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../reports/images/mail_report.png) | Distribute this report to defined recipients via fax or email | Click the `Distribute this report to defined recipients via fax or email` icon to send the report to configured recipients. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure printing settings. |

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network settings.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview, distribute, and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed pricing details match the selected report criteria.
3. Click `Distribute this report to defined recipients via fax or email` to distribute the report to configured recipients.
4. Click `Print` to generate the retail price confirmation report.

5. The retail price confirmation report is generated successfully.

---

## Key points

* Retail price confirmation reports support pricing validation and billing review workflows.
* Delivery volume source selection affects pricing calculations and report output.
* Pricing detail options help validate rate calculations and pricing components.
* Distribution options support operational and customer communication workflows.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Retail Price Confirmation (1 Month)** screen enables users to generate detailed retail pricing confirmation reports within **nGenue**.

By reviewing pricing calculations, delivery volumes, rates, and operational filters, users can support billing validation, pricing verification, operational review, and customer communication workflows.

---