# Understand Write-Off transactions (248)

A **Write-Off (248)** transaction is an Electronic Data Interchange (EDI) transaction used to communicate information about unpaid or un-collectible customer accounts. Utilities use this transaction to identify accounts that are eligible for write-off, collection activities, or financial adjustment processing.

Within **nGenue**, the **Write-Off (248)** transaction is received as an inbound file from the Local Distribution Company (LDC). The transaction helps suppliers identify delinquent accounts, maintain accurate accounts receivable records, and ensure that financial reporting reflects the true value of outstanding balances.

By automating the processing of write-off transactions, organizations can improve financial accuracy, streamline collection activities, and maintain complete audit records for un-collectible accounts.

<!-- Add EDI 248 Write-Off Workflow Diagram -->

---

## Business benefits

Using EDI 248 write-off transactions helps organizations:

* Automate the processing of un-collectible account information.
* Improve accounts receivable management.
* Maintain accurate financial reporting.
* Identify delinquent customer accounts more efficiently.
* Support collection and recovery activities.
* Improve communication between suppliers and utilities.
* Reduce manual processing effort.
* Maintain auditable records of write-off activities.

---

## Write-Off transaction workflow

The **Write-Off (248)** transaction process begins when the utility identifies accounts that are eligible for write-off or collection activities.

The process typically follows these steps:

1. The utility generates a **Write-Off (248)** transaction.
2. The transaction is transmitted to nGenue through the configured EDI communication channel.
3. The system receives and processes the inbound file.
4. The transaction data is validated against invoice information.
5. Any discrepancies are identified and investigated.
6. The write-off file is forwarded to designated contacts.
7. An **Acknowledgement (997)** transaction is generated and returned to the utility.
8. Transaction history is updated and archived for auditing purposes.

---

### File receipt and processing

The write-off process begins when the utility sends a **Write-Off (248)** file.

During processing:

1. The EDI service retrieves the inbound file.
2. The system validates the file structure and contents.
3. Transaction information is extracted and processed.
4. The write-off information is recorded within the application.
5. Successfully processed files are archived.

This automated process ensures that write-off information is captured accurately and made available for further review.

---

### Discrepancy handling

After the file is processed, the system validates the transaction information against existing invoice records.

The system compares the inbound **Write-Off (248)** transaction with the corresponding **Invoice (810)** transaction to ensure consistency.

Validation activities may include:

* Invoice number verification.
* Customer account verification.
* Outstanding balance verification.
* Amount validation.
* Transaction reference validation.

If discrepancies are identified:

* An investigation task is automatically created.
* The transaction is flagged for review.
* Users can analyze and resolve the inconsistency before taking further action.

This process helps ensure that write-off information accurately reflects the associated invoice records.

---

### File forwarding

After validation is completed, the write-off information is distributed to the appropriate contacts.

During this process:

1. The file is routed to pre-configured recipients.
2. The original **Write-Off (248)** file is attached to the notification.
3. The file is delivered without modification.
4. Designated users can review the write-off details and take any required action.

This ensures that all stakeholders receive the original utility-provided information for review and record-keeping purposes.

---

### Acknowledgement processing

After the **Write-Off (248)** transaction is successfully processed, nGenue generates an outbound **Acknowledgement (997)** transaction.

The acknowledgement confirms that:

* The file was successfully received.
* The transaction passed structural validation.
* The file was accepted for processing.

The acknowledgement is then transmitted back to the originating utility.

For additional information, see [**Acknowledgement transactions (997)**](../edi_997/acknowledgment_997.md).

---

## Transaction outcomes

After processing is completed:

* Eligible accounts are identified for write-off or collection activities.
* Financial records can be updated based on utility-provided information.
* Investigation tasks are created when discrepancies exist.
* Original transaction files are archived for auditing purposes.
* Transaction history is maintained for reporting and compliance requirements.

These activities help ensure that accounts receivable balances remain accurate and up to date.

---

## Related EDI transactions

Write-off processing depends on several related EDI transactions.

| Transaction         | Purpose                                                              |
| ------------------- | -------------------------------------------------------------------- |
| 810 Invoice         | Provides invoice information used for validation and reconciliation. |
| 248 Write-Off       | Communicates write-off and un-collectible account information.        |
| 997 Acknowledgement | Confirms receipt of EDI files.                                       |
| 820 Payment         | Communicates payment and remittance information.                     |

---

## Key points

* Write-Off transactions use the EDI 248 transaction standard.
* The utility sends the Write-Off (248) transaction as an inbound EDI file.
* The transaction identifies accounts that are eligible for write-off or collection activities.
* Write-off information is validated against Invoice (810) records.
* Investigation tasks are created when discrepancies are detected.
* Original write-off files are forwarded to designated contacts without modification.
* A 997 Acknowledgement transaction is generated after successful processing.
* All processed files are archived for auditing and compliance purposes.

---

## Summary

The EDI 248 Write-Off transaction provides a standardized method for communicating information about unpaid and un-collectible customer accounts. Within nGenue, write-off transactions are received from utilities, validated against invoice records, distributed to designated contacts, and acknowledged through the EDI process. By automating write-off processing and discrepancy management, organizations can improve financial accuracy, support collection activities, and maintain reliable records of accounts receivable adjustments.

---
