# Review rate audit logs

The **Rate Audit Logs** screen provides a read-only history of changes to pipeline rate configurations, including rate schedules, charges, and effective dates. It supports audit review, billing validation, and troubleshooting.

---

## Business benefits

* Provides visibility into rate configuration changes.  
* Supports accurate billing validation.  
* Helps identify and troubleshoot rate discrepancies.  
* Improves audit readiness and compliance tracking.  

---

## Prerequisites

Before you review rate audit logs, ensure that:

* You have permission to access or view the **Rate Audit Logs** screen.  
* The **[Pipeline](../getting_started/pipeline.md)** is configured and active.  
* [Rate schedules](../getting_started/configure_rates_tariffs.md#step-3-setup-rate-schedules) and [charge types](../getting_started/configure_rates_tariffs.md) exist for the pipeline.  
* Historical rate changes are available for the selected criteria.  

---

## Procedure to review rate audit logs

### Step 1: Access the Rate Audit Logs screen

1. Log in to **nGenue**.  
2. Click the `Search` icon.  
3. Enter *Audit Logs* in the search bar.  
4. Select **Rate Audit Logs** from results.  

5. The **Rate Audit Logs (Pipeline Operations)** screen opens.  
6. The screen contains two main sections:

     1. **Filter Rate Audit** – Used to define search criteria.  
     2. **Rate Audit Log** – Displays the audit results.  

---

### Step 2: Define rate audit filter criteria

1. Use the **Filter Rate Audit** section to control which audit records are displayed.

    | Field | Description |
    |-------|-------------|
    | Pipeline (Required) | Select the pipeline for which rate audit history is retrieved. This defines the scope of the audit records. |
    | Rate Schedule | Filter audit logs by a specific rate schedule configured for the selected pipeline. |
    | Charge Type | Filter audit records based on the type of charge impacted by the change, such as demand, commodity, fuel, or surcharge. |
    | Contract Types | Filter audit records by contract type, such as transportation or storage-related contracts. |
    | Start / End Date | Limit audit results to rate changes within the selected date range. |
    | Deal ID | Filter audit logs to display rate changes associated with a specific deal. |

---

### Step 3: Review rate audit log details

1. The **Rate Audit Log** section displays historical rate change records in a grid format. Each row represents a single rate-related change.

    | Field | Description |
    |-------|-------------|
    | Pipeline Charge Change Log ID | System-generated identifier for the rate change event. |
    | Type | Indicates the type of change, such as creation, modification, or effective date update. |
    | ID | Internal identifier associated with the rate or charge record. |
    | New Start Date | Displays the updated effective start date. |
    | New End Date | Displays the updated effective end date. |
    | Old Start Date | Displays the previous effective start date. |
    | Old End Date | Displays the previous effective end date. |
    | Pipeline | Identifies the pipeline associated with the rate change. |
    | Rate Schedule | Displays the rate schedule impacted by the change. |
    | Charge Type | Indicates the charge type affected by the change. |
    | Old Peak Rate | Displays the peak rate before the change. |
    | Old Off Peak Rate | Displays the off-peak rate before the change. |
    | New Peak Rate | Displays the updated peak rate. |
    | New Off Peak Rate | Displays the updated off-peak rate. |
    | Old Rate Path Type | Displays the previous rate path type configuration. |
    | New Rate Path Type | Displays the updated rate path type configuration. |
    | Old Rate Type | Displays the rate type before the change. |
    | New Rate Type | Displays the updated rate type after the change. |

This grid provides a before-and-after comparison to support audit and validation.

---

## Key points

* Logs are read-only and cannot be modified.
* Each record shows old and new values.
* Effective date changes are tracked.
* Used for audit, billing validation, and troubleshooting.
* Data can be exported for analysis.

---

## Summary

The **Rate Audit Logs** screen shows changes made to pipeline rate configurations, including rate values, effective dates, and related attributes. It is used to review historical updates and verify rate-related data.

---