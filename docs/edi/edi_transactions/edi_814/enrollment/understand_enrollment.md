# Understand Enrollment (814) transactions

An **Enrollment (814)** transaction is an Electronic Data Interchange (EDI) transaction used to establish natural gas service for a customer with a supplier through a Local Distribution Company (LDC). It is one of the most common EDI transactions used within deregulated energy markets and serves as the formal request to begin supplying natural gas to an end user.

The enrollment process allows suppliers and utilities to exchange customer information electronically using the industry-standard **EDI 814 transaction set**. By automating this communication, organizations can eliminate manual paperwork, improve processing accuracy, reduce delays, and accelerate customer onboarding.

Within **nGenue**, enrollment transactions are used to submit customer enrollment requests, track enrollment status, receive utility responses, and manage the complete enrollment lifecycle from submission through acceptance.

---

## Business benefits

Using EDI 814 enrollment transactions helps organizations:

- Automate customer onboarding processes.
- Reduce manual data entry and processing errors.
- Improve communication between suppliers and utilities.
- Accelerate service activation.
- Improve visibility into enrollment status.
- Maintain compliance with utility requirements.
- Create an auditable record of enrollment activities.

---

## Key participants in the enrollment process

Several parties participate in an enrollment transaction.

| Participant | Responsibility |
| --- | --- |
| Customer (End User) | Selects a supplier and authorizes service enrollment. |
| Supplier / Marketer | Creates and submits the enrollment request. |
| Local Distribution Company (LDC) | Reviews and validates the enrollment request. |
| nGenue | Generates, transmits, tracks, and manages enrollment transactions. |

---

## Enrollment transaction workflow

The enrollment process follows a series of validation and communication steps between the supplier and the LDC.

1. A prospect is converted into an end user.
2. Required customer and facility information is configured.
3. An enrollment request is generated.
4. nGenue creates an EDI 814 Enrollment transaction.
5. The transaction is transmitted to the LDC.
6. The LDC validates the enrollment request.
7. The LDC responds with an acceptance, rejection, or pending status.
8. nGenue updates the enrollment status based on the response.
9. Service activation occurs according to utility schedules and enrollment rules.

---

## How enrollment transactions are initiated

Enrollment transactions can be initiated in two ways within nGenue.

### Automatic enrollment

During the **Create End User** process, users can enable the **Requires Enrollment** option.

When this option is selected:

- The enrollment request is automatically generated.
- An EDI 814 Enrollment transaction is created.
- The enrollment enters the utility submission process.
- Users do not need to manually create a separate enrollment request.

This method is commonly used for new customer acquisitions.

---

### Manual enrollment

If the **Requires Enrollment** option is not selected during end user prospect conversion, enrollment can be initiated later.

Users can:

- Open the **Facility** screen.
- Select the required facility.
- Create the enrollment request manually.
- Submit the enrollment to the utility.

This method is commonly used when enrollment information is not available during initial customer setup.

---

## Information required before enrollment

Before an enrollment transaction can be submitted, certain information must be configured correctly.

### Customer account number

The customer account number uniquely identifies the account within the utility system.

The account number:

- Links the enrollment request to the utility account.
- Identifies the customer receiving service.
- Is validated by the LDC during processing.

Incorrect account numbers are one of the most common causes of enrollment rejection.

---

### Rate code or price

The rate code determines the pricing structure associated with the customer.

The selected rate:

- Determines billing calculations.
- Identifies the service classification.
- Must match utility requirements.

Invalid rate information may cause enrollment failures.

---

### Meter Read Cycle (MRC)

The Meter Read Cycle identifies when the utility reads customer consumption.

The meter read cycle:

- Determines enrollment timing.
- Impacts service start dates.
- Is maintained within LDC configuration records.

---

### Customer address

The service address identifies the physical location receiving natural gas service.

Utilities use the address to:

- Validate customer eligibility.
- Confirm service territory.
- Associate the account with the correct facility.

Incomplete or inaccurate addresses may result in enrollment rejection.

---

## Enrollment statuses

After submission, enrollment transactions typically progress through several statuses.

| Status | Description |
| --- | --- |
| Pending | Enrollment has been created but not yet processed by the utility. |
| Submitted | Enrollment has been transmitted to the utility. |
| Accepted | The utility has approved the enrollment request. |
| Rejected | The utility has rejected the enrollment request. |
| Cancelled | The enrollment request was cancelled before completion. |
| Completed | Service activation has been successfully completed. |

---

## Common reasons for enrollment rejection

Utilities may reject enrollment transactions for a variety of reasons.

Common rejection reasons include:

- Invalid customer account number.
- Incorrect service address.
- Invalid rate code.
- Missing required customer information.
- Account already enrolled with another supplier.
- Service location not eligible for enrollment.
- Enrollment submitted outside allowable enrollment windows.
- Utility validation failures.

When an enrollment is rejected, the supplier must correct the issue and resubmit the transaction.

---

## Relationship to other EDI transactions

Enrollment transactions are often the first transaction in the customer lifecycle.

After enrollment is completed, additional EDI transactions may occur:

| Transaction | Purpose |
| --- | --- |
| 814 Change | Updates customer account information. |
| 814 Drop | Terminates supplier service. |
| 814 Reinstatement | Restores previously terminated service. |
| 867 Monthly Usage | Provides consumption information. |
| 810 Invoice | Supports billing processes. |
| 820 Payment | Supports payment processing. |

---

## Key points

- Enrollment transactions use the EDI 814 transaction standard.
- Enrollment establishes supplier service for a customer.
- Utilities validate all enrollment requests before approval.
- Enrollment can be initiated automatically or manually in nGenue.
- Customer account information must be accurate before submission.
- Enrollment status tracking provides visibility throughout the onboarding process.
- Rejected enrollments must be corrected and resubmitted.

---

## Summary

The Enrollment (814) transaction is the foundation of the customer onboarding process within the natural gas industry. It enables suppliers to electronically submit service requests to utilities using standardized EDI communications. By automating enrollment processing, nGenue helps organizations improve onboarding efficiency, reduce manual effort, improve data accuracy, and provide greater visibility into customer enrollment activities from submission through service activation.

---