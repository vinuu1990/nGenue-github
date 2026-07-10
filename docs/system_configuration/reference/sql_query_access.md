# SQL query access

Operational and accounting workflows often require direct access to underlying application data for analysis, troubleshooting, reconciliation, reporting, and validation activities. While standard reports support most business operations, some scenarios require users to retrieve targeted data sets that are not available through predefined screens or reports.

The **SQL Query Access** screen in **nGenue** provides authorized users with a controlled interface to execute read-only SQL queries against the application database and review the results in a structured grid format. The screen supports ad-hoc data analysis, troubleshooting workflows, audit reviews, reconciliation activities, and advanced reporting requirements.

Users can create, load, execute, save, reuse, and export SQL queries while maintaining controlled access through application-level security and governance policies.

---

## Business benefits

* Supports advanced ad-hoc data analysis workflows.  
* Helps troubleshoot operational and accounting issues quickly.  
* Enables targeted reconciliation and audit review activities.  
* Allows reuse and sharing of frequently used SQL queries.  
* Supports export workflows for offline reporting and analysis.  
* Provides controlled access to underlying operational data.  

---

## Prerequisites

Before working with the **SQL Query Access** screen, ensure that:

* You have permission to add or modify records in the **SQL Query Access** screen.  
* You understand basic SQL syntax and query structure.  
* Queries comply with organizational data-governance and access-control policies.  
* The database environment is available and responsive before query execution.  

---

## Procedure to use SQL query access

### Step 1: Access the SQL Query Access screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *SQL Query Access* in the search bar.  
3. Select `SQL Query Access` from the results.  

     ![sql_query_1](../images/sql_query_1.png)

4. The **SQL Query Access** screen opens.  

5. Review the available sections on the screen:

      * **SQL Statement**: Used to enter, load, edit, or manage SQL query statements before execution.  

      * **SQL Results**: Displays the output generated from executed SQL queries in a structured grid format.  

           ![sql_query_2](../images/sql_query_2.png)

---

### Step 2: Enter or load a SQL statement

1. In the **SQL Statement** section, manually type or paste the required SQL query.  

2. To reuse a previously saved query, load the query using the available toolbar actions.  

3. Review and validate the SQL statement before execution.  

      ![sql_query_3](../images/sql_query_3.png)

The **SQL Statement** section allows users to retrieve targeted operational or accounting data sets based on specific business or troubleshooting requirements.

!!!note "Note"
    Queries executed through this screen are typically **SELECT-only** queries intended for data retrieval, analysis, reconciliation, troubleshooting, and reporting workflows.

---

### Step 3: Execute and review query results

1. Execute the SQL query using the available query execution controls.  

2. Review the output displayed in the **SQL Results** section.  

3. Use grid features such as sorting, grouping, filtering, and column arrangement to analyze the retrieved data.  

4. Export the query results if offline analysis or reporting is required.  

      ![sql_query_4](../images/sql_query_4.png)

Each row displayed in the **SQL Results** grid represents a database record returned by the executed SQL query.

---

## Horizontal action icons

The horizontal toolbar provides actions related to query management, import/export processing, and grid-level interactions.

![sql_query_5](../images/sql_query_5.png)

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![](../../assets/images/icons/save_to_excel_file.png) | Save to Excel File | Exports the currently displayed SQL query results into an Excel file for offline analysis, reconciliation, audit review, or reporting purposes. |
| ![](../../assets/images/icons/open_grid_excel.png) | Open Grid Data in Excel | Opens the SQL Results grid directly in Microsoft Excel while preserving the current grid layout and visible columns. |
| ![](../../assets/images/icons/configure_grid_column.png) | Configure Grid Columns | Allows users to configure the SQL Results grid layout by showing, hiding, resizing, or reordering columns. |
| ![](../../assets/images/icons/load_previously_saved_sql.png) | Load a Previously Saved SQL Statement | Loads a previously saved SQL query into the SQL Statement editor for reuse, execution, or modification. |
| ![](../../assets/images/icons/export_sql_statement.png) | Export the SQL Statement to a File | Saves the current SQL statement into an external file for backup, sharing, or reuse purposes. |
| ![](../../assets/images/icons/import_daily_pool_values.png) | Import SQL Statement from a File | Imports an externally stored SQL query file into the SQL Statement editor. |

---

## Vertical action icons

The vertical toolbar provides actions related to query execution, query management, and result export workflows.

![sql_query_6](../images/sql_query_6.png)

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![](../../assets/images/icons/collapse_section.png) | Collapse Controls | Collapses the **SQL Statement** section to maximize available workspace for reviewing query results. |
| ![](../../assets/images/icons/execute_query.png) | Execute a Query | Executes the SQL statement currently displayed in the SQL Statement editor and loads the returned records into the SQL Results grid. |
| ![](../../assets/images/icons/edit_current_icon.png) | Clear Query Statement | Clears the SQL Statement editor to allow entry of a new SQL query. |
| ![](../../assets/images/icons/save_icon.png) | Save to Use by Others | Saves the SQL query within the application so it can be reused by other authorized users. |
| ![](../../assets/images/icons/export_sql_statement.png) | Export to Comma Delimited File | Exports the SQL query results into a CSV (comma-delimited) file for external analysis or reporting workflows. |

---

## Key points

* SQL query access supports advanced operational and accounting data analysis workflows.  
* Queries executed through this screen are typically read-only and used for data retrieval.  
* Saved queries help standardize recurring analysis and reporting activities.  
* Export functionality supports offline reconciliation, audit, and reporting workflows.  
* Proper security permissions and governance controls are required before using this functionality.  
* Grid features support sorting, filtering, grouping, and operational data analysis.  
* Query results can be exported into Excel or CSV formats for external review.  

---

## Summary

The **SQL Query Access** screen is used to retrieve, analyze, and export operational data directly from the **nGenue** database using controlled SQL query execution workflows.

By supporting reusable query management, structured result analysis, export functionality, and advanced troubleshooting workflows, the screen helps organizations perform audit reviews, reconciliation activities, operational analysis, and ad-hoc reporting while maintaining controlled access to application data.

---