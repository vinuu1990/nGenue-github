# Generate daily nominations

Daily nominations represent the quantity of gas scheduled for delivery to or from a facility during a specific gas day. These nominations are generated using consumption data, storage targets, contractual quantities, and operational requirements to ensure that supply obligations are met and gas volumes remain balanced across pools, facilities, and Local Distribution Companies (LDCs).

The **Generate Daily LDC Nominations** screen allows you to generate daily nomination records using configurable filters, nomination calculation methods, storage targets, and contract quantities. By providing flexible nomination generation options, the screen helps you create nomination volumes that align with operational requirements, storage objectives, and contractual obligations.

Generating daily nominations on a regular basis helps you maintain compliance with LDC requirements, manage Maximum Daily Quantity (MDQ) limits, improve supply planning, reduce imbalance exposure, and support accurate scheduling activities across your gas portfolio.

---

## Prerequisites

Before you generate daily nominations, ensure that:

- You have permission to add or modify records in the **Generate Daily LDC Nominations** screen.
- Required security configurations, including [user type](../../system_configuration/security_group/user_types.md), [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- [LDC](../../ldcs/ldcs_configure.md), [LDC pool](../../ldcs/pool_management/configure_pool_management.md), [rate/rider](../../ldcs/ldcs_rider/configure_ldcs_riders.md), [end user](../../getting_started/end_users/create_end_user.md), and contract **Maximum Daily Quantity (MDQ)** configurations are configured.
- Required nomination, pool, and contract relationships are configured.
- End users are assigned to the appropriate LDC, pool, and rate/rider configurations.

---

## Procedure to generate daily nominations

### Step 1: Access the Generate Daily LDC Nominations screen

1. Log in to **nGenue**.
2. Click `Quick Access` in the upper-right corner of the application.

     ![quick_access](../../assets/images/icons/new_ui/quick_access.png)

3. Enter _Generate nominations_ in the search field.
4. Select `Generate Noms` from the results.

    ![generate_daily_nominations_nav](../../etrm/nominations/new_ui/generate_nominations_search.png)

5. The **Generate Daily LDC Nominations** screen opens.
6. The screen contains the following sections:

    - **LDC Nomination Generation Selection**: Enables you to define the criteria used to generate nominations.
    - **LDC Nomination Configuration**: Enables you to configure nomination calculation methods and processing behavior.

         ![generate_daily_nominations_screen](../../etrm/nominations/new_ui/generate_nominations_results.png)

---

### Step 2: Configure nomination generation filters

1. In the **LDC Nomination Generation Selection** section, configure the required filters.
2. Complete the fields listed in the table below:

    | Field    | Description   |
    | -------- | ------------- |
    | LDC      | Select the LDC used to retrieve storage categories and end users associated with the selected LDC.      |
    | Pool     | Select the pool used to filter storage-related records associated with the selected LDC.  |
    | Rate / Rider   | Select the rate class used to filter end users. Available options include: <br> - **Commercial/Industrial** and <br> - **Residential**. |
    | End User   | Select the end user for whom storage category tasks will be generated.   |
    | Single Storage Category   | Select the storage category to assign to the selected end user.  |
    | Exclude Self-Nominators   | Select this option to exclude end users that self-nominate their gas requirements.      |
    | Exclude Storage Expectation Categories   | Select this option to exclude storage expectation categories from task generation.   |
    | Generate Task if End User's Credit Limit Exceeded | Select this option to generate a task when the selected end user's credit limit is exceeded. Enabling this option makes **Assign All Tasks to Me** available.    |
    | Assign All Tasks to Me  | Select this option to assign all generated tasks to the current user. |

    ![generate_daily_nominations_section](../../etrm/nominations/new_ui/generate_nominations_selection.png)

    !!! note "Note"
        The **Assign All Tasks to Me** option remains unavailable until **Generate Task if End User's Credit Limit Exceeded** is selected. Once enabled, all generated tasks are assigned to the current user.

---

### Step 3: Configure nomination settings

1. In the **LDC Nomination Configuration** section, configure the nomination parameters.

    **Generate Nomination Date Range**

    | Field     | Description      |
    | ---------| --------- |
    | Generate Nomination Date Range   | Select the start and end dates used to define the period for which nominations will be generated.     |
    | Nominate Equal Volume Throughout Period | Select this option to distribute nomination volumes evenly across all days within the selected date range.   |
    | Prorate Fixed Daily Nom To Pool Members | Select this option to allocate fixed daily nomination volumes proportionally among pool members.    |
    | Therms   | Enter the daily nomination quantity, in therms, used when prorating fixed daily nominations to pool members.     |
    | Rounding Handling  | Select the rounding method applied when nomination calculations produce fractional values. Options include <br> - **Ignore** <br> - **Add To First Day** and <br> - **Add To Last Day**. |
    | Push Value To    | Select the nomination field to receive the generated values. Options include: <br> - **FOM And Current Nom** <br> - **Current Nom Only** and <br> - **FOM Nom Only**.  |

    **Nomination Basis**

    | Field    | Description     |
    | ---------| --------------- |
    | Best Known Usage   | Select this option to generate nominations based on the best available usage information. |
    | Net From Prior Data    | Select this option to generate nominations using net usage calculated from a prior date.    |
    | Pull Net Usage From     | Select the date from which net usage data will be retrieved when **Net From Prior Data** is selected.   |
    | Storage Targets   | Select this option to generate nominations based on defined storage targets.    |
    | LDC MDQ       | Select this option to generate nominations using the Maximum Daily Quantity (MDQ) defined for the LDC.   |
    | Contract MDQ   | Select this option to generate nominations using the Maximum Daily Quantity (MDQ) defined in the contract.   |
    | Monthly Contract Quantity  | Select this option to generate nominations using the monthly contract quantity.    |
    | Sum Of Defined Quantity Tiers  | Select this option to generate nominations based on the combined quantity of all defined quantity tiers.  |
    | Force Daily Nom To Meet Defined Quantities In Tiers | Select this option to adjust daily nominations so that defined tier quantities are satisfied during the nomination period. |
    | Skip Noms Already Exceeding Contract MDQ | Select this option to exclude nominations that already exceed the contract MDQ from further processing.  |

    ![generate_daily_nominations_config](../../etrm/nominations/new_ui/generate_nominations_configuration.png)

    !!! note "Note"
        Depending on the selected **Nomination Basis**, options such as **Nominate Equal Volume Throughout Period** and **Prorate Fixed Daily Nom To Pool Members** may become unavailable. The system enables or disables these options based on the selected nomination calculation method.

---

### Step 4: Generate nominations

1. Review the configured nomination filters and settings.
2. Click `Save` to generate nomination records.
3. The system generates nominations based on the selected criteria and calculation method.
4. Click `Cancel` to exit the screen without saving changes.

    ![generate_daily_nominations_save](../../etrm/nominations/new_ui/generate_nominations_configuration_save.png)

---

### Step 5: Verify the configuration

- After generating nominations, verify that the selected **Date Range** is correct and that the generated nomination volumes comply with applicable **LDC MDQ** and **Contract MDQ** limits. 
- Confirm that storage targets and usage-based calculations have been applied correctly. 
- If **Generate Task if End User's Credit Limit Exceeded** is enabled, verify that the appropriate tasks have been created.
- Ensure that the resulting nominations align with contractual requirements and operational planning objectives.

---

## Key points

- Daily nominations help you maintain compliance with LDC and contract requirements.
- MDQ controls help prevent over-nomination and contract violations.
- Storage-based and usage-based calculation methods provide flexible nomination generation options.
- Credit limit monitoring supports proactive risk management activities.
- Accurate nomination generation improves scheduling efficiency and operational planning.

---

## Summary

The **Generate Daily LDC Nominations** screen enables you to automate the allocation and scheduling of daily gas volumes within **nGenue**.

By configuring nomination filters, calculation methods, and processing rules, you can generate accurate nominations that support operational planning, contract compliance, supply management, and daily scheduling activities.

---