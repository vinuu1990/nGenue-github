# Configure storage target category

The **Storage Target Category** screen is used to define and manage storage classification categories within **nGenue**. These categories are used in **Storage Rate Target** configurations to control how storage targets are grouped and applied.

This guide provides comprehensive instructions for creating and managing storage target categories, ensuring proper configuration for your storage management needs. Proper configuration ensures accurate categorization and consistent behavior across storage-related processes.

---

## Prerequisites

Before configuring a storage target category, ensure that:

- You have permission to add or modify records in the **Storage Target Category** screen.
- The [LDC](../ldcs/ldcs_configure.md) is configured and available.  
- Security configurations [users](../system_configuration/security_group/security_group_assign_users.md), [groups](../system_configuration/security_group/security_group_assign_permissions.md), and permissions are set up. 

---

## Procedure to configure storage target category

### Step 1: Access the Storage Target Category screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Storage Target Category* in the search bar.
4. Select `Storage Target Category` from the results..

     ![storage_target_category](./images/storage_target_category.png)

5. The **Storage Target Category** screen opens.
6. The screen contains two main sections:

     - **LDC Selection** — Displays existing records.  
     - **Target Configuration** — Allows you to create or manage categories. 

         ![storage_target_category](./images/storage_target_category_1.png)

         The **Storage Target Category** screen is opened and ready for configuration.

---

### Step 2: Create a storage target category

1. Click the `Add a Storage Target Category Record` icon.
2. Enter the required details:

     - _Category Name_  
     - _Notes_ (optional)

3. Configure applicable options:

     - **Use an Exception Category** - Enables special handling or exclusion rules for storage targets. 
     - **Active** - Marks the category as active and available for use in storage rate targets.  

         ![category_configuration](./images/storage_target_category_2.png)

4. Click `Save Changes to Storage Target Category` icon to store and update the record.

    !!! note "Note"
        The storage target category created in this screen will appear automatically in the **Storage Rate Target** screen.

---

### Step 3: Verify the configuration

1. Confirm that:

    - The category appears in the list.
    - The name and options are correct.  

2. Verify that the category is available in the **Storage Rate Target** screen.

---

## Key points

- Storage target categories define grouping logic for storage configurations.  
- Categories created here are available in **Storage Rate Target** setup.  
- Enabling the **Active** option makes the category usable across the system.  
- Exception categories allow special handling rules.

----

## Summary

The **Storage Target Category** configuration enables users to create and manage storage target classifications that directly impact how storage rates are defined and applied. Proper configuration ensures accurate categorization, visibility, and control over storage-related parameters within the **nGenue** application.

By following the above procedure, you can efficiently add, edit, and maintain storage target categories to support operational and business needs.

---