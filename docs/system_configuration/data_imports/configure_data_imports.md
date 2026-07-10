# Data imports using templates

Bulk operational and configuration data often needs to be loaded into the system during onboarding, migration, setup, or mass update activities. Manually entering large volumes of data through individual screens can increase processing time and introduce configuration inconsistencies.

The **Data Imports** screen in nGenue provides a structured and template-driven mechanism to upload bulk data using predefined Excel templates. Each template enforces field-level validation rules such as required fields, data types, and maximum field lengths before data is imported into the application.

---

## Business benefits

* Reduces manual data entry across operational setup workflows.  
* Supports bulk configuration and onboarding activities using structured templates.  
* Improves data consistency through field-level validation rules.  
* Simplifies migration and mass update processes.  
* Provides detailed validation and error reporting before records are committed to the system.  
* Maintains audit visibility through import history and batch tracking.  

---

## Prerequisites

Before working with the **Data Imports** screen, ensure that:

* You have permission to add or modify records in the **Data Imports** screen.  
* The required template (for example, **Pipeline Rate Schedule**) is configured in the system.  
* Data prepared for import complies with the template structure, data types, and field-length requirements.  
* The import file is in `.xlsx` format.  
* The import file contains no more than **10,000 records**.  

---

## Procedure to import data using templates

### Step 1: Access the Data Imports screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Data Imports* in the search bar.  
3. Select `Data Imports` from the results.  

     ![data_imports_1](../images/data_imports_1.png)

4. The **Data Imports** screen opens.  

5. Review the available sections on the screen:

     * **Templates**: Displays all configured import templates available for bulk data upload workflows. This section is used to select templates, review field-level requirements, and generate blank Excel templates for data preparation.  

     * **Data Import Summary**: Displays import activity details, import history, validation results, processing summaries, and batch-level information associated with previously executed imports.  

         ![data_imports_2](../images/data_imports_2.png)

---

### Step 2: Generate an import template

The **Templates** section is used to select and generate structured import templates used during bulk upload workflows.

1. In the **Data Template** dropdown, select the required import template. For example, `Pipeline`.  

     ![data_imports_3](../images/data_imports_3.png)

2. Click `Generate Template` to open an excel sheet where you can manually enter the template details such as the name, supply region, business unit, etc. After entering the required information, save the excel sheet.

3. Review the template structure displayed in the lower section of the screen.

    | Field | Description |
    |------|-------------|
    | Template Column Name | Displays all fields available and required for the selected import template. These columns represent the data structure expected during import processing. |
    | Data Length | Displays the maximum allowed character length for the corresponding template field. Values exceeding the configured limit will fail validation during import processing. |
    | Data Type | Displays the required data format associated with the field, such as String, Date, Decimal, or Integer. The imported value must match the configured format. |
    | Is Required | Indicates whether the field is mandatory during import processing. Values displayed as `Y` represent required fields, while `N` represents optional fields. |

         ![data_imports_4](../images/data_imports_4.png)

4. Save the completed Excel file before beginning the import process.  

    !!!note
        By default, generated templates follow the naming convention: `<TemplateName>_Blank_Template_<YYYY-MM-DD>.xlsx`

The generated template includes all required columns, field structures, and validation expectations associated with the selected import configuration.

---

### Step 3: Import the data file

The **Data Import Summary** section contains the following tabs:

* **Import** tab: Used to upload, validate, and process import files.  
* **History** tab: Used to review previously executed import activities and historical batch records.  

To import the prepared file:

1. In the **Import** tab, click the `Folder` icon to browse and select the prepared Excel file from your system.  

2. Select the required `.xlsx` import file.  

3. Click `Import Data` to begin validation and import processing.  

     ![data_imports_5](../images/data_imports_5.png)

4. The system validates the uploaded file against:

     * Required field rules  
     * Data type validations  
     * Maximum field length validations  
     * Template structure validations  

5. After validation completes, the system processes the records and generates the import summary results.  

    !!!note
        * Only `.xlsx` files are supported for import processing.  
        * Import files must not exceed **10,000 rows**.  

---

### Step 4: Review import summary details

After the import process completes, review the results displayed in the **Import Summary** section.

The following fields are available:

| Field | Description |
|------|-------------|
| Import Batch ID | Displays the unique identifier assigned to the import session. This value is used to track and reference the batch during audit or troubleshooting workflows. |
| Total Record Count | Displays the total number of rows processed from the uploaded import file. |
| Successful Record Count | Displays the number of records successfully validated and imported into the system. |
| Failed Record Count | Displays the number of records that failed validation or import processing. |
| Import Start Time | Displays the timestamp indicating when the import process started. |
| Import End Time | Displays the timestamp indicating when the import process completed. |
| Imported By | Displays the user who initiated the import process. |

The import summary provides visibility into batch-level processing results and overall import status.

---

### Step 5: Review import detail records

The **Import Details** section provides record-level visibility into successful and failed import rows.

1. Review the **Successful Rows** tab to view all records successfully imported into the system.  

2. Records displayed in this section:

     * Passed all field-level validations.  
     * Matched the required template structure.  
     * Were successfully inserted into the database.  

3. Review the **Failed Rows** tab to analyze records that failed during import processing.  

4. Failed rows may occur due to:

     * Missing required values  
     * Invalid data types  
     * Invalid field lengths  
     * Incorrect formatting  
     * Template structure mismatches  

5. Review the validation error details associated with each failed record to identify the reason for failure.  

    !!!note
        * Each failed record displays a validation error message explaining the cause of the failure.  
        * The system uses color indicators to highlight validation issues for easier troubleshooting.  
        * Failed records can be exported into a single Excel file, corrected externally, and re-imported into the system.  

---

### Step 6: Review import history

The **History** tab provides visibility into previously executed import batches and historical processing activity.

Using this tab, users can:

* Filter historical imports using a date range.  
* Review previously imported files and processing summaries.  
* Analyze successful and failed records from prior import sessions.  
* Review historical batch-level validation results.  

To review historical imports:

1. Navigate to the **History** tab.  
2. Specify the required date range used to filter historical import activity.  
3. Click `Load`.  
4. Review the import batches displayed for the selected date range.  
5. In the **Import Summary** section, review details such as:

     * Batch ID  
     * Successful row count  
     * Failed row count  
     * Processing timestamps  
     * Import user details  

6. In the **Import Details** section, review the successful and failed rows associated with the selected historical batch.  

---

## What's next

After successful import processing:

* The imported data becomes available within the associated operational screens and workflows.  
* Imported records follow all system-level validation and configuration rules.  
* Successfully imported configuration data becomes available for downstream operational processing.  

For example:

* Importing records using the **Pipeline** template updates the **Pipeline Configuration (PZL)** screen within the **Pipeline** section.  

---

## Key points

* The **Data Imports** screen supports bulk configuration and operational onboarding workflows using structured templates.  
* Templates enforce field-level validation before records are committed to the system.  
* Import processing supports `.xlsx` files only.  
* Import files are limited to **10,000 rows** per upload.  
* Detailed validation reporting helps users identify and correct failed records quickly.  
* Historical batch tracking supports audit traceability and troubleshooting workflows.  
* Successfully imported records become available immediately within downstream operational workflows.  

---

## Summary

The **Data Imports** screen provides a structured, validation-driven mechanism for bulk data import processing within nGenue.

By combining predefined templates, field-level validations, batch-level tracking, historical audit visibility, and detailed error reporting, the feature supports efficient operational onboarding, migration processing, and large-scale configuration management workflows.

---