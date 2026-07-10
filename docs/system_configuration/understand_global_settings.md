# Understand global settings

Global settings are used to define default values, system behavior, and display preferences that are applied across the application. These settings help standardize configurations, reduce repetitive data entry, and maintain consistency across operational workflows.

The **Global Settings** screen in nGenue is used to configure system-wide defaults that influence how data is populated, displayed, and processed throughout the application. These configurations affect multiple modules and are automatically applied unless explicitly overridden by user-level, role-based, or transaction-level settings.

!!!note "Note"

    Changes made in the **Global settings** screen are applied system-wide and affect all users unless explicitly overridden by user-level or role-based configurations. Default values configured here are automatically populated in corresponding fields across the application wherever applicable. 

---

## Business benefits

* Reduces repetitive manual configuration across multiple screens.
* Ensures consistency in data entry and application behavior.
* Supports centralized management of system-wide defaults.
* Improves operational efficiency by automatically populating frequently used values.
* Helps enforce standardized formatting, configuration, and display behavior.

---

## Key default configurations

### File path default

The file path default defines the directory location where system-generated or user-uploaded files are stored.

This configuration supports the following functionality:

* Automatically assigns predefined storage locations for file operations.
* Maintains consistency in file organization across modules.
* Reduces dependency on users to manually select file paths.
* Supports centralized document storage management.

**Example:**
If a default file path is configured for invoice exports, generated invoice files are automatically saved to that location without requiring user input.

---

### Field-specific defaults

Field-specific defaults are used to define pre-populated values for frequently used fields across the application.

These defaults support the following functionality:

* Applies default values to fields such as **Standard Pricing**, **Unit of Measurement**, and **Currency**.
* Ensures consistent data entry across screens and transactions.
* Reduces the risk of incorrect or inconsistent values.
* Minimizes repetitive user input.

**Example:**
If **Unit of Measurement** is configured as `MMBtu`, the value is automatically populated in applicable transaction and configuration screens.

---

### Format defaults

Format defaults control how data is displayed throughout the application.

These defaults support the following functionality:

* Configures formats such as **Date Format**, **Number Format**, and **Invoice Layout**.
* Ensures consistent data representation across screens and reports.
* Improves readability and reduces ambiguity in displayed values.
* Supports regional or business-specific formatting requirements.

**Example:**
If the date format is configured as `MM/DD/YYYY`, all date fields throughout the application follow the same format.

---

### Color scheme default

The color scheme default defines the visual appearance of the application UI.

This configuration supports the following functionality:

* Applies selected color themes across menus, screens, and toolbars.
* Supports environment identification such as Test, Development, or Production.
* Maintains UI consistency across application modules.
* Improves visual clarity for users.

**Example:**
A production environment can use a distinct color scheme to help users differentiate it from non-production environments.

---

## How global settings impact the system

Global settings influence multiple aspects of the application and affect how data is processed, displayed, and managed across different modules.

- **Data consistency**: Ensures standardized values are applied consistently across transactions, reports, and configuration screens.  
- **User efficiency**: Reduces repetitive input and simplifies operational workflows by automatically populating default values.  
- **System governance**: Helps enforce organization-wide configuration standards and operational rules.  
- **User experience**: Provides a consistent and predictable interface through standardized formatting and behavior.  

---

## When to use versus when to override global settings

Global settings provide system-wide defaults intended to improve consistency and efficiency. However, some business scenarios require exceptions that differ from the standard configuration.

Understanding when to use global settings and when to apply overrides helps maintain both standardization and operational flexibility.

---

### When to use global settings

Use global settings when consistent behavior or values are required across the application.

Global settings are recommended when:

* The same value is repeatedly used across multiple screens or users.
* Standardized formats are required for billing, reporting, or compliance.
* Default values rarely change across operational processes.
* Reducing manual input and data-entry errors is important.
* Consistent behavior is required across departments or environments.

**Examples:**

* Configuring a default **Unit of Measurement (UOM)** used across transactions.
* Defining a standard **Date Format** or **Invoice Layout**.
* Setting a default **File Path** for exports and reports.

Using global settings in these scenarios improves consistency and operational efficiency.

---

### When to override global settings

Overrides are used when specific operational or business requirements differ from the configured system-wide default.

Overrides are recommended when:

* A transaction requires a different value from the standard default.
* Different users or operational teams require different configurations.
* Regional, customer-specific, or contract-specific variations exist.
* Temporary exceptions are needed without impacting the full system.
* Testing or validation activities require alternate configurations.

**Examples:**

* Using a different pricing method for a specific contract.
* Applying a different format for a customer-specific process.
* Temporarily overriding settings in non-production environments for testing.

Overrides provide flexibility while allowing the system to maintain overall configuration consistency.

---

## Key points

* Global settings define system-wide default configurations used across the application.
* Default values automatically populate applicable fields throughout the system.
* Global settings affect formatting, behavior, storage paths, and display preferences.
* Overrides provide flexibility for specific operational scenarios.
* Proper global configuration improves consistency, efficiency, and governance.
* Changes made in the **Global Settings** screen can impact multiple modules and users.

---

## Summary

Global settings are used to manage default values, display preferences, and system behavior across the application.

The **Global Settings** screen in nGenue supports this process by allowing administrators to configure centralized defaults that improve consistency, operational efficiency, and standardized behavior throughout the system.

---