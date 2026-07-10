# Configure an account number

An account number is a unique identifier assigned by a utility or Local Distribution Company (LDC) to an end user account. The account number is used throughout billing, enrollment, usage reporting, settlement, and EDI transactions to identify customer records and ensure that utility transactions are associated with the correct service location.

Account number changes are typically initiated by the utility due to account restructuring, customer migrations, system conversions, mergers, or administrative updates. These changes are communicated to marketers through an inbound Electronic Data Interchange (EDI) 814 transaction, which contains the updated account information.

The account number change process allows the **nGenue** application to receive, validate, process, and apply utility-issued account number updates automatically. This process helps maintain accurate customer records, supports billing continuity, and ensures that future EDI transactions are processed against the correct utility account.

---

## Business benefits

Processing account number changes helps organizations:

- Maintain accurate customer account information.
- Ensure future EDI transactions reference the correct utility account.
- Reduce billing discrepancies caused by outdated account numbers.
- Support utility-driven account migrations and system updates.
- Maintain data consistency between utility and marketer systems.
- Automate account maintenance activities through EDI processing.
- Improve auditability and transaction tracking.

---

## Prerequisites

Before processing an account number change request, ensure that:

- You have permission to review EDI transactions, activity logs, and tasks.
- Required [security configurations](../../../../system_configuration/security_group/security_user_configuration.md), including [user type](../../../../system_configuration/security_group/user_types.md), [security user](../../../../system_configuration/security_group/security_user_configuration.md), [security group](../../../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../../../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- The applicable [end user](../../../../getting_started/end_users/overview.md) record is configured.
- The associated [Facility](../../../../facility_management/overview.md) record is configured.
- EDI communication services are configured and operational.
- Utility communication settings and FTP configurations are configured.
- The inbound account number change transaction has been received from the utility.

---

## Procedure to configure an account number

### Step 1: Receive and decrypt the inbound file

1. Verify that the utility sends the **Inbound Account Number Change** request file to the marketer FTP location.
2. Verify that the EDI service retrieves the inbound file.
3. Verify that the EDI service decrypts the inbound file.
4. Verify that the decrypted file is placed in the designated inbound processing location.

---

### Step 2: Process the inbound file

1. Verify that the system processes the decrypted inbound file.
2. Verify that the existing account number is validated against the incoming utility data.
3. Verify that the system generates an [**Acknowledgment (997)**](../../edi_997/acknowledgment_997.md) response.
4. Verify that the acknowledgment response is transmitted successfully.
5. Verify that the inbound file is downloaded from the FTP location for processing.
6. Verify that successfully processed files are moved to the archive location.

---

### Step 3: Apply the account number update

1. Retrieve the inbound file from the FTP location.
2. Validate the inbound file structure and contents.
3. Decrypt the inbound file.
4. Verify that the system updates the **Activity Log** with the processing results.
5. Verify that the system creates a task when review or follow-up actions are required.
6. Verify that the updated account number is applied on the scheduled effective date.
7. Verify that future EDI transactions reference the updated account number.

---

### Step 4: Review account number change status

1. Review the account number change transaction in the **Activity Log**.
2. Verify that the updated account number is reflected in the appropriate customer records.
3. Review any tasks created during processing.
4. Verify that the inbound transaction was processed successfully.
5. Confirm that archived files are available for auditing and historical review.

---

## Key points

- Account numbers uniquely identify customer accounts within utility systems.
- Account number changes are initiated by the utility through an inbound EDI 814 transaction.
- The EDI service automatically retrieves, decrypts, and processes inbound account number change files.
- An acknowledgment (997) response is generated after the inbound transaction is processed.
- Successfully processed files are archived for audit and record keeping purposes.
- Activity logs provide visibility into transaction processing and account updates.
- Updated account numbers are used in future billing, settlement, and EDI transactions.
- Accurate account numbers help prevent billing and customer service issues.

---

## Summary

The account number change process enables **nGenue** to receive and process utility-issued account number updates through inbound EDI 814 transactions. By validating, decrypting, and applying updated account information, the system helps maintain accurate customer records, supports billing continuity, and ensures that future EDI transactions reference the correct utility account. Automated processing, activity logging, acknowledgments, and archival capabilities provide visibility, traceability, and operational reliability throughout the account number change lifecycle.

---