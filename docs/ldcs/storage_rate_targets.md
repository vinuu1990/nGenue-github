# Configure storage rate targets

The **Storage Rate Target** screen is used to define and manage monthly storage target percentages for each Local Distribution Company (LDC).

These targets support storage planning, regulatory reporting, seasonal demand management, and downstream processes such as forecasting, allocation, and rate modeling.

The primary purpose of the **Storage Rate Target** configuration is to:

- Define monthly target percentages for each storage category associated with an LDC.
- Build annual storage target structures for one or more planning years.
- Support downstream modules such as storage forecasting, rate allocation, and seasonal balancing.
- Allow users to maintain year-over-year target values as part of long-term planning.

---

## Prerequisites

Before configuring storage rate targets, ensure that:

- You have permission to add or modify records in the **Storage Rate Target** screen.  
- The [LDC](./ldcs_configure.md) is configured and active.  
- Planning years are available for the selected display range.  
- Related LDC rate components, forecasting or rate modules are configured (if applicable). 

---

## Procedure to configure storage rate targets

### Step 1: Access the Storage Rate Target screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Storage Rate Target* in the search bar.
4. Select `Storage Rate Target` from the results.

     ![storage_rate_target_search](./images/storage_rate_target_1.png)

5. The **Storage Rate Target** screen opens.
6. The screen contains two sections:

     - **Target Creation**: Select the LDC, define the planning year range, and generate or load the associated monthly target records.
     - **Target Categories and Monthly Targets**: Displays all storage rate categories configured for the selected LDC and their corresponding monthly target percentage values.

         ![storage_rate_target_results](./images/storage_rate_target_2.png)

        The **Storage Rate Target** screen is opened and ready for configuration.

---

### Step 2: Build storage target records

1. In the **Target Creation** section, configure the following fields:

    | Fields | Description |
    | --- | --- |
    | LDC                       | Displays all LDC configured in the system. Selecting an LDC loads the categories associated with that LDC. This field is required.    |
    | Display Range (From Year) | The starting year for which users want to view or build storage targets. The dropdown includes all active planning years.                                      |
    | Display Range (To Year)   | The ending year of the planning period. The system builds one target row per month for every year between the start and end years.                             |
    | Build Targets             | Generates the monthly target rows for the selected LDC and year range. If data already exists, the system loads existing records rather than overwriting them. |

2. Click `Build Targets`.

3. The system:

     - Creates monthly target rows if no data exists.  
     - Loads existing data if already configured. 

4. Target rows are generated or loaded for the selected year range.

---

### Step 3: Update monthly storage targets


1. In the **Target Categories and Monthly Targets** section:

    - Select a `storage category` from the left panel.  
    - Review the monthly rows displayed for the selected category.  

2. Update the **Target %** values for each month as required.

    | Fields | Description |
    | --- | --- |
    | Month    | Displays the calendar month number (1-12). This field is generated automatically.                                                           |
    | Year     | Displays the year associated with the row. This is also system-generated based on user-selected display range.                              |
    | Target % | The monthly storage target percentage for the selected category. Users can edit this value to set the planned storage level for each month. |

3. Repeat this for all required categories.

---

### Step 4: Save the configuration

1. Save the changes using the system’s `Save` option.

---

### Step 5: Verify the configuration

1. Confirm that:

    - Target rows exist for all selected years.  
    - Monthly percentages are entered correctly.  
    - All required categories are updated.  

2. Validate that targets are available for:

    - Forecasting  
    - Allocation  
    - Rate modeling  

---

## Key points

- The **LDC** field must be selected before building or reviewing targets.
- Storage targets define monthly allocation percentages for each category.  
- Targets are created for each month within the selected year range.  
- Categories are predefined and cannot be created in this screen.  
- Target percentages directly impact forecasting and allocation processes.  
- Multi-year planning is supported through the display range.

---

## Summary

The **Storage Rate Target** configuration enables you to define structured, multi-year storage planning values for each LDC.

By building target rows and maintaining monthly percentages across categories, you ensure accurate forecasting, consistent allocation, and reliable downstream processing within **nGenue**.

---