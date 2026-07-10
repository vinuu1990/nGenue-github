# Print nomination details report

The nomination details report provides a consolidated and printable view of nomination activity for a selected reporting period. Supply management, gas scheduling, and operations teams use this report to verify nominations, confirm scheduled locations, and maintain operational records.

The **Print Nomination Details** screen allows users to generate nomination detail reports using delivery period, pipeline, and receipt point filters. The report supports operational validation, balancing activities, settlement review, audit preparation, and downstream gas scheduling workflows.

---

## Prerequisites

Before you print nomination details report, ensure that:

- You have permission to add or modify records in the **Print Nomination Details** report.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including [User Type](../system_configuration/security_group/user_types.md), [Security User](../system_configuration/security_group/security_user_configuration.md), [Security Group](../system_configuration/security_group/security_group_configuration.md), [Security Assign User](../system_configuration/security_group/security_group_assign_users.md), and [Security Assign Permissions](../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- Nomination and scheduling records exist for the selected reporting period.
- Pipeline and receipt point configurations are available in the system.

---

## Procedure to print nomination details report

### Step 1: Access the Print Nomination Details report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print nomination details* in the search bar.
4. Select `Print Nomination Details` from the results.

     ![print_nomination_details_nav](../reports/images/nomination_details_nav.png)

5. The **Print Nomination Details** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Transactions Dated Between | Select the delivery period start and end dates used to retrieve nomination records for the report. |
    | Pipeline | Select the pipeline used to include nominations scheduled on the selected pipeline only. |
    | Receipt Point | Select the receipt point used to filter nominations by the selected location. |

3. These filters determine the nomination records included in the report.

     ![print_nomination_details](../reports/images/nomination_details_screen.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |------|------------|-------------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the nomination details report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure printing settings. |

     ![print_nomination_details](../reports/images/nomination_details_opt.png)

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network settings.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed nomination records match the selected report criteria.
3. Click `Print` to generate the nomination details report.

4. The nomination details report is generated successfully.

---

## Key points

* Nomination detail reports support operational validation and scheduling workflows.
* Pipeline and receipt point filters help isolate nomination activity by location.
* Delivery period filters help validate scheduled nomination records.
* Print preview should be reviewed before distributing finalized reports.
* Generated reports support balancing, settlement review, and audit preparation activities.

---

## Summary

The **Print Nomination Details** screen enables users to generate detailed nomination activity reports within **nGenue**.

By reviewing scheduled volumes, pipelines, receipt points, and delivery periods, users can support operational validation, balancing activities, settlement review, and gas scheduling workflows.

---