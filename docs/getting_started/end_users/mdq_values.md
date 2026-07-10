# Configure end user MDQ values

Maximum Daily Quantity (MDQ) values define the maximum quantity of natural gas that an end user or facility is expected to consume during a single day. MDQ values are commonly established by Local Distribution Company (LDC) and are used as operational reference points for monitoring customer consumption, planning supply requirements, and reviewing nomination activities.

Although MDQ values do not restrict consumption or affect system calculations, they provide important visibility into expected daily usage limits. Maintaining accurate MDQ values helps organizations compare actual consumption against contractual thresholds, identify potential over-consumption situations, and support operational reviews.

The **End User MDQ Values** screen allows users to create, manage, review, and delete MDQ records for end users and facilities.

---

## Business benefits

- Maintain visibility into customer-specific daily quantity limits.
- Support nomination and supply planning activities.
- Improve monitoring of daily consumption patterns.
- Provide reference values for operational reviews.
- Assist with identifying potential over-consumption situations.
- Simplify management of MDQ records across end users and facilities.
- Support LDC compliance and reporting activities.

---

## Prerequisites

Before working on the **End User MDQ Values** screen, ensure that:

- You have permission to add or modify records in the **End User MDQ Values** screen.
- Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
- The required [LDC](../../ldcs/ldcs_configure.md), [end User](./create_end_user.md), and [facility](../../facility_management/add_facility.md) records are configured.
- The required [LDC Daily Quantity (DQ) type](../../ldcs/daily_quantity_types.md) records are configured.
- The appropriate [LDC rate rider](../../ldcs/ldcs_rider/configure_ldcs_riders.md) is mapped to the required DQ type.
- The end user and associated facility records are active.

---

## Procedure to configure end user MDQ values

### Step 1: Access the End User MDQ Values screen

You can access the **End User MDQ Values** screen using either of the following methods:

1. From the application home page:

     1. Click the `Search` icon.
     2. Enter **End User MDQ Values** in the search bar.
     3. Double-click `End User MDQ Values` from the search results.

          ![mdq_values](./images/mdq_values.png)

2. From the **End User** screen:

     1. Select the required end user.
     2. Click the `Open MDQ Limits` icon.

          ![mdq_values](./images/mdq_icon.png)

3. In the **Daily Limit Selection** section, select the required criteria.

     | Field | Description |
     | --- | --- |
     | LDC | Select the Local Distribution Company associated with the end user. |
     | End User | Select the end user for which MDQ values will be maintained. |
     | View For | Select the month and year used to display MDQ records. |
     | DQ Type | Displays the Daily Quantity type associated with the selected end user and rate rider configuration. |

4. Click `Get Daily Values` to retrieve existing MDQ records.

     ![mdq_limits](./images/mdq_limts_1.png)

---

### Step 2: Create MDQ values

1. In the **Value Creation** section, enter the required information.

     | Field | Description |
     | --- | --- |
     | Value To Load | Enter the MDQ value that should be assigned to the selected period. |
     | Period To Load | Select the start date and end date for which the MDQ value should be created. |
     | Load/Create For All End Users | Select this option to apply the same MDQ value to all eligible end users. Clear this option to apply the value only to the selected end user. |

2. Click `Create Values For Period`.

3. The system automatically creates MDQ records for the specified date range.

     ![create_values_for_period](./images/create_values_for_period.png)

4. Verify that the records are successfully created.

---

### Step 3: Review MDQ records

1. Click `Get Daily Values` to retrieve the created records.

2. Review the MDQ values displayed for the selected period.

3. Verify that the values correspond to the required quantity limits.

4. Confirm that the appropriate DQ type and date range are displayed.

---

### Step 4: Delete MDQ records (Optional)

1. Load the required MDQ records.

2. Select one or more records from the displayed list.

3. Click `Delete`.

4. Confirm the deletion when prompted.

     ![delete_values_for_period](./images/end_user_mdq_values.png)

5. Verify that the selected records are removed successfully.

---

## Key points

- MDQ values are informational reference values used for operational visibility.
- MDQ values appear in the **Nomination And Storage Balance Review** screen.
- MDQ values display the maximum daily quantity established by the LDC.
- MDQ values do not affect calculations or system functionality.
- Users can consume quantities greater than the configured MDQ values.
- The system does not enforce consumption restrictions based on MDQ values.
- MDQ records can be created for individual end users or multiple end users simultaneously.
- MDQ values help users monitor daily consumption against expected limits.

---

## Summary

The **End User MDQ Values** screen allows users to create, maintain, review, and manage Maximum Daily Quantity records for end users and facilities. Although MDQ values do not restrict consumption or affect system calculations, they provide valuable operational visibility into expected daily quantity limits. Properly maintained MDQ values help organizations monitor customer usage, support nomination reviews, and maintain awareness of potential over-consumption relative to LDC-established thresholds.

---