# Understand Invoice transactions (810)

An **Invoice (810)** transaction is an Electronic Data Interchange (EDI) transaction used to communicate billing information between suppliers and utilities. It contains detailed invoice information, including customer charges, usage-based costs, taxes, adjustments, and payment-related information. The EDI 810 transaction serves as the standard method for exchanging invoice data within deregulated natural gas markets.

Within **nGenue**, invoice processing varies depending on the customer's billing arrangement. Customers are typically classified as either **Bill Ready** or **Rate Ready**, and each billing model follows a different invoice workflow.

The invoice transaction process ensures that billing information is exchanged accurately, reviewed by the appropriate trading partner, and delivered to the end user using standardized EDI communication methods.

<!-- Add EDI 810 Invoice Workflow Diagram -->

---

## Business benefits

Using EDI 810 invoice transactions helps organizations:

* Automate invoice generation and delivery.
* Improve billing accuracy.
* Reduce manual billing processes.
* Accelerate invoice processing.
* Improve communication between suppliers and utilities.
* Maintain auditable billing records.
* Support regulatory and utility compliance requirements.
* Improve customer billing transparency.

---

## Billing models supported

Invoice processing within nGenue supports two primary billing models:

| Billing model | Description                                                                                                     |
| ------------- | --------------------------------------------------------------------------------------------------------------- |
| Bill Ready    | The supplier creates the invoice and sends billing information to the utility for review and delivery.          |
| Rate Ready    | The utility calculates charges and sends invoice information to the supplier for validation and reconciliation. |

The workflow differs depending on the selected billing model.

---

## Bill Ready customers

In a **Bill Ready** arrangement, the supplier is responsible for generating invoice charges and sending billing information to the utility.

The invoice workflow typically follows these steps:

1. The utility sends a **Monthly Usage (867)** transaction.
2. nGenue validates the usage information.
3. An acknowledgement is generated and sent back to the utility.
4. The system creates an **Invoice (810)** transaction.
5. The invoice status is updated to **Not Reviewed**.

---

### Invoice outbound process (Supplier to Utility)

After the invoice is generated, the outbound process begins:

1. The EDI service retrieves the pending **Invoice (810)** transaction.
2. An outbound invoice file is generated.
3. The file is transmitted to the utility through the configured EDI communication channel.
4. The utility receives and reviews the invoice details.
5. The utility generates an **Application Advice (824)** transaction indicating acceptance or rejection of the invoice.

---

### Invoice inbound process (Utility to Supplier)

After the utility reviews the invoice, the inbound process begins:

1. The EDI service retrieves the inbound response file from the FTP site.
2. The system processes and validates the inbound file.
3. Processed files are archived for auditing purposes.
4. Upon receiving the **Application Advice (824)** transaction, the invoice status is updated to **Reviewed**.
5. If the invoice is accepted, the final invoice is generated and delivered to the customer.
6. If the invoice is rejected, the invoice remains available for investigation and correction.

This process allows the supplier to calculate charges and submit billing information while the utility performs a review before the invoice is finalized and delivered to the customer.

---

## Rate Ready customers

In a **Rate Ready** arrangement, the utility calculates the customer charges and sends invoice information to the supplier.

The process typically follows these steps:

1. The utility sends a **Monthly Usage (867)** transaction.
2. The utility sends an **Invoice (810)** transaction with a matching reference ID.
3. nGenue validates both transactions.
4. The system compares the reference ID in the invoice against the corresponding usage transaction.
5. If the reference IDs match, a **shadow bill** is generated for validation purposes.
6. If discrepancies are identified, an investigation task is created for review.

The shadow bill allows suppliers to compare expected charges against utility-generated charges and identify billing differences before settlement.

---

## Invoice transaction outcomes

After processing:

* Successfully validated invoices are recorded and processed according to the customer's billing model.
* Accepted invoices continue through the billing lifecycle.
* Rejected invoices require investigation and correction.
* Shadow bills are generated for Rate Ready customers when reference IDs match.
* Investigation tasks are created when billing discrepancies are detected.
* All processed files are archived for auditing and compliance purposes.
* Transaction history can be reviewed through EDI monitoring and session history screens.

---

## Related EDI transactions

Invoice processing depends on several related EDI transactions.

| Transaction            | Purpose                                                         |
| ---------------------- | --------------------------------------------------------------- |
| 867 Monthly Usage      | Provides consumption information used for billing calculations. |
| 810 Invoice            | Communicates invoice and billing information.                   |
| 824 Application Advice | Indicates acceptance or rejection of invoice transactions.      |
| 997 Acknowledgement    | Confirms receipt of EDI files.                                  |
| 820 Payment            | Supports payment and remittance processing.                     |

---

## Key points

* Invoice transactions use the EDI 810 transaction standard.
* Invoice processing differs for Bill Ready and Rate Ready customers.
* Bill Ready customers use supplier-generated invoices that are reviewed by the utility.
* Rate Ready customers use utility-generated invoices that are validated by the supplier.
* Monthly Usage (867) transactions are required for invoice processing.
* Application Advice (824) transactions communicate invoice acceptance or rejection.
* Shadow bills help validate utility-generated invoices.
* Investigation tasks are created when billing discrepancies are detected.
* All invoice transactions are tracked through the EDI process for auditing and compliance purposes.

---

## Summary

The EDI 810 Invoice transaction provides a standardized mechanism for exchanging billing information between suppliers and utilities. Within nGenue, invoice processing supports both Bill Ready and Rate Ready billing models. Bill Ready customers follow a supplier-driven billing process that includes invoice generation, outbound transmission, utility review, and inbound response processing. Rate Ready customers follow a utility-driven billing process where invoice information is validated against usage records and shadow bills are generated for reconciliation. By automating invoice generation, transmission, validation, review, and delivery, nGenue helps organizations improve billing accuracy, reduce manual effort, maintain compliance, and ensure efficient communication throughout the billing lifecycle.

---
