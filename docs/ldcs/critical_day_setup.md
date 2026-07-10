# Configure critical day type

A **Critical Day Type** defines operational restrictions applied by a **Local Distribution Company (LDC)** during periods of high demand, supply constraints, or system limitations. These configurations control how limits are enforced on nominations, deliveries, or storage, and enable automated notifications and compliance tracking within **nGenue**.

The **Critical day setup**  screen enables administrators to define and manage **Critical day types**, establish short-term or long-term limitations, and track historical records for reference and auditing purposes.

---

## Prerequisites

Before configuring a critical day type, ensure that:

- You have permission to add or modify records in the **Critical Day Setup** screen.
- The [LDC](./ldcs_configure.md) is configured and available.  
- **User type**, Security [users](../system_configuration/security_group/security_group_assign_users.md), [groups](../system_configuration/security_group/security_group_assign_permissions.md), [Security assign user](../system_configuration/security_group/security_group_assign_users.md), and [Security assign permissions](../system_configuration/security_group/security_group_assign_permissions.md) in their respective screens.
- Storage and operational limits are defined.  
- Notification templates (if required) are available.

---

## Procedure to configure critical day type

### Step 1: Access the Critical Day Setup screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Critical Day Setup* in the search bar.
4. Select `Critical Day Setup` from the results.

     ![critical_day_setup](./images/critical_day_setup.png)

5. The **Critical Day Setup** screen opens.
6. The screen contains two sections:

    - **LDC selection**: Search for and select an LDC to manage its critical day types.
    - **Critical day details**: View, create, and manage critical day types and their history for the selected LDC.

         The Critical Day Setup screen is opened and ready for configuration.

#### LDC selection section

Use this section to select the LDC to configure. After selecting an LDC, click the `Load LDC Critical Day Types` button to fetch the related data in the **Critical Day Details** section.

#### Critical day details section

This section allows you to create, edit, save, and delete critical day types, or view historical records. It includes two tabs:

1. **Critical Day Type** tab: Allows you to manage critical day records.
2. **History** tab: View and manage the history of critical day types.

    ![Critical_day_setup_screen](./images/critical_day_setup_screen.png)

---

### Step 2: Create a new critical day type

1. In the **Critical day details** section, ensure you are on the **Critical Day** tab
2. Click the `Add New Critical Day Type` icon.

     ![add_new_critical_day_type](./images/critical_day_setup_add.png)

3. Configure the required fields:

    | Field | Description |
    | --- | --- |
    | ID | A system-generated, unique identifier for the critical day type. This field is auto-populated. |
    | Code | Enter a unique code to identify the critical day type.|
    | Description | Provide a clear, descriptive name for the critical day type that explains its purpose or the condition it represents. |
    | Comments | Add any additional notes, context, or internal comments regarding this critical day type. |
    | Notification Subject | Enter the subject line for the notification email that will be sent when this critical day is declared. The subject should clearly indicate the type of critical day. |
    | E-mail Template | Select or enter the name of the email template that the nGenue application will use to format and send notifications for this critical day type. |
    | Vol Type Limited | Select the volume type to which the limitation applies from the dropdown menu:<br>• **Nomination:** Limits apply to nominated gas volumes.<br>• **Delivery:** Limits apply to delivered gas volumes at a specific point.<br>• **Storage:** Limits apply to storage withdrawal or injection volumes. |
    | LDC Charge for Violations | Select the specific charge or penalty from the dropdown that the LDC will apply if the limitations of this critical day type are violated. |

4. Click the `Save Critical Day Type` icon to save the record.

    ![critical_day_tab_form](./images/critical_day_setup_save.png)

    !!!note "Note"
        The critical day type configured here will be available in the **Critical day** screen under the **Critical Day Type** dropdown field within the **Critical Day Details** section.

---

### Step 3: Configure critical day history

1. Navigate to the **History** tab in the **Critical Day Details** section.
2. Click `Add New Critical Day Type History`.
3. You are redirected to the **Critical Day** screen, where you can configure the specific historical instance or declaration of the critical day. For more information, refer to [Critical Day](../ldcs/critical_day.md) article.
4. Configure the specific instance of the [Critical Day](../ldcs/critical_day.md).

   ![History_tab](./images/critical_day_setup_history_tab.png)

---

### Step 6: Verify the configuration

1. Confirm that:
     - The critical day type appears in the list.  
     - Configuration details are correct.  
     - History records are properly linked.

---

## Key points

- Critical day types define operational restrictions during high-demand periods  
- Limitation types control how restrictions are applied  
- Notification settings enable automated alerts  
- History records provide audit and tracking capabilities 

---

## Summary

The **Critical Day Setup** screen enables you to define and manage operational restrictions for an LDC.

By configuring critical day types and their associated rules, you ensure system stability, regulatory compliance, and accurate enforcement of operational limits within **nGenue**.

---
