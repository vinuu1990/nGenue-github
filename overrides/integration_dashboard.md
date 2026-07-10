# Integration dashboard overview

The **Integration dashboard** provides a unified view of all system integration activities, including EDI transactions and API calls. It helps users monitor integration performance, track success and failure rates, and review historical transaction details in real time. This screen acts as a central monitoring hub that consolidates integration data into interactive summaries, detailed grids, and transaction history panels.

The dashboard contains three primary tabs:

- **Overview**: Displays combined EDI and API metrics including total transactions, passed transactions, failed transactions, and usage insights.
- **EDI**: Shows detailed EDI-specific summaries such as total transactions, passed transactions, failed transactions, and transaction history for selected LDCs.
- **API**: Displays API call metrics including total calls, successful calls, failed calls, and detailed API history.

    ![integrationn](../images/integration_dashboard_1.png)


## Overview tab

The **Overview** tab provides a high-level summary of all integration activities processed within the selected time period.  
Users can filter data by:

- **Time period** (Today, Yesterday, Last 7 Days, Last 30 Days)
- **Date range** (Custom range)

![integrationn](../images/integration_dashboard_2.png)

### Overview tab components

| Section | Description |
|--------|-------------|
| **Total EDI transactions** | Displays the total number of EDI transactions processed. |
| **Passed EDI transactions** | Displays the number of successfully processed EDI transactions. |
| **Failed EDI transactions** | Displays the number of EDI transactions that encountered errors. |
| **Total API calls** | Displays the total number of API calls triggered. |
| **Successful API calls** | Displays the count of API calls executed successfully. |
| **Failed API calls** | Displays the count of API calls that failed. |
| **Top 10 EDI transactions / Most used** | Displays the most frequently used EDI transaction types. |
| **Top 10 API transactions** | Displays the most frequently used API calls. |

The **Overview** tab helps users quickly identify integration performance trends, success ratios, failures, and commonly used transactions.

## API tab

The **API** tab provides detailed information on all API activities for a selected endpoint and time period.

### API tab components

| Section | Description |
|--------|-------------|
| **Total API calls** | Displays the total number of API calls executed. |
| **Successful API calls** | Shows the number of API calls that completed without errors. |
| **Failed API calls** | Shows the number of API calls that encountered errors. |
| **Successful API calls history** | Lists details for each successful API call, including Session ID, Event description, Event details, Event date and time, and Target table. |
| **Failed API calls history** | Lists details for failed API calls and shows error-related information. |

The **API** tab helps users analyze API reliability, diagnose integration issues, and monitor endpoint-level performance.

![integrationn](../images/integration_dashboard_3.png)

## EDI tab

The **EDI** tab provides a detailed summary of EDI transactions for a selected LDC and time period.

### EDI tab components

| Section | Description |
|--------|-------------|
| **Total transactions** | Displays the total number of processed EDI transactions. |
| **Passed transactions** | Displays the number of EDI transactions completed successfully. |
| **Failed transactions** | Displays the number of EDI transactions that failed. |
| **Response panel** | Shows the response received for the selected EDI request. |
| **Passed transaction history** | Lists successful EDI transactions with fields such as Source ID and EDI action type. |
| **Failed transaction history** | Lists failed EDI transactions with details including Source ID and file name. |

The **EDI** tab helps users monitor LDC-specific EDI performance, identify transaction errors, and review detailed EDI processing activity.

![integrationn](../images/integration_dashboard_2.png)

---

## Summary

The **Integration dashboard** provides complete visibility into system integrations by allowing users to monitor EDI and API activity, review success and error metrics, analyze transaction histories, and track overall integration performance. This helps streamline integration workflows, reduce errors, and support informed decision-making across the organization.
