# Understand EDI message formats and protocols

Electronic Data Interchange (EDI) enables the automated exchange of business information between natural gas suppliers, marketers, Local Distribution Companies (LDCs), utilities, and other trading partners. For EDI transactions to be processed successfully, trading partners must agree on two key components:

- The **message format**, which defines how business information is structured.
- The **communication protocol**, which defines how the information is transmitted between systems.

For example, an enrollment transaction may be formatted as an **X12 814 Enrollment** transaction and transmitted through **SFTP** from a supplier to an LDC. Both the format and protocol must be understood by the receiving system to process the transaction successfully.

In the natural gas industry, message formats and protocols work together to automate customer enrollments, usage reporting, billing, payments, account maintenance, and other critical business processes.

<!-- Add architecture diagram showing Supplier → Protocol → Message Format → LDC -->

---

## Business benefits

Understanding EDI message formats and protocols helps organizations:

- Improve integration between suppliers and LDCs.
- Reduce manual data entry and processing effort.
- Improve transaction accuracy and consistency.
- Support automated customer lifecycle management.
- Accelerate transaction processing times.
- Improve compliance with utility and regulatory requirements.
- Enable secure and reliable data exchange.

---

## Relationship between formats and protocols

A common misconception is that EDI formats and protocols are the same thing. In reality, they serve different purposes.

| Component | Purpose | Example |
| --- | --- | --- |
| Message format | Defines how business data is structured. | X12 814 Enrollment |
| Communication protocol | Defines how the file is transmitted. | SFTP |
| Business transaction | Defines the business event being communicated. | Customer enrollment |

For example:

1. A customer signs up with a supplier.
2. The supplier generates an **814 Enrollment** transaction.
3. The transaction is formatted using **X12**.
4. The file is transmitted to the utility using **SFTP**.
5. The utility processes the enrollment request.
6. The utility returns a **997 Acknowledgement** confirming receipt.

---

## EDI message formats

EDI message formats define how business information is organized within a transaction file. These standards ensure that all trading partners interpret information consistently regardless of the software platform being used.

Message formats typically define:

- Required fields.
- Optional fields.
- Segment structure.
- Validation rules.
- Data types.
- Transaction boundaries.

### X12 format

**ANSI X12** is the most widely used EDI standard in the North American energy industry.

The X12 standard consists of predefined transaction sets that represent specific business events.

Common X12 transactions supported by nGenue include:

| Transaction | Purpose |
| --- | --- |
| 814 | Enrollment, drop, change, reinstatement |
| 810 | Invoice |
| 867 | Usage reporting |
| 820 | Payment and remittance |
| 997 | Acknowledgement |
| 248 | Write-off |

Example:

```text
ISA*00*          *00*          *ZZ*SUPPLIER       *ZZ*LDC            *240101*1200*U*00401*000000001*0*T*>
GS*GE*SUPPLIER*LDC*20240101*1200*1*X*004010
ST*814*0001
```

Benefits of X12 include:

- Industry standard across North America.
- Strong validation controls.
- Broad adoption among utilities and suppliers.
- High degree of automation.
- Regulatory acceptance.

---

### XML format

**Extensible Markup Language (XML)** is a structured format that uses descriptive tags to represent business information.

Unlike X12, XML is human-readable and easier to troubleshoot.

Example:

```xml
<Customer>
    <AccountNumber>123456</AccountNumber>
    <CustomerName>ABC Manufacturing</CustomerName>
</Customer>
```

XML is commonly used for:

- Custom integrations.
- API-based exchanges.
- Utility-specific interfaces.
- Data synchronization activities.

Benefits include:

- Easy to read.
- Easier troubleshooting.
- Flexible structure.
- Strong validation using XML schemas.

---

## Non-EDI formats

Although EDI is the preferred integration method, some trading partners exchange information using non-standardized file formats.

### Delimited files (CSV and Tab-delimited)

Delimited files separate data values using delimiters such as commas or tabs.

Example:

```csv
Account,UsageMonth,Volume
123456,2024-01,1023
123457,2024-01,875
```

These files are commonly used for:

- Monthly usage imports.
- Historical usage imports.
- Billing exports.
- Customer account maintenance.

Benefits include:

- Simple implementation.
- Easy integration.
- Minimal technical requirements.

---

### Excel files (XLS and XLSX)

Excel files are frequently exchanged when business users need to manually review or maintain information.

Common use cases include:

- Billing reports.
- Customer reports.
- Usage analysis.
- Settlement reviews.
- Regulatory reporting.

Benefits include:

- User-friendly format.
- Multiple worksheet support.
- Advanced calculations and formatting.

---

## EDI communication protocols

After a transaction file is created, it must be transmitted to the trading partner.

Communication protocols define how the file is securely exchanged.

Protocols provide:

- Authentication.
- Encryption.
- Delivery confirmation.
- Error handling.
- Data integrity validation.

---

### FTP

**File Transfer Protocol (FTP)** is one of the earliest methods used for exchanging files.

FTP is still used in some legacy environments and internal networks.

Typical uses include:

- Internal data transfers.
- Legacy utility integrations.
- Historical file exchanges.

Limitations include:

- No native encryption.
- Reduced security compared to modern protocols.

---

### SFTP

**Secure File Transfer Protocol (SFTP)** is the most common protocol used for EDI exchanges in the natural gas industry.

SFTP provides:

- End-to-end encryption.
- Secure authentication.
- Data integrity validation.
- Automated file transfers.

Typical uses include:

- Enrollment transactions.
- Usage reporting.
- Billing exchanges.
- Payment processing.
- Regulatory reporting.

Because of its security and automation capabilities, SFTP is generally the preferred protocol for EDI transactions.

---

### Website portals

Some LDCs provide web portals where suppliers can manually upload and download files.

Portal-based exchanges are commonly used when:

- Transaction volume is low.
- Automated integrations are unavailable.
- Manual review is required.

Typical portal functions include:

- Upload files.
- Download files.
- Review transaction status.
- Access transaction history.

---

### Email

Email-based exchanges involve sending structured files as attachments.

This approach is typically used for:

- Exception processing.
- Small-volume transactions.
- Customer-specific reporting.

Although easy to implement, email provides less automation and security than SFTP.

---

## How EDI communication works in nGenue

A typical EDI workflow within nGenue follows these steps:

1. A business event occurs (enrollment, usage reporting, invoice generation, payment processing).
2. nGenue generates the required EDI transaction.
3. The transaction is formatted using the appropriate standard (X12, XML, CSV, etc.).
4. The transaction is transmitted through the configured protocol (typically SFTP).
5. The trading partner validates and processes the file.
6. A response transaction (such as a 997 Acknowledgement) is returned.
7. nGenue updates transaction statuses and processing results.

---

## Key points

- Message formats define how data is structured.
- Communication protocols define how data is transmitted.
- X12 is the primary EDI format used in the natural gas industry.
- XML supports both EDI and custom integrations.
- CSV and Excel formats are commonly used for non-EDI exchanges.
- SFTP is the preferred protocol for secure automated file transfers.
- Most natural gas EDI workflows involve both a format and a protocol.
- nGenue supports multiple formats and communication methods to accommodate utility requirements.

---

## Summary

EDI message formats and communication protocols form the foundation of automated data exchange within the natural gas industry. Message formats such as X12, XML, CSV, and Excel define how business information is structured, while communication protocols such as SFTP, FTP, websites, and email determine how that information is transmitted between trading partners. Together, these technologies enable nGenue to automate enrollments, billing, usage reporting, payments, acknowledgements, and other critical business processes while ensuring secure, reliable, and efficient communication.

---