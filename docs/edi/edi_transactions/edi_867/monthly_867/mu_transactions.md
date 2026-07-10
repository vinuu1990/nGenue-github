# Understand Monthly Usage transactions (867)

A **Monthly Usage (867)** transaction is an Electronic Data Interchange (EDI) transaction used to communicate customer consumption data from a Local Distribution Company (LDC) to a supplier. The transaction contains detailed meter reading information collected during a specific **Meter Read Cycle (MRC)** and serves as the primary source of consumption data used for billing, forecasting, reporting, and operational analysis.

Within **nGenue**, the **867 Monthly Usage** transaction is received as an inbound EDI file from the LDC. The transaction provides verified usage information for customer facilities and updates historical consumption records maintained within the application.

The **867 Monthly Usage** transaction is part of the ANSI X12 EDI standard and typically includes:

* Meter identifiers associated with customer facilities.
* Meter read dates and read types.
* Consumption quantities and units of measurement.
* Service agreement information.
* Rate code information.
* Utility-specific account and billing metadata.

This information becomes part of the facility's historical usage profile and supports downstream processes such as billing, invoicing, forecasting, and regulatory reporting.

<!-- Add EDI 867 Monthly Usage Workflow Diagram -->

---

## Business benefits

Using EDI 867 Monthly Usage transactions helps organizations:

* Automate the collection of customer consumption data.
* Improve billing accuracy.
* Maintain reliable historical usage records.
* Support forecasting and demand planning activities.
* Improve regulatory reporting accuracy.
* Reduce manual meter data entry.
* Improve data consistency between suppliers and utilities.
* Maintain auditable usage histories.

---

## 867 Monthly Usage transaction workflow

The **867 Monthly Usage** process follows a structured workflow that includes file receipt, validation, data extraction, database updates, exception handling, archival, and acknowledgement processing.

The process typically follows these steps:

1. The LDC generates and transmits an **867 Monthly Usage** file.
2. The EDI service retrieves the inbound file.
3. The file is decrypted and validated.
4. Usage information is extracted and mapped to facility records.
5. Monthly usage information is stored in the database.
6. Quality checks and validation rules are applied.
7. Any discrepancies are logged and assigned for review.
8. The processed file is archived.
9. A **997 Functional Acknowledgement** is generated and transmitted back to the LDC.

This workflow ensures that consumption data is processed consistently and accurately.

---

### File receipt and retrieval

The process begins when the LDC sends an **867 Monthly Usage** transaction according to its configured meter read schedule.

During file receipt:

1. The utility generates the EDI X12 867 transaction.
2. The file is transmitted through the configured communication channel.
3. The file is placed in the inbound processing location.
4. The EDI service automatically retrieves the file for processing.

This automated retrieval process ensures that monthly usage information is available for processing as soon as it is received.

---

### Decryption, validation, and data extraction

After the file is received, the system performs a series of validation and extraction activities.

#### Decryption and validation

During validation:

1. The file is decrypted using the configured security settings.
2. The EDI transaction structure is validated.
3. Required EDI segments are verified.
4. Transaction integrity checks are performed.

Typical validation includes:

* ISA segment validation.
* GS segment validation.
* ST segment validation.
* SE segment validation.
* Utility-specific business rule validation.

---

#### Data extraction

After successful validation:

1. Meter read information is extracted.
2. Consumption values are parsed.
3. Read dates are identified.
4. Usage information is mapped to the appropriate facility records.

The extracted information is prepared for database processing.

---

### Database update and archival

After usage information is extracted, the system updates facility consumption records.

During database processing:

1. Monthly usage records are inserted or updated.
2. Facility history records are refreshed.
3. Consumption information is associated with the correct billing period.
4. Historical usage profiles are updated.

The system may also identify issues such as:

* Missing consumption data.
* Invalid units of measure.
* Duplicate usage records.
* Missing facility references.

After processing is completed:

1. The transaction is marked as processed.
2. The original file is archived.
3. Processing history is retained for auditing purposes.

Archiving ensures that original transaction files remain available for future investigation and compliance reviews.

---

### Data verification and exception handling

After database updates are completed, the system performs additional quality checks.

Validation activities may include:

* Historical usage comparisons.
* Consumption threshold validation.
* Facility-level validation checks.
* Utility metadata verification.
* Meter read consistency checks.

When validation issues are detected:

* An **Activity Log** entry is created.
* A review **Task** is generated.
* Users can investigate and resolve the issue.
* Processing history is retained for troubleshooting.

This exception management process helps maintain high-quality consumption data.

---

### Outbound 997 acknowledgement

After processing is completed, nGenue generates an outbound **997 Functional Acknowledgement** transaction.

The acknowledgement confirms:

* Receipt of the 867 transaction.
* Successful EDI validation.
* Acceptance or rejection of the transaction for processing.

The acknowledgement is then transmitted back to the LDC through the configured communication channel.

The **997 Functional Acknowledgement** helps close the communication loop by confirming that the usage transaction was received and processed successfully.

For additional information, see [**Acknowledgement (997)**](../../edi_997/acknowledgment_997.md).

---

## Transaction outcomes

After processing is completed:

* Monthly usage information is stored in the database.
* Facility consumption histories are updated.
* Billing processes receive updated consumption data.
* Forecasting and reporting activities can use current usage information.
* Validation issues are routed for review.
* Original files are archived for auditing purposes.
* Acknowledgements are returned to the utility.

These outcomes help ensure accurate and timely consumption management across the application.

---

## Related EDI transactions

Monthly usage processing depends on several related EDI transactions.

| Transaction         | Purpose                                                          |
| ------------------- | ---------------------------------------------------------------- |
| 867 Monthly Usage   | Communicates customer consumption and meter reading information. |
| 810 Invoice         | Uses consumption information to support billing activities.      |
| 820 Payment         | Communicates payment and remittance information.                 |
| 997 Acknowledgement | Confirms receipt of EDI transactions.                            |

---

## Key points

* Monthly Usage transactions use the EDI 867 transaction standard.
* The utility sends the 867 transaction as an inbound EDI file.
* The transaction contains customer consumption and meter reading information.
* Usage information is mapped to facility history records.
* Consumption data supports billing, forecasting, and reporting activities.
* Validation checks help ensure data quality and consistency.
* Activity Log entries and Tasks are created when exceptions occur.
* A 997 Functional Acknowledgement is generated after successful processing.
* All processed files are archived for auditing and compliance purposes.

---

## Summary

The EDI 867 Monthly Usage transaction provides a standardized method for communicating customer consumption information from utilities to suppliers. Within nGenue, monthly usage files are automatically received, validated, processed, and stored to maintain accurate facility consumption histories. By automating data extraction, validation, exception handling, archival, and acknowledgement processing, the 867 transaction helps organizations improve billing accuracy, support forecasting activities, maintain regulatory compliance, and ensure reliable communication between suppliers and utilities.

---
