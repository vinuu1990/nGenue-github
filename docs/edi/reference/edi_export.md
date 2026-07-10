# Configure EDI exports

Utilities require outbound EDI transactions to communicate customer enrollments, drops, billing information, usage data, meter reads, payment information, and other business transactions. These outbound files must be generated in utility-specific formats and delivered according to utility schedules and communication requirements.

The **EDI Exports** screen allows users to generate outbound EDI files for individual utilities and LDCs. Export routines define how transaction data is formatted, validated, and prepared for delivery. Once generated, these files can be transmitted to the utility through the configured communication process to support ongoing customer, billing, and operational activities.

Accurate EDI exports help ensure compliance with utility requirements, support timely transaction processing, reduce communication errors, and maintain synchronization between the application and utility systems.

---

## Business benefits

Configuring EDI exports helps organizations:

- Generate outbound utility transaction files efficiently.
- Support customer enrollment and drop processes.
- Communicate billing and usage information to utilities.
- Ensure compliance with utility-specific EDI requirements.
- Reduce manual file preparation activities.
- Improve transaction accuracy and consistency.
- Provide visibility into export processing and results.

---

## Prerequisites

Before configuring EDI exports, ensure that:

- You have permission to access and manage records in the **EDI Exports** screen.
- Required [user type](../../system_configuration/security_group/user_types.md), [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../system_configuration/security_group/security_group_assign_permissions.md) are configured.
- The applicable [LDC](../../ldcs/ldcs_configure.md) is configured and active.
- Required [facility](../../facility_management/add_facility.md) and [end user](../../getting_started/end_users/create_end_user.md) records are configured and active.
- Appropriate EDI transaction records exist for export processing.
- Appropriate permissions are available to execute export routines.

---

## Procedure to configure EDI exports

### Step 1: Access the EDI Exports screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *EDI exports* in the search bar.
4. Select `EDI Exports` from the results.

     ![edi_export_nav](../images/edi_exp_nav.png)

5. The **EDI Exports** screen opens.
6. The screen includes:

      - **EDI Export Selection** – Displays available LDCs and export routines associated with the selected utility.
      - **EDI Details** – Displays detailed information about the selected export routine.

         ![edi_export](../images/edi_exp_screen.png)

---

### Step 2: Select an export routine

1. From the **EDI Export Selection** section, select the utility or LDC associated with the export file.
2. Verify the **Export Session ID**.

      The **Export Session ID** is automatically populated when a utility or LDC is selected.

3. Select the `Hide Disabled Routines` checkbox to exclude inactive export routines from the list.
4. Review the available export routines.

5. The following information is displayed for each export routine:

      | Field | Description |
      |------------|------------|
      | Import # | System-assigned identifier for the export routine. |
      | Export Name | Specifies the name of the export routine that determines the type of outbound file generated. |
      | Active | Indicates whether the export routine is enabled and available for processing. |
      | Default Ext | Specifies the default file extension assigned to generated export files. |
      | Direction | Identifies the file direction. Export routines always generate outbound files. |
      | Multi-LDC | Indicates whether the routine supports multiple utilities within a single export file. |
      | Auto-Name | Indicates whether export filenames are automatically generated using predefined naming rules. |
      | Long Name | Displays the detailed descriptive name of the export routine. |
      | Import Type ID | Internal identifier associated with the EDI transaction type. |
      | UNC | Indicates whether UNC formatting rules apply to the export routine. |
      | Select Folder | Displays the folder location where generated files are written. |
      | UOM (Native) | Displays the application's internal unit of measure. |
      | UOM (Export As) | Displays the unit of measure used within the exported file when conversions are required. |

---

### Step 3: Review the export routine

1. Select the required export routine.
2. Click `Preview Export` to review the export information before processing.

     ![edi_session_history](../images/edi_exp_selection.png)

3. Verify that the correct export routine has been selected.
4. Review any information displayed during the preview process.

---

### Step 4: Generate the export file

1. Click `Export` to generate the outbound EDI file.

     ![edi_session_history](../images/edi_exp_options.png)

2. If required, select the `Mark Bills as Exported` checkbox.

      This option marks billing transactions as exported after the outbound file is generated successfully.

3. Wait for the export process to complete.
4. Verify that the export file is generated successfully.

---

### Step 5: Review export results

1. Click `View Export Session Results`.
2. Review the **EDI Session History** information associated with the export process.
3. Verify that the export completed successfully.
4. Review any warnings, validation messages, or processing errors.
5. If export errors occur:

      - Review the export session details.
      - Correct the underlying issue.
      - Re-run the export routine if required.

6. Click `Cancel` to close the **EDI Exports** screen.

---

## Key points

- EDI exports generate outbound files that are transmitted to utilities and LDCs.
- Export routines define how transaction data is formatted and processed.
- Different export routines are available for different EDI transaction types.
- Export session identifiers are automatically generated when a utility is selected.
- Export files can contain enrollment, drop, billing, usage, meter read, payment, and other utility transaction data.
- Disabled export routines can be hidden from the routine list.
- Export session results provide visibility into processing status and errors.
- Generated files help maintain synchronization between utility and application records.

---

## Summary

The **EDI Exports** screen provides a centralized location for generating outbound EDI files required by utilities and LDCs. By selecting the appropriate utility and export routine, users can generate enrollment, billing, usage, payment, and other transaction files in utility-specific formats. Proper management of EDI exports helps ensure compliance with utility requirements, supports accurate transaction processing, and maintains effective communication between the application and utility systems.

---