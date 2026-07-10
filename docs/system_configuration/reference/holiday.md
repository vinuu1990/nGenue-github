# Configure holidays and holiday sets

Holidays and holiday sets are used in **nGenue** to define non-working days, public holidays, company shutdown periods, and regional observances that affect operational schedules, settlement calculations, business-day processing, and workflow timelines.

A **Holiday** represents an individual non-working or special calendar date such as a public holiday, regional observance, or company-specific closure. A **Holiday Set** represents a collection of holidays and recurring non-working days used to create reusable business calendars throughout the application.

The **Holiday** and **Holiday Set** screens in **nGenue** are used together to create, manage, update, and maintain operational business calendars used across settlement processing, scheduling workflows, accounting operations, service activities, and reporting processes.

Proper holiday and holiday-set configuration helps organizations maintain scheduling accuracy, improve settlement-date calculations, support regional operational requirements, and ensure consistency across business-calendar workflows.

---

## Business benefits

* Supports accurate business-calendar and working-day calculations.  
* Improves scheduling consistency across operational workflows.  
* Helps maintain accurate settlement and payment-processing timelines.  
* Supports regional and organization-specific holiday observances.  
* Enables centralized management of non-working days and operational calendars.  
* Improves operational planning, workflow coordination, and service scheduling.  

---

## Prerequisites

Before configuring holidays and holiday sets, ensure that:

* You have permission to add or modify records in the **Holiday** and **Holiday Set** screens.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* Organizational holiday calendars and regional observance requirements are reviewed before configuration.  
* Operational scheduling and settlement-calendar requirements are established before setup.  

---

## Procedure to configure holidays

### Step 1: Access the Holiday screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Holiday* in the search bar.  
3. Select `Holiday` from the results.  

     ![holiday](../images/holiday_1.png)

4. The **Holiday** screen opens.  

5. Review the available sections on the screen:

     * **Holiday Selection**: Displays configured holiday records available within the application.  
     * **Holiday Configuration**: Displays detailed configuration information associated with the selected holiday record.  

6. Review the available tabs within the **Holiday Configuration** section:

     * **Holiday**: Used to create and maintain individual holiday records.  
     * **Holiday Set**: Used to assign holidays to configured holiday sets and manage holiday-calendar associations.  

         ![holiday](../images/holiday_2.png)

---

### Step 2: Create a holiday

1. In the **Holiday** tab, click the `Add a Record` icon.  

     ![holiday](../images/holiday_3.png)

2. Complete the following fields:

     * **Holiday Description**: Enter a clear and descriptive holiday name such as *Independence Day*, *Labor Day*, or *Company Foundation Day*.  
     * **Holiday ID**: Displays the system-generated unique identifier associated with the holiday record.  
     * **Date**: Select the calendar date associated with the holiday observance.  

3. Click the `Save Changes to Current` icon to store the configuration.  

     ![holiday](../images/holiday_4.png)

4. The system creates and stores the new holiday record.  

---

### Step 3: Manage holiday assignments

1. Open the **Holiday Set** tab.  

2. Use one of the following assignment options:

     * Click `Assign Holiday Sets to Holiday` to assign the selected holiday to one or more holiday sets.  
     * Click `Assign All Holidays to All Holiday Sets` to assign all configured holidays to all available holiday sets.  

         ![holiday](../images/holiday_5.png)

3. The system updates the holiday-set associations used throughout operational calendar workflows.  

---

### Step 4: Edit a holiday (optional)

1. In the **Holiday Selection** section, select the required holiday record.  

2. Click the `Edit Current Record` icon.  

3. Update the required fields such as:

     * Holiday description  
     * Holiday date  
     * Holiday-calendar details  

4. Click the `Save Changes to Current` icon to apply the updates.  

5. The system updates the selected holiday record.  

---

### Step 5: Delete a holiday (optional)

1. In the **Holiday Selection** section, select the required holiday record.  

