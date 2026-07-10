# Add facility MDQ values

The facility Max Daily Quantity (MDQ) functionality in nGenue allows organizations to define and manage the maximum quantity of natural gas a facility is expected or contractually allowed to consume within a single day.

MDQ values are commonly used for operational visibility, contractual reference, nomination review, and consumption monitoring across facilities associated with an LDC (Local Distribution Company). Proper MDQ configuration helps organizations monitor daily usage patterns and maintain awareness of contractual quantity expectations.

The **Facility MDQ Values** screen allows users to create, review, and manage facility-level MDQ records based on defined periods, facilities, end users, and DQ (Daily Quantity) types.

Although MDQ values do not restrict consumption or directly affect system calculations, they provide operational guidance and visibility for users reviewing nomination, balancing, and usage-related activities.

---

## Business benefits

* Helps monitor expected daily gas consumption limits.  
* Supports visibility into contractual daily quantity expectations.  
* Improves operational awareness during nomination and balancing reviews.  
* Helps organizations monitor potential over-consumption scenarios.  
* Supports centralized facility-level MDQ management.  
* Simplifies bulk loading of MDQ values across multiple facilities or end users.  
* Improves consistency in operational and reporting workflows.  

---

## Prerequisites

Before adding facility MDQ values, ensure that:

* You have permission to access and modify the **Facility MDQ Values** screen.  
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* The required [LDC](../ldcs/ldcs_configure.md) is configured.  
* Required [LDC Daily Quantity (DQ) Types](../ldcs/daily_quantity_types.md) are configured.  
* Required [Rate Rider to DQ Type mappings](../ldcs/ldcs_rider/configure_ldcs_riders.md) are completed.  
* The required [End User](../getting_started/end_users/create_end_user.md) is configured.  
* The required [Facility](./add_facility.md) is configured and associated with the appropriate end user.  

---

## Procedure to add facility MDQ values

### Step 1: Access the Facility MDQ Values screen

You can access the **Facility MDQ Values** screen using either of the following methods.

#### Method 1: Access from the search menu

1. Log in to the **nGenue** application.  

2. Click the `Search` icon and enter *Facility MDQ Values* in the search bar.  

3. Select `Facility MDQ Values` from the results.  

     ![mdq_values](./images/facility_mdq_values.png)

---

#### Method 2: Access from the Facility screen

1. Open the [Facility](./add_facility.md) screen.  

2. Select the required facility record.  

3. Click the `Open Facility Level MDQ's` icon.  

     ![mdq_values](./images/facility_mdq_icon.png)

4. The **Facility MDQ Values** screen opens.  

---

### Step 2: Load facility MDQ records

1. In the **Daily Limit Selection** section, select the required values:

     * `LDC`  
     * `End User`  
     * `Facility`  
     * `View For` (Month and Year)  

2. The system displays the associated **DQ Type** based on the selected criteria.  

3. Click `Load Facility Daily Limit Records`.  

     ![facility_mdq_values](./images/facility_mdq_1.png)

4. The system loads existing MDQ records associated with the selected facility and period.  

---

### Step 3: Create MDQ values

1. Enter the required MDQ configuration details.

    | Field | Description |
    |------|-------------|
    | Value to Load | Defines the MDQ value that will be assigned for the selected period. |
    | Period to Load | Defines the effective start date and end date for the MDQ values being created. |
    | Load/Create for All End Users | When enabled, the system applies the same MDQ values across all end users associated with the selected criteria. |
    | Sum End Users | When enabled, the system calculates cumulative values across multiple end users for operational visibility purposes. |

2. Click `Create Values for Period`.  

     ![facility_mdq_limits](./images/facility_mdq_2.png)

3. The system automatically generates MDQ records for the selected period.  

    !!!note "Note"
        * MDQ values are informational only and do not restrict actual gas consumption.  
        * The system displays MDQ values on the **Nomination and Storage Balance Review** screen for operational visibility.  
        * MDQ values represent the maximum allowable daily quantity defined by the LDC.  
        * Users may consume quantities higher than the configured MDQ values if operationally required.  
        * MDQ values do not impact calculations, nominations, or automated system functionality.  
        * The configuration helps users monitor potential over-consumption relative to expected operational thresholds.  
        * Once created, MDQ records are view-only and cannot be edited from this screen.  

---

### Step 4: Delete MDQ values (optional)

1. Load the required facility daily limit records.  

2. Select the MDQ record or records that must be removed.  

3. Click `Delete` to remove the selected MDQ values.  

     ![facility_mdq_limts](./images/facility_mdq_3.png)

4. The system removes the selected MDQ records from the application.  

---

## Facility MDQ screen elements

The **Facility MDQ Values** screen provides toolbar actions that allow users to navigate directly to related facility MDQ management screens.

| Screen Element | Description |
|------|-------------|
| Load Facility Daily Limit Records | Loads existing MDQ records based on the selected facility, end user, and period filters. |
| Create Values for Period | Automatically creates MDQ values for the selected effective period. |
| Delete | Removes selected MDQ records from the application. |
| Open Facility Level MDQ's | Opens the Facility MDQ Values screen directly from the Facility screen. |

---

## Key points

* MDQ values define expected or contractual daily quantity thresholds for facilities.  
* MDQ values are informational and do not restrict gas consumption.  
* The system displays MDQ values during nomination and operational review workflows.  
* Bulk loading options simplify MDQ creation across multiple end users.  
* MDQ records become view-only after creation.  
* Proper MDQ configuration improves operational visibility and monitoring.  
* Review MDQ periods carefully before creating records.  

---

## Summary

The **Facility MDQ Values** functionality in nGenue allows organizations to define and manage facility-level maximum daily quantity values for operational visibility and contractual reference purposes.

By configuring MDQ values accurately, organizations can improve operational awareness, monitor expected consumption thresholds, support nomination-review activities, and maintain consistency across facility-level quantity-management workflows.

---