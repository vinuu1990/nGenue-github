# Understand Payment transactions (820)

A **Payment (820)** transaction is an Electronic Data Interchange (EDI) transaction used to communicate payment and remittance information between utilities and suppliers. The transaction provides confirmation that payment has been processed and includes details required to reconcile invoices and update financial records.

Within **nGenue**, the **Payment (820)** transaction is received as an inbound file from the utility after payment has been made for one or more invoices. The transaction allows suppliers to automatically record payment information, maintain accurate financial records, and reconcile outstanding invoice balances.

The payment transaction process ensures that payment information is exchanged securely and efficiently between trading partners while providing a complete audit trail of payment activities.

<!-- Add EDI 820 Payment Workflow Diagram -->

---

## Business benefits

Using EDI 820 payment transactions helps organizations:

* Automate payment processing and reconciliation.
* Reduce manual data entry and accounting effort.
* Improve accuracy of payment records.
* Accelerate invoice settlement activities.
* Improve communication between suppliers and utilities.
* Maintain auditable payment histories.
* Reduce reconciliation errors.
* Support financial reporting and compliance requirements.

---

## Payment transaction workflow

The **Payment (820)** transaction process begins when a utility issues payment for one or more invoices and sends an inbound payment file to the supplier.

The process typically follows these steps:

1. The utility generates a **Payment (820)** transaction after payment is processed.
2. The payment file is transmitted to the supplier through the configured EDI communication channel.
3. The EDI service retrieves the inbound file from the FTP location.
4. The system decrypts and validates the inbound file.
5. Payment information is processed and loaded into the database.
6. Successfully processed files are archived for auditing purposes.
7. The supplier generates an outbound **Acknowledgement (997)** transaction confirming receipt of the payment file.

This automated workflow helps ensure that payment information is captured accurately and processed efficiently.

---

## Inbound payment processing

The **Payment (820)** transaction is processed as an inbound EDI transaction.

The inbound processing workflow includes:

1. The EDI service retrieves the inbound payment file from the FTP site.
2. The file is downloaded and prepared for processing.
3. The system decrypts the file if encryption is enabled.
4. The transaction contents are validated according to utility requirements.
5. Payment information is extracted from the transaction.
6. The payment data is stored in the application database.
7. Successfully processed files are archived.

The archived files provide a complete audit trail and support future troubleshooting or compliance reviews.

---

## Payment reconciliation

After payment information is processed, the transaction can be used to support invoice reconciliation activities.

The payment information typically helps organizations:

* Match payments to invoices.
* Verify payment amounts.
* Identify outstanding balances.
* Track customer payments.
* Support accounting and financial reporting processes.

Automated reconciliation reduces manual effort and improves the accuracy of financial records.

---

## Acknowledgement processing

After a **Payment (820)** transaction is successfully received and processed, the supplier sends an **Acknowledgement (997)** transaction back to the utility.

The acknowledgement serves as confirmation that:

* The payment file was received.
* The file passed structural validation.
* The transaction was accepted for processing.

The **997 Acknowledgement** does not confirm business acceptance of the payment; it only confirms successful receipt and processing of the EDI transaction.

For additional information, see [**Acknowledgement (997)**](../../edi_997/acknowledgment_997.md).

---

## Related EDI transactions

Payment processing depends on several related EDI transactions.

| Transaction            | Purpose                                                        |
| ---------------------- | -------------------------------------------------------------- |
| 810 Invoice            | Communicates invoice and billing information.                  |
| 820 Payment            | Communicates payment and remittance information.               |
| 997 Acknowledgement    | Confirms receipt of EDI files.                                 |
| 824 Application Advice | Indicates acceptance or rejection of certain EDI transactions. |

---

## Key points

* Payment transactions use the EDI 820 transaction standard.
* The utility sends the Payment (820) transaction after invoice payment is made.
* Payment transactions are processed as inbound EDI files.
* Payment information is automatically loaded into the database.
* Successfully processed files are archived for audit purposes.
* A 997 Acknowledgement transaction is generated after successful receipt.
* Payment transactions support invoice reconciliation and financial reporting.
* All payment activities are tracked through the EDI process.

---

## Summary

The EDI 820 Payment transaction provides a standardized method for communicating payment and remittance information between utilities and suppliers. Within nGenue, payment files are received, validated, processed, and archived automatically, ensuring accurate financial records and efficient invoice reconciliation. By integrating payment processing into the EDI framework, organizations can reduce manual effort, improve payment visibility, and maintain reliable audit trails for financial transactions.

---
