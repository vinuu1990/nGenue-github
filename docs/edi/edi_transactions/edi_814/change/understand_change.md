# Understand Change transactions (814)

A **Change (814)** transaction is an Electronic Data Interchange (EDI) transaction used to communicate updates to an existing customer account between a supplier and a Local Distribution Company (LDC). Unlike an enrollment transaction, which establishes service, a change transaction modifies information associated with an active customer account after service has already been established.

Change transactions allow suppliers and utilities to maintain synchronized customer information by electronically exchanging updates related to billing arrangements, rate codes, commodity pricing, tax exemptions, and other account-specific information. By automating these updates through EDI, organizations can reduce manual processing, improve data accuracy, and ensure that customer records remain consistent across systems.

Within **nGenue**, change transactions are processed using the industry-standard **EDI 814 Change** transaction set. The system generates outbound change requests, transmits them to the utility, receives utility responses, and automatically applies approved changes or creates review tasks when exceptions occur.

<!-- Add Change Transaction Workflow Diagram -->

---

## Business benefits

Using EDI 814 change transactions helps organizations:

- Maintain accurate customer account information.
- Automate account maintenance activities.
- Reduce manual communication with utilities.
- Improve billing accuracy.
- Ensure pricing updates are communicated efficiently.
- Support tax exemption management.
- Improve auditability and transaction tracking.
- Reduce processing delays and administrative effort.

---

## When are change transactions used?

Change transactions are commonly used when:

- A customer moves to a different pricing plan.
- Billing arrangements change.
- A contract amendment requires a new commodity price.
- Tax exemption status changes.
- Customer account information requires correction.
- Utility-specific account maintenance updates are required.

These changes help ensure that customer information remains accurate across both supplier and utility systems.

---

## Key participants in the change process

Several parties participate in a change transaction workflow.

| Participant | Responsibility |
| --- | --- |
| End User | Requests or authorizes account changes. |
| Supplier / Marketer | Creates and submits the change request. |
| Local Distribution Company (LDC) | Reviews and validates the requested changes. |
| nGenue | Generates, transmits, tracks, and processes EDI 814 change transactions. |

---

## Information required before submitting a change request

Before a change transaction can be submitted successfully, certain information must be available and validated.

### Valid account number

The customer account number identifies the account being updated.

The account number:

- Links the request to the correct customer account.
- Allows the utility to locate the account.
- Ensures updates are applied to the intended service location.

Incorrect account numbers commonly result in transaction rejection.

---

### Updated customer information

Any information being modified should first be updated within the application before the change request is submitted.

This ensures that:

- The outbound EDI transaction contains the correct information.
- Internal records remain synchronized with utility records.
- Audit and reporting information remains accurate.

---

### Active customer account

The account must generally be active within both the supplier and utility systems before a change transaction can be processed successfully.

---

## Change transaction workflow

The EDI 814 change process follows a structured workflow between the supplier and the utility.

1. A change is identified for an active customer account.
2. The required updates are entered in the application.
3. A change transaction is initiated.
4. nGenue generates an EDI 814 Change transaction.
5. The transaction is transmitted to the utility.
6. The utility validates the request.
7. The utility sends a response indicating acceptance or rejection.
8. nGenue processes the response.
9. Approved changes are applied automatically.
10. Rejected changes generate review tasks for user action.

---

## Types of change requests

nGenue supports several types of EDI 814 change transactions.

### Change bill type

The **Change Bill Type** transaction updates the billing arrangement associated with a customer account.

This transaction is commonly used when:

- Billing responsibility changes.
- Utility billing arrangements are modified.
- Supplier billing processes are updated.

For configuration details, see [**Change bill type**](./change_bill_type.md).

---

### Change rate code

The **Change Rate Code** transaction updates the utility rate code associated with a customer account.

Rate code changes may be required when:

- Customers move to a different service classification.
- Pricing programs change.
- Utility tariff classifications are updated.

For configuration details, see [**Change rate code**](./change_rate_code.md).

---

### Change commodity price

The **Change Commodity Price** transaction communicates commodity pricing updates to the utility.

