# Configure supply region

Supply regions define operational and financial groupings used across deals, pipelines, LDCs, and price agreements. At least one supply region must exist before you create deals, pipelines, or pricing configurations.

**Supply Region** configuration also captures accounting, reporting, and **Weighted Average Cost of Gas (WACOG)** data. Proper configuration ensures accurate cost tracking, allocation, and financial visibility.

<!-- 
Configuring a supply region impacts multiple operational and financial screens. Users see configured supply regions in dropdown fields across modules such as deals, pipelines, LDCs, and price agreements.

In several processes, such as creating a deal, configuring a new pipeline, creating an LDC, or defining a price agreement, at least one supply region must exist.

The supply region configuration captures accounting, reporting, and **Weighted Average Cost of Gas (WACOG)** information.  -->

---

## Prerequisites

Before you configure a supply region, ensure that:

- You have permission to add or modify records in the **Supply Region** screen.
- If linking to a business unit, it is configured in the **[Internal Book Structure](inbook_structure.md)**.
- If linking to a WACOG pool, it is created in the **[Supply WACOG Pool Configuration](../system_configuration/supply_wacog_pool.md)**.

<!-- 
- If linking to a business unit, the business unit is already configured in the **[Internal Book Structure](inbook_structure.md)** screen.
- If linking to a WACOG pool, the pool is created in the **[Supply WACOG Pool Configuration](../system_configuration/supply_wacog_pool.md)** screen. -->

---

## Procedure to configure a supply region

### Step 1: Access the Supply Region screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *supply region* in the search bar.
4. Select `Supply Regions` from results.

    ![supply_region_sections](./images/supply_region_1.png)

5. The screen contains two main sections:

      - **Supply Region Selection** – Displays existing supply region records.
      - **Supply Region Configuration** – Allows you to create, edit, save, or delete records.

        ![supply_region_sections](./images/supply_region_2.png)

        The supply region screen is opened and ready for configuration.

6. The following action icons are available:

    | Icon | Description |
    |------|------------|
    | ![](./images/icons/add_record_icon.png) | Add supply region record |
    | ![](./images/icons/edit_record_icon.png) | Edit selected record |
    | ![](./images/icons/save_icon.png) | Save record |
    | ![](./images/icons/edit_current_icon.png) | Cancel changes |
    | ![](./images/icons/delete_icon.png) | Delete record |

---

### Step 2: Create a supply region

1. In supply region configuration, click `Add Supply Region Record`.
2. Enter the required fields:

     | Field | Description |
     |-------|------------|
     | Supply Region ID | Auto-generated unique identifier created when the record is saved. | Auto-generated | Y | System | N/A |
     | Code | Unique identifier for the supply region. <br>Example: Supply Region Name: *ABC Supply Region* → Code: *ABSR* | String | Y | User input | **Pipeline Location** |
     | Supply Region Name | Name of the supply region used across operational screens. | String | Y | User input | **Pipeline**, **Pipeline Location**, **Deal Management** |
     | [Business Unit](./inbook_structure.md#business-unit) | Business unit linked to this supply region. | Dropdown | N | **Internal Book Structure** | N/A |
     | [Supply WACOG Pool](../system_configuration/supply_wacog_pool.md) | Links WACOG pool for blended cost calculation. If multiple contracts supply gas, the WACOG pool calculates a weighted average cost for billing and reporting. | Dropdown | N | **Supply WACOG Pool Configuration** | N/A |
     | [GL Expense Account](../system_configuration/configure_chart_of_accounts.md) | GL account used to record operational expenses such as transportation and storage. | Dropdown | N | **Chart of Accounts** | N/A |
     | [GL A/P Account](../system_configuration/configure_chart_of_accounts.md) | GL account used to track payables related to supply operations. | Dropdown | N | **Chart of Accounts** | N/A |
     | [GL A/R Account](../system_configuration/configure_chart_of_accounts.md) | GL account used to track receivables related to supply operations. | Dropdown | N | **Chart of Accounts** | N/A |
     | Description | Additional explanatory notes. | String | N | User input | **Pipeline**, **Deal Management** |

3. After entering required fields, click `Save`.

    ![save_the_changes](./images/supply_region_3.png)

    The supply region is created.

#### Integration points

The fields in the **Integration Points** section are automatically populated when third-party systems are integrated. If integrations are not configured, leave these fields blank.

| Integration Point | Purpose | System Usage |
|------------------|----------|--------------|
| CRM | Stores customer data | Retrieves customer records |
| ETRM | Records gas purchases and cost data | Calculates supply cost |
| GL ID | Financial system identifier | Posts billing and accounting entries |
| Sales Portal | Captures new deals | Converts deals into contracts |

---

### Step 3: Configure credit limits for supply region

Credit limits control financial exposure and enforce risk boundaries for a supply region.

#### Step 3.1: Create a limit type

1. Open the **Limit Type** screen.

    ![limit_type](./images/Search_limit_type.png)

2. Click `Add a Limit Type`.
3. Enter the following:

     - `Code` – Enter *unique limit code*
     - `Limit Type Name` – Enter *descriptive limit name*
     - `Limit Sub Group` – Select the appropriate subgroup from the dropdown.
     - `Data Caption` – Enter *caption text*
     - `Value Data Type` – Select from dropdown
     - `Limit type ID` – Auto-generated by the system.

4. Click `Save`.

    ![limit_type_settings](./images/limit_type.png)

#### Step 3.2: Assign credit limit to supply region

1. Open the **Limit Entity Type** tab.
2. Click `Add New Limit Entity`.
3. Select `Supply Region` from the entity dropdown.

    ![limit_entity_type](./images/limit_entity_type.png)

4. Return to the **Supply Region** screen.
5. Open the **Credit Limits** tab.
6. Right-click and select `Add Credit Type`.

7. In the **Limit Entry** window, enter:

     - `Supply Region` – Auto-populated with the supply region name.
     - `Limit` – Select the limit type from the dropdown.
     - `Value` – Enter the credit limit amount.
     - `Currency` – Select the currency from the dropdown.
     - `Effective From` – Select start date.
     - `Through` – Select end date.
     - `Note` – Enter additional remarks.

12. Click `Accept`.

    ![limit_entry](./images/limit_entry.png)

    Credit limits are applied to the supply region.

---

## Key points

- A supply region must be configured before creating deals, pipelines, or pricing configurations  
- Supply regions are used across multiple modules, including deals, pipelines, and price agreements  
- Proper configuration ensures accurate cost tracking, reporting, and financial visibility  
- Supply regions can be linked to business units, WACOG pools, and GL accounts  
- Incorrect or incomplete configuration can impact financial reporting and operational workflows  

---

## Summary

Supply regions play a critical role in operational classification, cost allocation, accounting integration, and WACOG calculations.

Proper configuration ensures:

- Accurate cost tracking  
- Correct GL posting  
- Structured reporting  
- Controlled financial exposure  
- Seamless integration with deal, pipeline, and pricing workflows  

A well-configured **Supply Region** strengthens operational discipline and financial transparency across nGenue.

---
