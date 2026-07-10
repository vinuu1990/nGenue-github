# Print supplier delivery report

In natural gas operations, supplier delivery reporting plays a critical role in validating supply commitments, confirming nominated quantities, and reconciling delivered volumes against contractual pricing structures. Operations, settlements, risk, and accounting teams use these reports to verify supply-side activity for a selected reporting period.

The **Print Supplier Delivery** screen allows users to generate supplier delivery reports using filters such as date range, supplier, supply deal, pipeline, and Local Distribution Company (LDC). It also provides configurable detail options such as tiered pricing, delivery legs, and path-level breakdowns to support operational analysis, pricing validation, and settlement reconciliation workflows.

---

## Prerequisites

Before you print supplier delivery report, ensure that:

- You have permission to add or modify records in the **Print Supplier Delivery** screen.
- Supply deals and supplier contracts exist in the system.
- Delivery, nomination, or settlement data exists for the selected reporting period.
- Pricing tiers are configured properly when tier-based pricing is used.

---

## Procedure to print supplier delivery report

### Step 1: Access the Print Supplier Delivery screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Supplier* in the search bar.
4. Select `Print Supplier Delivery` from the results.

     ![print_supplier_delivery_1](./images/print_supplier_delivery_1.png)

5. The **Print Supplier Delivery** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required supplier delivery filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Date Range | Select the start and end dates used to retrieve supplier delivery records for the selected reporting period. |
    | Supplier | Select the supplier used to retrieve delivery records associated with the selected supplier. |
    | Supply Deal | Select the supply deal used to retrieve delivery records associated with the selected contract or transaction. |
    | Pipeline | Select the pipeline used to retrieve delivery records associated with the selected transportation pipeline. |
    | LDC | Select the Local Distribution Company used to retrieve delivery records associated with the selected LDC. |

3. These filters help align the report scope with operational, pricing, and settlement review requirements.

     ![print_supplier_delivery_2](./images/print_supplier_delivery_2.png)

---

### Step 3: Configure report detail options

1. In the **Report Options** section, configure the required detail-level options.

2. Complete the required detail options available in the table below:

    | Field | Description |
    |--------|-------------|
    | Print Tiered Price Details | Select this option to display detailed pricing tiers associated with supply deals. |
    | Print Delivery Legs | Select this option to display transportation segment breakdowns for supplier deliveries. |
    | Print Daily Paths | Select this option to display daily path-level delivery breakdowns. |
    | Show Extended Deal Details | Select this option to display additional deal-level metadata and contract attributes. |
    | Show Daily Leg Details | Select this option to display detailed daily delivery leg information. This option is available only when `Print Delivery Legs` is selected. |
    | Show Daily Path Details | Select this option to display detailed daily path-level information. This option is available only when `Print Daily Paths` is selected. |

3. Additional detail options increase report granularity and may increase report processing time.

     ![print_supplier_delivery_3](./images/print_supplier_delivery_3.png)

---

### Step 4: Preview and print the report

1. Review the selected report filters and detail options.
2. Use the available report actions:

     * `Print` - Send the report directly to the configured printer.
     * `Print Preview` - Open the report in preview mode before printing.
     * `Print Setup` - Open printer configuration settings.

          ![print_supplier_delivery_4](./images/print_supplier_delivery_4.png)

3. Confirm the report output before final distribution.

!!! note
    When `Print` or `Print Preview` is selected, the report opens in a new window for review and printing.

---

## Key points

* Date range filters determine which supplier deliveries are included in the report.
* Supplier, deal, pipeline, and LDC filters help narrow the report scope.
* Tiered pricing and delivery leg options support operational and pricing analysis workflows.
* Additional detail options may increase report processing time.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Supplier Delivery** screen enables users to generate supplier-side delivery reports within **nGenue**.

By combining operational filters with configurable detail options, users can validate supplier delivery activity, review pricing structures, support settlement reconciliation, and improve operational transparency.

---