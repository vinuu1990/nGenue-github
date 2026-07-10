# Delete an end user or facility

End users and facilities represent contractual, operational, and volumetric entities that support nominations, allocations, billing, forecasting, settlements, and compliance activities throughout nGenue. Over time, records may become obsolete because of configuration errors, duplicate entries, contract terminations, business restructuring, or data cleanup initiatives.

Removing invalid or unused records helps maintain accurate master data and reduces confusion during operational activities. However, because end users and facilities can be associated with billing, volume management, pricing, contracts, and historical transactions, deletion is tightly controlled to protect data integrity and auditability.

The **Delete End User or Facility** screen allows authorized users to permanently remove eligible end user or facility records that no longer have operational, financial, or historical dependencies.

---

## Business benefits

Using the **Delete End User or Facility** screen helps organizations:

- Maintain clean and accurate master data.
- Remove duplicate or incorrectly created records.
- Reduce confusion caused by obsolete customer or facility records.
- Improve data quality across operational and reporting processes.
- Prevent inactive records from appearing in future business activities.
- Support controlled data cleanup while preserving historical integrity.

---

## Prerequisites

Before working on the **Delete End User or Facility** screen, ensure that:

- You have permission to add or modify records in the **Delete End User or Facility** screen.
- Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.
- The required [**LDC**](../ldcs/ldcs_configure.md), [**Pool**](../ldcs/pool_management/configure_pool_management.md), [**Rate Rider**](../ldcs/ldcs_rider/configure_ldcs_riders.md), and [**End User**](../getting_started/end_users/create_end_user.md) records are configured.
- The selected end user or facility does not contain transactional, billing, nomination, allocation, or historical dependencies.
- The record has been reviewed to confirm that deletion is appropriate.

---

## Procedure to delete an end user or facility

### Step 1: Access the Delete End User or Facility screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *Delete End User or Facility* in the search bar.
4. Double-click `Delete End User or Facility` from the search results.

     ![delete_enduser_facility](../user_tools/images/del_eu_fac_nav1.png)

5. The **Delete End User or Facility** screen allows users to locate and permanently remove eligible end user or facility records.

     ![delete_enduser_facility](../user_tools/images/del_entity.png)

---

### Step 2: Select the entity to delete

1. In the **Delete End User or Facility** screen, enter the required criteria.

    | Field | Description |
    | --- | --- |
    | LDC | Select the Local Distribution Company associated with the end user or facility record. |
    | Filter By Pool | Select the pool to narrow the search results to a specific pool configuration. |
    | Entity Level To Delete | Select the entity type to delete. Options include: <br><br> **End User**: Deletes the selected end user record if it meets deletion requirements. <br> **Facility**: Deletes the selected facility record associated with the selected end user. |
    | End Users (Active Only) | Select the active end user that you want to delete. |
    | Facility (Active Only) | Select the active facility associated with the selected end user. |
    | Number Of Facilities | Displays the number of facilities currently associated with the selected end user. |

2. Review the selected entity details to confirm that the correct record has been selected.

---

### Step 3: Delete the selected record

1. Click `Delete`.

     ![delete_enduser_facility](../user_tools/images/del_entity_accept.png)

2. Review any confirmation messages displayed by the system.
3. Confirm the deletion request.

    !!! warning "Warning"
        Deletion is permanent and cannot be reversed. Ensure that the selected end user or facility does not contain transactional, billing, pricing, nomination, allocation, settlement, or historical dependencies before proceeding.

---

## Deletion restrictions

The system may prevent deletion if the selected record is associated with:

- Billing transactions.
- Invoice records.
- Cash receipts.
- Nominations.
- Allocations.
- Historical volume data.
- Pricing agreements.
- Contract records.
- Regulatory reporting data.
- Other operational dependencies.

When dependencies exist, users should review the associated records and determine whether deactivation or another business process is more appropriate than deletion.

---

## Key points

- The **Delete End User or Facility** screen is intended for controlled master data cleanup activities.
- Only records without operational or historical dependencies can be deleted.
- End users and facilities may participate in billing, pricing, forecasting, settlements, and reporting processes.
- Deletion is permanent and cannot be reversed.
- Records with historical activity are typically protected from deletion to preserve auditability and reporting integrity.
- Users should carefully validate the selected record before confirming deletion.

---

## Summary

The **Delete End User or Facility** screen provides a controlled mechanism for removing unused or invalid end user and facility records from nGenue. By restricting deletion to records without historical or operational dependencies, the system helps maintain data accuracy while protecting the integrity of billing, pricing, forecasting, settlement, and reporting processes.

---