# Understanding EDI transaction error handling and resolution

During [**Electronic Data Interchange (EDI)**](../index.md) processing, transactions may occasionally fail due to invalid data, missing information, utility validation rules, configuration issues, communication failures, or business rule violations. When a transaction is rejected, it must be reviewed, corrected, and reprocessed to ensure successful communication between the marketer and the utility.

The application provides visibility into both successful and failed EDI transactions through automated email notifications, **Task Manager**, **EDI Session History**, and **EDI Schedule** records. These tools help users identify the cause of transaction failures, investigate rejection details, and take corrective actions to restore normal processing.

Effective EDI error handling helps maintain data accuracy, improve transaction success rates, reduce processing delays, and ensure reliable exchange of information between utilities and marketers.

---

## How EDI transaction error handling works

When an EDI transaction is submitted, it follows the standard outbound and inbound processing workflow. If the utility accepts the transaction, processing continues normally. If the utility rejects the transaction, the system records the rejection details and generates notifications for review.

The error handling process typically includes:

1. Transaction rejection by the utility.
2. Automatic creation of error records and notifications.
3. Review of rejection details.
4. Correction of invalid data or configuration issues.
5. Reprocessing of the failed transaction.
6. Monitoring of the updated transaction status.

This process ensures that failed transactions can be corrected and successfully resubmitted without requiring the entire transaction workflow to be recreated.

---

## Sources of EDI transaction errors

EDI transaction failures can occur for various reasons, including:

- Invalid account numbers.
- Missing customer information.
- Incorrect rate codes.
- Invalid bill types.
- Incorrect commodity pricing.
- Invalid tax rates.
- Enrollment configuration issues.
- Utility-specific validation failures.
- Missing mandatory fields.
- Communication or file transmission failures.
- Business rule violations enforced by the utility.

Identifying the root cause of the rejection is the first step toward successful resolution.

---

## Reviewing EDI transaction errors

When a utility rejects a transaction after submission:

1. The rejection is recorded in the **Task Manager**.
2. The rejection is recorded in **EDI Session History**.
3. Automated email notifications are generated.
4. The utility-provided rejection reason is stored with the transaction.

Users should review:

- Transaction type.
- Rejection reason.
- Error description.
- Processing status.
- Transaction date and time.
- Utility response details.

The rejection information helps users identify the exact cause of the failure and determine the corrective action required.

---

## Correcting transaction errors

After reviewing the rejection details, users must update the affected records within the application.

Common corrective actions include:

- Updating customer information.
- Correcting account numbers.
- Updating rate codes.
- Correcting pricing information.
- Updating tax rates.
- Correcting enrollment information.
- Updating facility configurations.
- Resolving missing or invalid data.

Once the required corrections are completed, the transaction becomes eligible for reprocessing.

---

## Reprocessing failed transactions

After errors are corrected, the system can reprocess failed transactions.

For most EDI transactions:

1. The corrected transaction remains in the EDI processing workflow.
2. The EDI service automatically attempts to process unsuccessful transactions during the next scheduled service run.
3. If the corrections resolve the issue, the transaction processes successfully through the normal outbound and inbound workflow.

This automated retry mechanism reduces manual intervention and helps ensure continuous transaction processing.

---

## Handling invoice-related transaction errors

Invoice-related transaction failures require additional review through the **Pending EDI Transactions** screen.

The invoice error resolution process includes:

1. Navigate to the **Pending EDI Transactions** screen.
2. Select the appropriate **Transaction Type** filter.
3. Click **Load** to display pending transactions.
4. Review the failed transaction.

Users should review:

- **Task Description**
- **Task Notes**

These fields provide details about the failure and identify the corrections required.

After correcting the issue:

1. Return to the **Pending EDI Transactions** screen.
2. Reload the transaction list.
3. Select the transaction.
4. Click **Reprocess**.
5. Click **OK** to confirm.

The system then:

- Reprocesses the transaction.
- Logs the transaction into the **EDI Schedule**.
- Removes the transaction from the **Pending Transactions** list.

---

## Monitoring transaction status

After a transaction is reprocessed, users should continue monitoring its status.

Transaction activity can be reviewed through:

- **Task Manager**
- **EDI Session History**
- **EDI Schedule**
- **Activity Log**
- Automated email notifications

These tools provide visibility into transaction progress and confirm whether the corrected transaction has been successfully accepted by the utility.

---

## Best practices for EDI error handling

To minimize transaction failures and improve processing efficiency:

- Regularly monitor **Task Manager** for new review tasks.
- Review **EDI Session History** frequently.
- Address transaction failures promptly.
- Correct all identified issues before reprocessing.
- Use utility rejection codes and descriptions to identify root causes.
- Validate customer, facility, pricing, and billing data before submission.
- Maintain records of recurring errors and resolutions.
- Review automated email notifications promptly.
- Monitor reprocessed transactions until final completion.

---

## Key points

- Failed EDI transactions generate automated notifications and review tasks.
- Rejection details are available through **Task Manager** and **EDI Session History**.
- Utility rejection messages provide the information required for troubleshooting.
- Most failed transactions are automatically retried after corrections are made.
- Invoice-related transaction failures can be manually reprocessed through the **Pending EDI Transactions** screen.
- Successfully reprocessed transactions are returned to the standard EDI workflow.
- Activity logs and session history provide complete visibility into transaction processing activities.
- Regular monitoring helps reduce processing delays and improve transaction success rates.

---

## Summary

EDI transaction error handling and resolution is the process of identifying, investigating, correcting, and reprocessing failed EDI transactions. Through automated notifications, task management workflows, session history tracking, and transaction reprocessing capabilities, the application helps users quickly resolve utility rejections and maintain reliable EDI communication. By following established error handling practices, organizations can improve transaction success rates, reduce processing delays, and ensure accurate exchange of business-critical information between marketers and utilities.

---