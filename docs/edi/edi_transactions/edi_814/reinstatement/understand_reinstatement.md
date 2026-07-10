# Understand Reinstatement transactions (814)

A **Reinstatement (814)** transaction is an Electronic Data Interchange (EDI) transaction used to cancel a previously submitted drop request before the scheduled service termination occurs. It allows a supplier to notify a Local Distribution Company (LDC) that a customer should remain with the current supplier and that the pending service termination should not be executed.

Reinstatement transactions are commonly used when a customer decides to remain with the supplier after previously requesting cancellation, resolves an issue that triggered a drop request, renews a contract, or when a drop request was submitted in error. By using the industry-standard **EDI 814 Reinstatement** transaction, suppliers and utilities can electronically communicate cancellation of pending drops while maintaining accurate customer account information.

Within **nGenue**, reinstatement transactions are generated, transmitted, tracked, and processed through the EDI framework. The system manages outbound requests, utility responses, and transaction status updates to ensure continuity of service for eligible customers.

<!-- Add EDI 814 Reinstatement Workflow Diagram -->

---

## Business benefits

Using EDI 814 reinstatement transactions helps organizations:

- Prevent unintended service terminations.
- Maintain continuity of customer service.
- Reduce customer churn caused by administrative errors.
- Automate cancellation of pending drop requests.
- Improve communication between suppliers and utilities.
- Reduce manual intervention and processing delays.
- Maintain accurate customer account records.
- Support contract renewal and customer retention initiatives.

---

## When are reinstatement transactions used?

Reinstatement transactions are commonly used when:

- A customer decides not to switch suppliers.
- A customer renews an expiring contract.
- A previously submitted drop request was entered in error.
- A customer resolves an issue that triggered the drop request.
- Service termination is no longer required.
- Customer retention activities result in continuation of service.

In these situations, the supplier must notify the utility before the scheduled drop date to prevent service termination.

---

## Key participants in the reinstatement process

Several parties participate in a reinstatement transaction workflow.

| Participant | Responsibility |
| --- | --- |
| End User | Requests continuation of service or renews an agreement. |
| Supplier / Marketer | Creates and submits the reinstatement request. |
| Local Distribution Company (LDC) | Reviews and validates the reinstatement request. |
| nGenue | Generates, transmits, tracks, and manages EDI 814 reinstatement transactions. |

---

## Information required before submitting a reinstatement request

Before a reinstatement transaction can be submitted successfully, certain information must be available and validated.

### Account number

The account number uniquely identifies the customer account within the utility system.

The account number:

- Identifies the account associated with the pending drop.
- Allows the utility to locate the customer record.
- Ensures the reinstatement request is applied to the correct account.

An invalid account number is one of the most common reasons for transaction rejection.

---

### Price agreement

The price agreement identifies the commercial arrangement between the supplier and the customer.

The agreement:

- Confirms the active supplier relationship.
- Supports utility validation processes.
- Ensures the customer remains eligible for continued service.

---

### Rate code

The rate code identifies the utility pricing classification associated with the account.

The utility uses the rate code to:

- Validate customer eligibility.
- Verify account configuration.
- Confirm consistency with utility records.

---

## Reinstatement transaction workflow

The EDI 814 reinstatement process follows a structured workflow between the supplier and the utility.

1. A pending drop request exists for the customer account.
2. The supplier determines that the drop should be cancelled.
3. Required customer information is validated.
4. A reinstatement request is created.
5. nGenue generates an EDI 814 Reinstatement transaction.
6. The transaction is transmitted to the utility.
7. The utility validates the request.
8. The utility sends an acceptance, rejection, or pending response.
9. nGenue updates the transaction status.
10. The pending drop is cancelled if the reinstatement is accepted.

---

## Reinstatement transaction processing

### Request submission

The reinstatement process begins when a user creates a reinstatement request.

During request submission:

1. The user provides the required information.
2. The system validates the request.
3. Required fields are verified.
4. The transaction is prepared for EDI processing.

