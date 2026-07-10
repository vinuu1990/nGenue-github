# View EDI session history

Every inbound and outbound [**Electronic Data Interchange (EDI)**](../index.md) transaction processed by the application is recorded as part of an EDI session. These sessions contain detailed information about imported and exported files, processing results, validation messages, logged events, transaction details, and processing errors. Session history provides visibility into EDI communication between marketers and utilities and helps users verify transaction processing activities.

The **EDI Session History** screen allows users to review import and export sessions, examine logged events, view imported and exported text rows, troubleshoot transaction failures, and validate utility communications. The screen serves as a central location for monitoring EDI processing activity and investigating transaction-related issues.

Regular review of EDI session history helps organizations identify processing issues quickly, validate transaction results, support auditing requirements, and maintain accurate communication with utilities.

---

## Business benefits

Viewing EDI session history helps organizations:

- Monitor inbound and outbound EDI transaction activity.
- Validate successful transaction processing.
- Troubleshoot import and export failures.
- Review utility communication history.
- Investigate processing warnings and errors.
- Support auditing and compliance requirements.
- Improve visibility into EDI operations.

---

## Prerequisites

Before viewing EDI session history, ensure that:

- You have permission to access records in the **EDI Session History** screen.
- Required [user type](../../system_configuration/security_group/user_types.md), [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../system_configuration/security_group/security_group_assign_permissions.md) are configured.
- The applicable [LDC](../../ldcs/ldcs_configure.md) is configured and active.
- Required [facility](../../facility_management/add_facility.md) and [end user](../../getting_started/end_users/create_end_user.md) records are configured and active.
- EDI import and export transactions have been processed in the system.

---

## Procedure to view EDI session history

### Step 1: Access the EDI Session History screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *EDI session history* in the search bar.
4. Select `EDI Session History` from the results.

     ![edi_session_history_nav](../images/edi_session_his_nav.png)

5. The **EDI Session History** screen opens.
6. The screen includes:

      - **Session Query** – Filter and retrieve EDI session records.
      - **Session Details** – View import and export session information, logged events, and transaction details.

         ![edi_session_history](../images/edi_sess_his_screen.png)

7. The **Session Details** section contains the following tabs:

      - **Import Sessions**
      - **Imported Logged Events**
      - **Export Sessions**
      - **Exported Logged Events**

---

### Step 2: Load session data

1. In the **Session Query** section, specify the required search criteria.

2. Complete the following fields as needed:

      | Field | Description |
      |------------|------------|
      | Filter by Session ID | Enter a session identifier to retrieve a specific import or export session. |
      | Filter by Session Date Range | Specify the start date and end date used to retrieve sessions processed during a specific period. |
      | LDC | Select the LDC associated with the sessions you want to review. |
      | Filter by File Name | Enter the file name to locate a specific import or export session. |
      | Filter by Import/Export Type | Select the session type to retrieve import or export transactions. |
      | Filter by User | Enter the user identifier to retrieve sessions processed by a specific user. |
      | Search in Text Row | Enter search text to locate matching content within imported or exported text rows. |
      | Hide Unused Types from Lookup | Select this checkbox to display only active import and export types. |
      | Hide Sessions with 0 Rows | Select this checkbox to exclude sessions that contain no processed rows. |

3. Click `Load Session Data` to retrieve matching session records.

     ![edi_session_history_load](../images/edi_sess_his_screen.png)

---

### Step 3: Review session details

1. In the **Session Details** section, select one of the following options:

      - **Show Details for Selected Parent Session Only**
      - **Show All Details Based on Search Criteria**

2. Select the appropriate value in **Filter Logs by Severity Level**.

     ![edi_session_history_load](../images/edi_session_details.png)

3. Available severity levels include:

      - **All Messages**
      - **Informational**
      - **Warnings**
      - **Errors**
      - **Errors and Warnings**
      - **Success**
      
---

### Step 4: Review import session history

1. Go to the **Import Sessions** tab.
2. Review the import session information.

3. The following fields are available:

      | Field | Description |
      |------------|------------|
      | Import Type | Indicates the type of EDI file imported. |
      | Import Session ID | Unique identifier assigned to the import session. |
      | Import Datetime | Date and time when the file was imported. |
      | File Imported | Name of the imported file. |
      | Imported By | User or process that executed the import. |
      | Total Rows | Total number of rows contained within the imported file. |
      | Success | Number of rows processed successfully. |
      | Failed | Number of rows that failed processing. |
      | Warning | Number of rows processed with warnings. |
      | LDC(s) | LDC associated with the imported file. |
      | Dollars Imported | Total dollar amount imported successfully, when applicable. |
      | Dollars Skipped | Dollar amount excluded from processing. |
      | Dollars Total | Total dollar value contained within the file. |
      | Marketer ID | Identifier associated with the marketer. |
      | UOM (Native) | Original unit of measure used in the file. |
      | UOM (Import As) | Unit of measure used after import processing. |

      ![edi_session_history_imports_tab](../images/imp_session_log.png)

