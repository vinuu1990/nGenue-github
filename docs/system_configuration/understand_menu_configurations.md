# Understand menu configuration

Menu configuration organizes and controls how application screens are grouped and displayed within the application navigation structure. It enables administrators to configure screens, menu categories, and layouts that define how users access functional areas of the application.

This functionality helps create a structured and maintainable navigation hierarchy that supports usability, scalability, and role-based organization of application screens.

---

## Business benefits

* Improves navigation consistency across application modules.
* Enables structured grouping of related screens and functions.
* Reduces navigation complexity by organizing screens into categories.
* Supports configurable menu layouts without application code changes.
* Allows creation of different navigation structures based on business requirements.

---

## Key concepts

### Screens

Screens represent individual functional pages or modules within the application. These screens are the actual UI components used to perform business operations such as billing, contracts, nominations, or counterparty management.

Examples include:

* **Counterparty**
* **Contracts**
* **Billing**
* **Nominations**

Screens are assigned to menu categories to control how they appear in the application navigation.

---

### Menu categories

Menu categories are used to group related screens into logical sections within the application menu structure.

For example:

* Billing-related screens can be grouped under a **Billing** category.
* Contract-related screens can be grouped under a **Contracts** category.

Menu categories support the following functionality:

* Multiple screens can be assigned to a single category.
* Screens within a category can be ordered based on business priority or frequency of use.
* Categories help reduce menu clutter and improve navigation clarity.
* Categories provide logical separation between functional areas of the application.

Refer to: [Configure menu category](./configure_menu_configurations.md#step-2-configure-menu-categories)

---

### Menu layouts

Menu layouts define how menu categories are arranged and displayed in the application UI. These layouts determine the overall navigation structure presented to end users.

Menu layouts support the following functionality:

* Multiple categories can be assigned to a single layout.
* Categories can be ordered within the layout.
* Different layouts can be configured for different operational or business requirements.
* Layouts control how the navigation hierarchy is rendered in the application.

Refer to: [Configure menu layouts](./configure_menu_configurations.md#step-3-configure-menu-layouts)

---

## How menu configuration works

Menu configuration follows a hierarchical structure that controls how screens are organized and displayed in the application.

1. Screens are assigned to a **Menu Category**.
2. Multiple **Menu Categories** are grouped into a **Menu Layout**.
3. The configured **Menu Layout** is displayed in the application UI for end-user navigation.

This hierarchy allows administrators to manage navigation structures in a modular and controlled manner.

---

## Key capabilities

* **Flexible organization**: Group and order screens and categories logically.
* **Dynamic configuration**: Modify navigation structures without application code changes.
* **Role-based adaptability**: Configure layouts for different operational needs.
* **Scalability**: Support expansion as application functionality grows.

---

## Example scenario

Consider a scenario where an organization wants to organize its application navigation structure.

1. Create menu categories such as **Contracts**, **Billing**, and **Nominations**.
2. Assign related screens to each category.
3. Define the order of screens within each category.
4. Group the categories into a **Main Menu Layout**.
5. Configure the layout to appear in the application for end users.

This configuration results in a structured navigation hierarchy that improves accessibility and organization of application modules.

---

## Key points

* Menu configuration controls how screens are grouped and displayed in the application.
* Screens are organized into menu categories before being added to menu layouts.
* Menu layouts determine the final navigation structure displayed to end users.
* Categories and layouts support configurable ordering and grouping.
* Navigation structures can be modified without changing application code.
* Proper menu configuration improves usability and navigation consistency.

---

## Summary

Menu configuration is used to organize application screens into structured navigation hierarchies using screens, menu categories, and menu layouts.

The **Menu Configuration** functionality in nGenue supports this process by enabling administrators to configure how screens are grouped, ordered, and displayed throughout the application UI.

---