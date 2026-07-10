# Manage deal activity logs

The **Deal Activity Log** screen in nGenue provides a complete audit trail of all changes made to deal records in the system. It tracks modifications to deal parameters such as volume, contract type, pipeline location, and trader details to support transparency, accountability, and compliance.

Use the activity log to monitor updates, verify data accuracy, and maintain compliance. Each entry shows who made the change, when the change occurred, and what values changed.

The deal activity log allows you to:

- Track every edit or update performed on deal records.  
- Identify unauthorized or unintended changes in deal data.  
- Maintain a historical log of modifications for audit and compliance reporting.  
- Support reconciliation between internal and external systems (e.g., trading and accounting systems).  
- Enhance traceability for operational accountability and governance.  

This log provides visibility into all deal changes and records field-level differences between previous and updated values in the deal master database.

---

## Prerequisites

Before you work with deal activity logs, ensure that:

- You have permission to access the **Deal Management** module.
- Required [counterparties](../getting_started/counterparty/create_counterparty.md) are configured.
- [Legal entities](../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) and [business units](../getting_started/configure_book_structure.md#step-3-add-a-business-unit) are set up.
- [Supply regions](../getting_started/configure_supply_region.md) and [pipelines](../getting_started/configure_pipeline.md) are configured.
- [Portfolios](../getting_started/configure_book_structure.md#step-4-add-a-portfolio) and [strategy](../getting_started/configure_book_structure.md#step-5-add-a-strategy) are defined.
- Deal records already exist in the system.
- The deals include one or more updates to generate activity logs.

---

## Procedure to manage deal activity logs

### Step 1: Access the deal activity log screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Deal Activity Log_ in the search bar.
4. Select `Deal Activity Log` from the results.
     
     ![deal_activity_1](./images/deal_activity_1.png) 

5. The **Deal Activity Log** screen opens.
6. The screen includes two sections:

    - **Deal Activity Log Query** – Filter and load activity records  
    - **Deal Activity Log Details** – View change history  
        
         ![deal_activity_2](./images/deal_activity_2.png)

### Step 2: Filter activity log records

Use the **Deal Activity Log Query** section to retrieve logs.

| Field | Description |
|------------|-----------------|
| Instrument | Select the deal instrument type such as *Physical NG*, *Financial Swap*, *Option*, or *Forward*. This filters logs for the selected instrument. |
| Trader | Filter log entries by the trader assigned to the deal. |
| nGenue Deal ID | Enter a deal ID to retrieve logs for a specific deal. This corresponds to the `DealID` in the system. |
| Date Range (From/To) | Define the time window for which the activity log is displayed. |
| Load Activity Log Data | Run the query and load matching records in the **Deal Activity Log Details** section. |

 ![deal_activity_3](./images/deal_activity_3.png)

### Step 3: Review activity details

Use the **Deal Activity Log Details** section to review changes.

| Field | Description |
|------------|-----------------|
| Deal ID | Displays the unique identifier of the deal whose data was modified. |
| Instrument | Indicates the type of instrument such as *Physical NG* or *Financial Swap*. |
| Trader | Displays the trader associated with the deal. |
| Initial Data | Shows the original field name and value before the change. For example: *“The ‘Volume’ field data was initially set to ‘176.00’”*. |
| Data Changed To | Displays the new field value after the change. For example: *“The ‘Volume’ field data is changed to ‘1954.00’”*. |
| Changed By | Identifies the user or system that made the change. |
| Time Stamp | Records the exact date and time when the modification occurred. |
| Comments | Displays any comments or notes related to the modification. |

 ![deal_activity_4](./images/deal_activity_4.png)

---

## Functional workflow

From a functional standpoint:

1. Any change made to a deal (e.g., modification of start/end dates, price, volume, or counterparty) is automatically logged.  
2. The log entry captures both the **before** and **after** states of the field.  
3. Users can view and verify these changes from the **Deal Activity Log** screen by applying filters for specific deals, traders, or date ranges.

---

## Example scenario

A deal administrator suspects discrepancies in deal volumes for several physical gas transactions handled by different traders.  
To investigate:

1. They navigate to the **Deal Activity Log** screen.  
2. Under **Instrument**, select *Physical NG*.  
3. Enter the **Date Range** (e.g., *01/01/2025 to 03/01/2025*).  
4. Click **Load Activity Log Data**.  

The results show that for **Deal ID 150264**, the *Volume* field was modified from **176.00** to **1954.00** by **Sarah Jones** on **01/01/2025 at 23:29:49**.  

This confirms the exact change, its timing, and the responsible user. This supports accurate follow-up actions and helps prevent future discrepancies.

---

## Summary

The **Deal Activity Log** screen provides a transparent audit mechanism that records all modifications made to deals within nGenue. It tracks field-level changes, timestamps, and user details to ensure data accuracy, governance, and compliance.

By using the **Deal Activity Log**, teams gain visibility into every update, enabling better accountability, faster issue resolution, and improved operational control.

---