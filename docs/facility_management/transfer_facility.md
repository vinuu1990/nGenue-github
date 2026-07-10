# Transfer a facility to an end user

A facility in nGenue represents a physical location where natural gas is delivered, consumed, measured, billed, and operationally managed. Each facility is associated with an end user who is responsible for gas consumption, billing obligations, operational coordination, and contractual ownership within the system.

A facility transfer is performed when operational or legal responsibility for a facility changes from one end user to another. Transferring the facility ensures that all future billing, contractual, operational, and reporting activities are associated with the correct end user account.

The **Transfer Facility** functionality in nGenue allows administrators and operational users to reassign facilities between end users while maintaining operational continuity, billing accuracy, and customer-account integrity.

Proper facility transfer management helps organizations maintain accurate customer ownership records, prevent billing disputes, support operational consistency, and ensure regulatory and contractual compliance across gas-delivery workflows.

---

## Business benefits

* Ensures facilities are associated with the correct end user.  
* Maintains accurate billing and contractual ownership records.  
* Supports operational continuity during ownership or tenant changes.  
* Reduces billing disputes and customer-account inconsistencies.  
* Improves reporting accuracy and operational traceability.  
* Supports customer transitions, restructures, and supplier changes.  
* Maintains accurate service and operational responsibility assignments.  

---

## Prerequisites

Before transferring a facility, ensure that:

* The current end user associated with the facility is active.  
* The target end user already exists within the application.  
* The facility is not participating in active nomination, billing, or settlement cycles.  
* Outstanding invoices, obligations, or operational dependencies are reviewed before transfer.  
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* Administrative approvals are completed before initiating the transfer, if required.  

---

## Procedure to transfer a facility to another end user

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

### Step 3: Open the Transfer Facility screen

1. Click the `Transfer Facility to Another End User` (![transfer_facility_icon](../assets/images/icons/transfer_facility.png)) icon.  

2. The **Transfer Facility** screen opens.  

     ![transfer_facility_screen](./images/transfer_facility.png)

---

### Step 4: Configure the facility transfer

1. Search for and select the current active end user associated with the facility.  

2. Search for and select the target active end user who will receive ownership of the facility.  

3. Select the appropriate transfer type:

     * **Transfer As Of**: Transfers the facility using a specified effective date.  

     * **Complete Move**: Transfers all related services and operational relationships associated with the facility.  

4. Enter the effective transfer date. 

5. Review all transfer information carefully before proceeding.  

---

### Step 5: Complete the transfer

1. Click `Accept` to initiate the facility transfer.  

2. The system transfers the facility to the selected end user.  

3. The updated ownership relationship becomes effective based on the selected transfer configuration and effective date.  

---

## What happens if the facility is not transferred?

Failure to transfer a facility when ownership or operational responsibility changes may result in:

* Incorrect customers continuing to receive invoices.  
* New customers not receiving operational or billing notifications.  
* Invalid customer-account relationships within the application.  
* Operational reporting inconsistencies.  
* Contractual and regulatory compliance issues.  
* Financial disputes and reconciliation problems.  

Proper facility transfer management helps maintain accurate operational, billing, and customer-account relationships throughout the system.

---

## Common scenarios that require a facility transfer

### Change of ownership

Facility transfers are commonly required when ownership of a business or property changes.

In these situations:

* The existing owner is no longer operationally responsible for the facility.  
* The new owner becomes responsible for future gas usage, billing, and contracts.  
* The facility must be reassigned to the new end user account.  

    !!!note "Example"
        A warehouse is sold to another company. The facility associated with the original owner must now be transferred to the new owner’s end user account.

---

### Tenant move-out and move-in

Commercial and residential properties frequently experience tenant changes.

When tenants change:

* The previous tenant must no longer receive invoices or operational notifications.  
* The new tenant must become associated with the facility.  
* Billing and operational relationships must reflect the updated occupant.  

    !!!note "Example"
        A restaurant vacates a commercial property and a new restaurant begins operations at the same location. The facility must be transferred to the new restaurant’s end user account.

---

### Business reorganization or internal transfers

Organizations may restructure departments, business units, or operational ownership internally.

In these situations:

* Operational responsibility shifts between internal business entities.  
* The facility ownership relationship must be updated within the application.  
* Billing and operational accountability must reflect the new organizational structure.  

    !!!note "Example"
        A company separates its manufacturing and logistics operations into separate business entities and transfers operational responsibility for the facility accordingly.

---

### Customer switching gas suppliers or contracts

Facilities may also require reassignment when customers transition between suppliers, marketers, or contract structures.

In these situations:

* The facility relationship may change operationally or contractually.  
* New supplier or contract relationships must be reflected within the system.  
* Billing and reporting workflows must align with the updated agreement structure.  

    !!!note "Example"
        A customer transitions from a fixed-rate agreement to a market-based contract managed under a different operational account structure.

---

## Key points

* Facility transfers reassign operational and billing ownership between end users.  
* Transfers help maintain accurate customer-account relationships within the application.  
* Review operational dependencies before initiating transfers.  
* Ensure billing and settlement activities are completed before transfer processing.  
* Transfer effective dates control when ownership changes become active.  
* Complete Move transfers all related operational services associated with the facility.  
* Proper facility transfer management helps prevent billing disputes and operational inconsistencies.  

---

## Summary

The **Transfer Facility** functionality in nGenue allows organizations to reassign facilities from one end user to another while maintaining operational continuity, billing accuracy, and customer-account integrity.

By properly managing facility transfers, organizations can support ownership changes, tenant transitions, operational restructures, and supplier changes while ensuring accurate billing, reporting, operational tracking, and regulatory compliance across natural gas-delivery workflows.

---