# Configure time zones

Time zones are used to define geographical time offsets associated with operational processing, scheduling, reporting, timestamp management, and workflow execution within **nGenue**. Proper time-zone configuration helps ensure that application activities reflect accurate local time across different operational regions and business locations.

The **Time Zones** screen in **nGenue** is used to create, manage, update, and maintain time-zone records used throughout the application. These records support scheduling workflows, operational timestamps, reporting activities, and time-sensitive processing across multiple geographical regions.

Maintaining accurate time-zone configuration helps organizations improve operational consistency, reduce scheduling discrepancies, and ensure reliable timestamp alignment across distributed operational environments.

---

## Business benefits

* Supports accurate scheduling and operational time management.  
* Improves consistency across geographically distributed operations.  
* Ensures correct timestamp alignment for workflows and reporting.  
* Reduces operational discrepancies caused by regional time differences.  
* Supports accurate reporting and audit-trail activities.  
* Improves reliability of time-sensitive operational processing.  

---

## Prerequisites

Before configuring time zones, ensure that:

* You have permission to add or modify records in the **Time Zones** screen.   
* Organizational operational regions and scheduling requirements are reviewed before configuring time zones.  
* Standardized GMT/UTC offset requirements are validated before configuration.  

---

## Procedure to configure time zones

### Step 1: Access the Time Zones screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Time Zones* in the search bar.  
3. Select `Time Zones` from the results.  

     ![time_zone](../images/time_zone_1.png)

4. The **Time Zones** screen opens.  

5. Review the available sections on the screen:

     * **Time Zone Selection**: Displays configured time-zone records available within the application. This section is used to search, review, and select time-zone records for modification or review.  

     * **Time Zones Configuration**: Displays detailed configuration information associated with the selected time zone and is used to create, update, or manage time-zone records.  

         ![time_zone](../images/time_zone_2.png)

---

### Step 2: Add a time zone

1. In the **Time Zones Configuration** section, click the `Add a Time Zones Record` icon.  

     ![time_zone](../images/time_zone_4.png)

2. Complete the following fields:

     * **Code**: Enter the short identifier associated with the time zone. This value is typically used throughout operational workflows and scheduling activities.  

     * **Name**: Enter the descriptive name associated with the time zone.  

     * **GMT Offset**: Enter the GMT/UTC offset associated with the selected time zone. This value determines the geographical time difference applied during scheduling and timestamp processing workflows.  

3. Click the `Save Changes to Current Time Zone` icon to store the configuration.  

     ![time_zone](../images/time_zone_3.png)

4. The system creates and stores the new time-zone record.  

---

### Step 3: Edit a time zone (optional)

1. In the **Time Zone Selection** section, select the required time-zone record.  

2. Click the `Edit Current Time Zones` icon.  

3. Update the required fields such as:

     * Time-zone code  
     * Time-zone name  
     * GMT/UTC offset values  

4. Click the `Save Changes to Current Time Zone` icon to apply the updates.  

5. The system updates the selected time-zone record.  

---

### Step 4: Delete a time zone (optional)

1. In the **Time Zone Selection** section, select the required time-zone record.  

2. Click the `Delete Current Time Zones Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected time-zone record.  

    !!!note "Note"
        Time zones currently associated with active operational workflows, scheduling activities, or reporting configurations may not be eligible for deletion.

---

## Time zones screen elements

The **Time Zones** screen includes toolbar icons used to manage time-zone records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![alt text](../images/icons/add_record_icon.png) | Add a Time Zones Record | Creates a new time-zone record within the application. |
| ![alt text](../images/icons/edit_record_icon.png) | Edit Current Time Zones | Opens the selected time-zone record for modification. |
| ![alt text](../images/icons/save_icon.png) | Save Changes to Current Time Zones | Saves newly created or modified time-zone records. |
| ![alt text](../images/icons/edit_current_icon.png) | Cancel Changes to Time Zones Record | Discards unsaved changes associated with the current time-zone record. |
| ![alt text](../images/icons/delete_icon.png) | Delete Current Time Zones Record | Permanently removes the selected time-zone record from the application. |

These toolbar actions are available directly within the **Time Zones** screen.

---

## Key points

* Time zones control operational timestamp alignment and scheduling workflows.  
* GMT/UTC offsets determine regional time calculations across operational processes.  
* Proper time-zone configuration helps maintain accurate reporting and audit trails.  
* Review time-zone configurations regularly to maintain operational consistency across regions.  
* Time-zone records support geographically distributed operational workflows.  
* Avoid deleting time zones currently associated with active operational or scheduling configurations.  

---

## Summary

The **Time Zones** screen is used to create, manage, and maintain geographical time-offset records within **nGenue**.

By configuring accurate time-zone definitions and GMT/UTC offsets, organizations can improve scheduling consistency, maintain accurate timestamps, support geographically distributed operations, and ensure reliable time-based processing across operational workflows and reporting activities.

---