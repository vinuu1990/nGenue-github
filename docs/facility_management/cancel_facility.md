# Cancel a facility

Canceling a facility in nGenue changes the facility status from an active operational state to a non-operational status such as terminated or setup/pending.

Facility cancellation is typically performed when a location no longer receives natural gas service, has been permanently closed, was created incorrectly, or is no longer operationally associated with the original end user.

The cancellation process helps organizations maintain accurate operational records, prevent billing and nomination errors, avoid invalid operational activity, and improve audit and reporting accuracy across facility-management workflows.

The **Facility Status** functionality in nGenue allows authorized users to update facility operational status in a controlled and auditable manner while preserving historical facility information for reporting, reconciliation, and compliance purposes.

---

## Business benefits

* Maintains accurate operational and customer records.  
* Prevents billing and nomination activity for inactive facilities.  
* Reduces operational confusion and reporting inconsistencies.  
* Supports audit and compliance requirements through historical record retention.  
* Prevents accidental use of inactive or invalid facilities.  
* Supports operational lifecycle management for facilities.  
* Improves data quality across billing and operational workflows.  

---

## Prerequisites

Before canceling a facility, ensure that:

* The facility currently exists within the **Facility** screen.  
* The facility status is active or operational.  
* No open transactions, pending invoices, nominations, or linked operational activities remain unresolved.  
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* Operational and billing impacts associated with the cancellation are reviewed before processing.  
* Administrative approval is completed, if required.  

---

## Procedure to cancel a facility

### Step 1: Access the Facility screen

1. Log in to the **nGenue** application.  
2. Navigate to the [End user](../getting_started/end_users/create_end_user.md) screen.  
3. Select the required end user.  
4. Click the `Facilities` icon in the header.  

     ![end_user_screen](./images/end_user_screen.png)

5. The **Facility** screen opens.  

---

### Step 2: Select the facility

1. In the **Facility Selection** section, review the list of configured facilities associated with the selected end user.  

2. If multiple facilities exist, select the appropriate facility record that must be validated.  

---

### Step 3: Open the Facility Status screen

1. Click the `Change Facility Status` (![cancel_facility_icon](../assets/images/icons/activate_facility.png)) icon.  

2. The **Facility Status** screen opens.  

     ![cancel_facility_screen](./images/cancel_facility.png)

3. Review the current facility status displayed in the **Facility Status** panel.  

---

### Step 4: Cancel the facility

1. In the **New Status** field, select `Terminated`.  

2. Enter the effective date on which the facility should become terminated or move into the selected status.  

3. Review the status-change details carefully before proceeding.  

4. Click `Accept` to apply the status update.  

5. The system updates the facility status and marks the facility as inactive or terminated based on the selected configuration.  

---


## Common scenarios for canceling a facility

### Business closure

A facility may need to be canceled when a business permanently ceases operations.

In these situations:

* The end user no longer requires natural gas service.  
* Operational activity associated with the facility must stop.  
* The facility should no longer participate in billing or nomination workflows.  

---

### Transfer of service

Facilities may require cancellation when service ownership is transferred to another end user.

In these situations:

* The original operational relationship must be closed.  
* Billing and operational ownership must no longer reference the previous end user.  
* The original facility association should be terminated appropriately.

---

### Setup or configuration errors

Facilities sometimes require cancellation due to incorrect setup or duplicate creation.

In these situations:

* The facility may have been added incorrectly.  
* Incorrect LDC or operational relationships may exist.  
* Duplicate facilities may have been created during onboarding activities.

---

## What happens after canceling a facility?

Once a facility is canceled:

* The facility is removed from active operational listings.  
* The facility is no longer eligible for billing, nominations, or operational transactions.  
* Historical operational and billing data remains available for reporting and audit purposes.  
* The facility cannot participate in active operational workflows unless reconfigured appropriately.  

---

## Key points

* Facility cancellation changes the facility from an active operational state to a non-operational status.  
* Canceled facilities no longer participate in billing, nominations, or operational workflows.  
* Historical facility information remains available for audits and reporting.  
* Review all operational and billing dependencies before canceling a facility.  
* Incorrect facility cancellation may impact customer billing and operational reporting.  
* Facility cancellation should be coordinated carefully with operational and billing cycles.  
* Duplicate or incorrectly configured facilities should be terminated to maintain data accuracy.  

---

## Summary

The **Facility Status** functionality in nGenue allows organizations to cancel facilities in a controlled and auditable manner by updating facility operational status.

By properly managing facility cancellations, organizations can maintain accurate operational records, prevent billing and nomination errors, support compliance and reporting requirements, and ensure inactive facilities no longer participate in active gas-delivery workflows.

---