Commodity price changes are commonly associated with:

- Contract amendments.
- Pricing renegotiations.
- Market-based pricing updates.
- New pricing agreements.

For configuration details, see [**Change commodity price**](./change_commodity_price.md).

---

### Change customer tax rate

The **Change Customer Tax Rate** transaction updates customer tax information maintained by the utility.

This transaction may be required when:

- Tax exemption certificates are issued.
- Tax exemption certificates expire.
- Tax classifications change.
- Regulatory requirements are updated.

For configuration details, see [**Change customer tax rate**](./change_customer_tax_rate.md).

---

### Change account number

The **Change Account Number** transaction processes utility-initiated account number updates.

These updates typically occur when:

- Utilities restructure account numbering systems.
- Customer accounts are consolidated.
- Utility account maintenance activities require account reassignment.

Unlike most change transactions, account number changes are commonly initiated by the utility and received as inbound EDI transactions.

For configuration details, see [**Change account number**](./change_account_number.md).

---

## Utility response processing

After a change request is submitted, the utility evaluates the request and returns a response transaction.

The response typically indicates one of the following outcomes:

| Status | Description |
| --- | --- |
| Accepted | The requested change was approved and applied by the utility. |
| Rejected | The utility rejected the requested change. |
| Pending | The utility is still reviewing the request. |
| Completed | The requested change has been fully processed. |

The response status determines how nGenue proceeds with transaction processing.

---

## Outbound and inbound processing

### Outbound process

The outbound process begins when the supplier submits a change request.

During outbound processing:

1. The requested changes are validated.
2. nGenue generates the EDI 814 Change transaction.
3. The transaction is formatted according to utility requirements.
4. The transaction is transmitted to the utility.
5. The transaction status is updated for tracking purposes.

For additional information, see [**Outbound process**](./outbound_and_inbound.md).

---

### Inbound process

The inbound process begins when the utility returns a response.

During inbound processing:

1. The utility response is received.
2. The response is validated.
3. nGenue evaluates the response status.
4. Approved changes are applied automatically.
5. Rejected transactions generate review tasks.
6. Transaction history is updated for auditing purposes.

For additional information, see [**Inbound process**](./outbound_and_inbound.md).

---

## Common reasons for change transaction rejection

Utilities may reject change requests for several reasons.

Common rejection causes include:

- Invalid account number.
- Missing required information.
- Invalid rate code.
- Invalid pricing information.
- Tax exemption validation failures.
- Customer account not eligible for modification.
- Utility-specific validation errors.
- Duplicate change requests.

When a rejection occurs, nGenue creates a task that allows users to investigate and resolve the issue before resubmission.

---

## Relationship to other EDI transactions

Change transactions are part of the overall customer lifecycle.

They commonly occur after successful enrollment and before account termination.

Related EDI transactions include:

| Transaction | Purpose |
| --- | --- |
| 814 Enrollment | Establishes supplier service. |
| 814 Change | Updates customer account information. |
| 814 Drop | Terminates supplier service. |
| 814 Reinstatement | Restores previously terminated service. |
| 867 Monthly Usage | Communicates customer consumption information. |
| 810 Invoice | Supports customer billing activities. |

---

## Key points

- Change transactions use the EDI 814 Change transaction set.
- Change transactions update information for active customer accounts.
- Utilities validate all requested changes before approval.
- Multiple change types are supported within nGenue.
- Approved changes are applied automatically.
- Rejected changes generate review tasks for investigation.
- Change transactions help maintain synchronization between supplier and utility systems.
- Accurate customer information reduces transaction rejection rates.

---

## Summary

The EDI 814 Change transaction enables suppliers and utilities to maintain accurate customer account information throughout the customer lifecycle. By automating updates to billing arrangements, rate codes, commodity pricing, tax exemptions, and account information, nGenue helps organizations reduce manual effort, improve data accuracy, and ensure that supplier and utility systems remain synchronized. Automated response processing further improves operational efficiency by applying approved changes and generating tasks for rejected transactions that require review.

---