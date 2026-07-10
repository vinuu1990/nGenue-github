# Understand Acknowledgement transactions (997)

An **Acknowledgement (997)** transaction is an Electronic Data Interchange (EDI) transaction used to confirm the receipt and validation status of another EDI transaction. It acts as an electronic receipt between trading partners, confirming whether an inbound EDI file was successfully received and whether it passed basic EDI validation checks.

The **997 Functional Acknowledgement** does not indicate that a business transaction has been completed. Instead, it confirms that the receiving system successfully received the EDI transaction and was able to process its structure according to EDI standards.

Within **nGenue**, Acknowledgement transactions are generated and processed as part of the EDI communication framework, providing visibility into the status of transactions exchanged between suppliers and utilities.

The **997 Acknowledgement** is commonly generated in response to transactions such as:

* [Enrollment (814)](../edi_814/enrollment/configure.md)
* [Monthly Usage (867)](../edi_867/monthly_867/mu_transactions.md)
* [Historical Usage (867)](../edi_867/historical_usage_867/hu_transactions.md)
* [Invoice (810)](../edi_810/edi_invoice_810.md)
* [Payment (820)](../edi_820/payment_820/understand_payment.md)
* [Write-Off (248)](../edi_248/edi_writeoff_248_transaction.md)

<!-- Add EDI 997 Acknowledgement Workflow Diagram -->

---

## Business benefits

Using EDI 997 Acknowledgement transactions helps organizations:

* Confirm successful receipt of EDI transactions.
* Identify transmission and validation issues quickly.
* Improve communication between suppliers and utilities.
* Reduce uncertainty regarding transaction delivery.
* Support auditing and compliance requirements.
* Improve transaction tracking and monitoring.
* Reduce manual follow-up activities.
* Maintain reliable EDI processing records.

---

## What is a 997 Acknowledgement?

A **997 Functional Acknowledgement** is generated when a receiving system validates an incoming EDI transaction.

The acknowledgement confirms:

* The file was received.
* The file structure was validated.
* Required EDI segments were identified.
* The transaction was accepted or rejected for processing.

The acknowledgement does not confirm that the business transaction itself was approved.

For example:

* An **Enrollment (814)** transaction may receive a successful **997 Acknowledgement** because the file structure is valid.
* The enrollment request may still be rejected later due to an invalid account number or business rule violation.

For this reason, the 997 should be viewed as a technical acknowledgement rather than a business approval.

---

## Acknowledgement transaction workflow

The Acknowledgement process follows a structured workflow between suppliers and utilities.

1. A supplier or utility transmits an EDI transaction.
2. The receiving system retrieves the file.
3. The file is validated against EDI standards.
4. The receiving system generates a **997 Acknowledgement**.
5. The acknowledgement is transmitted back to the sender.
6. The sender processes the acknowledgement.
7. Transaction status and audit records are updated.

This process ensures that both trading partners have visibility into transaction receipt and validation status.

---

### Utility receives EDI transaction

The acknowledgement process begins when the utility receives an inbound EDI transaction.

Examples include:

* Enrollment requests (814).
* Monthly Usage transactions (867).
* Invoice transactions (810).
* Payment transactions (820).

The utility retrieves the file and prepares it for validation.

---

### Utility validates the file

Before generating a 997 acknowledgement, the utility performs EDI validation checks.

Typical validation activities include:

* EDI syntax validation.
* Required segment validation.
* Transaction structure validation.
* Data completeness verification.
* Utility-specific validation rules.

Examples of validated information may include:

* Account number.
* Rate code.
* Meter Read Cycle (MRC).
* Service identifiers.
* Required transaction fields.

If validation errors are detected, the transaction may be rejected or partially accepted.

---

### Utility generates the 997 acknowledgement

After validation is completed, the utility generates a **997 Functional Acknowledgement** transaction.

The acknowledgement communicates one of the following outcomes:

