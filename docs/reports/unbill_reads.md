# Generate unbilled reads report

In natural gas operations, unbilled read reporting is essential for validating consumption data before billing. It provides visibility into deals where meter reads or transactional quantities exist but are not yet billed. Monitoring unbilled reads supports operational review, billing accuracy, counterparty communication, and reconciliation between trading, operations, and finance teams.

The unbilled read confirmation process allows users to generate and send confirmations individually or in bulk. Users can trigger reports from deal-level screens or schedule reports for multiple counterparties through batch processing workflows.

---

## Prerequisites

Before you generate unbilled reads reports, ensure that:

- You have permission to add or modify records for deal confirmations and scheduled reports.
- [Counterparties](../getting_started/counterparty/create_counterparty.md) are configured in the system.
- [Counterparty contacts](../getting_started/counterparty/create_counterparty.md#contacts-tab) are created and assigned properly.
- Contacts are enabled under [Document Recipients](../counterparty_contract/configure_counterparty_contract.md#document-recipients-tab), where applicable.
- Relevant deals exist in the system and contain unbilled read data.
- Required workflow approvals are completed before confirmation dispatch.

!!! note
    If contacts are not configured, the system does not load them in the **Deal Query** or **Deal Details** sections in the **Deal Management** screen.

---

## Configure counterparty contacts

You must configure counterparty contacts before generating a single unbilled reads report. The system retrieves contacts from counterparty setup or contract configuration.

### Configure a contact in the Counterparty screen

1. Open the **Counterparty** screen.
2. Search for and select the required counterparty.
3. Add a new contact or update an existing contact.

     ![unbill_reads_2](./images/unbill_reads_2.png)

     ![unbill_reads_3](./images/unbill_reads_3.png)

4. Click `Save` to save the changes.

---

### Select the contact in the Counterparty Contract screen

1. Open the [Counterparty Contract](../counterparty_contract/configure_counterparty_contract.md) screen.
2. Go to the [Document Recipients](../counterparty_contract/configure_counterparty_contract.md#document-recipients-tab) tab.
3. Select the required contact by enabling the `Settle` and `Confirm` checkboxes.

     ![unbill_reads_4](./images/unbill_reads_4.png)

4. Click `Save` to save the record changes.
5. The system links the selected contact to the deal and enables confirmation generation.

!!! tip
    Verify recipient selections before generating reports to prevent delivery failures.

---

## Procedure to generate unbilled reads reports

You can generate unbilled reads reports in the following ways:

1. Generate a single report
2. Generate a bulk report

---

## 1. Generate a single unbilled reads report

Use this method when you need to send a confirmation to a specific contact.

### Step 1: Access the Deal Management screen

1. Log in to **nGenue**.
2. Open the `Deal Management` screen.
3. In the **Deal Query** section, click `Load Deal Records` to retrieve deal data.

---

### Step 2: Select contact and send confirmation

1. Locate the required contact from the loaded list.
2. Hover over the selected contact.
3. Right-click to open the context menu.
4. Select `Send/Resend Confirmation`.

     ![unbill_reads_single](./images/unbill_reads_single.png)

5. The system generates and sends the unbilled reads report for the selected contact.

---

## 2. Generate bulk unbilled reads reports

Use this method to send reports to multiple counterparties simultaneously.

### Step 1: Access the Schedule Reports for Email screen

1. Open the `Schedule Reports for Email` screen.
2. Go to the **Deal Confirmations** tab.
3. Select the required counterparty.
4. Click `Process`.

     ![unbill_reads_bulk](./images/unbill_reads_bulk.png)

5. The system generates and sends reports in bulk.
6. After processing completes successfully, the status updates to `100%`.

---

## Key points

* Contact configuration is required before generating single confirmation reports.
* Contacts can be configured at the counterparty or contract level.
* Single confirmation workflows support targeted communication.
* Bulk processing improves operational efficiency for large report distributions.
* Status updates to `100%` confirm successful report generation and dispatch.

---

## Summary

The unbilled reads reporting process provides a structured and controlled way to communicate pending billing data to counterparties within **nGenue**.

By configuring contacts properly and using single or bulk report generation methods, users can improve billing transparency, support reconciliation accuracy, and strengthen operational and financial control workflows.

---