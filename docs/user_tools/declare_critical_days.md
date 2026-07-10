# Declare critical days

A critical day is a gas day designated by a Local Distribution Company (LDC) or pipeline when operational controls must be enforced to maintain supply reliability and system integrity. Critical days are typically declared during periods of high demand, constrained supply, operational limitations, or extreme weather conditions.

The **Declare Critical Days** screen allows users to define and manage critical day declarations within **nGenue**. Declared critical days affect balancing tolerances, nomination flexibility, cashout exposure, penalty calculations, and operational compliance processes across end users, pools, and rate structures.

---

## Prerequisites

Before you declare critical days, ensure that:

- You have permission to add or modify records in the **Declare Critical Days** screen.
- Required security configurations, including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.
- [LDC](../ldcs/ldcs_configure.md), [pool](../ldcs/pool_management/configure_pool_management.md), [rate rider](../ldcs/ldcs_rider/configure_ldcs_riders.md), and [end user](../getting_started/end_users/create_end_user.md) records are configured.
- Required operational balancing and nomination configurations are available.

---

## Procedure to declare critical days

### Step 1: Access the Declare Critical Days screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Declare critical days* in the search bar.
4. Select `Declare Critical Days` from the results.

    ![declare_critical_days](../user_tools/images/declare_critical_day_search.png)

5. The **Declare Critical Days** screen opens.
6. The screen allows users to define operational parameters used for critical day declarations.

    ![declare_critical_days](../user_tools/images/declare_critical_day_scrn.png)

---

### Step 2: Define critical day parameters

1. In the **Declare Critical Days** screen, enter the required declaration details.

    | Field           | Description                                                                         |
    | --------------- | ----------------------------------------------------------------------------------- |
    | LDC             | Select the Local Distribution Company associated with the critical day declaration. |
    | Pool            | Select the affected pool associated with the declaration.                           |
    | Rate            | Select the applicable rate or rider associated with the operational rules.          |
    | Start Date      | Enter the first gas day for which the declaration is effective.                     |
    | End Date        | Enter the last gas day for which the declaration is effective.                      |
    | Type of the Day | Select the operational impact type associated with the declared critical day.       |

2. Review the available `Type of Day` options.

    | Option | Description  |
    | ------ | --------- |
    | Operational Flow Order (OFO) | Select this option to require end users to closely match deliveries with usage to maintain system integrity. |
    | Long Limit Critical Day  | Select this option to apply stricter balancing limits or penalties for over-delivered positions.  |
    | Short Limit Critical Day | Select this option to apply stricter balancing limits or penalties for under-delivered positions. |
    | Cancel Critical Day | Select this option to remove or cancel a previously declared critical day. |

---

### Step 3: Save the critical day declaration

1. Review the configured declaration details.
2. Click `Accept` to apply the critical day declaration.

    ![declare_critical_days](../user_tools/images/declare_critical_day.png)

3. The critical day declaration is saved successfully.

---

## Key points

- Critical days help maintain system reliability during constrained operational conditions.
- Critical day declarations affect balancing tolerances and penalty calculations.
- Operational Flow Orders (OFOs) enforce stricter delivery and usage controls.
- Long and short limit critical days affect imbalance management workflows.
- Accurate critical day declarations support compliance and operational monitoring activities.

---

## Summary

The **Declare Critical Days** screen enables users to define and manage operational critical day declarations within **nGenue**.

By configuring critical day parameters and operational rule types, users can support balancing compliance, volume management, operational control, and system reliability workflows.

---