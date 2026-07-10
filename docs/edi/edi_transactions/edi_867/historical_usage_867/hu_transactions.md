# Understand Historical Usage transactions (867)

A **Historical Usage (867)** transaction is an Electronic Data Interchange (EDI) transaction used to obtain past consumption data for a customer facility from a Local Distribution Company (LDC). The transaction provides historical meter readings and usage information that suppliers can use for customer analysis, pricing, forecasting, budgeting, and contract evaluation.

Within **nGenue**, Historical Usage transactions are typically requested when historical consumption information is not already available in the system. Once requested, the utility provides the historical usage data through an **867 Historical Usage** transaction, allowing the application to update facility consumption records with verified utility data.

Historical usage information is commonly used during customer acquisition, contract pricing, usage analysis, and forecasting activities because it provides visibility into a facility's past consumption patterns.

<!-- Add Historical Usage (867) Workflow Diagram -->

---

## Business benefits

Using Historical Usage (867) transactions helps organizations:

* Obtain verified utility consumption history.
* Improve contract pricing accuracy.
* Support forecasting and budgeting activities.
* Analyze customer consumption trends.
* Improve proposal and quote accuracy.
* Reduce manual collection of usage information.
* Support regulatory and reporting requirements.
* Maintain accurate facility consumption records.

---

## When are Historical Usage transactions used?

Historical Usage requests are commonly initiated when:

* A new prospect is being evaluated.
* A customer requests pricing proposals.
* Historical consumption data is unavailable.
* Contract negotiations require usage analysis.
* Budgeting and forecasting activities are being performed.
* Customer consumption trends need to be reviewed.

The transaction allows suppliers to obtain utility-verified consumption information without requiring customers to manually provide historical bills or usage records.

Unlike **Monthly Usage (867)** transactions, which provide current billing-period consumption information, Historical Usage transactions provide prior usage periods that can be used for analysis and planning purposes.

---

## Historical Usage transaction processing

The Historical Usage process follows a structured request-and-response workflow between the supplier and the utility. Historical usage requests are transmitted to the utility through the EDI framework, and the resulting usage data is returned through a Historical Usage (867) transaction.

### Outbound process (Supplier to Utility)

The outbound process begins when a Historical Usage request is submitted.

1. The request is added to the **EDI Schedule**.
2. The **EDI service** processes the request at the scheduled time.
3. The system generates an outbound file in the configured format.
4. The outbound file is transmitted to the utility through the configured communication method.
5. Depending on utility requirements, the file may be transmitted using:
    - **Utility FTP**
    - **Utility website upload**
6. The system creates an **Activity Log** entry for tracking purposes.
7. The transaction becomes visible in:
    - **Pending EDI Actions**
    - **Activity Log**

Once transmitted, the request remains in an awaiting status until a utility response is received.

---

### Inbound process (Utility to Supplier)

After receiving the request, the utility processes and returns an inbound response indicating whether the request has been accepted or rejected.

During inbound processing:

1. The utility sends an inbound **814 response** transaction.
2. The EDI service retrieves the file from the configured communication location.
3. The file is decrypted and validated.
4. The system evaluates the response.

If the request is accepted:

- The **Historical Usage** status is updated to **Accepted**.
- The system begins waiting for the inbound **867 Historical Usage** file containing the requested usage information.

If the request is rejected:

- Rejection information is recorded in the **Activity Log**.
- A review task is created for investigation.
- Users can review the rejection details and take corrective action.

After processing is completed, the inbound files are archived for auditing and compliance purposes.

---

### Handling Historical Usage 867 file

After a request has been accepted, the utility sends an inbound **867 Historical Usage** transaction containing the requested consumption information.

The system processes the file by:

1. Retrieving the inbound 867 file.
2. Decrypting and validating the transaction.
3. Extracting the historical usage information.
4. Updating facility consumption history records.
5. Updating the **Monthly Usage** screen with the source identified as **History**.

If processing succeeds:

- The **Activity Log** records successful processing.
- The **Facility** screen updates the EDI status to **Accepted**.
- Historical usage information becomes available for reporting, forecasting, pricing, and analysis.

If processing fails:

- The **Activity Log** records the processing error.
- A review task is created.
- The file remains available for troubleshooting and reprocessing if required.

All successfully processed files are archived to support auditing, compliance, and historical transaction tracking.

---

## Transaction outcomes

After successful processing:

* Historical usage records are stored in the database.
* Facility consumption history is updated.
* Usage information becomes available for analysis.
* Forecasting activities can use verified utility data.
* Pricing and quoting processes gain access to historical consumption patterns.
* Transaction history is retained for auditing purposes.

If processing fails:

* Errors are recorded.
* Tasks are generated for review.
* Original files remain archived for investigation.

---

## Related EDI transactions

Historical Usage processing relies on several related EDI transactions.

| Transaction          | Purpose                                                  |
| -------------------- | -------------------------------------------------------- |
| 867 Historical Usage | Provides historical consumption information.             |
| 867 Monthly Usage    | Provides current billing-period consumption information. |
| 997 Acknowledgement  | Confirms receipt of EDI files.                           |
| 810 Invoice          | Uses consumption information for billing activities.     |

---

## Key points

* Historical Usage transactions use the EDI 867 transaction standard.
* Historical Usage data is requested from the utility when past consumption information is required.
* Historical Usage transactions are commonly used for pricing, forecasting, and customer analysis.
* Utilities return historical consumption information through an inbound 867 transaction.
* Accepted requests result in facility consumption history updates.
* Rejected requests generate activity records and review tasks.
* Historical usage information supports accurate forecasting and contract evaluation.
* All processed files are archived for auditing and compliance purposes.

---

## Summary

The Historical Usage (867) transaction provides a standardized method for obtaining past customer consumption information from utilities. Within nGenue, Historical Usage requests are submitted through the EDI framework and processed through a structured outbound and inbound workflow. Once received, historical consumption data is validated, stored, and associated with the appropriate facility records, enabling accurate forecasting, pricing, reporting, and customer analysis. By automating the collection and processing of historical usage information, nGenue helps organizations improve decision-making while maintaining accurate and auditable consumption histories.

---