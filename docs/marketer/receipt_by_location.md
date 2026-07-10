# View receipt by location

Receipt by location represents gas receipt activity recorded at city gate locations associated with pipelines, Pools, marketers, and Local Distribution Companies (LDCs). Reviewing receipt information helps users validate gas deliveries, reconcile transactions, and monitor operational gas movement across multiple entities.

The **Receipt by Location** screen allows users to review and analyze gas receipt activity using configurable filters such as pipeline, Pool, marketer, LDC, and date range. This screen supports reconciliation, operational analysis, scheduling validation, and reporting workflows by providing visibility into marketer-specific city gate receipt activity.

---

## Prerequisites

Before you view receipt by location, ensure that:

- You have permission to add or modify records in the **Receipt by Location** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including [user type](../system_configuration/security_group/user_types.md), [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), [security assign user](../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- [LDC](../ldcs/ldcs_configure.md) records are configured.
- [LDC pool](../ldcs/pool_management/configure_pool_management.md) records are configured.
- [Pipeline, zone, and location](../getting_started/configure_pipeline.md) records are configured.
- [Marketer](./marketer.md) records are configured.
- Retail demand pool records are configured.
- [Deal management](../deal_management/types_of_deal/physical_deal.md) records are configured with retail demand requirements and auto sync retail demand settings where applicable.

---

## Procedure to view receipt by location

### Step 1: Access the Receipt by Location screen

1. Log in to **nGenue**.
2. Click `Quick Access` in the upper-right corner of the application.

    ![marketer_screen](../getting_started/images/icons/new_ui/quick_access.png)

3. Enter *Receipt by location* in the search field.
4. Select `Receipt By Location` from the results.

     ![receipt_by_location](../marketer/new_ui_images/receipt_by_location_search.png)

5. The **Receipt by Location** screen opens.

6. The screen contains the following sections:

    - **Citygate Location Query**: Enables users to define criteria used to retrieve city gate receipt activity.
    - **Receipts by Citygate Location Records**: Displays receipt information based on the selected query filters.

          ![Filter_for_city_gate](../marketer/new_ui_images/receipt_by_location_result.png)

---

### Step 2: Execute a city gate receipt query

1. In the **Citygate Location Query** section, configure the required filters.

2. Complete the fields listed in the table below:

     | Field    | Description                |
     | ------- | --------------------------- |
     | Date Range   | Select the beginning and ending dates used to retrieve city gate activity for the reporting period.   |
     | Pipeline  | Select the pipeline used to retrieve records associated with the selected pipeline.   |
     | Pipeline Location | Select the city gate or delivery location used to filter activity for a specific receipt or delivery point. |
     | Pool   | Select the pool used to retrieve records associated with the selected pool.            |
     | LDC   | Select the Local Distribution Company associated with the city gate activity.           |
     | Marketer  | Select the marketer associated with the city gate records and transactions.         |

     ![load_records_receipt_by_location](../marketer/new_ui_images/receipt_by_location_filter.png)

3. Click `Load` to retrieve matching receipt records.

4. The system displays matching records in the **Receipts by Citygate Location Records** section.

---

### Step 3: Review receipts by city gate location

1. In the **Receipts by Citygate Location Records** section, review the available receipt information.

2. Review the information listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Date | Review the transaction date associated with the gas receipt record. |
    | Pipeline Location | Review the city gate or delivery point associated with the receipt activity. |
    | LDC | Review the Local Distribution Company associated with the receipt transaction. |

     ![receipts_by_city_gate_location](../marketer/new_ui_images/receipt_by_location_query.png)

3. Review the displayed receipt records.

---

## Key points

- Receipt by location records support operational analysis and reconciliation workflows.
- City gate receipt activity can be filtered by marketer, LDC, Pool, pipeline, and reporting period.
- Pipeline location filters help isolate delivery activity at specific city gate locations.
- Receipt analysis helps validate scheduled and actual gas movements.
- Accurate receipt tracking supports balancing and reporting activities.

---

## Summary

The **Receipt by Location** screen enables users to review and analyze gas receipt activity across pipelines, marketers, Pools, and Local Distribution Companies within **nGenue**.

By filtering and reviewing city gate receipt data, users can support reconciliation activities, validate operational gas movements, and maintain accurate gas delivery tracking workflows.

---