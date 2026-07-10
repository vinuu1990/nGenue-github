# View volume overview details

A parameter-driven analytical component that provides a consolidated view of volume data across daily and monthly timeframes for selected operational dimensions. This functionality enables users to analyze consumption trends, validate volume sources, and compare estimated, metered, and best volume values within **nGenue**.

The **Volume Overview** screen defines how volume data is filtered, aggregated, and displayed across LDCs, pools, pipelines, and end users. Proper use ensures accurate forecasting, reliable reconciliation, and operational transparency.

---

## Prerequisites

Before you review volume overview details, ensure that:

- You have permission to add or modify records in the **Volume Overview** screen.
- The selected [LDC](../ldcs/ldcs_configure.md) is configured and active.
- Volume data exists for the selected date range.
- Associated [pools](../ldcs/pool_management/configure_pool_management.md), [pipelines](../getting_started/configure_pipeline.md), and [facilities](../facility_management/add_facility.md) are configured where applicable.

---

## Procedure to view volume overview details

### Step 1: Access the Volume Overview screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Volume overview_ in the search bar.
4. Select `Volume Overview` from the results.

    ![volume_overview_1](./images/volume_overview_1.png)

5. The **Volume Overview** screen opens.
6. The screen contains two sections:

    - **Filter Query**: Defines retrieval and layout criteria.
    - **Volume Overview Details**: Displays retrieved volume data.

         ![volume_overview_2](./images/volume_overview_2.png)

---

### Step 2: Configure filter query criteria

1. The **Filter Query** section controls how the system retrieves and displays volume data.

| Field             | Description                                                                 |
| ----------------- | --------------------------------------------------------------------------- |
| LDC               | Select the Local Distribution Company for which volume data is displayed.   |
| Rate / Rider      | Select the rate or rider used to filter the volume data.                    |
| Pool              | Select the pool used to filter the volume data, when applicable.            |
| End User          | Select the end user for which volume data is retrieved.                     |
| Pipeline          | Select the pipeline used to filter the volume data.                         |
| Pipeline Location | Select the pipeline location used to filter the volume data.                |
| Start / End Date  | Enter the date range for which volume data is retrieved.                    |
| Mode              | Select whether to display **Daily**, **Monthly**, or **Both** volume types. |

2. After defining the criteria, click `Load Volume Details` to retrieve the data.

    ![volume_overview_3](./images/volume_overview_3.png)

---

### Step 3: Configure layout options (optional)

The **View as Layout Configuration** section allows you to create, modify, and manage custom grid layouts.

- **Layout Name**: Name of the layout configuration being created or selected.                                       
- **Public / Private**: Determines whether the layout is available only to the user (**Private**) or shared (**Public**). 
- **Select Layout**: Allows selection of an existing saved layout configuration.                                       

---

### Step 4: Review volume overview details

1. The **Volume Overview Details** section displays retrieved records.

2. Users can switch between:

    - **Monthly View**: Aggregated monthly volume data
    - **Daily View**: Daily-level volume records

---

### Step 5: Review volume data attributes

1. Review the volume data displayed in the results grid.
2. Use the below fields to analyze volume details:

    | Field            | Description                                                                     |
    | ---------------- | ------------------------------------------------------------------------------- |
    | Year             | Year associated with the volume data.                                           |
    | Month            | Month associated with the volume data.                                          |
    | Daily Read       | Actual daily metered volume values, if available.                               |
    | Monthly Estimate | Estimated volume values calculated for the month.                               |
    | Best Volume      | System-determined best volume based on available sources.                       |
    | Status           | Indicates the processing or posting status of the volume.                       |
    | Status As Of     | Date as of which the volume status is applicable.                               |
    | Cycle Read       | Identifies the billing or read cycle associated with the volume.                |
    | Load Profile     | Load profile used in volume calculation.                                        |
    | Volume Source    | Source from which the volume was derived (metered, estimated, projected, etc.). |
    | LDC              | LDC associated with the volume data.                                            |
    | Facility         | Facility contributing to the volume.                                            |
    | Pool             | Pool associated with the volume.                                                |
    | Rate Class       | Rate class applied to the volume.                                               |
    | End User         | End user associated with the volume record.                                     |

3. Use the grid sorting, grouping, and filtering options to analyze volume trends and identify discrepancies.

    ![volume_overview_4](./images/volume_overview_4.png)

---

### Step 6: Verify the configuration

1. Confirm that:

    - Volume records are accurate.
    - Filters are correctly applied.
    - Daily and monthly views align with expected results.

2. Volume overview analysis is complete.

---

## Key points

- The **Volume Overview** screen provides consolidated daily and monthly visibility into volume data.
- Mode selection controls whether daily, monthly, or combined volume data is displayed.
- Supports forecasting, reconciliation, and operational analysis workflows.
- **Best Volume** represents the system-selected optimal value used for downstream processes.
- Flexible layout configurations improve usability and support different analysis needs.
- Enables validation of both metered and estimated volume data for accuracy and consistency.

---

## Summary

The **Volume Overview** screen enables you to analyze and validate operational volume data within **nGenue**.

By combining flexible filtering, configurable layouts, and consolidated volume metrics, this screen supports forecasting, billing validation, reconciliation, and operational decision-making across gas management workflows.

---