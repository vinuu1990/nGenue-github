# Configure EDI enrollment calendar

The **EDI enrollment calendar** is used to define and manage enrollment submission schedules for each [**Local Distribution Company (LDC)**](../../ldcs/ldcs_configure.md). These schedules determine when enrollment requests can be submitted for specific pools and ensure that enrollment transactions are processed according to utility-defined timelines and business requirements.

The **EDI Enrollment Calendar** screen allows users to create, maintain, and manage enrollment submission dates for individual LDCs and pools. The system uses these configured dates to validate enrollment requests and support the processing of [**EDI Enrollment (814)**](../edi_transactions/edi_814/enrollment/configure.md) transactions.

This configuration is essential for managing customer enrollments efficiently, as it helps prevent late submissions, supports compliance with LDC enrollment requirements, and ensures proper coordination between marketers and utilities during the enrollment process.

---

## Business benefits

Configuring the EDI enrollment calendar helps organizations:

- Maintain compliance with LDC enrollment schedules and business rules.
- Prevent late enrollment submissions.
- Improve customer onboarding efficiency.
- Support accurate EDI enrollment transaction processing.
- Reduce enrollment-related processing errors.
- Centralize enrollment schedule management.
- Improve coordination between marketers and utilities.

---

## Prerequisites

Before configuring the EDI enrollment calendar, ensure that:

- You have permission to create, modify, and delete records in the **EDI Enrollment Calendar** screen.
- Required [user type](../../system_configuration/security_group/user_types.md), [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../system_configuration/security_group/security_group_assign_permissions.md) are configured.
- The applicable [LDC](../../ldcs/ldcs_configure.md) is configured and active.
- The applicable [LDC pool](../../ldcs/pool_management/configure_pool_management.md) is configured for the selected LDC.
- The enrollment submission requirements for the selected LDC are available.
- Appropriate permissions are assigned to manage enrollment schedules.

---

## Procedure to configure the EDI enrollment calendar

### Step 1: Access the EDI Enrollment Calendar screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *EDI Enrollment Calendar* in the search bar.
4. Double-click `EDI Enrollment Calendar` from the search results.

     ![search_edi_enrollment_calendar](../images/enrollment_calender_1.png)

5. The screen is divided into the following sections:

     - **Enrollment Selection**: Used to search and load enrollment records based on the selected LDC.
     - **Enrollment Details**: Used to create, view, modify, and delete enrollment configurations for the selected LDC.

         ![edi_enrollment_calendar](../images/enrollment_calender_2.png)

6. Review the **Enrollment Selection** section.
    
    This section is used to search and load enrollment records based on the selected LDC. It contains the following options:

     - **LDC**: Displays all LDCs configured in the system. Select the LDC whose enrollment schedules you want to view or configure.
     - **Load Enrollment Record(s)**: Loads all enrollment configurations associated with the selected LDC. The grid displays configured pools and their associated submission dates.

         ![enrollment_selection](../images/enrollment_calender_3.png)

6. Review the **Enrollment Details** section.
    
    This section is used to create, view, modify, and delete enrollment calendar records for the selected LDC.

---

### Step 2: Create a new enrollment calendar record

1. In the **Enrollment Selection** section, select the required **LDC**.
2. In the **Enrollment Details** section, click the **Add** icon.
3. Complete the following fields:

      | Field | Description |
      |---------|-------------|
      | LDC | Displays the selected LDC associated with the enrollment calendar record. When a different LDC is selected, the configuration is created under the newly selected LDC. |
      | Pool | Select the LDC pool associated with the enrollment schedule. Different pools may have different enrollment submission requirements. |
      | Month | Select the month for which the enrollment submission date applies. |
      | Year | Specify the year associated with the enrollment schedule. |
      | Submission Date | Specify the date on which enrollment transactions must be submitted for the selected LDC and pool. This is a mandatory field. |

      ![enrollment_configuration](../images/enrollment_calender_5.png)

4. Click the **Save** icon to create the enrollment calendar record.
5. Verify that the newly created record appears in the grid under the **Enrollment Selection** section.

      ![view_enrollment_configuration](../images/enrollment_calender_6.png)

    !!! note "Note"
        A unique system-generated identifier is assigned to each enrollment calendar record when the configuration is saved.

---

### Step 3: Edit an enrollment calendar record

1. Select the enrollment calendar record that you want to modify.
2. Click the **Edit** icon.

      ![edit_enrollment_configuration](../images/enrollment_calender_7.png)

3. Update the required information.
4. Click the **Save** icon.
5. Verify that the updated information is reflected in the grid.

---

### Step 4: Delete an enrollment calendar record (optional)

1. Select the enrollment calendar record that you want to delete.
2. Click the **Delete** icon.

      ![delete_enrollment_configuration](../images/enrollment_calender_8.png)

3. Confirm the deletion when prompted.
4. Verify that the selected record is removed from the grid.

---

## Example scenarios

### Scenario 1: Adding a new enrollment date

You need to configure the enrollment schedule for LDC **ABC Gas** for pool **ABC-Pool**.
The LDC has communicated that the enrollment submission for **January 2025** must be made by **10-Nov-2025**.

To configure:

1. Select **LDC = ABC Gas**.
2. Click on **Add** icon.
3. Set:
    1. **Pool** = ABC-Pool
    1. **Month** = January
    1. **Year** = 2025
    1. **Submission date** = 10/11/2025

4. Click **Save**.

This ensures that marketers submitting enrollments after this date are flagged as late.

### Scenario 2: Modifying an existing schedule

If the LDC **ABC** updates the submission date to **10-Dec-2025**, select the existing record, click **Edit**, update the date, and save the changes.

---

## What's next

After configuring enrollment calendar records:

- The system uses the configured submission dates to validate enrollment requests.
- EDI enrollment transactions are processed according to the configured schedules.
- Marketers can reference enrollment deadlines when planning customer onboarding activities.
- Enrollment schedules can be updated whenever LDC requirements change.

---

## Key points

- The EDI enrollment calendar controls enrollment submission schedules for each LDC.
- Enrollment schedules are configured by LDC, pool, month, and year.
- Submission dates are used to validate enrollment processing timelines.
- The system generates a unique identifier for each enrollment calendar record.
- Existing enrollment schedules can be modified or deleted when business requirements change.
- Accurate enrollment schedules help prevent late enrollment submissions.
- Enrollment calendars support EDI enrollment processing and customer onboarding activities.

---

## Summary

The **EDI Enrollment Calendar** screen allows users to configure and manage enrollment submission schedules for individual LDCs and pools. By defining month-specific submission dates, organizations can maintain compliance with utility requirements, improve enrollment accuracy, and support successful customer onboarding activities. Centralized management of enrollment schedules helps ensure that EDI enrollment transactions are submitted within required timelines and processed efficiently throughout the enrollment lifecycle.

---