# Review sales activity analysis

The **Sales Activity Analysis** screen provides a centralized view of sales-related activity across end users and facilities. This screen helps users review enrollment progress, facility status, campaign participation, and EDI processing activity across a selected period.

The **Sales Activity Analysis** screen allows users to analyze sales activity records using query filters, facility status indicators, EDI enrollment statuses, and date-based reporting criteria. This screen supports operational monitoring, enrollment troubleshooting, audit reporting, and sales pipeline analysis workflows.

---

## Prerequisites

Before you review sales activity analysis, ensure that:

- You have permission to view records in the **Sales Activity Analysis** screen.
- [LDC](./ldcs_overview.md) and [LDC pools](./pool_management/configure_pool_management.md) are configured and active.
- [End users](../getting_started/end_users/create_end_user.md) and [facilities](../facility_management/add_facility.md) exist in the system.
- Sales campaigns, rate plans, and [EDI configurations](../edi/index.md) are configured.
- Enrollment and facility status records exist for the selected analysis period.

---

## Procedure to review sales activity analysis

### Step 1: Access the Sales Activity Analysis screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Sales activity* in the search bar.
4. Select `Sales Activity Analysis` from the results.

     ![sales_activity_analysis_1](./images/sales_activity_analysis_1.png)

5. The **Sales Activity Analysis** screen opens.

6. The screen contains two sections:
     
     - **Sales Activity Query**: Defines filter criteria used to retrieve sales activity records.
     - **Sales Activity Records**: Displays sales activity records based on the selected filters.

        ![sales_activity_analysis_2](./images/sales_activity_analysis_2.png)

---

### Step 2: Define sales activity query criteria

1. In the **Sales Activity Query** section, enter the required filter criteria.

    | Field                     | Description                                                                   |
    | ------------------------- | ----------------------------------------------------------------------------- |
    | LDC                       | Select the Local Distribution Company under which sales activity is analyzed. |
    | Pool                      | Select the pool used to filter sales activity, when applicable.               |
    | Rate                      | Select the rate class or rider used to filter sales activity records.         |
    | Primary Rep (Active Only) | Select the active primary sales representative used to filter records.        |
    | Service Rep (Active Only) | Select the active service representative responsible for the account.         |
    | Legal Entity              | Select the legal entity or customer group used to filter records.             |
    | End User #                | Enter the end user number used to filter sales activity records.              |
    | Sales / Price Campaign    | Select the sales or pricing campaign associated with the records.             |
    | Character Search          | Enter text to search across customer-related fields.                          |

2. The selected query criteria are applied to the sales activity search.

---

### Step 3: Filter by facility, EDI enrollment status and date range

1. Use the available facility and EDI status options to refine the sales activity analysis results.

     ![sales_activity_analysis_3](./images/sales_activity_analysis_3.png)

    #### Facility Status

    | Option          | Description                                                               |
    | --------------- | ------------------------------------------------------------------------- |
    | Setup / Pending | Review facilities that are configured but not yet active.                 |
    | Active          | Review facilities that are actively enrolled and operational.             |
    | Terminated      | Review facilities that have been terminated.                              |
    | Transferred     | Review facilities that have been transferred between pools or rate plans. |

    #### EDI Enrollment Status

    | Option                             | Description                                                                       |
    | ---------------------------------- | --------------------------------------------------------------------------------- |
    | NA Non-EDI                         | Review facilities that are not enrolled in EDI processes.                         |
    | Ready to Send Enrollment           | Review enrollments that are ready to be transmitted.                              |
    | Pending - Finance Forecasts        | Review enrollments pending financial validation.                                  |
    | Awaiting Confirmation              | Review enrollments that have been sent and are awaiting confirmation.             |
    | Accepted - Awaiting History        | Review enrollments that have been accepted but are pending historical processing. |
    | Enrollment Rejected                | Review enrollments rejected by the LDC or counterparty.                           |
    | Enrollment Confirmed               | Review enrollments that have been successfully completed.                         |
    | Enrollment Error                   | Review enrollments that encountered processing errors.                            |
    | Send Updated Enrollment            | Review updated enrollments pending transmission.                                  |
    | Requires Review                    | Review enrollments that require manual validation or review.                      |
    | Ready to Send Cancellation         | Review cancellation requests that are ready to be transmitted.                    |
    | Awaiting Cancellation Confirmation | Review cancellation requests that have been sent and are awaiting confirmation.   |
    | Cancellation Received              | Review cancellations confirmed by the counterparty.                               |
    | Facility Terminated                | Review facilities that have been terminated after enrollment processing.          |
    | Date Range                         | Enter the start and end dates used to analyze sales activity.                     |

2. Click `Load Sales Activity` to run the query and display the matching records in the results grid.

---

### Step 5: Review sales activity records

1. Review the records displayed in the **Sales Activity Records** section.

2. Review the available sales activity details.

    | Field | Description |
    |--------|-------------|
    | Voice | Unique identifier associated with the sales activity record. |
    | LDC | LDC associated with the facility record. |
    | Pool Description | Pool associated with the facility. |
    | Facility Account | Account number associated with the facility. |
    | End User Alt ID | Alternate identifier associated with the end user. |
    | Facility Name | Name of the facility. |
    | End User Name | Name of the associated end user. |
    | Contact Name | Primary contact associated with the sales activity. |
    | Address 1 / Address 2 | Facility service address information. |
    | City / State / Zip | Geographic location associated with the facility. |

     ![sales_activity_analysis_4](./images/sales_activity_analysis_4.png)

3. The results grid supports sorting, filtering, and export operations for reporting and audit activities.

---

## Key points

- Sales activity analysis provides visibility into enrollment and onboarding workflows.
- Facility and EDI status filters help identify enrollment processing issues.
- Query filters support operational, audit, and sales analysis activities.
- Date range selection supports historical and trend analysis workflows.
- Exported results can be used for reporting and compliance purposes.

---

## Summary

The **Sales Activity Analysis** screen enables users to review and analyze sales and enrollment activity across end users and facilities in **nGenue**.

By using query filters, status tracking, and detailed sales activity records, users can monitor enrollment progress, troubleshoot operational issues, and support reporting and audit workflows.

---