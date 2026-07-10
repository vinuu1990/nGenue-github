# Manage layout configuration

Layout configurations in **nGenue** are used to preserve customized screen views across operational and analytical workflows. Users can rearrange columns, apply filters, configure grouping, sort data, and customize grid-based screens such as **Daily Balances**, **MTM**, and **Price Exposure** to match operational or analytical requirements.

The **Manage Layout Configuration** screen in **nGenue** provides a centralized location to view, manage, review, and maintain saved layouts created from supported operational screens. These layouts preserve the exact configuration of the originating screen, allowing users to quickly restore customized analytical views without manually reapplying settings.

Proper layout management helps organizations improve operational efficiency, standardize reporting views, and support consistent analytical workflows across teams and departments.

---

## Business benefits

* Improves operational efficiency by preserving customized screen layouts.  
* Reduces repetitive manual configuration of analytical views.  
* Supports standardized reporting and operational analysis across teams.  
* Enables controlled sharing of layouts through public and private visibility settings.  
* Improves consistency across operational and analytical workflows.  
* Supports reusable and centralized layout-management processes.  

---

## How layouts are created

Layouts are not created directly from the **Manage Layout Configuration** screen.

To create a layout:

1. Navigate to a supported operational or analytical screen such as:
     * **Daily Balances**  
     * **MTM**  
     * **Price Exposure**  

2. Customize the screen layout by:
     * Rearranging columns  
     * Applying filters  
     * Grouping rows  
     * Adjusting sorting and display settings  

3. Click the `Save Layout` option available on the originating screen.  

4. The saved layout becomes available within the **Manage Layout Configuration** screen for future management and review.  

The **Manage Layout Configuration** screen is used to centrally manage saved layouts, visibility settings, and layout metadata.

---

## Layout management capabilities

The **Manage Layout Configuration** screen allows users to:

* View saved layouts associated with supported operational screens.  
* Modify layout metadata and visibility settings.  
* Review filters, grouping, sorting, and column configurations.  
* Control Public or Private layout visibility.  
* Delete saved layouts when authorized.  
* Export saved layout configurations for operational use.  

---

## Prerequisites

Before managing layout configurations, ensure that:

* You have permission to access and manage records in the **Manage Layout Configuration** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* At least one layout is saved from a supported operational or analytical screen.  
* The originating screen supports layout customization and layout-saving functionality.  
* Users understand the difference between **Public** and **Private** layout visibility settings.  

---

## Procedure to manage layout configuration

### Step 1: Access the Manage Layout Configuration screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Manage Layout* in the search bar.  
3. Select `Manage Layout Configuration` from the results.  

     ![manage_layout_1](../images/manage_layout_1.png)

4. The **Manage Layout Configuration** screen opens.  

5. Review the available sections on the screen:

     * **Layout Selection**: Used to search, filter, and load saved layout records associated with supported screens.  

     * **Layout Configuration**: Displays detailed configuration information associated with the selected saved layout.  

     ![manage_layout_2](../images/manage_layout_2.png)

---

### Step 2: Search and load a layout

1. In the **Layout Selection** section, review and configure the following fields:

    | Field | Description |
    |------|-------------|
    | Select Screen | Select the originating operational or analytical screen associated with the saved layout. Only layouts related to the selected screen are displayed. For example- **Daily Balances**, **Mark to Market** screen. |
    | Layout Search | Enter the full or partial layout name to search for matching saved layouts. |
    | Load Records | Loads and displays layout records that match the selected search criteria. |

2. Review the available layout records displayed in the grid:

    | Field | Description |
    |------|-------------|
    | Owner Name | Displays the user who originally created the saved layout. |
    | Updated User Name | Displays the user who most recently modified the saved layout. |
    | Layout Template | Displays the user-defined name associated with the saved layout configuration. |

     ![manage_layout_3](../images/manage_layout_3.png)

3. Select the required layout record to review the associated configuration details.  

---

### Step 3: Review layout configuration details

1. When a saved layout is selected, review the following configuration fields displayed in the **Layout Configuration** section:

    | Field | Description |
    |------|-------------|
    | Layout ID | Displays the system-generated identifier associated with the saved layout record. |
    | Screen Name | Displays the originating screen from which the layout was saved. |
    | Public / Private | Indicates whether the layout is restricted to the owner (**Private**) or accessible to additional users (**Public**). |
    | Owner | Displays the user who originally created the layout. |
    | Layout Name | Displays the descriptive name associated with the saved layout. |
    | Date Created | Displays the timestamp when the layout was initially created. |
    | Last Updated | Displays the timestamp associated with the most recent modification. |
    | Last Updated By | Displays the user who most recently modified the layout configuration. |
    | Comments | Displays optional notes or descriptive comments associated with the saved layout. |

2. Review the lower configuration sections that preserve the exact screen state at the time the layout was saved:

    | Field | Description |
    |------|-------------|
    | Filters | Displays all filter conditions applied during layout creation, including field names, operators, and filter values. |
    | Columns | Displays saved column visibility, ordering, grouping, and sorting configurations associated with the layout. |
    | Rows | Displays row-level grouping or hierarchical data structures associated with the layout configuration. |
    | Data | Displays saved aggregation settings such as totals, averages, or calculated values associated with the layout. |
    | Query Filters | Displays backend-level query filters applied during layout creation that may not be directly visible within the grid interface. |

3. These settings represent the exact configuration state captured when the user selected the `Save Layout` option on the originating screen.  

---

### Step 4: Edit a layout configuration (optional)

1. In the **Layout Selection** section, select the required layout record.  

2. Modify the required layout details such as:

     * Layout name  
     * Comments  
     * Visibility settings  
     * Metadata configurations  

3. Save the updated layout configuration.  

4. The system updates the selected saved-layout record.  

---

### Step 5: Delete a layout configuration (optional)

1. In the **Layout Selection** section, select the required layout record.  

2. Delete the selected layout configuration.  

3. Confirm the deletion request.  

4. The system permanently removes the selected layout record.  

    !!!note "Note"
        Public layouts shared across operational teams or workflows should be reviewed carefully before deletion.

---

## Key points

* Layouts are created from supported operational or analytical screens and managed centrally through the **Manage Layout Configuration** screen.  
* Layouts preserve filters, column order, grouping, sorting, and aggregation settings.  
* Public layouts are accessible to multiple users, while private layouts remain restricted to the owner.  
* Layout naming conventions improve discoverability and operational consistency.  
* Layout configurations support reusable analytical and reporting workflows.  
* Review saved layouts regularly to maintain operational relevance and consistency.  

---

## Summary

The **Manage Layout Configuration** screen is used to centrally manage saved operational and analytical screen layouts within **nGenue**.

By preserving customized filters, column configurations, grouping, sorting, and aggregation settings, organizations can improve operational efficiency, standardize analytical workflows, support reusable reporting configurations, and maintain consistent user experiences across operational and analytical processes.

---