---

### Step 5: Review imported logged events

1. Select the **Imported Logged Events** tab.
2. Review the processing events associated with the selected import session.

3. The following fields are available:

      | Field | Description |
      |------------|------------|
      | File Name | File associated with the logged event. |
      | Import Type | Type of EDI import that generated the event. |
      | Timestamp | Date and time when the event occurred. |
      | Description | Detailed explanation of the event. |
      | Severity Level | Indicates whether the event is informational, warning, success, or error related. |
      | Target ID | Identifier of the affected record. |
      | Target Table | Database table containing the affected record. |
      | Facility Name | Facility associated with the event, when applicable. |
      | Facility Account | Facility account associated with the event. |

---

### Step 6: Review imported text rows

1. Select the **Imported Text Rows** tab.
2. Review the imported transaction details.

3. The following fields are available:

      | Field | Description |
      |------------|------------|
      | Session ID | Identifier of the import session. |
      | File Name | Name of the imported file. |
      | Import Datetime | Date and time of import processing. |
      | Import Type | Type of import performed. |
      | Facility Name | Facility referenced within the imported text. |
      | Facility Account | Facility account referenced within the imported text. |
      | Imported Text | Text extracted from the imported EDI file. |
      | Import Line ID | Identifier assigned to the imported line. |
      | Result Codes | Processing result codes generated during import. |
      | Target ID | Identifier of the affected record. |
      | Target Table | Database table containing the affected record. |

---

### Step 7: Review export session history

1. Select the **Export Sessions** tab.
2. Review the export session information.

3. The following fields are available:

      | Field | Description |
      |------------|------------|
      | Export Type | Type of EDI file generated. |
      | Export Datetime | Date and time when the file was created. |
      | Export By | User or process that executed the export. |
      | File Name Created | Name of the generated export file. |
      | Total Rows | Total number of rows contained within the export file. |
      | Export Type ID | Identifier associated with the export type. |
      | Export Enrollment Session ID | Enrollment session identifier associated with the export, when applicable. |
      | UOM (Native) | Original unit of measure used within the application. |
      | UOM (Export As) | Unit of measure used in the generated file. |
      | LDC String | LDC identifiers included within the export file. |
      | Marketer | Marketer associated with the export file. |

     ![edi_session_history_exports_tab](../images/export_sessions_log.png)

---

### Step 8: Review exported logged events

1. Select the **Exported Logged Events** tab.
2. Review the export processing events.

3. The following fields are available:

      | Field | Description |
      |------------|------------|
      | File Name | File associated with the logged event. |
      | Export Type | Type of export that generated the event. |
      | Log Timestamp | Date and time when the event occurred. |
      | Description | Detailed description of the export event. |
      | Severity Level | Indicates whether the event is informational, warning, or error related. |
      | Target ID | Identifier of the affected record. |
      | Target Table | Database table containing the affected record. |
      | Export Datetime | Date and time of export processing. |

---

### Step 9: Review exported text rows

1. Select the **Exported Text Rows** tab.
2. Review the exported transaction details.

3. The following fields are available:

      | Field | Description |
      |------------|------------|
      | Export Type | Type of export performed. |
      | Export Datetime | Date and time when the file was exported. |
      | Export Row | Exported text row content. |
      | Export Row ID | Identifier assigned to the exported row. |
      | Session ID | Export session identifier. |
      | File Name | Name of the generated file. |
      | Table Destination | Destination table associated with the exported row, when applicable. |
      | Target ID | Identifier of the referenced record. |

---

## Key points

- EDI session history provides visibility into all import and export processing activities.
- Session history includes both successful and failed transactions.
- Import and export sessions can be filtered using multiple search criteria.
- Logged events provide detailed processing and validation information.
- Text row tabs allow users to review imported and exported transaction data.
- Severity levels help identify warnings, errors, and successful processing activities.
- Session history supports troubleshooting, auditing, and operational monitoring.
- Import and export session details help validate communication with utilities.

---

## Summary

The **EDI Session History** screen provides a centralized location for reviewing all import and export transaction activity processed by the application. By examining session records, logged events, and transaction details, users can validate successful processing, investigate errors, troubleshoot utility communications, and maintain complete visibility into EDI operations. Regular review of session history helps ensure data accuracy, supports compliance requirements, and improves overall EDI transaction management.

---