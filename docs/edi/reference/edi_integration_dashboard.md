# View EDI integration dashboard

Electronic Data Interchange (EDI) processes generate a large volume of inbound and outbound transactions between marketers, utilities, and external systems. Monitoring these transactions is essential to ensure successful processing, identify failures, track integration performance, and maintain reliable communication with utilities.

The **EDI Integration Dashboard** provides a centralized location for monitoring, analyzing, and troubleshooting EDI activities across the application. The dashboard consolidates operational metrics, visualizes processing trends, highlights errors, and provides access to configuration information related to EDI integrations and import processes.

Regular use of the EDI Integration Dashboard helps organizations identify processing issues quickly, monitor transaction volumes, improve operational visibility, and support effective decision-making for EDI operations.

---

## Business benefits

Viewing the EDI Integration Dashboard helps organizations:

- Monitor EDI processing activity across the application.
- Identify transaction failures and processing issues.
- Analyze integration and LDC EDI performance trends.
- Review processing volumes and error counts.
- Troubleshoot EDI communication issues.
- Access EDI configuration information from a centralized location.
- Improve visibility into utility and integration processing activities.

---

## Prerequisites

Before viewing the EDI Integration Dashboard, ensure that:

- You have permission to access the **EDI Integration Dashboard** screen.
- Required [user type](../../system_configuration/security_group/user_types.md), [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../system_configuration/security_group/security_group_assign_permissions.md) are configured.
- The applicable [LDC](../../ldcs/ldcs_configure.md) is configured and active.
- EDI integration services are configured and operational.
- API integration settings are configured if EDI processes use API-based communication.

---

## Procedure to view EDI integration dashboard

### Step 1: Access the EDI Integration Dashboard screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *EDI integration dashboard* in the search bar.
4. Select `EDI Integration Dashboard` from the results.

     ![edi_integration_dashboard](../images/edi_integation_dashboard.png)

5. The **EDI Integration Dashboard** screen opens.
6. The screen includes the following tabs:

      - **Dashboard** – View EDI integration metrics, charts, and processing summaries.
      - **LDC EDI** – Review LDC-specific EDI processing activities, tasks, and errors.
      - **Configuration** – View EDI integration and import configuration details.

         ![edi_integration_dashboard](../images/edi_integation_dashboard_1.png)

---

### Step 2: Review dashboard information

1. Select the required date range.
2. Click `Load Dashboard Data`.

3. The **Dashboard** tab displays the following information:

      - **Chart Visualization** – Displays graphical trends for integration and LDC EDI processing.
      - **Integration** – Displays integration session processing statistics.
      - **LDC EDI** – Displays LDC-specific processing statistics.

         ![edi_integration_dashboard](../images/edi_integation_dashboard_2.png)

---

### Step 3: Review chart visualization

1. Review the chart displayed in the **Dashboard** tab.

2. The chart displays the following metrics:

      | Field | Description |
      |------------|------------|
      | Integration Success | Number of successfully processed integration records. |
      | Integration Errors | Number of integration records that failed processing. |
      | LDC EDI Success | Number of successfully processed LDC EDI records. |
      | LDC EDI Errors | Number of LDC EDI records that failed processing. |

3. Click `Customize Chart` to modify chart settings.

4. Available customization options may include:

      - Chart colors.
      - Date ranges.
      - Display settings.
      - Chart presentation options.

5. Click `Line Diagram` to restore the default chart view.

---

### Step 4: Review integration processing data

1. Review the **Integration** table.

2. The table contains the following fields:

      | Field | Description |
      |------------|------------|
      | Type | Type of integration process. |
      | Session ID | Unique identifier assigned to the integration session. |
      | Success | Number of successfully processed records. |
      | Error | Number of records that failed processing. |

    !!! note "Note"
        If no records match the selected criteria, the system displays **No data to display**.

---

### Step 5: Review LDC EDI processing data

1. Review the **LDC EDI** table.

2. The table contains the following fields:

      | Field | Description |
      |------------|------------|
      | Type | Type of LDC EDI process. |
      | Session ID | Unique identifier assigned to the session. |
      | Success | Number of successfully processed records. |
      | Error | Number of failed records. |

3. Analyze the processing statistics to identify trends or issues requiring further investigation.

     ![edi_integration_dashboard](../images/edi_integation_dashboard_3.png)

---

### Step 6: Review LDC EDI activity

1. Select the **LDC EDI** tab.
2. Specify the required date range.
3. Select a predefined or custom date range.
4. Enter the **Start Date** and **End Date**.
5. Click `Load LDC EDI`.

6. The system displays:

      - Processed record counts.
      - Task counts.
      - Error counts.
      - Processing trends.
      - Detailed task and file-level information.

---

### Step 7: Review LDC EDI details

1. Review the chart displayed at the top of the screen.

      The chart displays:

      - Processed records.
      - Tasks.
      - Errors.

2. Review the upper table.

3. The upper table contains the following fields:

      | Field | Description |
      |------------|------------|
      | LDC | Local Distribution Company associated with the transaction. |
      | EDI Type | Type of EDI transaction processed. |
      | Processed | Number of successfully processed records. |
      | As Of | Timestamp of the latest update. |
      | Task | Number of generated tasks. |
      | Error | Number of processing errors. |

4. Review the lower table.

5. The lower table contains the following fields:

      | Field | Description |
      |------------|------------|
      | Description | Description of the file or batch. |
      | Total | Total number of records contained in the file. |
      | Processed | Number of records processed successfully. |
      | Task | Task-related information. |
      | Error | Number of processing errors identified. |

---

### Step 8: Change chart type

1. Click `Line Diagram`.
2. Select the required chart type.

3. Available chart types include:

      - Area Diagram
      - Bar Diagram
      - Column Diagram
      - Line Diagram
      - Pie Diagram
      - Stacked Area Diagram
      - Stacked Bars Diagram
      - Stacked Columns Diagram

         ![edi_integration_dashboard_ldc_edi](../images/edi_integation_dashboard_4.png)

    !!! note "Note"
        The chart updates immediately after a new chart type is selected.

---

### Step 9: Review configuration information

1. Select the **Configuration** tab.
2. Select a value from the **Type** dropdown.

3. Available options include:

      - **Integration**
      - **Import**

4. Click `Load Configuration`.

     ![edi_configuration](../images/edi_integation_dashboard_5.png)

5. Review the configuration details displayed in the results grid.

---

## Key points

- The **EDI Integration Dashboard** provides centralized visibility into EDI processing activities.
- Dashboard metrics display integration and LDC EDI success and error trends.
- Users can review processing statistics, tasks, and errors across multiple date ranges.
- Multiple chart types are available for analyzing EDI processing data.
- The **LDC EDI** tab provides detailed utility-specific processing information.
- Configuration information can be reviewed directly from the dashboard.
- Dashboard information helps identify processing issues and operational trends.
- Session-level visibility supports troubleshooting and performance monitoring.

---

## Summary

The **EDI Integration Dashboard** provides comprehensive visibility into EDI integration and utility processing activities across the application. By reviewing dashboard metrics, LDC EDI statistics, processing trends, error counts, and configuration information, users can monitor EDI performance, identify operational issues, troubleshoot processing failures, and make informed decisions regarding EDI operations. The dashboard serves as a centralized monitoring tool that helps improve processing efficiency, data accuracy, and overall EDI management.

---