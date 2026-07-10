# Configure indices and curves

Indices and curves are fundamental components used within nGenue to support pricing calculations, valuation processes, and financial reporting. These elements represent benchmark price references that are applied across multiple modules including pricing agreements, deal management, and settlement calculations. Proper configuration of indices ensures that pricing mechanisms remain aligned with market benchmarks and internal pricing logic.

The **Index Curve Definition** screen enables users to create and maintain index records that represent market prices, internally calculated indices, or Local Distribution Company (LDC) published values. These indexes can then be used throughout the system to support pricing agreements, contract settlements, and financial reporting processes.

---

## Prerequisites

Before you configure indices and curves, ensure that:

* You have add or modify permissions for the **Index Curve Definition** screen.
* A [Local Distribution Company (LDC)](../ldcs/ldcs_configure.md) and a [pipeline](../getting_started/configure_pipeline.md) must already be configured in the system.

---

## Procedure to configure indices and curves

### Step 1: Access the Index Curve Definition screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *index* in the search bar.
4. Select `Index Curve Definition`.

     ![index_curve_definition](./images/index_curve_definition_1.png)

5. The screen is divided into two sections:
     - **Index Query**: Filter and search index records
     - **Index Configuration**: Create or modify index records

          ![index_curve_definition](./images/index_curve_definition.png)

6. The **Index Query** section allows you to narrow down records displayed in the data grid using the following filters:

     - **Filter by LDC** – Filters records based on Local Distribution Company.
     - **Filter by Pipeline** – Filters records according to pipelines.
     - **Index Group** – Narrows records based on predefined index groups.
     - **Index Type** – Filters records by index type.
     - **Character Search** – Allows searching using partial or full index names.
     
     ![index_curve_filter](./images/index_curve_definition_2.png)

7. The **Index Configuration** section provides options to create and manage index records.

     ![index_configuration](./images/index_curve_definition_3.png)

    | Icons | Description |
    |------|-------------|
    | ![add](./images/icons/add_record_icon.png) | Add a new record. By selecting this option, you can enter the necessary details for a new index, such as its name, category, and relevant pricing information. This action is typically the starting point for adding any new index data into the system. |
    | ![edit](./images/icons/edit_record_icon.png) | Edit the record detail. This is used to modify an existing record. This feature allows you to update an index entry if any details have changed or need correction. For example, if the index’s value or associated pricing parameters need adjustment, you can select the record, make the necessary changes, and save the updated information. |
    | ![save](./images/icons/save_icon.png) | Save the record. |
    | ![cancel](./images/icons/edit_current_icon.png) | Cancel the updates being made to the record. This allows you to reset any data entered in the current session without saving. |
    | ![delete](./images/icons/delete_icon.png) | Delete a record. This cannot be undone. |

---

### Step 2: Add a new record

1. Click the `Add New Record` icon in the **Index Configuration** section.
2. Enter values in the **Index Name** and **Code** fields.
3. The code serves as a quick reference for identifying the index, especially when searching through large datasets.

    !!!example "Example"
        If the index name is **ABC Index**, the code could be **ABCINDEX**.

4. Configure the fields listed in the table below.
    
     ![index_configurations](./images/index_curve_definition_4.png)

    | Field | Description |
    |------|-------------|
    | ID | The ID field is an auto-generated, unique identifier for each index record. It is primarily used in the backend to reference the index in other screens and modules, ensuring consistency across various parts of the system. |
    | Report Name | This field is a text field used for entering the name of the index as it should appear in reports. This field is particularly useful if the reporting name needs to differ slightly for clarity or if specific formatting is required in external reports. |
    | [Commodity](../system_configuration/reference/commodities.md) | The Commodity field is a dropdown menu where users select the commodity type associated with the index. This dropdown is populated with predefined commodity types, which are configured in a separate screen known as **Commodities**. Choosing the right commodity type is critical for accurate categorization. |
    | Provider Index Name | This is a text field where users can enter the name of the index as defined by the external provider or publisher. |
    | External Provider | This is a text field where users enter the name of the organization or entity that publishes the index data. |
    | Provider Product ID | This field is where you input the unique product ID or code assigned by the external provider to the index. |

5. After entering the required information, save the record.

---

### Step 3: Configure index tabs

1. After saving the index record, several configuration tabs become available.
2. Each tab contains specific settings and fields that help classify and configure the index according to its usage, type, and integration with other parts of the system. This structure ensures that each index is appropriately organized and applied in the relevant contexts, such as pricing agreements, third-party integrations, and pipeline associations.

---

#### General tab

The **General** tab is the primary configuration area where most of the index’s defining characteristics are set. This tab contains several fields, each serving a specific purpose to ensure accurate setup and integration of the index in the system.

1. Click the `General` tab.
    
     ![general_tab](./images/index_curve_definition_5.png)

