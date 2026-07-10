# Configure EDI imports

Utilities regularly send inbound EDI files containing enrollment confirmations, drop responses, meter reads, usage information, billing transactions, payment details, and other operational data. Processing these files ensures that customer accounts, facility records, billing information, and transaction statuses remain accurate and up to date within the application.

The **EDI Imports** screen provides a centralized location for importing and processing inbound utility transactions. Users can select the appropriate utility, choose an import routine, and load EDI files into the system. During processing, the application validates the file contents and updates the relevant records based on the transaction data received.

Accurate processing of inbound EDI files helps maintain synchronization with utility records, supports billing and enrollment activities, and improves overall operational efficiency.

---

## Business benefits

Configuring EDI imports helps organizations:

- Import utility transactions efficiently.
- Synchronize customer and facility information with utility records.
- Process enrollment, drop, billing, usage, and payment transactions.
- Reduce manual data entry activities.
- Improve data accuracy and consistency.
- Support automated utility communication workflows.
- Provide visibility into import processing and error handling.

---

## Prerequisites

Before configuring EDI imports, ensure that:

- You have permission to access and manage records in the **EDI Imports** screen.
- Required [user type](../../system_configuration/security_group/user_types.md), [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../system_configuration/security_group/security_group_assign_permissions.md) are configured.
- The applicable [LDC](../../ldcs/ldcs_configure.md) is configured and active.
- Required [facility](../../facility_management/add_facility.md) and [end user](../../getting_started/end_users/create_end_user.md) records are configured and active.
- EDI inbound folders are configured and accessible.
- Appropriate permissions are available to execute import routines.
- Inbound EDI files are available for processing.

---

## Procedure to configure EDI imports

### Step 1: Access the EDI Imports screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *EDI imports* in the search bar.
4. Select `EDI Imports` from the results.

     ![edi_import_nav](../images/edi_imports_nav.png)

5. The **EDI Imports** screen opens.
6. The screen includes:

      - **EDI Utility Selection** – Lists utilities and LDCs associated with inbound EDI files.
      - **EDI Import Routine Selection** – Displays available import routines used to process inbound EDI files.

         ![edi_import_screen](../images/edi_imp_screen.png)

---

### Step 2: Select a utility and import routine

1. From the **EDI Utility Selection** section, select the utility or LDC for which files will be imported.
2. In the **Search for an Import Routine** field, enter the routine name or description.

      - Enter `All` to display all import routines associated with the selected LDC.
      - Enter a partial routine name to filter the available import routines.

3. Select the `Hide Disabled Routines` checkbox to exclude inactive routines from the list.

     ![edi_import_screen](../images/list_import_routines.png)

4. Review the available import routines.

5. The following information is displayed for each import routine:

      | Field | Description |
      |------------|------------|
      | Import # | System-assigned identifier for the import routine. This field is read-only. |
      | Import Name | Specifies the name of the import routine that defines how inbound files are processed. |
      | Enabled | Indicates whether the import routine is active and available for processing. |
      | Def Ext | Specifies the default file extension expected for inbound files. |
      | Direction | Indicates the transaction direction. Import routines always process inbound files. |
      | Multi-LDC | Indicates whether the routine supports multiple LDCs within a single import file. |
      | Auto-Name | Indicates whether the system automatically identifies files using predefined naming conventions. |
      | Long Name | Displays the detailed descriptive name of the import routine. |
      | Import Type ID | Internal identifier associated with the EDI transaction type. |
      | UNC | Indicates whether the routine uses UNC formatting structures. |
      | Select Folder | Displays the folder location from which inbound files are retrieved. |
      | UOM (Native) | Displays the unit of measure used within the inbound file. |
      | UOM (Import As) | Displays the unit of measure used when the data is imported into the application. |

---

### Step 3: Import inbound EDI files

1. Select the required import routine.
2. Click `Import` to process the inbound file.

     ![edi_import_screen](../images/import_options.png)

3. Follow the system prompts to complete the import process.

4. If required, select the `Import Pass Through Charges` checkbox. This option imports utility charges contained within the inbound file and applies them to customer billing records.

5. Wait for the import process to complete.

---

### Step 4: Review import results

1. Click `View Session Log` to review import processing results.
2. Verify that the inbound file was processed successfully.
3. Review any warnings, validation messages, or processing errors.
4. If errors are identified:

      - Review the session log details.
      - Correct the underlying issue.
      - Re-run the import routine if required.

5. Click `Cancel` to close the **EDI Imports** screen.

---

## Key points

- EDI imports process inbound utility transaction files received from LDC.
- Import routines determine how inbound files are validated and processed.
- Different import routines are available for different transaction types.
- Utilities may send enrollment, drop, usage, billing, payment, and other EDI transactions.
- Import routines can be filtered using routine names or descriptions.
- Disabled routines can be hidden from the routine list.
- Session logs provide visibility into import results and processing errors.
- Imported data updates customer, facility, billing, usage, and transaction information within the application.

---

## Summary

The **EDI Imports** screen provides a centralized location for importing inbound EDI files received from utilities. By selecting the appropriate utility and import routine, users can process enrollment, usage, billing, payment, and other utility transactions efficiently. Regular use of EDI imports helps maintain synchronization between utility records and the application while supporting accurate billing, enrollment management, usage tracking, and operational processing.

---