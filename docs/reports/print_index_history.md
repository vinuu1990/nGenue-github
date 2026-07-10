# Print index history report

In natural gas operations, index history reporting plays an important role in tracking and validating the price indexes used for contract valuation, settlements, and risk analysis. These reports display the historical values of published indexes for a selected reporting period. Operations, settlements, risk, and accounting teams use this report to confirm that the correct pricing data was applied to physical and financial transactions.

The **Print Index History** screen allows users to review and verify published index values using configurable filters such as Index Group, Index Type, Pipeline, and LDC. The report also helps users identify active indexes and review related daily index values used during operational, pricing, settlement, and audit workflows.

---

## Prerequisites

Before you print index history report, ensure that:

- You have permission to add or modify records in the **Print Index History** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.

---

## Procedure to print index history report

### Step 1: Access the Print Index History report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Index history* in the search bar.
4. Select `Print Index History` from the results.

     ![print_index_history_nav](../reports/images/index_his_nav.png)

5. The **Print Index History** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Date Range | Select the start and end dates used to retrieve published index values for the selected reporting period. |
    | LDC | Select the Local Distribution Company used to filter index values associated with the selected LDC. |
    | Pipeline | Select the pipeline used to restrict index values associated with the selected pipeline. |
    | Index Group | Select the index group used to display indexes assigned to the selected group. |
    | Index | Select the index used to display historical values for a specific pricing index. |
    | Index Type | Select the index type used to filter index values. Available options include: <ol><li>**Internal Indexes**: These are pricing benchmarks that the organization creates and maintains within the system </li><li>**Published Indexes**: These are pricing benchmarks provided by external market publishers.</li></ol> |

3. These filters help align the report scope with operational, pricing, and settlement review requirements.

     ![print_index_history_screen](../reports/images/index_his_screen.png)

---

### Step 3: Configure report detail options

1. In the **Report Options** section, configure the required report detail options.

2. Complete the required detail options available in the table below:

    | Field | Description |
    |--------|-------------|
    | Hide Indexes if not in use | Select this option to exclude indexes not currently referenced by pricing, contracts, or calculations. |
    | Show Extended Index Details | Select this option to display additional index attributes such as calculation methodology, publication source, and effective dates. |
    | Display Inactive Indexes | Select this option to include inactive indexes that were valid during the selected reporting period. |
    | Display Daily Index Values (if applicable) | Select this option to display daily index values instead of summarized monthly values when daily pricing exists. |

3. Additional detail options increase report granularity and may increase processing time.

     ![print_index_history_screen2](../reports/images/index_his_screen2.png)

---

### Step 4: Preview and print the report

1. Review the selected report filters and detail options.
2. Use the available report actions:

     * `Print` - Send the report directly to the configured printer.
     * `Print Preview` - Open the report in preview mode before printing.
     * `Print Setup` - Open printer configuration settings.

          ![print_index_history](../reports/images/index_his.png)

3. Confirm the report output before final distribution.

!!! note
     When `Print` or `Print Preview` is selected, the report opens in a new window for review and printing.

---

## Key points

* Date range filters define the reporting period included in the index history report.
* LDC and Pipeline filters help narrow report results to specific operational areas.
* Index Group and Index filters help isolate specific pricing indexes and categories.
* Detail options help control report granularity and operational visibility.
* Daily index values support detailed pricing and settlement validation workflows.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Index History** screen provides a structured and auditable view of historical index values used in pricing, settlement, and contract workflows within **nGenue**.

By applying targeted filters such as date range, index group, and pipeline, users can isolate relevant pricing data, validate historical index values, and support operational, settlement, and audit review workflows.

---