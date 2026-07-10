# Understand Advance Notification Drop (814) transactions

An **Advance Notification Drop (814)** transaction is an Electronic Data Interchange (EDI) transaction sent by a Local Distribution Company (LDC) to notify a supplier of a future customer service termination. Unlike a standard drop transaction that is initiated by the supplier, an advance notification drop is typically initiated by the utility and serves as an early warning that a customer account is scheduled for termination on a future effective date.

Advance notification drops allow suppliers to take proactive action before service termination occurs. This advance notice provides time to communicate with customers, review account status, resolve potential issues, and determine whether a reinstatement transaction should be submitted to prevent the scheduled drop.

Within **nGenue**, advance notification drop transactions are received as inbound EDI 814 transactions. The system validates the incoming file, records the pending drop information, updates transaction history, and schedules the facility status update according to the effective termination date provided by the utility.

<!-- Add Advance Notification Drop Workflow Diagram -->

---

## Business benefits

Using Advance Notification Drop (814) transactions helps organizations:

- Receive early notice of upcoming service terminations.
- Improve customer retention opportunities.
- Reduce unexpected customer drops.
- Improve communication between suppliers and utilities.
- Provide visibility into pending account terminations.
- Support proactive account management.
- Maintain accurate service status information.
- Improve auditability and transaction tracking.

---


## When are Advance Notification Drop transactions used?

Advance notification drop transactions are commonly used when:

- A customer requests supplier termination through the utility.
- A customer switches suppliers.
- A utility schedules service termination.
- A contract reaches its termination date.
- Regulatory requirements require advance notification.
- Utility-specific business rules trigger future termination notices.

These notifications help suppliers manage customer accounts before service is terminated.

---

## Key participants in the process

Several parties participate in an advance notification drop workflow.

| Participant | Responsibility |
| --- | --- |
| End User | Initiates or is affected by the future service termination. |
| Local Distribution Company (LDC) | Generates and transmits the advance notification drop transaction. |
| Supplier / Marketer | Reviews the pending drop and determines any required action. |
| nGenue | Receives, validates, processes, and tracks the inbound EDI transaction. |

---

## Information required for an Advance Notification Drop transaction

Utilities typically include information required to identify the affected customer account and scheduled termination.

### Account number

The account number uniquely identifies the customer account.

The account number:

- Links the notification to the correct customer.
- Allows suppliers to locate the account.
- Supports utility validation and processing.

---

### Drop request date

The drop request date identifies when the termination request was created or submitted.

This information helps:

- Track transaction timing.
- Monitor utility processing.
- Support auditing and reporting activities.

---

### Future termination date

The future termination date identifies when service termination is scheduled to occur.

This date:

- Determines when service will end.
- Drives facility status updates.
- Provides time for supplier intervention if necessary.

---

## Advance Notification Drop transaction workflow

The Advance Notification Drop process follows a structured inbound EDI workflow.

1. The utility creates a future drop request.
2. The utility generates an EDI 814 Advance Notification Drop transaction.
3. The transaction is transmitted to the supplier.
4. nGenue receives the inbound file.
5. The file is validated and processed.
6. An EDI 997 acknowledgement is returned.
7. Transaction details are recorded.
8. Pending drop information becomes available for review.
9. Facility status is updated on the effective termination date if no corrective action is taken.

---

## File reception and initial handling

The process begins when the utility transmits the Advance Notification Drop transaction.

### File reception

During file reception:

1. The inbound file is received by nGenue.
2. The file is decrypted if encryption is enabled.
3. Initial validation checks are performed.
4. File integrity is verified.

---

### Acknowledgement generation

After successful validation:

1. nGenue generates an EDI 997 Acknowledgement transaction.
2. The acknowledgement confirms receipt of the file.
3. The acknowledgement is transmitted back to the utility.

The acknowledgement confirms only that the file was received and validated structurally. It does not indicate business acceptance of the transaction.

---

### EDI service processing

After acknowledgement processing:

1. The EDI service retrieves the file.
2. Processing begins according to the EDI schedule.
3. The file is moved to the designated inbound processing location.
4. Transaction records are created.

---

## File processing

During file processing, the system evaluates the transaction contents and prepares the information for business processing.

### File retrieval

The system retrieves the file from the configured communication location.

Supported communication methods may include:

- SFTP
- FTP
- Utility-specific communication channels.

---

### Validation

The file is validated according to utility and business requirements.

Validation activities may include:

- Account number verification.
- Customer account validation.
- Transaction format validation.
- Effective date verification.
- Utility-specific business rule validation.

---

### Archiving

After successful processing:

1. The file is archived automatically.
2. Processing history is retained.
3. Audit records are maintained.

Archived files support future auditing, troubleshooting, and compliance requirements.

---

## Process outcomes

After processing is completed, the system updates transaction records and customer information based on the transaction details.

### Successful processing

When processing is successful:

- Future drop details are recorded.
- Pending termination information becomes available.
- The cancellation deadline is displayed.
- Activity records are updated.
- EDI transaction history is updated.
- Facility status is scheduled for future termination.

Users can review transaction details in:

- **Activity Log**
- **EDI Session History**
- **Import** tab

On the effective termination date, the facility status is automatically updated to **Terminated** if no reinstatement activity occurs.

---

### Rejected processing

If processing fails or validation errors occur:

- Rejection details are recorded.
- Transaction history is updated.
- Review tasks are created.
- Processing errors are logged.
- Archived files remain available for investigation.

Users must review and resolve any issues before additional processing can occur.

---

## Relationship to reinstatement transactions

Advance Notification Drop transactions are closely related to **EDI 814 Reinstatement** transactions.

A reinstatement transaction may be submitted when:

- A customer decides to remain with the supplier.
- A drop request was submitted in error.
- Customer retention efforts are successful.
- Contract renewal occurs before termination.

If the utility accepts the reinstatement request before the scheduled drop date, the pending termination is cancelled and service remains active.

---

## Common reasons for processing issues

Processing issues may occur for several reasons.

Common causes include:

- Invalid account numbers.
- Missing customer information.
- Corrupted inbound files.
- Utility formatting errors.
- Communication failures.
- Invalid effective dates.
- Duplicate transactions.
- Utility-specific validation failures.

Review tasks are created when manual intervention is required.

---

## Key points

- Advance Notification Drop transactions are inbound EDI 814 transactions.
- The utility initiates the transaction rather than the supplier.
- The transaction provides advance notice of a future service termination.
- An EDI 997 acknowledgement is generated after successful file receipt.
- Transaction details are recorded in the Activity Log and EDI Session History.
- Facility status is updated to **Terminated** on the effective drop date.
- Reinstatement transactions can be used to cancel pending drops before termination occurs.
- All processed files are archived for auditing and compliance purposes.

---

## Summary

The Advance Notification Drop (814) transaction provides suppliers with advance notice of future customer service terminations initiated by the utility. By receiving these notifications before the effective drop date, organizations gain valuable time to review customer accounts, communicate with customers, initiate retention efforts, and submit reinstatement requests when appropriate. Through automated inbound processing, validation, acknowledgement generation, status tracking, and auditing capabilities, nGenue helps organizations manage future service terminations efficiently while maintaining accurate customer and facility records.

---