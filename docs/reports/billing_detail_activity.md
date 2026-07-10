# Review billing detail activity

The billing detail activity report provides a detailed view of billing-related transactions for a selected reporting period. This report helps users review charges, credits, and transaction-level billing activity associated with customers, pipelines, and receipt points.

The **Billing Detail Activity** screen allows users to review, validate, reconcile, and print billing transaction records before or after invoice generation. Billing teams use this report to support billing verification, audit preparation, customer inquiry resolution, and financial reconciliation workflows.

---

## Prerequisites

Before you review billing detail activity, ensure that:

- You have permission to add or modify records in the **Billing Detail Activity** report.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.
- Billing transaction records exist for the selected reporting period.
- Pipeline and receipt point configurations are available in the system.

---

## Procedure to review billing detail activity

### Step 1: Access the Billing Detail Activity report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Billing detail activity* in the search bar.
4. Select `Billing Detail Activity` from the results.

     ![print_billing_detail_activity_nav](../reports/images/billing_detail_activity.png)

5. The **Billing Detail Activity** screen opens.

     ![print_billing_detail_activity](../reports/images/billing_detail_activity_1.png)

---

### Step 2: Define report criteria

1. In the **Report Options** section, configure the required report filters and reporting criteria.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Transactions Dated Between (To) | Select the date range used to retrieve billing transaction records for the selected reporting period. |
    | Pipeline | Select the pipeline associated with the billing transactions included in the report. |
    | Receipt Point | Select the Local Distribution Company (LDC) or receipt point used to filter billing activity records for a specific location. |

3. The selected report criteria are applied to the **Billing Detail Activity** report.

     ![print_billing_detail_activity](../reports/images/billing_detail_activity_2.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |------|------------|-------------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the billing detail activity report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the billing detail activity report before printing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure printing settings. |

2. Click `Printer Setup` to configure report printing options such as printer name, paper size, orientation, properties, and network settings.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the **Billing Detail Activity** report.
2. Verify that the displayed billing transactions match the selected report criteria.
3. Click `Print` to generate the **Billing Detail Activity** report.

4. The **Billing Detail Activity** report is generated successfully.

---

## Key points

* Billing detail activity reports provide transaction-level visibility into billing records.
* Reports support billing validation and reconciliation workflows.
* Pipeline and receipt point filters help isolate billing activity records.
* Print preview functionality helps validate report output before printing.
* Generated reports support audit preparation and customer inquiry resolution activities.

---

## Summary

The **Billing Detail Activity** screen enables users to review and print detailed billing transaction records within **nGenue**.

By reviewing transaction-level billing activity, users can support billing validation, financial reconciliation, audit preparation, and customer support workflows.

---