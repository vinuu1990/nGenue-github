# Configure critical day

The **Critical Day** screen is used to define, issue, and manage critical day notices for a **Local Distribution Company (LDC)**. Critical day settings influence how daily usage, nominations, and MDQ limits are validated across the system.

A critical day represents a period during which the utility enforces operational or contractual limits due to conditions such as extreme weather, system imbalance, or pipeline constraints. These configurations control how limits are applied to usage, nominations, and storage, and enable automated notifications within **nGenue**.

---

## Prerequisites

Before reviewing Critical day, ensure that:

- You have permission to add or modify records in the **Critical Day** screen.
- The [LDC](./ldcs_configure.md) is configured and active in the system.
- [Critical Day Types](../ldcs/critical_day_setup.md) field is configured and predefined in the [Critical Day Setup](../ldcs/critical_day_setup.md) screen.
- Pipeline points and operational zones are fully configured if enforcement will apply to specific locations.

---

## Procedure to configure a critical day

### Step 1: Access the Critical Day screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Critical Day* in the search bar.
4. Select `Critical Day` from the results.

    ![critical_day_search](./images/critical_day_1.png)


5. The **Critical Day** screen opens.
6. The screen contains two sections:

    - **Critical Day List**: Displays all existing critical day records for the selected LDC. Selecting an LDC refreshes the list of critical day events associated with it.

    - **Critical Day Details**: Creates new critical days or update existing ones. 

         ![critical_day_results](./images/critical_day_2.png)

      The Critical Day screen is opened and ready for configuration.

---

### Step 2: Create or select a critical day record

1. Select the required **LDC** from the list section.
2. To create a new record, click `Add`.
3. To edit an existing record, select it from the list.
4. The critical day record is ready for configuration.

---

### Step 3: Configure critical day details

1. In the **General Info** tab.

2. Enter or review the following fields:

    | Field | Description |
    | --- | --- |
    | ID| Displays the unique system-generated identifier for the critical day record. This value is created automatically and cannot be edited. It is used for internal tracking, auditing, and linking related records. |
    | Date Issued | The date on which the critical day notice is formally issued. Used for compliance tracking and for identifying when the notice was communicated. This may be earlier than the Start Date. |
    | Start Date| The first date on which the critical day conditions take effect. From this date onward, any limits, warnings, or enforcement rules begin to apply.|
    | End Date| The last date for which the critical day remains active. After this date, the system stops applying critical day-based validations or limits. |
    | Max Limit | Specifies the numeric limit that applies during the critical day period. This may represent a usage cap, MDQ limitation, nomination restriction, or other value. When “Limit is Percent” is selected, the value is treated as a percentage. |
    | Critical Day Type | A dropdown listing all predefined critical day categories (for example: weather event, system constraint, imbalance event). The selected type defines the nature and behavior of the critical day notice. |
    | LDC | Displays the Local Distribution Company associated with this critical day record. The value is derived from the LDC selected in the Critical Day List section.|
    | Limit Apply To| Defines what the Max Limit applies against. Options include Usage, MDQ, Delivery, Injection, Withdrawal. The selection determines how the system interprets and enforces the limit. |
    | Is Warning Only | When checked, the critical day acts as an advisory notice only. The system shows warnings but does not enforce restrictions.|
    | Is Long | Indicates the critical day represents a “long” imbalance condition, typically meaning over-delivery or excess gas on the system.|
    | Is Short| Indicates a “short” imbalance condition where the system may be experiencing under-delivery or high demand. |
    | Limit is Percent| When selected, the Max Limit value is interpreted as a percentage rather than an absolute unit. The percentage applies against the value selected in “Limit Apply To.”|
    | Enforce Daily | When checked, critical day limits are enforced on a daily basis instead of over the entire critical day period. Each day is evaluated independently.|

3. Enter additional details:

   - `Additional Language` — Optional explanatory text  
   - `Path To Attachment` — Attach supporting documents 

4. Click `Distribute Notices` to notify configured recipients, such as customers, marketers, or internal teams, and distribute the critical day announcement and instructions.

### Step 4: Configure affected pipeline points

Use the **Affected Pipeline Points** tab to identify pipeline locations, meters, and segments impacted during a Critical Day event. This ensures that critical day limits, warnings, and restrictions apply only to the selected locations.

1. In the **Critical Day Details** section, click the **Affected Pipeline Points** tab.

<!-- 2. The grid displays existing pipeline point assignments with the following columns:

   - **ID** — System-generated identifier  
   - **Pipeline** — Pipeline associated with the point  
   - **Pipeline Location** — Specific location on the pipeline  
   - **Meter ID** — Meter identifier linked to the location   -->

3. To add pipeline points:

   - Click the `Add` icon (top-left of the grid).  
   - A new row is created.

4. In the new row, enter:

   - `Pipeline`  
   - `Pipeline Location`  
   - `Meter ID` 

5. Affected pipeline points are added and configured successfully for the critical day.

---

### Step 3: Verify the configuration

1. Confirm that:
     - The critical day record appears in the list  
     - Dates and limits are correct  
     - Pipeline points are properly assigned

---

## Key points

- Critical days enforce operational limits during constrained conditions  
- Limits can be defined as absolute values or percentages  
- Daily enforcement ensures consistent validation  
- Notifications inform stakeholders of active restrictions  
- Pipeline point selection controls where limits apply 

## Key points to remember

1. LDC selection is mandatory before creating or viewing a Critical Day.
2. **Critical Day Type** determines the operational behavior and must be selected carefully.
3. Limits can be applied as absolute values or percentages using the **Limit is Percent** checkbox.
4. **Enforce Daily** ensures that violations are checked each day rather than cumulatively.
5. Attachments and additional language fields help maintain compliance with regulatory documentation requirements.
6. Use **Distribute Notices** to ensure timely communication.

---

## Summary

The **Critical Day** screen allows LDCs to define, issue, and manage operational restrictions for periods of system stress or special conditions.

It enables users to:

* Create and maintain Critical Day records.
* Apply usage, MDQ, or percent-based limits.
* Issue warning-only or enforcement-based events.
* Identify affected pipeline points.
* Notify internal and external stakeholders.

This configuration ensures accurate system validation, compliance, and operational efficiency during critical events.

---