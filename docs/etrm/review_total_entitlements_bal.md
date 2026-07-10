# Review total entitlements balance

The **Total Entitlements Balance** screen enables you to review contractual entitlement balances, exercised quantities, and remaining available capacity for transportation or supply deals. It provides a consolidated view of entitlement utilization, helping you monitor contract compliance and determine the remaining capacity available for nominations and operational planning.

Reviewing total entitlements balances helps you validate contractual usage, monitor Maximum Daily Quantity (MDQ) limits, identify remaining available capacity, and support credit, risk, and scheduling decisions.

---

## Prerequisites

Before you review total entitlements balances, ensure that:

- You have permission to access the **Total Entitlements Balance** screen.
- Required security configurations, including [user type](../../system_configuration/security_group/user_types.md), [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- The required [deal management](../deal_management/overview.md) configurations are completed.
- Pipeline and transportation configurations are available.
- Entitlement information has been generated for the selected deals.

---

## Procedure to review total entitlements balance

### Step 1: Access the Total Entitlements Balance screen

1. Log in to **nGenue**.
2. Click `Quick Access` in the upper-right corner of the application.

     ![quick_access](../../assets/images/icons/new_ui/quick_access.png)

3. Enter *Total Entitlements Balance* in the search field.
4. Select `Total Entitlements Balance (Credit and Risk)` from the results.

    ![total_entitlements_balance_search](../etrm/images/total_entitlements_bal_nav.png)

5. The **Total Entitlements Balance** screen opens.
6. The screen contains the following sections:

    - **Total Entitlements Balance Query**: Enables you to define the criteria used to retrieve entitlement balance records.
    - **Total Entitlements Balance Records**: Displays entitlement balances and available capacities for the selected deals.

         ![total_entitlements_balance_screen](../etrm/images/total_entitlements_bal.png)

---

### Step 2: Configure the entitlement balance query

Configure the query criteria to retrieve entitlement balances for a specific deal and reporting period.

1. In the **Total Entitlements Balance Query** section, complete the fields listed in the table below.

    | Field | Description |
    |------|-------------|
    | Deal ID | Enter or select the deal whose entitlement balance you want to review. |
    | Start Date | Select the beginning of the reporting period. |
    | End Date | Select the end of the reporting period. |

2. Click `Load`.
3. The system retrieves entitlement balance records that match the selected criteria.

    ![load_total_entitlements](../etrm/images/load_total_entitlements.png)

---

### Step 3: Review entitlement balance records

The **Total Entitlements Balance Records** section displays summarized entitlement information for the selected deal and reporting period.

1. Review the returned entitlement balance records.
2. Drag and drop column headers, if required, to reorganize the results grid.
3. The following fields are available in the **Total Entitlements Balance Records** grid.

    | Field | Description |
    |------|-------------|
    | Name | Displays the name associated with the entitlement record. |
    | MDQ | Displays the Maximum Daily Quantity (MDQ) defined for the entitlement. |
    | DayAhead/Intraday | Indicates whether the entitlement applies to Day Ahead or Intraday operations. |
    | Total Entitlements | Displays the total contractual entitlement available for the deal. |
    | Exercised | Displays the entitlement volume that has already been exercised. |
    | Available | Displays the remaining entitlement available for use. |
    | Days Remaining | Displays the number of days remaining in the entitlement period. |

4. Review the displayed values to verify entitlement utilization and remaining available capacity.

    ![total_entitlement_results](../etrm/images/total_entitlement_result.png)

     !!! note
         You can drag and drop column headers to reorganize the results grid and display entitlement information in the order that best supports your operational analysis.

---

### Step 4: Review entitlement details

Select an entitlement record to review additional deal-level information.

1. Select a record from the **Total Entitlements Balance Records** grid.
2. Review the detailed entitlement information.
3. The following fields are available for the selected entitlement record.

    | Field | Description |
    |------|-------------|
    | Date | Displays the effective date of the entitlement record. |
    | DayAhead/Intraday | Indicates whether the entitlement applies to Day Ahead or Intraday operations. |
    | Deal Exercised | Displays the cumulative exercised volume for the selected deal. |
    | Contract Exercised | Displays the cumulative exercised volume across the contract. |
    | Pipeline | Displays the pipeline associated with the entitlement. |
    | Volume | Displays the entitlement volume for the selected date. |

Review the detailed records to understand how the summarized entitlement values are calculated and to validate daily entitlement activity.

---

### Step 5: Verify the configuration

After reviewing the entitlement balance records, verify that:

- The correct deal and reporting period have been selected.
- Total Entitlements, Exercised, and Available values reconcile correctly.
- Days Remaining reflects the selected reporting period.
- Detailed entitlement records accurately support the summarized entitlement balances.
- Remaining entitlement capacity is sufficient for planned nominations and operational activities.

---

## Key points

- Review total entitlement balances regularly to monitor contractual utilization.
- Compare exercised volumes with available entitlement before creating nominations.
- Monitor MDQ values to ensure contractual limits are not exceeded.
- Review remaining entitlement capacity to support operational planning.
- Entitlement balances provide valuable information for credit and risk management activities.

---

## Summary

The **Total Entitlements Balance** screen enables you to review contractual entitlement balances, exercised quantities, and remaining available capacity within **nGenue**.

By retrieving entitlement records, reviewing summarized and detailed entitlement information, and validating remaining contractual capacity, you can support nomination planning, monitor contract compliance, and improve operational and credit risk management.