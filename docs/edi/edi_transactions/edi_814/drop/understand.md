# Understand Drop transactions (814)

A **Drop (814)** transaction is an Electronic Data Interchange (EDI) transaction used to terminate a customer's service relationship with a natural gas supplier through a Local Distribution Company (LDC). It serves as the formal notification that a customer should no longer receive supply service from the current supplier after a specified effective date.

Drop transactions are commonly initiated when a customer switches suppliers, cancels service, relocates, reaches the end of a contract term, or when a utility requires supplier service termination for operational or regulatory reasons. By using the industry-standard **EDI 814 Drop** transaction, suppliers and utilities can communicate service termination requests electronically, ensuring consistency, accuracy, and compliance throughout the customer lifecycle.

Within **nGenue**, drop transactions are generated, transmitted, tracked, and processed through a structured EDI workflow that manages both outbound requests and inbound utility responses.

<!-- Add EDI 814 Drop Transaction Workflow Diagram -->

---

## Business benefits

Using EDI 814 drop transactions helps organizations:

- Automate customer service termination processes.
- Reduce manual communication with utilities.
- Maintain accurate customer account records.
- Prevent billing for inactive customers.
- Support supplier switching activities.
- Improve transaction tracking and auditing.
- Ensure compliance with utility and regulatory requirements.
- Reduce operational errors associated with manual account termination.

---

## When are drop transactions used?

Drop transactions are commonly used when:

- A customer switches to a different supplier.
- A customer cancels service.
- A customer relocates to a different service location.
- A contract reaches its expiration date.
- Service is terminated due to business requirements.
- Utility-specific termination conditions occur.
- Customer accounts become inactive.

These transactions ensure that supplier records and utility records remain synchronized throughout the termination process.

---

## Key participants in the drop process

Several parties participate in a drop transaction workflow.

| Participant | Responsibility |
| --- | --- |
| End User | Requests service termination or selects a new supplier. |
| Supplier / Marketer | Creates and submits the drop request. |
| Local Distribution Company (LDC) | Reviews, validates, and processes the drop request. |
| nGenue | Generates, transmits, tracks, and manages EDI 814 drop transactions. |

---

## Information required before submitting a drop request

Before a drop transaction can be submitted successfully, certain information must be available and validated.

### Customer account number

The customer account number uniquely identifies the account that will be dropped.

The account number:

- Identifies the customer within the utility system.
- Links the drop request to the correct account.
- Enables accurate termination processing.

Invalid account numbers commonly result in transaction rejection.

---

### Service address

The service address identifies the physical location associated with the account.

Utilities use this information to:

- Validate the service location.
- Confirm customer eligibility.
- Verify account ownership.

---

### Rate code

The rate code identifies the pricing classification associated with the customer account.

Utilities may use the rate code to:

- Validate service eligibility.
- Verify account information.
- Confirm active service arrangements.

---

### Contract reference

Contract information may be required to:

- Validate supplier-customer relationships.
- Confirm contract termination eligibility.
- Support utility processing requirements.

---

## Drop transaction workflow

The EDI 814 drop process follows a structured workflow between the supplier and utility.

1. A service termination event occurs.
2. Customer account information is validated.
3. A drop request is created.
4. nGenue generates an EDI 814 Drop transaction.
5. The transaction is transmitted to the utility.
6. The utility validates the request.
7. The utility sends an acceptance, rejection, or pending response.
8. nGenue processes the response.
9. Customer service status is updated accordingly.
10. Historical transaction records are retained for auditing purposes.

---

## Methods of initiating a drop request

Drop requests can be initiated in multiple ways.

### Manual initiation

A user manually submits the drop request through the application.

This method is commonly used when:

- Customers request service cancellation.
- Customer service representatives process account terminations.
- Business users manually manage supplier switching activities.

Typical manual process:

1. Locate the customer account.
2. Select the facility associated with the service.
3. Create the drop request.
4. Review and validate account information.
5. Submit the EDI transaction.

---

### Automated initiation

The system can automatically generate drop requests based on predefined business events.

Common automated triggers include:

