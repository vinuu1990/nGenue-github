# View monthly/cycle meter read history

Monthly and cycle meter read history represents recorded natural gas consumption volumes captured from Local Distribution Company (LDC), meters, and billing systems over defined billing or cycle periods. These records serve as the source for actual usage and are essential for reconciliation, billing, and imbalance resolution.

The **Monthly/Cycle Meter Read History** screen allows users to view, filter, and manage historical meter read data sourced from actual, estimated, or adjusted readings. This historical data forms the foundation for usage validation, forecast accuracy analysis, and downstream billing and settlement processes.

---

## Prerequisites

Before working on the **Monthly/Cycle Meter Read History** screen, ensure the following prerequisites are met: 

- Ensure the **nGenue** application is installed and use valid login credentials to log into the application.
- Configure the user permissions including [**User type**](../system_configuration/security_group/user_types.md), [**Security user**](../system_configuration/security_group/security_user_configuration.md), [**Security group**](../system_configuration/security_group/security_group_configuration.md), [**Security assign user**](../system_configuration/security_group/security_group_assign_users.md), and [**Security assign permissions**](../system_configuration/security_group/security_group_assign_permissions.md) in their respective screens to enable access to the **Monthly/Cycle Meter Read History (Volume management)** screen.
- [**LDC**](../ldcs/ldcs_configure.md), [**Pool**](../ldcs/pool_management/configure_pool_management.md), [**End user**](../getting_started/end_users/create_end_user.md), and [**Facility**](../facility_management/add_facility.md) and **WACOG** are properly configured and usage data is available for the selected entity.

---

## Procedure to view monthly/cycle meter read history

### Step 1: Navigate to the Monthly/Cycle Meter Read History screen

1. Log in to **nGenue** application.
2. Click the **Search** icon and enter *Monthly/cycle Meter Read History* in the search bar.
3. Double-click **Monthly/Cycle Meter Read History** to open the respective screen.

4. In **Monthly/Cycle Meter Read History (Volume management)** screen consists of two sections:
   
    1. **Usage History Query**: This section defines which pipelines, contracts, and time period are evaluated.
    1. **Usage History Records**: This section displays calculated imbalances across transport, storage, pooling, and delivery points.

        ![monthly/cycle_meter_reads](../volume_management/images/monthly_meter_reads_screen.png)

### Step 2: Execute the query

1. Enable and select the fields available in the **Usage History Query** section to retrieve the meter reads data.

    | Fields | Description |
    |------------|------------|
    | Filter by LDC | Select the LDC to filter meter records by LDC. |
    | Filter by Pool | Select the pool to filter records for the selected active end user. |
    | End user (Active only) | Select the active end user to retrieve the records for the chosen end user. |
    | Facility (Active only) | Select the facility to retrieve the records for the chosen facility. |
    | Parent customer | Select the parent customer to filter records by parent customer.  |
    | Account | Select the end user account to retrieve data associated to that end user account. |
    | Import session | Provide import session ID to filter records by the import session in which the data is loaded. |
    | Billing month | Select the billing month and year to filter records by billing month. |
    | End month | Select the end month to filter records by ending month of the read period. |
    | Cycle month | Select the cycle month to filter records by meter cycle month. |
    | Marketer | Select the marketer to retrieve the data by chosen marketer. |
    | Filter by starting read date | Select the starting read date to retrieve the data from that specified read date. |
    | Filter by ending read date | Select the ending read date to retrieve the data to that specified read date.|
    | Filter by date and time imported | Specify the date and time imported to filter records based on that. |
    | LDC ref number | Provide LDC ref number to filter records related to it. |
    | Only show non-actualized estimates | Select this checkbox to display only estimated records that have not been actualized. |
    | View mode | Select this to only view the displayed records. |
    | Entry mode | Select this to allow import or manual entry for the selected records. |
    | Billing status | Select the billing status to filter records by billing status such as **Not for billing**, **Ready to bill**, **Billed**, **Billing held up**, **Ready for true up**. One or more of these checkboxes can be selected to define billing status to retrieve data based on that. |
    | Sources | Select the data source to retrieve records such as **History**, **Volume to bill**, **Estimate to bill**, **Cancel**, **Other**. One or more of these checkboxes can be selected to define billing source to retrieve data based on that. |
    | Sort by | Select the sort order of the retrieved data from the drop-down. |

2. Click **Load Meter Reads** to load the data of meter reads based on the selected criteria.

    ![monthly/cycle_meter_reads](../volume_management/images/monthly_meter_reads_query.png)

### Step 3: View monthly/cycle meter read history

1. After executing the query the meter read history based on specified criteria will be displayed in the **Usage History Records** section with following fields:

    | Fields | Description |
    |------------|------------|
    | LDC | Specifies the associated LDC. |
    | End user | Specifies the end user name. |
    | Facility | Specifies the associated facility. |
    | Facility account | Specifies the facility account number. |
    | Start date | Specifies the start date of the meter read period. |
    | End date | Specifies the end date of the meter read period. |
    | Volume | Specifies the measured volume for the period. |
    | UOM | Specifies the UOM for the recorded volume. |
    | Converted volume | Specifies the converted volume based on the selected UOM. |
    | Converted UOM | Specifies the converted unit of measure. |
    | Volume billed | Specifies the volume billed for the period. |
    | Rev volume | Specifies the revised volume.|
    | Source | Specifies the source of the meter read record. |
    | Meter # | Specifies the meter identifier. |
    | WACOG price | Specifies the Weighted Average Cost of Gas price. |
    | Billing status | Specifies the current billing status of the record. |
    | Proj vol | Specifies the projected volume associated with the record. |
    | Facility ID | Specifies the unique identifier for the facility. |
    | Period ID billed | Specifies the bill period identifier. |
    | Commission paid | Indicates whether commission has been paid. |
    | Bill month | Specifies the billing month. |
    | Bill year | Specifies the billing year. |
    | Rec ID | Specifies the unique identifier for the record. |

    ![monthly/cycle_meter_reads](../volume_management/images/monthly_meter_read_rec.png)

### Step 4: Add and Edit meter read record

1. In the **Usage History Record** section, click **Add a meter read record** icon to create a new record or **Edit a meter read record** to modify the existing record.
2. Select **LDC** and specify **UOM** and **Converted UOM**. 
3. Click **Save a meter read record**.

    ![monthly/cycle_meter_reads](../volume_management/images/monthly_meter_read_add.png)

---

## Summary

The **Monthly/Cycle Meter Read History** screen provides detailed visibility into historical natural gas consumption data. By consolidating meter reads from multiple sources and supporting review, adjustment, and audit, nGenue ensures accurate usage reconciliation, reliable billing, and effective imbalance management across billing cycles.

---