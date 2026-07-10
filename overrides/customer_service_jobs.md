# Configure customer service jobs 

The **Customer service jobs** represent structured operational tasks used to manage and coordinate operational activities within the natural gas lifecycle. These jobs define who is responsible, what action is required, and when it must be completed for specific operational processes.

Each configured job type groups related tasks and assigns them to designated members based on their operational role. Members associated with a job type perform specific responsibilities. This ensures accountability, consistency, and timely execution across natural gas operations in nGenue.

---

## Prerequisites

Before working on the **Customer Service Jobs** screen, ensure the following prerequisites are met: 

- Ensure the **nGenue** application is installed and use valid login credentials to log into the application.
- Configure the user permissions including [**User type**](../system_configuration/security_group/user_types.md), [**Security user**](../system_configuration/security_group/security_user_configuration.md), [**Security group**](../system_configuration/security_group/security_group_configuration.md), [**Security assign user**](../system_configuration/security_group/security_group_assign_users.md), and [**Security assign permissions**](../system_configuration/security_group/security_group_assign_permissions.md) in their respective screens to enable access to the **Customer Service Job (User Tools)** screen.
- Ensure that [**LDC**](../ldcs/ldcs_configure.md), [**Pool**](../ldcs/pool_management/configure_pool_management.md), [**Rate rider**](../ldcs/ldcs_rider/configure_ldcs_riders.md) and [**End user**](../getting_started/end_users/create_end_user.md) account are properly configured.

---

## Procedure to configure customer service job

### Step 1: Navigate to the Customer Service Job screen

1. Log in to **nGenue** application.
2. Click the **Search** icon and enter *Customer Service Job* in the search bar.
3. Double-click **Customer Service Job** to open the respective screen. 

4. In **Customer Service Job (User Tools)** screen, there are two sections:
   
    1. **Job Query**
    1. **Distribution Job Configuration**

        1. **Definition**
        1. **Members**

### Step 2: Execute the job query

1. In the **Job Query** section, select the **Start date (to)** and **Creator** from the available drop-down. 
2. Click **Load distribution jobs** to retrieve the existing customer service job records based on the selected criteria.

    ![customer_service_jobs](../user_tools/images/customer_service_job_qry.png)

### Step 3: Configure a job

The following table lists the icons available on the **Distribution Job Configuration** screen and their respective functions:
 
| Icons | Icon name | Description |
| ------ | ----------- | ------------ |
| ![Add Record](../getting_started/images/icons/add_record_icon.png) | Add a job record | Creates a new customer service job definition. |
| ![Edit Record](../getting_started/images/icons/edit_record_icon.png) | Edit current job | Opens the selected job record for editing. |
| ![Save](../getting_started/images/icons/save_icon.png) | Save changes to current job | Saves the configured job definition. |
| ![Cancel](../getting_started/images/icons/edit_current_icon.png) | Cancel changes to job record | Discards unsaved changes made to the record. |
| ![Delete](../getting_started/images/icons/delete_icon.png) | Delete current job record | Permanently removes the selected job definition. |

#### Define job details

1. In the **Distribution Job Configuration** section, complete the available fields in the **Definition** tab that are listed in the following table:

    | Fields | Description |
    |------------|------------|
    | Job Type | Select the job type that defines the operational category of the job. |
    | Start Date | Select the date on which the job becomes active and available for assignment. |
    | Due Date | Select the expected completion date for the job. |
    | Distribution Creator | Select the user that created the job. |
    | Member Types | Select the type of members allowed to participate in this job. |
    | Description | Provides a detailed explanation of the job’s purpose and operational context. |

2. Click **Save Changes to Current Job** to save the configuration.

    ![customer_service_jobs](../user_tools/images/customer_service_job_def.png)

#### Assign job members

3. Navigate to the **Members** tab to view or manage members assigned to the selected job type.
4. The **Members** tab displays all users or entities associated with the job, along with their status and identifiers.

    | Fields | Description |
    |------------|------------|
    | Name | Specifies the name of the member assigned to the job.  |
    | Account | Specifies the associated end user account. |
    | Done | Indicates whether the member has completed their assigned task. |
    | Source ID | Identifier linking the job to its originating process or record. |
    | Job ID | Specifies the unique identifier for the customer service job. |
    | Source type | Specifies the source category triggering the job. |
    | SEQ ID | Specifies system-generated sequence number used for tracking execution order. |

    ![customer_service_jobs](../user_tools/images/customer_service_job_mem.png)

---

## Summary

The **Customer Service Jobs** screen in nGenue helps to manage operational responsibilities across natural gas customer service, billing, and volume management workflows. By defining job types, assigning members, and tracking task completion, nGenue ensures accountability, consistency, and timely execution of critical operational activities. This configuration supports efficient coordination between members and helps maintain data accuracy, regulatory compliance, and reliable customer service outcomes throughout the natural gas lifecycle.

---