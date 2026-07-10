# Configure end user document distribution

Organizations often distribute operational, billing, usage, and management reports to end users on a recurring basis. Manually generating and sending these reports can be time-consuming and may increase the risk of delays or inconsistencies. Automated report distribution helps ensure that customers receive accurate information at the required frequency while reducing administrative effort.

The **End User Document Distribution** screen allows users to configure report delivery settings for end users. Users can filter and locate end users, assign reports, define distribution frequencies, and automate report delivery schedules. Once configured, the system automatically distributes the selected reports according to the specified schedule.

---

## Business benefits

- Automate report delivery to end users.
- Reduce manual effort associated with report distribution.
- Improve consistency and accuracy of report sharing.
- Ensure customers receive reports on time.
- Simplify management of report distribution schedules.
- Support customer communication and reporting requirements.
- Improve visibility into assigned reports and distribution settings.

---

## Prerequisites

Before working on the **End User Document Distribution** screen, ensure that:

- You have permission to add or modify records in the **End User Document Distribution** screen.
- Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
- The required [LDC](../../ldcs/ldcs_configure.md), [LDC Pool](../../ldcs/pool_management/configure_pool_management.md), [LDC Rate Configuration](../../ldcs/ldcs_rider/configure_ldcs_riders.md), and [End User](./create_end_user.md) records are configured.
- The required reports are available for distribution.
- The end user records exist and are active.

---

## Procedure to configure end user document distribution

### Step 1: Access the End User Document Distribution screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter **End User Document Distribution** in the search bar.
4. Double-click `End User Document Distribution` from the search results.

     ![end_user_document_distribution](./images/end_user_document_distribution.png)

5. The **End User Document Distribution** screen contains the following sections:

     - **End User Selection**: Allows users to filter and retrieve end user records.
     - **End User Distribution Configuration**: Allows users to assign reports, configure distribution frequencies, and maintain report delivery settings.

          ![end_user_document_distribution_screen](./images/end_user_document_distribution_1.png)

---

### Step 2: Select an end user

1. In the **End User Selection** section, enter the required search criteria.

     | Field | Description |
     | --- | --- |
     | LDC | Select the Local Distribution Company used to filter end users associated with a specific utility. |
     | Rider | Select the rate rider used to narrow the list of end users based on rate classifications. |
     | Pool | Select the LDC pool used to retrieve end users associated with a specific operational or billing pool. |
     | Group | Select the group used to filter end users belonging to a specific customer classification or reporting group. |

2. Click `Load End User (Active Only)` to retrieve active end user records.

     ![end_user_selection](./images/end_user_document_distribution_2.png)

3. Select the required end user from the displayed results.

---

### Step 3: Configure report distribution

1. In the **End User Distribution Configuration** section, select a report from the **Reports With Distribution Capability** list.

2. Click `Add Report` to assign the selected report to the end user.

3. To remove a report assignment, select the report and click `Remove Report`.

4. Review the reports displayed in the **Reports To Distribute To Selected End User** list.

5. Configure the distribution frequency.

     | Frequency | Description |
     | --- | --- |
     | None | Assigns the report to the end user without enabling automatic distribution. The report remains available for manual execution and viewing. |
     | Daily | Automatically generates and distributes the report every business day. This option is commonly used for operational and consumption-related reports. |
     | Weekly | Automatically generates and distributes the report once each week. This option is commonly used for summary and management reports. |
     | Bimonthly | Automatically generates and distributes the report twice each month, typically on predefined dates such as the 1st and 15th. |
     | Monthly | Automatically generates and distributes the report once each month. This option is commonly used for billing, settlement, and management reporting. |

6. Click `Save Frequency` to save the selected distribution frequency.

7. Click `Accept Changes` to save the report distribution configuration.

     ![end_user_distribution_configuration](./images/end_user_document_distribution_3.png)

---

### Step 4: Review distribution settings

1. Verify that the required reports appear in the **Reports To Distribute To Selected End User** list.

2. Confirm that the correct distribution frequency is assigned to each report.

3. Save any additional changes as required.

4. Verify that the configuration is available for automated report distribution processing.

---

## Key points

- End user document distribution automates report delivery to customers.
- Multiple reports can be assigned to a single end user.
- Distribution frequencies can be configured independently for each report.
- Assigned reports can be added or removed as business requirements change.
- Automated report delivery improves consistency and reduces manual effort.
- Distribution settings can be modified at any time.

---

## Summary

The **End User Document Distribution** screen provides a centralized location for managing report delivery settings for end users. By assigning reports and configuring distribution frequencies, organizations can automate report distribution, improve customer communication, reduce administrative effort, and ensure that end users receive accurate information according to established schedules.

---