- Contract expiration.
- Supplier switching events.
- Utility-generated requests.
- Customer account closures.
- Automated lifecycle management processes.

Automated processing helps reduce manual effort and improves transaction consistency.

---

## Utility response processing

After a drop request is submitted, the utility reviews the transaction and returns a response.

The response determines whether the drop request can proceed.

### Accepted

An **Accepted** status indicates that:

- The utility approved the request.
- The customer will be removed from supplier service.
- Service termination will occur according to utility processing schedules.

---

### Rejected

A **Rejected** status indicates that:

- The utility could not process the request.
- Errors or validation issues exist.
- Corrections are required before resubmission.

Rejected transactions remain available for review and correction.

---

### Pending

A **Pending** status indicates that:

- The utility has received the request.
- Additional review or processing is required.
- A final response has not yet been issued.

---

## Outbound and inbound processing

### Outbound process

The outbound process begins when the supplier submits a drop request.

During outbound processing:

1. Customer information is validated.
2. The EDI 814 Drop transaction is generated.
3. The transaction is formatted according to utility requirements.
4. The file is transmitted to the utility.
5. Transaction status is updated for monitoring purposes.

---

### Inbound process

The inbound process begins when the utility returns a response.

During inbound processing:

1. The utility response is received.
2. The response is validated.
3. Status information is processed.
4. Customer records are updated.
5. Tasks are generated for rejected transactions.
6. Transaction history is updated.

---

## Purpose of drop transactions

Drop transactions play a critical role in customer lifecycle management.

### Maintaining accurate customer records

Drop transactions ensure that customer accounts are removed from active supplier service when appropriate.

This helps:

- Maintain accurate account information.
- Reduce data inconsistencies.
- Improve operational reporting.

---

### Preventing unauthorized activity

Service termination prevents additional transactions from being processed against inactive accounts.

This helps:

- Prevent incorrect billing.
- Avoid unauthorized service activity.
- Reduce operational risk.

---

### Supporting regulatory compliance

Utilities often require service termination requests to be submitted using standardized EDI transactions.

This helps organizations:

- Comply with utility requirements.
- Meet regulatory obligations.
- Maintain auditable transaction records.

---

### Enabling supplier switching

Drop transactions support competitive energy markets by facilitating supplier changes.

This helps:

- Prevent service overlap.
- Improve customer experience.
- Ensure smooth supplier transitions.

---

## Common reasons for drop transaction rejection

Utilities may reject drop requests for several reasons.

Common rejection causes include:

- Invalid account number.
- Incorrect service address.
- Customer account not found.
- Account already terminated.
- Invalid supplier information.
- Pending account activities preventing termination.
- Utility-specific validation failures.
- Duplicate drop requests.

Rejected requests must be reviewed, corrected, and resubmitted when necessary.

---

## Relationship to other EDI transactions

Drop transactions are one component of the customer lifecycle.

Related EDI transactions include:

| Transaction | Purpose |
| --- | --- |
| 814 Enrollment | Establishes supplier service. |
| 814 Change | Updates customer account information. |
| 814 Drop | Terminates supplier service. |
| 814 Reinstatement | Restores previously terminated service. |
| 867 Monthly Usage | Provides customer consumption information. |
| 810 Invoice | Supports customer billing activities. |
| 820 Payment | Supports payment and remittance processing. |

---

## Key points

- Drop transactions use the EDI 814 transaction standard.
- Drop transactions terminate supplier service for a customer account.
- Requests can be initiated manually or automatically.
- Utilities validate all drop requests before approval.
- Accepted transactions result in customer service termination.
- Rejected transactions require correction and resubmission.
- Drop transactions support supplier switching and contract termination activities.
- Historical transaction records remain available for auditing and reporting.

---

## Summary

The EDI 814 Drop transaction is used to electronically terminate supplier service for a customer account through a Local Distribution Company. By automating service termination requests, nGenue helps organizations maintain accurate customer records, prevent unauthorized activity, support supplier switching, and comply with utility requirements. Through structured outbound and inbound processing, drop transactions provide a reliable and auditable mechanism for managing customer service terminations throughout the natural gas customer lifecycle.

---