Required information includes:

- Account number.
- Price agreement.
- Rate code.

Only complete and valid requests proceed to the next stage.

---

### EDI processing

Once submitted, the request enters the EDI processing queue.

During EDI processing:

1. The request is added to the EDI schedule.
2. Scheduled EDI services identify pending transactions.
3. The transaction is prepared for outbound generation.
4. Processing logs are updated.

This process is typically automated and requires no manual intervention.

---

### Outbound file generation

After EDI processing begins, the system generates the outbound transaction file.

During outbound generation:

1. An EDI 814 Reinstatement transaction is created.
2. Customer and account information is formatted according to utility requirements.
3. The file is validated.
4. The transaction is transmitted using the configured communication protocol.

The generated transaction notifies the utility that the pending drop should be cancelled.

---

### Utility validation

After receiving the transaction, the utility performs a series of validation checks.

Typical validation activities include:

- Verifying that the account exists.
- Confirming that the account is active.
- Confirming that a drop request is currently pending.
- Verifying the associated rate code.
- Validating the supplier relationship.
- Confirming agreement information.

If validation succeeds, the utility proceeds with reinstatement processing.

---

### Status update

After validation is completed, the utility returns a response.

nGenue updates the transaction status based on the utility response.

| Status | Description |
| --- | --- |
| Accepted | The utility approved the reinstatement request and cancelled the pending drop. Service remains active. |
| Rejected | The utility rejected the reinstatement request. The scheduled drop remains active and continues through the termination process. |
| Awaiting Response | The request has been transmitted and is waiting for utility processing. |

The transaction history is updated automatically when responses are received.

---

## Utility response processing

### Accepted response

An accepted response indicates that:

- The reinstatement request was approved.
- The pending drop was cancelled.
- The customer remains active with the supplier.
- No further action is required.

---

### Rejected response

A rejected response indicates that:

- The utility could not process the request.
- Validation requirements were not satisfied.
- The pending drop remains active.
- Additional investigation may be required.

---

### Awaiting response

An awaiting response status indicates that:

- The utility has not yet completed processing.
- The request remains under review.
- Final disposition has not been received.

---

## Common reasons for reinstatement rejection

Utilities may reject reinstatement requests for several reasons.

Common rejection causes include:

- Invalid account number.
- Missing agreement information.
- Invalid rate code.
- Drop request already completed.
- Account no longer eligible for reinstatement.
- Utility validation failures.
- Duplicate reinstatement requests.
- Supplier mismatch.

When a rejection occurs, users should review the transaction details and determine whether a new enrollment or alternative process is required.

---

## Relationship to other EDI transactions

Reinstatement transactions are closely related to customer lifecycle transactions.

Related EDI transactions include:

| Transaction | Purpose |
| --- | --- |
| 814 Enrollment | Establishes supplier service. |
| 814 Change | Updates customer account information. |
| 814 Drop | Schedules supplier service termination. |
| 814 Reinstatement | Cancels a pending drop request. |
| 867 Monthly Usage | Communicates customer usage information. |
| 810 Invoice | Supports billing processes. |

---

## Key points

- Reinstatement transactions use the EDI 814 transaction standard.
- Reinstatement transactions cancel pending drop requests.
- A reinstatement can only occur before the drop is completed.
- Accepted reinstatements prevent service termination.
- Rejected reinstatements allow the scheduled drop to continue.
- Account number, price agreement, and rate code are required for processing.
- Utility validation determines whether reinstatement is approved.
- Reinstatement transactions support customer retention and service continuity.

---

## Summary

The EDI 814 Reinstatement transaction provides a mechanism for cancelling pending service termination requests before they are executed by the utility. By electronically communicating reinstatement requests through standardized EDI processes, nGenue helps suppliers maintain customer relationships, prevent unintended service interruptions, and improve operational efficiency. Through automated validation, transmission, and response processing, reinstatement transactions ensure that service continuity is maintained whenever a pending drop no longer reflects the customer's intent.

---