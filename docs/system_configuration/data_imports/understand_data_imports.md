# Understand data imports

Data imports are used to create or update large volumes of configuration and transactional data within the system. This functionality supports bulk data onboarding and maintenance activities by allowing users to upload structured data using predefined templates instead of manually entering records across multiple screens.

The **Data Imports** screen in **nGenue** is used to import bulk data through template-driven Excel files. Each template defines the required fields, data types, and validation rules needed for successful import processing.

This functionality is commonly used during system implementation, migration activities, mass configuration updates, and operational onboarding processes where large datasets must be loaded efficiently and consistently.

---

## Business benefits

* Reduces manual data entry across multiple screens.
* Supports faster onboarding and bulk configuration activities.
* Improves data consistency through predefined templates and validations.
* Reduces operational errors caused by manual entry.
* Simplifies migration and mass update activities.

---

## Key concepts

### Template-driven import process

The data import functionality uses predefined templates to standardize how information is uploaded into the system.

Each template defines:

* Required fields.
* Accepted data types.
* Field length restrictions.
* Import validation rules.

This ensures that imported data follows the expected system structure and formatting requirements.

---

### Bulk data management

The **Data Imports** screen supports importing multiple records simultaneously instead of creating records individually through application screens.

This functionality helps:

* Reduce repetitive manual entry.
* Improve operational efficiency.
* Support large-scale setup and maintenance activities.
* Simplify ongoing data management processes.

---

### Validation-driven imports

During the import process, the system validates uploaded data against template requirements.

Validation includes:

* Mandatory field verification.
* Data type validation.
* Field length validation.
* Template structure validation.

This helps identify incorrect or incomplete data before records are created or updated in the system.

---

## Key features of data imports

### Template selection

The import process begins by selecting a predefined template based on the type of data being imported.

After selecting a template, the system displays:

* **Template columns**: Displays all fields available within the selected template.
* **Mandatory fields**: Identifies fields that must contain values before import.
* **Data length and type**: Displays accepted formats, lengths, and data types for each column.

This information helps users prepare import data correctly before uploading.

---

### Excel template generation

After selecting a template, users can generate an Excel file containing all fields associated with the selected template.

This functionality allows users to:

* Prepare data offline.
* Populate records using a structured format.
* Maintain consistency across imported records.
* Reduce formatting issues during import.

The generated Excel sheet includes all required columns associated with the selected import template.

---

### Structured screen layout

The **Data Imports** screen is divided into separate sections to improve usability and visibility during the import process.

* **Left panel**: Displays template details, field definitions, mandatory indicators, and validation information.
* **Right panel**: Displays import summary information and processing details related to the uploaded file.

This layout helps users review template requirements and monitor import progress from a single screen.

---

## How data imports work

The typical workflow for importing data includes:

1. Select the required import template.
2. Review template columns and validation requirements.
3. Generate the Excel template.
4. Populate the Excel file with the required data.
5. Upload the completed Excel file into the system.
6. Review validation results and import summary details.
7. Complete the import process to create or update records.

---

## Example scenario

Consider a scenario where pipeline records must be imported into the system.

1. Select the **Pipeline** import template.
2. Review the required pipeline-related fields displayed by the system.
3. Generate the Excel template for the selected import type.
4. Populate the Excel sheet with pipeline configuration data.
5. Upload the completed file into the system.
6. Review validation results and correct any identified issues.
7. Complete the import process.

After successful import, the system creates or updates the corresponding records in the **Pipeline** screen.

---

## Why data imports are important

Without bulk import functionality, users must manually create or update records across multiple application screens.

This approach can:

* Increase operational effort.
* Require repetitive navigation between screens.
* Introduce manual entry errors.
* Slow down onboarding and migration activities.

The **Data Imports** screen simplifies this process by enabling structured bulk uploads using validated templates.

---

## Key points

- Data imports support bulk creation and update of records.  
- Templates enforce validation and formatting rules.  
- Excel templates can be generated for offline preparation.  
- Validation helps identify incorrect or incomplete data.  
- Imports support migration and onboarding activities.  

---

## Summary

Data imports are used to upload large volumes of structured configuration and transactional data into the system using predefined templates.

The **Data Imports** screen in **nGenue** supports this process by providing template-driven Excel imports, validation capabilities, and structured bulk data management functionality.

---