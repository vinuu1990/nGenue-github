# Review LDC nomination and storage balance 

Nomination and storage balances represent the relationship between scheduled gas quantities, actual usage, storage inventory, and imbalance positions associated with Local Distribution Companies (LDCs), pools, facilities, and end users. Monitoring these balances helps ensure that nominated volumes align with consumption requirements, storage targets, contractual limits, and LDC balancing requirements.

The **LDC Nomination nd Storage Balance Review** screen allows users to review daily nominations, usage activity, imbalances, storage balances, and related end-user trading activity. By providing visibility into nomination performance and storage positions, the screen helps users identify imbalances, evaluate storage utilization, and perform corrective actions such as creating End User Trades to reallocate volumes and maintain operational balance.
 
Reviewing nominations and storage balances on a regular basis helps ensure compliance with LDC balancing requirements, supports accurate storage management, reduces exposure to imbalance penalties, and enables proactive adjustments before generating future nominations or executing settlement and allocation activities.

## Prerequisites

Before you review nominations and storage balance, ensure that:

- You have permission to add or modify records in the **LDC Nomination and Storage Balance Review** screen.
- Required security configurations, including [user type](../../system_configuration/security_group/user_types.md), [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- [LDC](../../ldcs/ldcs_configure.md), [LDC pool](../../ldcs/pool_management/configure_pool_management.md), [end user](../../getting_started/end_users/create_end_user.md), [facility](../../facility_management/add_facility.md) and [contract (MDQ)](../../facility_management/add_mdq_values_to_facility.md) configurations are configured.
- [Daily nominations](../../etrm/nominations/generate_daily_nominations.md) have been generated.
- Required nomination, facility, and contract relationships are configured.

---

## Procedure to review nominations and storage balance

### Step 1: Access the LDC Nomination and Storage Balance Review screen

1. Log in to **nGenue**.
2. Click `Quick Access` in the upper-right corner of the application.

     ![quick_access](../../assets/images/icons/new_ui/quick_access.png)

3. Enter _LDC nomination and storage balance_ in the search field.
4. Select `LDC Nomination nd Storage Balance Review` from the results.

     ![nomination_storage_bal_nav](../../etrm/nominations/new_ui/ldc_nominations_storage_balance_review_results.png)

5. The **LDC Nomination and Storage Balance Review** screen opens.
6. The screen contains the following sections:

    - **End User Nomination Query**: Enables you to filter and retrieve nomination and storage balance records.
    - **Nomination Details**: Displays nomination volumes, usage quantities, imbalances, and storage balances based on your selected criteria.

         ![nomination_storage_bal_screen](../../etrm/nominations/new_ui/ldc_nominations_storage_balance_review_screen.png)

### Step 2: Review nomination and storage balance details

1. In the **End User Nomination Query** section, configure the required filters.
2. Complete the fields listed in the table below:

    | Field      | Description     |
    | -----------| ----------------|
    | LDC (Required)                | Select the LDC used to retrieve nomination, delivery, and imbalance data.  |
    | Pool                          | Select the pool used to filter records associated with the selected LDC.   |
    | Tariff                        | Select the tariff used to filter end users and associated records. Available options include: <br> - **Commercial/Industrial** and <br> - **Residential** |
    | End User (Active Only)        | Select the active end user used to retrieve nomination and imbalance information.  |
    | Calculate Imbalance Based On  | Select the basis used to calculate imbalances. Available options include: <br> - **Delivery** <br> - **Nominations** and <br> - **Test Nominations**.    |
    | Deduct Fuel Percentage        | Select this option to deduct applicable fuel retention percentages when calculating imbalances.    |
    | Disable Auto Refresh          | Select this option to prevent the screen from automatically refreshing data.     |
    | Enable Live Editing           | Select this option to allow values to be edited directly within the results grid.    |
    | Round to Whole Numbers        | Select this option to display calculated values as whole numbers.   |
    | Date Range Used When Updating | Select the start and end dates used when applying updates to nomination records.    |
    | Date Range of Storage Review  | Select the start and end dates used to define the storage review period.    |
    | Additional Information        | Select the type of supplemental information to display. Available options include: <br> - **Storage Variables / Warnings** <br> - **15 Days History** and <br> - **None**. |
    | Display Current Days Only     | Select this option to display records for the current gas day only.    |
    | Total Review Period Only      | Select this option to display summarized totals for the selected review period.    |

    <!-- ![calculate_storage](../images/cal_storage.png) -->

2. Click `Load` to retrieve nomination and storage balance records.
3. Review the displayed nomination volumes, usage quantities, storage balances, and imbalance calculations.

    !!! note "Note"
        The available options displayed in the **Nominations Records** section vary based on the selected criteria.<br>
           * Click `Storage Variables / Warnings` to open the **Show Storage Limitations** window and review storage limitations for nomination records.<br>
           * Click `15 Days History` to open the **Recent Day History** window and review nomination record activity for the previous 15 days.
    

---

### Step 3: Create an end user trade 

1. In the **End User Nomination Query** section, click `Create an End User Trade` to open respective screen.

    ![create_end_user_trade](../../etrm/nominations/new_ui/ldc_nominations_storage_balance_create_end_user.png)

2. The **Create End User Trade** screen opens.
3. The screen contains the following sections:
  
    - **Trade Participants**: Displays the end users participating in the trade.
    - **Trade Details**: Displays trade information and transaction details.

        ![create_end_user_trade](../../etrm/nominations/new_ui/ldc_nominations_storage_balance_review_end_user_trade.png)

4. Complete the fields listed below.

    **Trade Participants**

    | Field                           | Description                                                                         |
    | ------------------------------- | ----------------------------------------------------------------------------------- |
    | Trade From End User             | Select the end user transferring therms to another end user.                        |
    | Trade To End User (Active Only) | Select the active end user receiving the transferred therms.                        |
    | LDC                             | Displays the LDC associated with the selected end user.                             |
    | Account Details                 | Displays account information for the selected end user on the specified trade date. |
    | Sale Price per Therm            | Enter the price per therm charged to the receiving end user.                        |
    | Purchase Price per Therm        | Enter the price per therm paid to the transferring end user.                        |


    **Trade Details**

    | Field | Description |
    |------------|------------|
    | Date | Select the trade date. |
    | Therms To Be Traded | Enter the quantity of therms to be exchanged. |
    | Trade Description | Provide a description or note for the trade. |

4. Click `Save` to create the trade record.
5. Click `Cancel` to discard changes.

---

### Step 4: View end user trades

1. In the **End User Nomination Query** section, click `View End User Trades`. 

    ![view_end_user_trade](../../etrm/nominations/new_ui/ldc_nominations_storage_balance_view_end_user_screen.png)

2. The **View End User Trades** screen opens.
3. The screen contains the following sections:

    - **End User Trade Query**: Enables you to define criteria used to retrieve trade records.
    - **End User Trade Records**: Displays trade records that match your selected criteria.

        ![view_end_user_trade](../../etrm/nominations/new_ui/ldc_nominations_storage_balance_view_end_user.png)

4. Complete the fields listed in the table below:
 
    | Field | Description |
    |------------|------------|
    | LDC | Select the LDC to filter the trades. |
    | End Users (Active Only) | Select the end user to view trades associated with them. |
    | Date Range | Select the start and end dates used to retrieve trade records. |

5. Click `Load` to retrieve matching trade records.
6. Review the information displayed in the **End User Trade Records** section.

    | Field               | Description                                                                                 |
    | ------------------- | ------------------------------------------------------------------------------------------- |
    | End User            | Review the end user associated with the trade transaction.                                |
    | Trade Date          | Review the date on which the trade was executed.                                          |
    | Traded Volume       | Review the quantity of gas traded, expressed in therms.                                   |
    | Price               | Review the price per therm associated with the trade.                                     |
    | Description         | Review additional details or comments associated with the trade.                          |
    | Other Trading Party | Review the end user or trading party on the opposite side of the trade transaction.       |
    | Counter End User ID | Review the unique identifier assigned to the counterparty end user involved in the trade. |

7. Click `Cancel` to discard your changes.

---

## Key Points

- Daily monitoring helps prevent cumulative nomination imbalances.
- Storage balances should remain within LDC and contract limits.
- End User Trades can be used to correct imbalances and redistribute storage volumes.
- Fuel deductions and rounding options affect imbalance calculations.
- Live editing supports operational adjustments before finalizing balancing activities.

## Summary

The **LDC Nomination and Storage Balance Review** screen provides operational visibility into daily nominations, actual usage, imbalances, and storage balances within **nGenue**.

By reviewing nomination activity and creating **End User Trades** when necessary, users can maintain compliance with LDC requirements, manage storage balances effectively, reduce operational risk, and support accurate daily balancing activities.

