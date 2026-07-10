# Print end user list report

The end user list report provides a structured view of end users and their associated facilities based on operational, contractual, and organizational criteria. This report helps operations, sales, customer service, and management teams review active and inactive end users, validate customer assignments to LDCs and pools, and verify contract and facility status across the system.

The **Print End User List** screen allows users to generate end user reports using configurable filters such as LDC, Pool, Rate/Rider, customer hierarchy, representatives, facility status, and contract status. The report supports high-level customer summaries as well as detailed facility and contractual reporting used during operational review, audit preparation, customer management, and reporting workflows.

---

## Prerequisites

Before you print end user list report, ensure that:

- You have permission to add or modify records in the **Print End User List** report.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.
- Price agreements, [LDC](../ldcs/ldcs_configure.md), [Pool](../ldcs/pool_management/configure_pool_management.md), [End Users](../getting_started/end_users/create_end_user.md), and [Facility](../facility_management/add_facility.md) records are configured in the system.
- Contract and facility status records exist for the selected reporting criteria.
- Representative and legal entity records are configured properly.

---

## Procedure to print end user list report

### Step 1: Access the Print End User List report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print End User List* in the search bar.
4. Select `Print End User List` from the results.

     ![print_end_user_list_nav](../reports/images/end_user_list_nav.png)

5. The **Print End User List** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required facility reporting fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | LDC | Select the Local Distribution Company used to limit the report to end users and facilities associated with the selected utility. |
    | Pool | Select the pool used to include end users assigned to the selected gas pool within the selected LDC. |
    | Rate/Rider | Select the rate schedule or rider used to filter end users billed under the selected pricing structure. |
    | Parent Customer | Select the parent customer used to list end users associated with the selected parent customer. |
    | End Users (Active Only) | Select the active end users used for the selected reporting criteria. |
    | Primary Rep | Select the primary sales representative used to filter end users assigned to the selected representative. |
    | Customer Service Rep | Select the customer service representative used to filter end users assigned to the selected representative. |
    | Legal Entity | Select the legal entity used to filter end users contracted under the selected organization. |
    | Facility Status to Include | Select the facility status used to determine which facilities appear in the report. Available options include: <ol><li>**Active Only**</li><li>**Active or Setup Pending**</li><li>**Terminated Only**</li></ol> |
    | Contract Status | Select the contract status used to include end users with matching contract states. Available options include: <ol><li>**Awaiting LDC Confirmation**</li><li>**Awaiting Credit Approval**</li><li>**Awaiting Enrollment Complete**</li><li>**Enrollment Complete**</li></ol> |

3. Configure the required detail print options available below:

    - Select `Extended end user details` to include additional customer-level information such as contact details and contract references.
    - Select `List individual facilities` to display each facility separately under the associated end user.
    - Select `Extended facility details` to display detailed facility attributes such as address, service identifiers, and operational status.

4. These filters and detail options determine the end user and facility records included in the report.

     ![print_end_user_list](../reports/images/end_user_list_screen.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |------|------------|-------------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the end user list report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure printing settings. |

     ![print_end_user_list](../reports/images/end_user_list_options.png)

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network settings.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed end user and facility records match the selected report criteria.
3. Click `Print` to generate the end user list report.

4. The end user list report is generated successfully.

---

## Key points

* End user list reports support operational review and customer management workflows.
* Facility and contract status filters help validate operational and enrollment activity.
* Representative and legal entity filters support organizational reporting requirements.
* Detail print options allow both summary and facility-level reporting.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print End User List** screen enables users to generate detailed end user and facility reports within **nGenue**.

By reviewing customer assignments, operational statuses, facility details, and contractual relationships, users can support operational validation, customer management, audit preparation, and reporting workflows.

---