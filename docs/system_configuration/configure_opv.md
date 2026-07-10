# Review open position valuation

The **Open Position Valuation** screen provides a centralized view of outstanding commodity positions and their associated market valuation. This screen helps users evaluate exposure, monitor market risk, and review the value of unfulfilled contracts based on configured pricing and index definitions.

The **Open Position Valuation** screen allows users to calculate and review commodity position values using market prices, weighted average pricing methods, and configured index curves. This screen supports accounting, risk analysis, valuation review, and financial reporting workflows.

---

## Prerequisites

Before you review open position valuation, ensure that:

- You have permission to add or modify records in the **Open Position Valuation** screen.
- Required security configurations, including user permissions and security groups, are configured.
- [Price Agreement](../getting_started/end_users/add_price_agreement.md) records are configured.
- [Index Curve Definition](../etrm/configure_indices_and_curves.md) records are configured.
- Weighted Average Cost of Gas (WACOG) and Weighted Average Settlement Price (WASP) pricing methods are configured and available for valuation processing.

---

## Procedure to review Open Position Valuation

### Step 1: Access the Open Position Valuation screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Open position valuation* in the search bar.
4. Select `Open Position Valuation` from the results.

     ![open_position_valuation_nav](../system_configuration/images/open_position_val_nav.png)

5. The **Open Position Valuation (Accounting)** screen opens.
6. The screen contains two sections:

     - **Open Position Valuation Query**: Defines filter criteria used to retrieve valuation records.
     - **Open Position Valuation Result**: Displays calculated open position valuation records.

        ![open_position_valuation](../system_configuration/images/open_position_val.png)

---

### Step 2: Define valuation query criteria

1. In the **Open Position Valuation Query** section, enter the required valuation criteria.
2. Select the `As Of` date used as the reference date for valuation processing.
3. Enter the required value in `Mos to Display` to define the number of months displayed in the results.
4. Click `Execute` to run the valuation query.

    ![open_position_valuation_execute](../system_configuration/images/open_position_val_execute.png)

5. Open position valuation records matching the selected criteria are displayed in the **Open Position Valuation Result** section.

---

### Step 3: Review valuation records

1. In the **Open Position Valuation Result** section, review the displayed valuation records.

2. Review the available valuation details.

    | Field | Description |
    | --------- | --------- |
    | Index     | Select or review the reference index associated with the position. The system uses this index with the **Index Curve Definition** or **Price Agreement** to calculate pricing values such as WACOG and WASP. |
    | Exposure Year  | Review the year for which the exposure or position is applicable.  |
    | Exposure Month | Review the month for which the exposure or position is applicable. |
    | WACOG Price    | Review the **Weighted Average Cost of Gas (WACOG)** price calculated from the configured price agreement and index settings. |
    | WASP Price     | Review the **Weighted Average Settlement Price (WASP)** calculated from the configured price agreements and index definitions. |
    | Average Price  | Review the calculated average price for the position based on WACOG and WASP pricing methods. |
    | Market Price   | Review the current market price used for commodity valuation. |
    | Net Price      | Review the net price after contractual adjustments or pricing modifications. |
    | Net Volume     | Review the effective commodity volume after applicable adjustments. |
    | Amount         | Review the total monetary value associated with the position. |

3. The selected valuation records are displayed successfully.

---

## Key points

- Open position valuation supports commodity exposure and risk analysis workflows.
- Valuation processing uses configured pricing agreements and index curve definitions.
- WACOG and WASP pricing methods are used during valuation calculations.
- Market prices and net volumes directly affect valuation results.
- Accurate valuation review supports accounting and financial reporting activities.

---

## Summary

The **Open Position Valuation** screen enables users to calculate and review outstanding commodity position values in **nGenue**.

By reviewing valuation records, pricing methods, and market exposure details, users can support accounting operations, risk analysis, financial reporting, and valuation monitoring workflows.

---