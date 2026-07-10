# Configure meter read import wizard

The **Meter Read Import Wizard** is used to import daily and monthly usage data into the application for billing, reporting, settlement, and consumption analysis. The wizard provides a configurable import framework that allows users to upload usage files from utilities, marketers, and external systems while mapping file data to the appropriate system fields.

The **Meter Read Import Wizard** supports both **Daily** and **Monthly/Cycle** usage imports. During the import process, users can define file formats, configure column mappings, specify billing-related options, and validate usage data before it is loaded into the system. The wizard also supports the import of LDC charges and bill items associated with usage records.

Accurate meter read imports help ensure reliable billing calculations, consumption reporting, settlement activities, and downstream operational processes. The wizard provides validation, logging, and error tracking capabilities to help identify and resolve import issues efficiently.

---

## Business benefits

Configuring the Meter Read Import Wizard helps organizations:

- Import daily and monthly usage data efficiently.
- Support billing and invoicing processes.
- Improve data accuracy through configurable validation rules.
- Reduce manual data entry activities.
- Standardize usage data imports across multiple LDCs.
- Support settlement and reporting activities.
- Provide visibility into import results and processing errors.

---

## Prerequisites

Before configuring the Meter Read Import Wizard, ensure that:

- You have permission to access and perform imports using the **Meter Read Import Wizard** screen.
- Required [user type](../../system_configuration/security_group/user_types.md), [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../system_configuration/security_group/security_group_assign_permissions.md) are configured.
- The applicable [LDC](../../ldcs/ldcs_configure.md) is configured.
- Required facility and account records exist in the system.
- The usage import file is available and contains the required data.
- File layouts and field mappings are known prior to import.

---

## Procedure to configure meter read import wizard

### Step 1: Access the Meter Read Import Wizard screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *meter read import wizard* in the search bar.
4. Select `Meter Read Import Wizard` from the results.

     ![meter_read_import_wizard](../images/meter_read_import_wizard.png)

5. The **Meter Read Import Wizard** screen opens.
6. The screen includes:

     - **User Defined Meter Read Import** – Configure the meter read type, LDC, source file, billing options, and import settings.
     - **Import Column Mapping** – Configure file structure settings and map source file columns to application fields.

         ![meter_read_import_wizard](../images/meter_read_import_wizard_1.png)

---

### Step 2: Configure the import settings

1. In the **User Defined Meter Read Import** section, configure the import options.

    !!! note "Note"
        Import configurations are stored and retrieved for each user based on the selected meter read type and LDC.

2. Complete the following fields:

      | Field | Description |
      |---------|-------------|
      | Meter Read Type | Select **Daily** or **Monthly/Cycle** depending on the type of usage file being imported. |
      | Importing to LDC | Select the LDC associated with the usage file. |
      | File to Import | Browse and select the usage file to be imported. |
      | Cycle Volume Source | Available only for Monthly/Cycle imports. Select **History**, **Volume to Invoice**, **Estimate**, **Cancel/Rebill**, or **Other**. |
      | Cycle Billing Status | Available only for Monthly/Cycle imports. Select **Not for Billing**, **Ready to Bill**, **Billed**, **Billing Held Up**, or **Ready for True-Up**. |
      | Add LDC Charges to Billing | Enable this option to include LDC charges during billing processing. |
      | Bill Month and Year | Select the billing month and year associated with the imported data. |
      | Bill Item Type for Charges | Select the bill item type associated with imported charges. |
      | Invoicing Batch | Create or select an invoicing batch for the imported records. |

      ![meter_read_import_wizard](../images/meter_read_import_wizard_2.png)

3. If creating a new invoicing batch:

      - Click `New Invoice Batch`.
      - Select the log file location.
      - Click `Accept`.

---

### Step 3: Configure column mappings

1. In the **Import Column Mapping** section, configure the file layout settings.

2. Complete the following fields:

      | Field | Description |
      |---------|-------------|
      | Delimiter | Select the file delimiter:<br>**Comma**: For CSV-style files.<br>**Tab**: For tab-separated text files.<br>**Fixed width**: For files where each column has a predefined character width.<br>**Pipe**: For data separated using `|` symbols. |
      | First row | Enter the row number where actual data begins (excluding headers). Example: If rows 1–4 are headers, enter **5**. |
      | UOM apply to all rows | Enable if the same Raw UOM and Converted UOM apply to every row. |
      | File contains daily reads for a single day | Enable only if all daily reads in the file correspond to one date. |
      | Row content | Specify the row containing column names (if applicable). |
      | Position | Required for fixed-width files; defines the starting character position. |

3. Configure the required field mappings.

      | Field | Description |
      |---------|-------------|
      | Facility Account # | Identifies the facility associated with the usage record. |
      | Daily Read Date | Specifies the read date for daily usage imports. |
      | Converted Volume | Represents the normalized usage volume used for billing and reporting. |
      | Period Start Date | Specifies the beginning of the billing or usage period. |
      | Period End Date | Specifies the ending date of the billing or usage period. |

4. Configure optional field mappings if they exist in the import file.

      | Field | Description |
      |---------|-------------|
      | Conversion Factor | Indicates the conversion multiplier applied to the usage data. |
      | Raw UOM | Displays the original unit of measure contained in the source file. |
      | Converted UOM | Displays the standardized unit of measure used by the application. |
      | Current Charges | Displays charges associated with the usage record. |
      | Total Due | Displays the total billed amount. |
      | Period Volume | Displays the measured volume for the specified period. |

      ![import_column_mapping](../images/meter_read_import_wizard_3.png)

---

### Step 4: Import the usage data

1. Review the configured import settings and column mappings.
2. Click `Import` to begin processing the usage file.


3. If required, use the following options:

      - **Import LDC Charges Only**: Imports only LDC charge information.
      - **Import Bill Items**: Imports bill item records associated with the usage data.

        ![import_process](../images/meter_read_import_wizard_4.png)

4. Verify that the import process starts successfully.

---

### Step 5: Review import results

1. Click `Log` to review import results and processing messages.
2. Click `Session` to open the **EDI Session History** screen.

     ![import_status](../images/meter_read_import_wizard_5.png)

3. Review the import results and processing details.
4. Verify that all records were imported successfully.
5. Review any validation errors or processing failures.

6. If import errors occur:

      - Review the error details in the log file.
      - Review the import session information in **EDI Session History**.
      - Correct the source file or mapping configuration.
      - Re-import the file after corrections are completed.

---

## Key points

- The meter read import wizard supports both **Daily** and **Monthly/Cycle** usage imports.
- Import configurations are stored separately for each user, meter read type, and LDC.
- Required field mappings must be configured before importing usage data.
- The wizard supports multiple file formats, including comma-delimited, tab-delimited, pipe-delimited, and fixed-width files.
- **Monthly/Cycle** imports support billing-specific configuration options.
- LDC charges and bill items can be imported independently when required.
- Import validation helps identify missing or invalid data before processing.
- Import logs and EDI session history provide visibility into processing results and errors.

---

## Summary

The **Meter Read Import Wizard** provides a flexible and configurable framework for importing daily and monthly usage data into the application. By supporting customizable field mappings, validation rules, billing options, and import monitoring capabilities, the wizard helps organizations maintain accurate usage records and supports billing, settlement, reporting, and operational processes. Built-in logging and error tracking functionality further help ensure reliable and efficient usage data management.

---