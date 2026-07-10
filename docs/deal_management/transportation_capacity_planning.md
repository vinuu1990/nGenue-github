# Configure transportation capacity planning

The **Transportation Capacity Planning** screen is used to analyze, forecast, and plan the receipt and delivery volumes of natural gas across pipelines for selected locations, zones, and time periods.

Use this screen to monitor pipeline capacity usage and plan allocations on a **daily**, **monthly**, or **future** basis.

The primary purpose of the **Transportation Capacity Planning** screen is to:

* View and manage available transportation capacity across pipeline locations.  
* Perform daily, monthly, or future capacity allocations.  
* Project capacity utilization for future years based on pipeline configurations.  
* Support operational, commercial, and strategic planning for transportation deals.  

---

## Prerequisites

Before you configure transportation capacity planning, ensure that:

- You have permission to access the **Transportation Capacity Planning** screen.
- Required [counterparties](../getting_started/counterparty/create_counterparty.md) are configured.
- [Legal entities](../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) and [business units](../getting_started/configure_book_structure.md#step-3-add-a-business-unit) are set up.
- [Supply regions](../getting_started/configure_supply_region.md) and [pipelines](../getting_started/configure_pipeline.md) are configured.
- [Portfolios](../getting_started/configure_book_structure.md#step-4-add-a-portfolio) and [strategy](../getting_started/configure_book_structure.md#step-5-add-a-strategy) are defined.
- [Pipeline Zone Location (PZL)](../getting_started/pipeline.md) screen and required fields are configured.
- [Pipeline contracts](../etrm/configure_pipeline_scheduling.md) with defined Maximum Daily Quantity (MDQ) are available.
- [Physical buy deals](./types_of_deal/physical_deal.md) are linked to pipelines.
- Operational area and market area configurations are available.

---

## Procedure to configure transportation capacity planning

### Step 1: Access the Transportation Capacity Planning screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Transportation Capacity_ in the search bar.
4. Select `Transportation Capacity Planning` from the results.
 ![transportation_capacity_planning_1](./images/transportation_capacity_planning_1.png)

5. The **Transportation Capacity Planning** screen opens.
6. The screen includes two sections:

    - **Transportation Capacity Planning Query** – Apply filters and load projections  
    - **Transportation Capacity Planning Results** – View allocation and projection data  

     ![transportation_capacity_planning_2](./images/transportation_capacity_planning_2.png)

---

### Step 2: Configure query filters

The **Transportation Capacity Planning Query** section allows users to filter and load pipeline capacity data.

1. Select the required filters. The filters include:

    | Field | Description |
    |--------|--------------|
    | Pipeline (required) | Displays all configured pipelines. This field is mandatory. |
    | Zone | Displays zones linked to the selected pipeline. |
    | Location | Displays locations within the selected zone and pipeline. |
    | Meter | Displays meters configured under the selected location. |
    | Parent location rollup | Aggregates data for all sub-locations under the parent location. |
    | Definition month/year | Defines the planning period. |
    | Number of years | Defines projection duration. |
    | Projection date | Defines the effective date. Defaults to the current date. |
    | Supply area | Source region of natural gas. |
    | Op area | Operational area for the pipeline or location. |
    | Market area | Market where gas is consumed. |

2. Click `Load Projection` to display results.

    ![transportation_capacity_planning_3](./images/transportation_capacity_planning_3.png)

---

#### Transportation Capacity Planning tabs

Use **Transportation Capacity Planning Results** tabs to manage allocations and projections. The section includes:

- **Daily Allocation**
- **Monthly Allocation**
- **Future Allocation**
- **Projection Definition**

Each tab supports a specific planning function.

---

##### Daily Allocation tab

The **Daily Allocation** tab displays and manages gas allocations on a daily basis.

The toolbar contains six icons (left to right):

| Icon | Name | Description |
| --- | ---- | --- |
| ![add_record_icon](../assets/images/icons/add_record_icon.png) | Add new daily allocation record | Creates a new allocation record. <br>1. Click the icon.<br>2. A blank row appears with *Unsaved* selected.<br>3. Enter required details.<br>4. Click **Save**. |
| ![edit_record_icon](../assets/images/icons/edit_record_icon.png) | Edit daily allocation record | Edits a selected record.<br>1. Select a row.<br>2. Click **Edit**.<br>3. Update fields.<br>4. Click **Save** or **Cancel**. |
| ![save_record_icon](../assets/images/icons/save_icon.png) | Save daily allocation record | Saves changes and clears *Unsaved*. Updates audit fields. |
| ![cancel_record_icon](../assets/images/icons/refresh_records.png) | Cancel changes | Discards unsaved changes. Saved records remain unchanged. |
| ![delete_record_icon](../assets/images/icons/delete_icon.png) | Delete daily allocation record | Deletes selected records. |
| ![split_record_icon](../assets/images/icons/split_daily_allocation.png) | Split daily allocation record | Splits a record.<br>1. Select a record.<br>2. Choose split method.<br>3. Enter details.<br>4. Save records.<br>Volumes must match the original. |

The following table describes the fields in the **Daily Allocation** grid:

| Field | Description |
|--------|--------------|
| Unsaved | Indicates whether the record is saved. |
| Alloc exists | Indicates whether an allocation exists for the day. |
| Allocation date | Date of the allocation. |
| Allocation description | Description or note. |
| Rec meter # | Receipt meter number. |
| Del meter # | Delivery meter number. |
| Total volume | Total capacity for the day. |
| Allocated volume | Assigned volume. |
| Remaining volume | Unallocated capacity. |
| Pipeline rate schedule | Applied rate schedule. |
| Receipt pipeline name | Pipeline receiving gas. |
| Rec pipe abbrev | Receipt pipeline abbreviation. |
| Receipt location name | Receipt location. |
| Receipt zone name | Receipt zone. |
| Rec zone | Receipt zone identifier. |
| Rec location abbrev | Receipt location abbreviation. |
| Rec location type | Location type. |
| Delivery location name | Delivery location. |
| Delivery pipeline name | Delivery pipeline. |
| Del pipe abbrev | Delivery pipeline abbreviation. |
| Delivery zone name | Delivery zone. |
| Del zone | Delivery zone identifier. |
| Pipeline projection def ID | Projection definition ID. |
| Pipeline projection alloc ID | Allocation ID. |
| Rec pipeline ID | Receipt pipeline ID. |
| Rec pipeline zone ID | Receipt zone ID. |
| Del pipeline ID | Delivery pipeline ID. |
| Del pipeline zone ID | Delivery zone ID. |
| Updated by | Last modified by. |
| Last updated | Last update timestamp. |
| Fuel % | Fuel percentage. |
| Fuel vol | Fuel volume. |
| After fuel | Net volume after fuel. |
| View rec pipeline location ID | Receipt location ID. |
| View del pipeline location ID | Delivery location ID. |
| Del abbrev | Delivery location abbreviation. |

---

##### Monthly Allocation tab

The **Monthly Allocation** tab allows users to plan capacity on a monthly basis.

| Field | Description |
| ----------------- | --------------------------------------------------------------- |
| Receipt pipeline | Pipeline where gas is received. |
| Receipt zone | Receipt zone. |
| Receipt location | Receipt location. |
| Receipt meter | Receipt meter. |
| Delivery pipeline | Delivery pipeline. |
| Delivery zone | Delivery zone. |
| Delivery location | Delivery location. |
| Rate schedule | Applied rate. |
| Total volume | Total monthly capacity. |
| Remaining volume | Remaining capacity. |

This tab provides a consolidated monthly view.

---

##### Future Allocation tab

The **Future Allocation** tab allows users to plan future capacity.

| Field | Description |
| --- | --- |
| Receipt pipeline | Receipt pipeline. |
| Receipt zone | Receipt zone. |
| Receipt location | Receipt location. |
| Receipt meter | Receipt meter. |
| Delivery pipeline | Delivery pipeline. |
| Delivery zone | Delivery zone. |
| Delivery location | Delivery location. |
| Rate schedule | Rate used for planning. |

This tab supports multi-year planning.

---

##### Projection Definition tab

The **Projection Definition** tab manages projection configurations.

| Field | Description|
| ------------------------- | ------------------------------------------------------------------------ |
| Definition description | Projection description. |
| Start date | Start date. |
| End date | End date. |
| Season start / season end | Seasonal period. |
| Pipeline rate schedule | Rate schedule. |
| Delivery meter # | Delivery meter. |
| Receipt meter # | Receipt meter. |
| Receipt location name | Receipt location. |
| Delivery location name | Delivery location. |
| Rec abbrev / del abbrev | Location abbreviations. |
| Rec zone code | Receipt zone code. |
| Receipt zone name | Receipt zone. |
| Receipt pipeline name | Receipt pipeline. |
| Rec pipe | Receipt pipeline abbreviation. |
| Delivery pipeline name | Delivery pipeline. |
| Del pipe | Delivery pipeline abbreviation. |
| Receipt market area | Receipt market area. |
| Delivery market area | Delivery market area. |
| Receipt operating area | Receipt operational area. |
| Delivery operating area | Delivery operational area. |
| Receipt supply region | Source region. |
| Delivery supply region | Delivery region. |
| Updated by | Last modified by. |
| Last updated | Last update timestamp. |

 ![transportation_capacity_planning_4](./images/transportation_capacity_planning_4.png)

---

## Key points

- Select a Pipeline before running any query.  
- Click `Load Projection` after applying filters.  
- Daily, monthly, and future allocations operate independently.  
- Verify **Remaining Volume** and **Fuel %** for accuracy.  
- Save all changes before exiting the screen.  

---

## Summary

The **Transportation Capacity Planning** screen provides tools to monitor, plan, and project transportation capacity across pipelines and locations.

It enables pipeline operators and analysts to:

- Allocate capacity efficiently  
- Monitor utilization  
- Identify constraints  
- Forecast future capacity needs  

---