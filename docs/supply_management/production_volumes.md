# Review production volumes

Production volume review helps organizations monitor and validate the quantities of natural gas produced at individual production meters and delivered into the pipeline system. These production readings are used throughout supply-management operations to support balancing, forecasting, settlement, production accounting, upstream deal reconciliation, and operational reporting activities.

Production volumes are generated from imported production meter reads and then converted into standardized units using configured conversion and fuel factors. The system tracks production data by meter, reporting period, import session, pipeline zone, and delivery location, allowing users to analyze both detailed meter-level activity and summarized production reporting data.

In nGenue, the **Production Volumes** screen allows users to retrieve production meter read sessions, review converted production data, analyze meter-level volume information, and generate pipeline-aligned production reporting details used in supply-management workflows.

---

## Business benefits

* Helps organizations monitor natural gas production activity by meter and reporting period.
* Supports balancing, forecasting, and settlement workflows.
* Provides visibility into imported production meter read sessions.
* Helps validate converted production volumes and fuel adjustments.
* Supports upstream deal reconciliation and supply accounting activities.
* Improves production-volume reporting accuracy across pipeline zones and delivery locations.
* Helps identify missing or incomplete production meter reads.
* Supports operational and financial production reporting processes.

---

## Prerequisites

Before reviewing production volumes, ensure that:

* You have permission to view records in the **Production Volumes** screen.
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* Required [Local Distribution Company (LDC)](../ldcs/ldcs_configure.md) configurations are completed.
* Required [facility](../facility_management/add_facility.md) configurations are completed.
* Required [end user](../getting_started/end_users/create_end_user.md) configurations are completed.
* Production meter read data is imported into the system for the required reporting period.

---

## Procedure to review production volumes

### Step 1: Access the Production Volumes screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *Production Volumes* in the search bar.
4. Select `Production Volumes` from the search results.

     ![production_volumes](../supply_management/images/production_vol_nav.png)

5. The **Production Volumes** screen opens.

6. Review the available screen sections:

    * **Production Meter Read Query**: Allows users to filter and retrieve imported production meter read sessions.
    * **Production Meter Read Results**: Displays the imported production meter read sessions and related reporting details.

7. Review the available tabs in the **Production Meter Read Results** section:

    * **Production Meter Volume Data**: Displays detailed production meter read information and converted production values.
    * **Production Meter Volume Reporting**: Displays summarized production reporting data organized by pipeline and delivery information.

         ![production_volumes](../supply_management/images/prod_vol_screen.png)

---

### Step 2: Configure production meter read query filters

1. In the **Production Meter Read Query** section, enter the required details.

    | Field | Description |
    |------|-------------|
    | Filter by Session ID | Enter a session ID to retrieve a specific production meter read import session. |
    | Filter by Session Date Range | Select the start date and end date used to filter production meter read sessions within the selected date range. |
    | LDC | Select the LDC associated with the imported production meter read file. |
    | Filter by File Name | Enter the import file name used to retrieve matching production meter read sessions. |
    | Filter by Import/Export Type | Select the import or export type used to filter the production meter read sessions. |
    | Filter by User | Select the user whose production meter read sessions should be displayed. |
    | Search in Text Row | Enter text used to search within the raw imported production meter read lines. |
    | Hide Unused Types from Lookup | Enable this option to hide inactive or unused import types from the lookup lists. |
    | Hide Sessions with 0 Rows | Enable this option to suppress sessions that do not contain imported production meter read records. |

---

### Step 3: Load production meter read sessions

1. Review the selected query filters.

2. Click `Load Session Data` to retrieve the matching production meter read sessions.

     ![production_volumes](../supply_management/images/prod_vol_load.png)

3. The system loads the matching production meter read sessions into the **Production Meter Read Results** section.

---

### Step 4: Review production meter volume data

1. Go to the **Production Meter Volume Data** tab.

2. Review the detailed production meter volume records.

3. Verify the production meter readings, converted volumes, conversion rates, and fuel factors.

4. Review the available production meter volume data fields.

    | Field | Description |
    |------|-------------|
    | ID # | Displays the unique system identifier associated with the production meter read record. |
    | Production Meter | Displays the production meter associated with the recorded production volumes. |
    | Read Start Date | Displays the start date of the production meter reading period. |
    | Read End Date | Displays the end date of the production meter reading period. |
    | RAW Volumes | Displays the original imported production volume before conversion processing. |
    | RAW UOM | Displays the unit of measure associated with the imported production volume. |
    | Converted Volume | Displays the calculated production volume after conversion and fuel adjustments are applied. |
    | Converted UOM | Displays the unit of measure used after conversion processing. |
    | Data Source Note | Displays notes or identifiers describing the source of the imported production data. |
    | Conv Rate | Displays the conversion rate applied to calculate the converted production volume. |
    | Fuel Rate | Displays the fuel deduction factor applied to the production volume. |
    | Date Created | Displays the date and time when the production meter read record was created. |
    | Created By | Displays the user who created or imported the production meter read record. |
    | Date Modified | Displays the date and time when the production meter read record was last updated. |
    | Modified By | Displays the user who last modified the production meter read record. |
    | BAV | Displays the production volume aligned to the Base Annual Volume calculation. |
    | External Ref | Displays the external reference number used for cross-system reconciliation. |

---

### Step 5: Review production meter volume reporting

1. Go to the **Production Meter Volume Reporting** tab.

2. Review the summarized production reporting information.

3. Verify the pipeline zone, delivery location, production volume, and imbalance-related details.

4. Review the available production meter reporting fields.

    | Field | Description |
    |------|-------------|
    | Pipeline Zone | Displays the pipeline zone associated with the production meter. |
    | Location | Displays the delivery or receipt location associated with the production meter data. |
    | Counterparty | Displays the counterparty associated with the production meter activity. |
    | Start Date | Displays the beginning date of the reported production period. |
    | End Date | Displays the ending date of the reported production period. |
    | Daily Date | Displays the daily reporting date for the production entry. |
    | UOM | Displays the unit of measure associated with the reported production quantity. |
    | Fuel | Displays the fuel deduction percentage or quantity applied to the production volume. |
    | Energy Factor | Displays the conversion factor used for volume-to-energy calculations. |
    | Missing Read | Displays whether the production meter read is missing or incomplete for the selected date. |
    | Daily | Displays the calculated daily production volume. |
    | Daily Volume in MMBTU | Displays the daily production volume expressed in MMBTU. |
    | Daily Volume in MCF | Displays the daily production volume expressed in MCF. |
    | Month - Year | Displays the reporting month and year associated with the production record. |
    | Pipeline | Displays the pipeline associated with the production meter delivery. |
    | Deal ID | Displays the upstream deal or purchase transaction associated with the production volume. |

     ![production_volumes](../supply_management/images/prod_vol_results.png)

---

## Key points

* Production volumes represent measured natural gas quantities received from production meters.
* Imported production meter reads are converted using configured conversion and fuel factors.
* Production volume data supports balancing, forecasting, settlement, and production accounting workflows.
* The **Production Meter Volume Data** tab displays detailed meter-level production records.
* The **Production Meter Volume Reporting** tab displays summarized pipeline-aligned reporting information.
* Missing or incomplete production meter reads can be identified using the reporting fields.
* Production volume data supports upstream deal reconciliation and operational reporting processes.

---

## Summary

Production volume review helps organizations validate and analyze imported natural gas production readings used in supply-management operations.

By reviewing production meter read sessions, converted production values, pipeline reporting information, and production reconciliation details, users can improve operational visibility, support balancing and settlement activities, validate production accounting data, and maintain accurate supply-management reporting within nGenue.

---