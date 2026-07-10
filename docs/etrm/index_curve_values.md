# View index curve values

An index curve value represents market-based pricing data used to determine commodity prices for a specific location, pipeline, product, or time period. These values may be externally published or internally maintained and serve as key inputs for billing, settlements, forecasting, and risk analysis.

Index curve values are used wherever pricing is tied to market indices. They support calculations such as payments, accruals, mark-to-market valuations, and exposure across pricing and settlement processes.

Index and curve setups are defined in the **Index/Curve Definition** screen. Once configured, index values can be updated manually or imported through market data feeds to reflect current market conditions.

---

## Prerequisites

Before you view index curve values, ensure that:

- You have permission to add or modify records in the **Index Curve Values** screen.
- The following configurations are complete:

    - [Index Curve Definition](../etrm/configure_indices_and_curves.md)  
    - [Pipeline](../etrm/configure_pipeline_scheduling.md)  
    - [Local Distribution Company (LDC)](../ldcs/ldcs_configure.md) 

---

## Procedure to view index curve value

### Step 1: Access the Index Curve Values screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Index/curve values* in the search bar.
4. Select `Index/Curve Values` from results.

     ![Index_curve_value_nav](../etrm/images/index_curve_value_nav.png)

5. The **Index/Curve Values** screen opens.

6. This screen contains two primary sections:

    - **Index Query**: Provides filterable fields to load index data.
    - **Index Records**: Displays monthly and daily index records.
        
         ![Index_curve_value_screen](../etrm/images/index_curve_value_screen.png)

    The **Index Curve Values** screen is opened and ready for configuration.

---

### Step 2: Load index data

1. Enable and select the required fields available in the **Index Query** section to execute the query and fetch the relevant index data.

    | Field | Description |
    |------------|------------|
    | LDC | Selects the Local Distribution Company for which index data is to be retrieved.  |
    | Filter by Pipeline | Filters the index records by pipeline or transport path. |
    | Filter by Index (s)| Selects one or more indices to include in the query. |
    | Index Subgroup | Groups or classifies indices under related categories. |
    | Include Published |Includes officially published external index values. |
    | Include Internal  | Includes internally calculated or adjusted index values. |
    | Terminated | Includes historical or terminated index records in the results. |
    | Filter by Date | Limits the data retrieval to a specific date range. |
    | Sort by | Defines the sorting order of the displayed results. |

2. Click **Load Index Data** to retrieve index records based on selected filters.

    ![Load_index_curve_value](../etrm/images/index_curve_value_query.png)

---

### Step 3: Review index records

1. In the **Index Records** section, review the available tabs:

    - **Monthly:** Displays aggregated values such as averages, highs, lows, and month-end rates.
    - **Daily:** Displays individual daily index values.

2. Within each tab, review:

    - **Index Prices**: Displays data in tabular format.
    - **Graphical Representation**: Displays trends using charts (line/bar).

3. Analyze index data fields.

    Each record includes the following details:

    | Field | Description |
    |------------|------------|
    | Index ID | Unique system-generated identifier for the index. |
    | Index Name | Official name of the market index. |
    | Subgroup | Classification group associated with the index. |
    | Year | Calendar year of the index record. |
    | Month | Applicable calendar month.  |
    | Published Mo End Rate  | End-of-month published index rate. |
    | Average | Monthly average index value. |
    | High | Highest reported value for the period. |
    | Low | Lowest reported value for the period. |
    | Est | Estimated value for future or incomplete data periods.  |
    | Value Source Note | Notes specifying data origin or feed source. |
    | Use for Market | Indicates whether the index is used for market pricing.|
    | Use for Supply | Indicates whether the index is used for supply or cost reference. |
    | Index Comments | entered notes or contextual comments. |
    | Active   | Indicates if the index record is active. |
    | Index type | Defines the index type. |
    | Feed ID 1 | Identifiers for data feed sources.|
    | Feed ID 2 | Identifiers for data feed sources. |
    | Report Name | Name of the report or data source from which index values were imported.  |
    | Last Updated By | User who last modified the index record. |
    | Last Updated On | Timestamp of the last update. |
    | Composite | Shows if the index includes NYMEX-linked pricing components. |
    | Includes NYMEX | Specifies the source where the activity logged from.  |
    | Basis | Represents the differential between two related indices. |
    | Cashout | Reflects the final settlement adjustment rate. |
    | Effective | Effective start date of the index record.|
    | End Date | End date for which the index record is valid. |
    | Month Year | Combined display of month and year for quick reference. |

---

### Step 4: Manage index records

1. Select a record from the **Index Records** section.
2. Perform the required action:

    - Click `Edit Record` to modify. 
    - Click `Delete Record` to remove.
    - Click `Post Edit` to save changes.
    - Click `Cancel Edit` to discard changes.

        ![Load_index_curve_value](../etrm/images/index_curve_value_rec.png)

3. Click `Calculate Daily Index Averages` to automatically compute monthly averages from daily values.

    ![Load_index_curve_value](../etrm/images/cal_daily_index_avg.png)

4. Index records are updated and calculations are applied successfully.

---

### Step 5: Verify the data

1. Confirm that:

    - Loaded data matches selected filters.
    - Monthly and daily values are accurate.
    - Graphical representation reflects tabular data.  
    - Updated records are saved correctly.  

---

## Key points

- Index curve values drive pricing and settlement calculations.  
- Filters help retrieve relevant index data. 
- Tabular and graphical views support analysis.  
- Regular updates ensure alignment with market data.  
- Accurate index values are critical for financial reporting. 

---

## Summary

The **Index Curve Values** screen enables users to load, review, and manage market-based pricing data in **nGenue**.

By applying filters, reviewing records, and validating data, you ensure accurate pricing inputs for billing, settlements, and financial analysis.