2. Click the `Delete Current Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected holiday record.  

    !!!note "Note"
        Holidays currently associated with holiday sets, operational schedules, settlement calendars, or workflow-processing rules may not be eligible for deletion.

---

## Procedure to configure holiday sets

### Step 1: Access the Holiday Set screen

1. Click the `Search` icon and enter *Holiday Set* in the search bar.  
2. Select `Holiday Set` from the results.  

     ![holiday_set](../images/holiday_set_1.png)

3. The **Holiday Set** screen opens.  

4. Review the available sections on the screen:

     * **Holiday Set Selection**: Displays configured holiday-set records available within the application.  
     * **Holiday Set Configuration**: Displays detailed configuration information associated with the selected holiday set.  

5. Review the available tabs within the **Holiday Set Configuration** section:

     * **Holiday Set**: Used to configure holiday-set details and recurring non-working days.  
     * **Holiday Set Holidays**: Used to view, filter, and manage holidays associated with the selected holiday set.  

         ![holiday_set](../images/holiday_set_2.png)

---

### Step 2: Create a holiday set

1. In the **Holiday Set** tab, click the `Add a Record` icon.  

     ![holiday_set](../images/holiday_set_3.png)

2. Complete the following fields:

    | Field | Description |
    |------|-------------|
    | Holiday Set Name | Enter a descriptive name associated with the holiday set such as *US Federal Holidays* or *Regional Office Calendar*. |
    | Holiday Set ID | Displays the system-generated unique identifier associated with the holiday-set record. |
    | Holiday Type | Select the operational or regional holiday type associated with the holiday set. |
    | Holiday Set Non-Workdays | Select the recurring weekly non-working days such as Saturday and Sunday. |

3. Click the `Save Changes to Current` icon to store the configuration.  

     ![holiday_set](../images/holiday_set_4.png)

4. The system creates and stores the new holiday-set record.  

---

### Step 3: View and manage holiday-set holidays

1. Open the **Holiday Set Holidays** tab.  

2. Review the configured holidays associated with the selected holiday set.  

3. Use the available filters to manage holiday visibility:

     * Filter holidays by year.  
     * Use the search field to locate specific holiday records.  

         ![holiday_set](../images/holiday_set_5.png)

4. The system displays the holidays associated with the selected holiday set based on the applied filters.  

---

### Step 4: Edit a holiday set (optional)

1. In the **Holiday Set Selection** section, select the required holiday-set record.  

2. Click the `Edit Current Record` icon.  

3. Update the required fields such as:

     * Holiday-set name  
     * Holiday type  
     * Non-working days  
     * Holiday-calendar configurations  

4. Click the `Save Changes to Current` icon to apply the updates.  

5. The system updates the selected holiday-set record.  

---

### Step 5: Delete a holiday set (optional)

1. In the **Holiday Set Selection** section, select the required holiday-set record.  

2. Click the `Delete Current Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected holiday-set record.  

    !!!note "Note"
        Holiday sets currently associated with operational schedules, settlements, business calendars, or workflow-processing rules may not be eligible for deletion.

---

## Key points

* Holidays define individual non-working dates and observances used throughout operational workflows.  
* Holiday sets group holidays together into reusable business calendars.  
* Non-working weekdays such as weekends can be configured within holiday sets.  
* Holiday and holiday-set configurations affect settlement timelines, scheduling calculations, and operational workflows.  
* Centralized holiday management improves business-calendar consistency across the application.  
* Review holiday calendars regularly to maintain operational and regional accuracy.  
* Avoid deleting holidays or holiday sets currently associated with active operational workflows.  

---

## Summary

The **Holiday** and **Holiday Set** screens are used together to create, manage, and maintain business-calendar configurations within **nGenue**.

By configuring holidays, defining holiday sets, assigning recurring non-working days, and maintaining operational calendars, organizations can improve scheduling accuracy, support reliable settlement calculations, maintain operational consistency, and ensure accurate handling of non-working days across operational, accounting, and workflow-management processes.

---