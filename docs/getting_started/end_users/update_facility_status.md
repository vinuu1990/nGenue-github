# Update facility status

Facilities represent the physical locations where energy is delivered, consumed, measured, and billed. Throughout the facility lifecycle, there may be situations where a facility needs to be activated, placed in a pending state, or terminated due to operational, contractual, or customer-related changes.

Maintaining accurate facility status information is critical because facility status directly impacts operational processes such as nominations, usage calculations, billing, settlements, forecasting, and reporting. Incorrect facility status can result in inaccurate billing, invalid nominations, and reporting discrepancies.

The **Change Facility Status** screen allows users to update the operational status of facilities associated with end users. Users can activate new facilities, place facilities into a setup or pending status, or terminate facilities when service is no longer required. Status changes are controlled through effective dates to ensure that downstream processes reflect the correct facility lifecycle stage.

---

## Business benefits

Using the **Change Facility Status** screen helps organizations:

- Maintain accurate facility lifecycle information.
- Control facility participation in operational processes.
- Prevent billing and nominations for inactive facilities.
- Improve accuracy of usage calculations and settlements.
- Support customer onboarding and termination activities.
- Ensure effective-dated status management.
- Maintain historical facility information for reporting and auditing purposes.

---

## Prerequisites

Before working on the **Change Facility Status** screen, ensure that:

- You have permission to add or modify records in the **Change Facility Status** screen.
- Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
- The required [LDC](../../ldcs/ldcs_configure.md), [LDC pool](../../ldcs/pool_management/configure_pool_management.md), [end user](./create_end_user.md), and [Facility](../../facility_management/add_facility.md) records are configured.
- The end user associated with the facility is active.
- Operational, nomination, and billing dependencies have been reviewed before changing the facility status.

---

## Procedure to update facility status

### Step 1: Access the Change Facility Status screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter **Change Facility Status** in the search bar.
4. Double-click `Change Facility Status` from the search results.

     ![update_facility_status_1](../end_users/images/update_facility_status_1.png)

5. The **Change Facility Status (User Tools)** screen contains the following sections:

     - **Facility Selection**: Allows users to locate and select the facility whose status will be updated.
     - **Facility Status**: Allows users to select a new facility status and define the effective date of the change.

6. In the **Facility Selection** section, enter the required information.

     | Field | Description |
     | --- | --- |
     | LDC | Select the Local Distribution Company associated with the facility. |
     | Pool | Select the pool associated with the facility. |
     | End Users (Active Only) | Select the active end user associated with the facility. |
     | Facility (Active Only) | Select the facility whose status will be updated. |

    !!! note "Note"
        Only active end users and facilities are available for selection.

7. Review the **Current Status** field.

    The **Current Status** field displays the existing status of the selected facility and is provided for reference only.

---

### Step 2: Select the new facility status

1. In the **Facility Status** section, select the required status from the **Set New Status To** options.

     | Status | Description |
     | --- | --- |
     | Setup / Pending | Indicates that the facility is being configured and is not yet active for operational processing. Facilities in this status are generally excluded from billing, nominations, and usage processing until activation. |
     | Active | Indicates that the facility is operational and eligible for nominations, usage calculations, billing, settlements, forecasting, and reporting activities. |
     | Terminated | Indicates that the facility is permanently inactive and no longer participates in future operational, billing, nomination, or settlement processes. Historical records remain available for reporting and audit purposes. |

2. Verify that the selected status accurately reflects the desired operational state of the facility.

---

### Step 3: Define the effective date

1. Enter the **Effective Date**.
2. The effective date determines when the selected status change becomes active throughout the system.
3. Review the selected facility, status, and effective date before proceeding.

---

### Step 4: Apply the facility status change

1. Click `Accept` to apply the status change.
     
     ![update_facility_status_2](../end_users/images/update_facility_status_2.png)

2. Click `Cancel` to close the screen without saving changes.
3. After the change is accepted, the system updates the facility status based on the specified effective date.
4. Verify that the facility status has been updated successfully.

---

## Key points

- Facility status controls whether a facility participates in operational processing.
- Effective dates determine when status changes become active.
- Active facilities participate in nominations, billing, settlements, and usage calculations.
- Terminated facilities are excluded from future operational processing.
- Historical facility information remains available after termination.
- Facility status changes should be coordinated with customer, nomination, and billing activities.
- Accurate facility status management improves operational and reporting accuracy.

---

## Summary

The **Change Facility Status** screen provides a controlled mechanism for managing facility lifecycle states throughout the organization. By applying effective-dated status changes, users can ensure that facilities participate appropriately in operational processes such as nominations, usage calculations, billing, settlements, and reporting. Proper facility status management helps maintain data accuracy, operational consistency, and compliance with customer and contractual requirements.

---