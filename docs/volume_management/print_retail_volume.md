# Print retail volume summary

A parameter-driven reporting component that generates a summarized view of retail gas volumes for selected billing periods, LDCs, and pools. This functionality enables users to review consolidated retail volume data for operational analysis, billing validation, and audit purposes within **nGenue**.

The **Retail Volume Summary Reports** screen define how retail gas volume data is filtered, summarized, and presented for reporting. Proper configuration ensures accurate operational reporting, reliable billing validation, and improved audit visibility.

---

## Prerequisites

Before you generate the retail volume summary report, ensure that:

- You have permission to add or modify records and **Print Retail Volume** reports.
- The required cycle month and year are available for reporting.
- The [LDC](../ldcs/ldcs_overview.md) and [pool](../ldcs/pool_management/understand_pool_management.md) are configured and active.
- Retail volume data exists for the selected reporting criteria.

---

## Procedure to generate the retail volume summary report

### Step 1: Access the Print Retail Volume Summary screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Print retail volume_ in the search bar.
4. Select `Print Retail Volume Summary` from the results.

    ![print_report_2](./images/print_report_2.png)

5. The **Print Retail Volume Summary** screen opens.
6. The screen contains the Report options section used to define report parameters before printing.

---

### Step 2: Configure report options

1. Use the **Report Options** section to define report scope:

    | Field             | Description                                                                                           |
    | ----------------- | ----------------------------------------------------------------------------------------------------- |
    | Printer (Default) | Review the default printer configured on the user’s system (for example, *Microsoft Print to PDF*). |
    | Cycle Month       | Select the billing or reporting month for which the retail volume summary is generated.               |
    | Year              | Select the corresponding year for the selected cycle month.                                           |
    | LDC               | Select the Local Distribution Company for which the report is generated.                              |
    | Pool              | Select the pool associated with the selected LDC.                                                     |

2. These parameters determine the retail volume data included in the report.

    ![print_report_1](./images/print_report_1.png)

---

### Step 3: Generate and print the report

1. The following report actions are available:

    | Action        | Description                                                  |
    | ------------- | ------------------------------------------------------------ |
    | Print         | Generates the report and opens it in a new tab for printing. |
    | Print Preview | Opens the report in preview mode before printing.            |
    | Print Setup   | Configures printer and page setup options.                   |

    ![print_report_3](./images/print_report_3.png)

    !!!note

        - Both Print and Print Preview render the report in a new tab.
        - Reports can be printed or saved depending on printer configuration.

---

### Step 4: Verify the configuration

1. Confirm that:

    - Selected cycle month and year are correct.
    - LDC and pool filters are accurate.
    - Report output reflects expected retail volume data.

2. Retail volume summary report is ready for printing or review.

---

## Key points

- The report generates a summarized, read-only view of retail gas volume data.
- Output is controlled by the selected cycle month, year, LDC, and pool filters.
- Supports cycle-based reporting for validation and operational review.
- LDC and pool filters enable targeted reporting of specific datasets.
- Print and Print Preview open the report in a new tab for review or printing.
- Print Setup configures printer settings but does not generate the report.
- Print Preview allows users to verify output before final printing, ensuring accuracy and audit readiness.

---

## Summary

The **Print Retail Volume Summary** screen enables you to generate consolidated retail gas volume reports within **nGenue**.

By configuring report parameters and validating report outputs, you ensure accurate operational review, reliable billing validation, and effective audit support across retail gas operations.

---