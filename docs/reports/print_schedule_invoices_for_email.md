# Schedule invoices for email

In natural gas operations, timely and accurate invoice distribution is critical for cash flow, customer communication, and compliance. Although invoices are generated during billing cycles, they must be distributed according to customer-specific delivery preferences such as email, postal services, or internal storage workflows. Incorrect delivery settings can delay payments, create disputes, or introduce compliance risks.

The **Schedule Invoices for Email** screen allows users to filter invoices, define delivery preferences, and schedule invoice distribution in a controlled and auditable manner. Billing and operations teams use this screen to ensure invoices are transmitted accurately while maintaining operational traceability and delivery accountability.

---

## Prerequisites

Before you schedule invoices for email, ensure that:

- You have permission to add or modify records in the **Schedule Invoices for Email** screen.
- Invoice records exist for the selected reporting period.
- Email configuration is completed for [end users](../getting_started/end_users/overview.md) and/or [facilities](../facility_management/add_facility.md).
- Delivery preferences are configured properly.
- Billing cycles for the selected reporting period are completed.

---

## Procedure to schedule invoices for email

### Step 1: Access the Schedule Invoices for Email screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Schedule invoices* in the search bar.
4. Select `Schedule Invoices for Email` from the results.

     ![schedule_invoices_for_emails_1](./images/schedule_invoices_for_emails_1.png)

5. The **Schedule Invoices for Email** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required invoice filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Select Single LDC | Select a single LDC used to limit invoice processing to one Local Distribution Company. |
    | Select a Single Pool | Select a single pool used to restrict invoices to the selected pool. |
    | Select a Single Rate | Select a single rate used to filter invoices by rate class. |
    | End Users (Active Only) | Select this option to include active end users only. |
    | Invoice Numbers | Enter the invoice number range used to retrieve invoice records. |
    | Invoices Dated | Select the invoice date range used to retrieve invoices for processing. |
    | Invoices Printed | Select the print date range used to retrieve previously printed invoices. |
    | Retail Consultant | Select the retail consultant used to restrict invoice processing to consultant-specific accounts. |

3. Review the filtered invoice results before continuing.

---

### Step 3: Configure delivery settings

1. Configure the required delivery and transmission settings.

2. Complete the required delivery fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Delivery Method | Select the delivery channel used for invoice transmission. Available options include: <br> **All** - Includes invoices configured for any method. <br> **Email** - Schedules email delivery only. <br> **Postal Services** - Filters invoices for physical mailing. <br><br>If misconfigured, invoices may not be delivered through the intended channel. |
    | Schedule | Select the transmission timing option. Available options include: <br> **Immediate Delivery** - Sends invoices as soon as processing completes. <br> **Standard Transmission Time** - Sends invoices according to predefined batch transmission schedule. |
    | Optional Remittance ID | Select the remittance reference used during invoice processing. Available options include: <br> **None** - No additional remittance reference applied. <br> **Custom ID 1 Not used** - Reserved or inactive configuration. <br> **Cust Num** - Includes customer number in remittance details. |
    | Send As | Select the document version used during invoice transmission. Available options include:  <br> **Original** - Sends the original invoice. <br> **Duplicate** - Sends duplicate copy. |
    | Addresses to Include | Select the recipient address configuration. Available options include: <br> **Both Billing & Duplicate** - Sends to both addresses. <br> **Billing Only** - Sends only to billing contact. <br> **Duplicate Only** - Sends only to duplicate contact. |
    | Action | Select the invoice processing action. Available options include: <br> **Schedule Email** - Queues invoices for email transmission. <br> **Store PDF Only** - Generates and stores PDFs without sending emails. |

     ![schedule_invoices_for_emails_2](./images/schedule_invoices_for_emails_2.png)

---

### Step 4: Preview and process invoices

1. Click `Preview List` to review invoices matching the selected criteria.

     ![schedule_invoices_for_emails_3](./images/schedule_invoices_for_emails_3.png)

2. Verify invoice records, delivery methods, and recipient details.
3. Click `Process` to initiate invoice scheduling and transmission.
4. Monitor the progress indicator to confirm successful processing.

!!! note
    * A task is created automatically when email configuration is missing for an **End User** or **Facility**.
    * If email configuration does not exist, the system creates a follow-up task instead of failing silently.

---

### Step 5: Review invoice results

1. Review the invoice results displayed in the lower section of the screen.

2. The invoice result section includes the following details:

    | Column | Description |
    |--------|-------------|
    | End User | Displays the customer receiving the invoice. |
    | Invoice # | Displays the invoice identifier. |
    | Amount | Displays the invoice amount. |
    | Invoice Date | Displays the invoice generation date. |
    | End User Email | Displays the configured end user email address. |
    | Facility Email | Displays the configured facility email address. |

     ![schedule_invoices_for_emails_4](./images/schedule_invoices_for_emails_4.png)

---

## Key points

* Invoice filters determine which invoices are eligible for processing.
* Delivery method settings control invoice transmission channels.
* Schedule settings control invoice transmission timing.
* Remittance ID settings affect payment processing workflows.
* Preview invoice records before processing large invoice batches.
* Missing email configurations automatically generate follow-up tasks.

---

## Summary

The **Schedule Invoices for Email** screen enables users to control invoice distribution workflows within **nGenue**.

By separating invoice selection from delivery configuration, users can manage invoice transmission accurately while maintaining compliance, operational traceability, billing efficiency, and customer communication workflows.

---