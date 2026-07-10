# Key EDI transactions supported

**Electronic Data Interchange (EDI)** enables the electronic exchange of business documents between trading partners using standardized transaction formats. Within the natural gas industry, EDI automates critical business processes such as customer enrollment, billing, usage reporting, payment reconciliation, and account maintenance.

**nGenue** supports a comprehensive set of EDI transactions designed specifically for natural gas suppliers, marketers, utilities, and distributors. These transactions help organizations reduce manual effort, improve data accuracy, accelerate processing times, and maintain compliance with industry standards.

The following sections describe the key EDI transaction sets supported within nGenue and their purpose within the natural gas business process.

---

## Business benefits

Using EDI transactions within **nGenue** helps organizations:

- Automate customer enrollment and account maintenance activities.
- Reduce manual processing and data entry errors.
- Improve billing and payment accuracy.
- Accelerate communication between trading partners.
- Support regulatory and industry compliance requirements.
- Improve customer service and operational efficiency.
- Provide reliable and auditable transaction histories.

---

## EDI 814 transactions

**EDI 814** transactions are used to manage customer lifecycle activities such as enrollment, account changes, drops, reinstatements, and future service termination notifications.

These transactions help ensure that customer account information remains accurate and synchronized between suppliers, marketers, and utilities.

| Type | Description |
| --- | --- |
| [Enrollment (814)](./edi_transactions/edi_814/enrollment/understand_enrollment.md) | Used to add new customers to a natural gas service. This transaction is commonly used when a customer selects a new supplier or switches from utility service to a retail natural gas supplier. |
| [Change (814)](./edi_transactions/edi_814/change/understand_change.md) | Used to update existing customer account information, including service address changes, contract modifications, customer information updates, and rate changes. |
| [Drop (814)](./edi_transactions/edi_814/drop/understand.md) | Used to terminate a customer's natural gas service with a supplier. Drops may occur due to customer requests, contract expirations, supplier changes, or non-payment situations. |
| [Reinstatement (814)](./edi_transactions/edi_814/reinstatement/understand_reinstatement.md) | Used to restore service for a customer whose account was previously terminated or dropped. |
| [Advance Notification Drop (814)](./edi_transactions/edi_814/advance_drop/edi_advance_notification_drop.md) | Used to notify trading partners of a future customer service termination before the actual drop date occurs. |

---

## EDI 810 transactions

**EDI 810** transactions are used to exchange invoice and billing information between suppliers, utilities, marketers, and customers.

These transactions help automate invoice generation, delivery, and processing while improving billing accuracy and reducing administrative effort.

| Type | Description |
| --- | --- |
| [Invoice (810)](./edi_transactions/edi_810/edi_invoice_810.md) | Used to electronically exchange billing and invoice information between trading partners. The transaction contains invoice amounts, billing details, charges, taxes, adjustments, and payment-related information. |

---

## EDI 867 transactions

**EDI 867** transactions are used to exchange customer consumption and usage information between trading partners.

These transactions provide the usage data required for billing, forecasting, settlements, reporting, and customer account management.

| Type | Description |
| --- | --- |
| [Monthly Usage (867)](./edi_transactions/edi_867/monthly_867/mu_transactions.md) | Used to communicate monthly natural gas consumption data for a customer or delivery location. This information is commonly used for billing, reporting, and settlement activities. |
| [Historical Usage (867)](./edi_transactions/edi_867/historical_usage_867/hu_transactions.md) | Used to communicate historical consumption information covering prior months or years. Historical usage data supports forecasting, budgeting, customer analysis, and contract evaluations. |

---

## EDI 997 transactions

**EDI 997** transactions are used to acknowledge the receipt and validation of EDI documents exchanged between trading partners.

These transactions help ensure communication integrity by confirming that a transaction was successfully received and processed.

| Type | Description |
| --- | --- |
| [Acknowledgement (997)](./edi_transactions/edi_997/acknowledgment_997.md) | Serves as an electronic receipt confirming that an EDI transaction was received. The transaction also indicates whether the received file passed validation checks or contains processing errors that require correction. |

---

## EDI 248 transactions

**EDI 248** transactions are used to communicate write-off information associated with outstanding balances, receivables, and financial adjustments.

These transactions support accounting and financial management processes by documenting uncollectible amounts and balance adjustments.

| Type | Description |
| --- | --- |
| [Write Off (248)](./edi_transactions/edi_248/edi_writeoff_248_transaction.md) | Used to communicate the write-off of receivables or outstanding balances. Write-offs recognize that a receivable is uncollectible or that an asset has lost value. The transaction supports accounting adjustments and financial reporting requirements. |

---

## EDI 820 transactions

**EDI 820** transactions are used to exchange payment and remittance information between trading partners.

These transactions automate payment processing activities and provide detailed remittance information that helps recipients reconcile incoming payments.

| Type | Description |
| --- | --- |
| [Payment (820)](./edi_transactions/edi_820/payment_820/understand_payment.md) | Used to communicate payment instructions and remittance advice information between a payer and a payee. The transaction contains payment details, invoice references, settlement information, and instructions describing how payments should be applied. |

---

## Key points

- EDI transactions automate communication between natural gas trading partners.
- EDI 814 transactions manage customer enrollment and account maintenance activities.
- EDI 810 transactions support invoice and billing exchanges.
- EDI 867 transactions communicate customer usage and consumption information.
- EDI 997 transactions acknowledge receipt and validation of EDI files.
- EDI 248 transactions support write-off and financial adjustment activities.
- EDI 820 transactions automate payment and remittance processing.
- EDI transactions improve operational efficiency, accuracy, and compliance.

---

## Summary

nGenue supports a comprehensive set of EDI transaction types that automate critical natural gas industry processes, including customer enrollment, account maintenance, billing, usage reporting, payment processing, acknowledgements, and financial adjustments. By using standardized EDI transactions, organizations can improve communication between trading partners, reduce manual processing effort, improve data accuracy, and support efficient end-to-end business operations.

---