| Status             | Description                                                                |
| ------------------ | -------------------------------------------------------------------------- |
| Accepted           | The EDI file passed validation and was accepted for processing.            |
| Rejected           | The file failed validation and cannot be processed.                        |
| Partially Accepted | Portions of the transaction passed validation while other portions failed. |

The acknowledgement may also include error codes and validation messages to help identify processing issues.

---

### Utility transmits the acknowledgement

After generation, the utility transmits the acknowledgement back to the supplier.

The acknowledgement is typically delivered through the same communication channel used for EDI transactions, such as:

* FTP
* SFTP
* Utility portals
* Other configured EDI communication methods

The acknowledgement is received as an inbound transaction within nGenue.

---

### Supplier processes the acknowledgement

After the acknowledgement is received, nGenue processes the transaction and updates transaction records.

#### Accepted acknowledgement

If the transaction is accepted:

* The transaction is marked as successfully received.
* The **EDI Activity Log** is updated.
* The transaction status may be updated to **Awaiting Confirmation** or the next processing stage.
* No additional action is required.

---

#### Rejected acknowledgement

If the transaction is rejected:

* The rejection is recorded in the **Activity Log**.
* Review tasks may be created.
* Users can review the validation errors.
* Required corrections can be made.
* The transaction can be resubmitted.

This process helps ensure that invalid transactions are identified and corrected quickly.

---

### Audit and record keeping

Acknowledgement transactions are retained for auditing and compliance purposes.

The system stores acknowledgement records in:

* **EDI Session History**
* **Import Session History**
* Activity tracking records
* Transaction audit logs

Maintaining acknowledgement history helps organizations:

* Verify transaction receipt.
* Investigate processing issues.
* Demonstrate compliance.
* Support troubleshooting activities.

---

## Common acknowledgement outcomes

The following table summarizes common acknowledgement responses.

| Outcome             | Description                                                                          |
| ------------------- | ------------------------------------------------------------------------------------ |
| Accepted            | The transaction passed EDI validation and was accepted for processing.               |
| Rejected            | The transaction failed validation and requires correction.                           |
| Partially Accepted  | Some transaction components passed validation while others failed.                   |
| Awaiting Processing | The acknowledgement has been received and additional business processing is pending. |

---

## Related EDI transactions

Acknowledgement transactions support many EDI transaction types.

| Transaction          | Purpose                            |
| -------------------- | ---------------------------------- |
| 814 Enrollment       | Customer enrollment processing.    |
| 814 Change           | Customer account maintenance.      |
| 814 Drop             | Service termination requests.      |
| 814 Reinstatement    | Cancellation of pending drops.     |
| 867 Monthly Usage    | Monthly consumption reporting.     |
| 867 Historical Usage | Historical consumption reporting.  |
| 810 Invoice          | Billing and invoicing.             |
| 820 Payment          | Payment and remittance processing. |
| 248 Write-Off        | Uncollectible account processing.  |

---

## Key points

* Acknowledgement transactions use the EDI 997 transaction standard.
* A 997 transaction acts as an electronic receipt for EDI communications.
* The acknowledgement confirms receipt and validation of an EDI transaction.
* A successful 997 does not guarantee business acceptance of the transaction.
* Accepted acknowledgements indicate successful EDI validation.
* Rejected acknowledgements indicate validation failures that require correction.
* Acknowledgements help improve transaction visibility and monitoring.
* All acknowledgement transactions are retained for auditing and compliance purposes.

---

## Summary

The EDI 997 Functional Acknowledgement transaction plays a critical role in ensuring reliable communication between suppliers and utilities. By confirming receipt and validation of EDI transactions, acknowledgements provide visibility into transaction processing, help identify issues quickly, and support efficient resolution of validation errors. Within nGenue, acknowledgement processing helps maintain data integrity, improve communication, and provide a complete audit trail for all EDI transactions exchanged between trading partners.

---
