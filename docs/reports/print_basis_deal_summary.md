# Print basis deal summary report

The **Print Basis Deal Summary** report provides a structured view of basis-related deals within a selected date range. Use this report to review fixed-volume and fixed-price deals that include a non-zero markup and qualify as basis transactions.

The **Print Basis Deal Summary** screen allows users to review and analyze deal activity by month, region, end user, and individual deal based on the selected detail level. Operations, settlements, and risk management teams use this report to validate basis deal structures, monitor financial exposure, and review qualifying basis transactions.

---

## Prerequisites

Before you print basis deal summary report, ensure that:

- You have permission to add or modify records in the **Print Basis Deal Summary** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.

---

## Procedure to print basis deal summary report

### Step 1: Access the Print Basis Deal Summary report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print basis deal summary* in the search bar.
4. Select `Print Basis Deal Summary` from the results.

     ![print_basis_deal_summary_nav](../reports/images/print_basis_deal_summary_nav.png)

5. The **Print Basis Deal Summary** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description | Additional Information |
    |--------|-------------| --- |
    | Date Range | Select the start and end dates used to retrieve qualifying basis deals with activity. | 
    | Report Detail Level | <ol><li>**Month/Year Summary**: Select the start and end dates to analyze basis deals by month and year.</li><li>**Show Regional Details**: Choose this option to evaluate regional performance, such as deals by market or geographic region.</li><li>**End User and Deal Details**: Displays detailed information by end user and individual deal.</li></ol> |
    | A Market or Supply Tier will be included as basis when: | <ol><li>The fixed Volume does NOT equal zero AND</li><li> The fixed Price does NOT equal zero AND</li><li> The Markup does NOT equal zero </li></ol> | If any of these values equals zero, the system excludes the deal from the **Basis Deal Summary** report. This validation ensures the report includes only valid basis transactions with a defined structure and financial impact. |

     ![print_basis_deal_summary_screen](../reports/images/print_basis_deal_summary_screen.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |---------|---------|----------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the basis deal summary report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure print settings. |

     ![print_basis_deal_summary_options](../reports/images/print_basis_deal_summary_options.png)

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network options.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed basis deal records match the selected report criteria.
3. Click `Print` to generate the basis deal summary report.

4. The basis deal summary report is generated successfully.

---

## Key points

* Basis deal summary reports help review qualifying basis transactions within a selected reporting period.
* Report detail levels support summary, regional, and deal-level analysis workflows.
* Basis transactions require non-zero fixed volume, fixed price, and markup values.
* Regional and end user detail views support operational and financial analysis activities.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Basis Deal Summary** screen enables users to generate basis transaction summary reports within **nGenue**.

By reviewing qualifying basis deals, regional activity, and deal-level details, users can support financial analysis, operational review, settlement validation, and risk management workflows.

---
