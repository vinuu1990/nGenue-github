# Configure menu categories and layouts

Menu categories and layouts are used to organize application screens into structured navigation hierarchies. Categories group related screens together, while layouts control how those categories are arranged and displayed within the application.

The **Menu Configuration** screen in nGenue is used to configure menu categories and layouts. This functionality helps administrators organize navigation structures, simplify screen access, and improve usability across the application.

By configuring categories and layouts, users can access related functionality through a structured and maintainable navigation system.

---

## Business benefits

* Improves navigation structure and usability across the application.
* Groups related screens into logical functional categories.
* Simplifies access to commonly used screens and modules.
* Supports configurable menu layouts without application code changes.
* Provides flexibility for organizing navigation based on operational requirements.

---

## Prerequisites

Before configuring menu categories and layouts, ensure that:

* You have permission to add or modify records in the **Menu Configuration** screen.
* Required application screens are available for assignment.
* Appropriate security permissions are configured to access menu configuration functionality.

---

## Procedure to configure menu structure

### Step 1: Access the Menu Configuration screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *Menu Configuration* in the search bar.
4. Select `Menu Configuration` from the results.

     ![menu_configurations](./images/menu_config_1.png)

5. The **Menu Configuration** screen opens.

6. Review the available sections:

     * **Category Listing**: Displays existing menu categories configured in the system.
     * **Category Details**: Displays details for the selected category and allows category configuration activities such as add, edit, or delete operations.

         ![menu_category_sections](./images/menu_category_1.png)

---

### Step 2: Configure menu categories

#### Create a category

1. Click the `Category` button.
2. In the **Category Details** section, click the `Add a New Category Record` icon.
3. Enter the required details:

    | Field           | Description                                                                                  |
    | --------------- | -------------------------------------------------------------------------------------------- |
    | Category Name   | Enter a meaningful name used to identify the category within the application menu structure. |
    | Category ID     | Review the system-generated identifier associated with the category record.                  |
    | Image Selection | Select an image or icon used to visually represent the category in the application UI.       |
    | Category Hint   | Enter a description or tooltip text used to provide additional context for the category.     |

4. Click `Save` to create the category.

     ![save_category](images/menu_category_2.png)

5. The system creates and stores the category record.

---

#### Assign screens to a category

1. Select the required category from the **Category Listing** section.

2. Click the `Adjust Category Screen Assignment` button.

     ![assign_screens](images/menu_category_3.png)

3. In the assignment popup window, use the `Arrow Controls` to move screens between available and assigned sections.
4. Assign the required screens to the selected category.
5. Click `Accept Changes` to save the configuration.

     ![accept_changes](images/menu_category_4.png)

6. Review the assigned screens displayed in the **Category Details** section.

---

### Step 3: Configure menu layouts

#### Create a layout

1. Click the `Layout` button.
2. In the **Layout Details** section, click the `Add a New Layout Record` icon.
3. In the **General** tab, enter the required details:

    | Field              | Description                                                         |
    | ------------------ | ------------------------------------------------------------------- |
    | Layout Name        | Enter a name used to identify the menu layout.                      |
    | Layout ID          | Review the system-generated identifier associated with the layout.  |
    | Layout Description | Enter a description explaining the purpose or usage of the layout.  |
    | Size               | Define the display size used for menu icons within the layout.      |
    | Font Size          | Define the text size used for screen names displayed in the layout. |

4. Click `Save` to create the layout.

     ![save_menu_layout](images/menu_layout_2.png)

5. The system creates and stores the layout record.

---

#### Assign categories to a layout

1. Select the required layout from the **Layout Listing** section.

2. Click the `Assign Category to Home Page Layout` button.

     ![assign_category_to_layout](images/menu_layout_3.png)

3. In the **Category Selection** popup window, use the `Arrow Controls` to move categories between available and assigned sections.
4. Assign the required categories to the selected layout.
5. Click `Accept Changes` to save the configuration.

     ![accept_changes](images/menu_layout_4.png)

6. Review the assigned categories displayed in the **Layout Details** section.

     ![layout_details](images/menu_layout_5.png)

    !!!note "Note"
        - The system automatically adds **Favorites** and **Search** categories to every layout.
        - Restart the **nGenue** application to apply and view layout changes.

---

## Key points

* Menu categories are used to group related screens together.
* Menu layouts control how categories are displayed in the application UI.
* Categories must be created before they can be assigned to layouts.
* Screens are assigned to categories using assignment controls.
* Layouts support configurable icon and font display settings.
* The system automatically includes **Favorites** and **Search** categories in layouts.
* Restarting the application is required to view layout updates.

---

## Summary

Menu categories and layouts are used to organize application navigation into structured and manageable hierarchies.

The **Menu Configuration** screen in nGenue supports this process by allowing administrators to create categories, assign screens, configure layouts, and control how navigation structures are presented within the application UI.

---