2. Configure the following fields.

    | Field | Description |
    |------|-------------|
    | Status | A dropdown with two options: Active and Inactive. <br>Setting the index to Active enables it to appear in other screens and modules, making it available for use across the system. The Inactive status hides the index from other screens, effectively disabling it without deleting the record.|
    | Index Type | A dropdown with three options: Published, Internal, and LDC. <br> 1. Published: Indicates that the index is published by a provider (e.g., ICE, Platts). <br>2. Internal: Refers to indexes created within the system based on other indexes or benchmark values, such as NYMEX and Basis. <br>3. LDC: Designates indexes published by a Local Distribution Company (LDC). |
    | Index Effective Dates | Date selectors for start and end dates, defining the period during which the index is valid. This range determines when the index data will be available for use, ensuring that only current and relevant indexes are applied. |
    | Enable Index for Retail Pricing | A checkbox that, when checked, enables the index for retail pricing. If left unchecked, the index will not be applied in retail pricing scenarios. |
    | Enable Index for Wholesale/Financial Pricing | A checkbox that allows the index to be used in wholesale or financial pricing. Leaving this unchecked excludes the index from wholesale pricing applications. |
    | Index Can Be Selected for Basis Values | A checkbox indicating whether the index can be selected as a basis. When checked, the index is available as a basis option for pricing or other applications that require a basis selection. |
    | Index Can Be Selected for Cashout Values | A checkbox relevant to retail configurations, enabling the index for cashout selections when checked. This setting ensures the index is available for any cashout-related calculations. |
    | Optional Index Sub-Group | A dropdown used to categorize the index into subgroups, which helps organize indexes by specific classifications. <br>Index groups are discussed further in the **"Index group"** section below. |
    | [Holiday Schedule](../system_configuration/reference/holiday.md#step-2-create-a-holiday-set) | A dropdown populated based on holiday schedules configured in the **Holiday Set** screen. Selecting a holiday set allows the index to account for holidays, ensuring that holidays are factored into index calculations. |
    | Expiry Schedule | A dropdown where users can define the expiration schedule for the index. This schedule determines when the index expires and is no longer valid for use. |
    | Index Contains Future Daily Pricing | A checkbox that, when checked, indicates that the index contains daily pricing for future dates. Checking this option enables the use of both historical and future prices within the index. |
    | Group This Index Curve With Parent Index | A checkbox that, when checked, allows the index to be grouped with a parent index. Once enabled, a dropdown appears to select the relevant parent index. This setting helps in scenarios where the index needs to be grouped with another to form a hierarchical relationship. |
    | Parent Index/Curve | A dropdown list populated with other indexes created within the system. This dropdown only becomes active if the **"Group this index curve with parent index"** checkbox is checked, allowing users to specify the parent index. |
    | This Is a Composite of Other Indexes | When checked, marks the index as a composite index. Composite indexes are combinations of other indexes and are discussed further in the "Composite Index" section below. |
    | Index Is Inclusive of NYMEX | A checkbox that, when checked, indicates that the index includes NYMEX pricing. This is useful for indexes that incorporate NYMEX values, ensuring that this inclusion is clear in the index definition. |
    | Monthly Values Are All-In | A checkbox that, when checked, specifies that the index is monthly and represents an all-in value. Monthly indexes provide one value per month, which is used across daily pricing applications. |
    | Daily Values Are All-In | A checkbox indicating that the index is a daily index with 30 or 31 values per month. Each day of the month has its own value, making it suitable for applications needing daily pricing details.|
    | Index Values Remain Constant Until Changed | A checkbox that, when selected, keeps the index value constant until a new value is manually set. This setting is helpful in scenarios where index values are not updated frequently. |
    | Create Daily Index Records During Monthly Initialization | A checkbox enabling the creation of daily index records as part of the monthly initialization process. When checked, this setting ensures daily records are automatically generated, streamlining data management. |
    | Comments | A free-text field where users can enter any additional information or notes about the index. This field is flexible and can include observations, instructions, or other relevant details. |

---

#### Associated LDCs tab

In the **Associated LDCs** tab, you can assign specific LDC to the index. This assignment ensures that only the selected LDCs will have this Index populated in their respective transactions. If an LDC is not selected, it will not utilize the Index in any operations involving it.

![associated_ldcs](./images/index_curve_definition_6.png)

* **Table Structure:** The tab contains a comprehensive table listing all LDCs currently assigned to the Index.
* **Create Button:** This button opens a pop-up window where users can assign or unassign LDCs using the *left/right/top/bottom* arrow keys.
* **Delete Button:** This function allows users to remove the currently selected LDC record from the index.

---

#### Associated Pipelines tab

The **Associated Pipelines** tab functions similarly to the LDCs tab, providing you with the ability to link specific pipelines to the Index. Only the selected pipelines will have access to this Index for any relevant transactions, while unselected pipelines will not utilize it.

![associated_pipelines](./images/index_curve_definition_7.png)

* **Table Structure:** The tab features a table listing all pipelines assigned to the Index. 
* **Create Button:** This button launches a pop-up window where you can assign or unassign pipelines using the *left/right/top/bottom* arrow keys. 
* **Delete Button:** You can click this button to delete the currently selected pipeline from the index.

---

#### Price Agreements tab

The **[Price Agreements](../getting_started/end_users/add_price_agreement.md)** tab serves a vital role within the retail side of the system. It consolidates all price agreements that have been configured in conjunction with the Index. This centralization allows for easy management and oversight of pricing strategies associated with the Index, ensuring that all relevant agreements are accounted for and accessible.

![price_agreements](./images/index_curve_definition_8.png)

---

#### Index Groups tab

In the **Index Groups** tab, you can assign the index to a specific group of related indexes, which enhances organizational clarity and simplifies management. You can create a new Index group using the New button, allowing for greater flexibility in categorizing and associating indexes. You also have the option to either edit, update, modify or save the record.

![index_group](./images/index_curve_definition_9.png)

---

#### Composite Members tab

In this section, you will be able to manage composite indexes, which allow for the calculation of one or more indexes through a defined set of formulas and calculation methods. This tab is critical for aggregating data from various indexes to derive meaningful insights or values.

![composite_members](./images/index_curve_definition_10.png)

Below are the fields available on this tab and their detailed explanation:

| Field     | Description                          |
| ----------- | ------------------------------------ |
|Composite Calculation Method | This field is presented as a dropdown menu from which users can select the method for calculating the composite index. The chosen calculation method dictates how the index values will be processed and combined. Users must select an appropriate method that aligns with their desired calculation approach.|
|Sample Date Test | This is a date selection dropdown where users can pick a specific date. The selected date serves as a reference point to evaluate the composite index value on that day. After selecting both the composite calculation method and the sample date, users can click the Test Price button to proceed.|
|Composite Price | After the Test Price button is clicked, the calculated price for the composite index will populate this field. This price is derived based on the selected method and date. It is crucial for users to verify that the computed price aligns with their expectations and the logic of the calculation method selected. |
|Add/Edit/Delete/Cancel/Save | You can manage the underlying data that contribute to the composite index's final value. You’ll be able to either create a new record, modify, clear, delete or save the changes to the record. |
|Re-Calculate Composite Values | Using the Re-Calculate Composite Values button, you can trigger a recalculation of the composite values whenever the calculation method is modified, ensuring that any changes are reflected in the derived values.|

There is another section that is comprised of seven columns, each configured to support the formulation of composite index calculations:

| Column     | Description                          |
| ----------- | ------------------------------------ |
|Composite Member | This column lists the origin indexes that serve as the foundation for the composite index. Users must select which indexes to incorporate into their composite calculations.|
|Index Point | Here, you can specify where the values of the selected indexes will be drawn from for calculation purposes. This defines the source data for the composite index.|
|Multiplier |This field requires users to input a numeric value. The multiplier is utilized in conjunction with an operator to perform calculations on the index values.|
|Sample Value| You can input a sample value here, which helps estimate and visualize the potential outcomes of the calculations.|
|Operator | This dropdown allows users to select the type of operation that will be applied to the index values. Different operators can yield significantly different results, depending on the chosen calculation method.|
|Published Rate | This column displays the actual value of the origin index for the selected entry, allowing users to cross-check calculated values against the published rates to ensure accuracy.|
|Daily | This is a checkbox indicating whether the index is considered a daily index. When checked, it signifies that the associated calculations will pertain to daily data.|

This comprehensive structure within the Composite Members tab not only facilitates the configuration and management of composite indexes but also ensures that users can effectively validate and adjust calculations based on their specific needs and parameters.

---

#### Used in Composites tab

The **Used in Composites** tab provides insight into whether the selected index is utilized in any composite index calculations. This feature is beneficial for tracking the origin index's role in composite calculations, enhancing the user's understanding of the index's overall impact within the system.

![used_in_composites](./images/index_curve_definition_11.png)

---

#### 3rd Party Integration tab

The **[3rd Party Integration](../system_configuration/integration_points.md)** tab facilitates connections with external systems through API integration. This feature allows the nGenue system to interface with external Energy Trading and Risk Management (ETRM) systems, enabling the transfer of index values and other relevant data. Once the appropriate values and endpoints are selected and configured, the Index values will be sourced from the external ETRM, ensuring that the nGenue system remains synchronized with external data streams. This integration is crucial for users who require real-time data exchange and comprehensive operational flexibility.

![used_in_composites](./images/index_curve_definition_12.png)

---

## Key points

- Indices define pricing references across the system  
- Proper configuration ensures accurate pricing and settlement  
- Index types determine usage context (Published, Internal, LDC)  
- Composite indexes enable advanced pricing calculations  
- External integration supports real-time data synchronization 

---

## Summary

The **Index Curve Definition** screen is a key component for configuring pricing data within nGenue. By defining index attributes, assigning pipelines and LDCs, configuring composite calculations, and enabling external integrations, organizations can ensure accurate pricing references across multiple modules.

Proper index configuration supports reliable pricing strategies, consistent financial reporting, and seamless integration with external market data sources.

---