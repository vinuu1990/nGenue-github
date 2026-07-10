# Review sales tax

The **Sales Tax Review** screen provides a centralized view of sales tax records associated with invoices, end users, facilities, and Local Distribution Companies (LDCs). This screen helps users review taxable and non-taxable amounts, applied tax rates, exemptions, and aggregated tax totals for compliance and reporting purposes.

This screen allows users to query, validate, and analyze sales tax records across selected billing periods and geographic regions. This screen supports tax validation, audit preparation, invoice verification, and regulatory reporting workflows.

---

## Prerequisites

Before you review sales tax, ensure that:

- You have permission to add or modify records in the **Sales Tax Review** screen.
- Required security configurations, including user permissions and security groups, are configured.
- [LDC](../ldcs/ldcs_configure.md) and [facility](../facility_management/add_facility.md) records are configured.
- [Invoice](../data_management/invoice_generation/configure_invoice_generation.md) records exist for the selected [end user](../getting_started/end_users/create_end_user.md).
- Sales tax definitions are configured in the **Sales Tax Review** screen.

---

## Procedure to review sales tax

### Step 1: Access the Sales tax review screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Sales tax review* in the search bar.
4. Select `Sales Tax Review` from the results.

    ![sales_tax_review](../system_configuration/images/sales_tax_review_nav.png)

5. The **Sales Tax Review** screen opens.
6. The screen contains two sections:
     
     - **Sales Tax Review Query**: Defines filter criteria used to retrieve sales tax records.
     - **Sales Tax Review Result**: Displays sales tax records and aggregated tax results.

        ![sales_tax_review](../system_configuration/images/sales_tax_review.png)

---

### Step 2: Define sales tax query criteria

1. In the **Sales Tax Review Query** section, enter the required filter criteria.

    | Field               | Description                                                            |
    | ------------------- | ---------------------------------------------------------------------- |
    | LDC                 | Select the Local Distribution Company associated with the tax records. |
    | Delivery Month/Year | Select the delivery month and year used for the tax review.            |
    | State               | Select the state used to filter tax records.                           |
    | Country             | Select the country used to filter tax records.                         |

2. Click `Load Sales Tax Data` after selecting filters.
3. Sales tax records matching the selected criteria are displayed in the **Sales Tax Review Result** section.

     ![sales_tax_review](../system_configuration/images/sales_tax_review.png)

---

### Step 3: Review sales tax records

1. In the **Sales Tax Review Result** section, review the displayed tax records.

2. Review the available sales tax details.

    | Field                        | Description                                                                   |
    | ---------------------------- | ----------------------------------------------------------------------------- |
    | ST                           | Select the state in which the tax is applied.                                 |
    | Country                      | Select the country in which the tax is applied.                               |
    | Zip                          | Enter or review the ZIP code associated with the facility or end user.        |
    | Invoice #                    | Select or review the invoice number linked to the tax record.                 |
    | Invoice Tax Item Description | Select or review the description of the tax item associated with the invoice. |
    | Tax Item on Invoice          | Select or review the tax item applied to the invoice.                         |
    | Taxable Item Description     | Select or review the description of the taxable item.                         |
    | Tax Detail ID                | Review the identifier associated with the tax detail record.                  |
    | Tax Rate ID                  | Review the identifier associated with the applied tax rate.                   |
    | Parent_Tax_Item ID           | Review the parent reference identifier used for tax item grouping.            |
    | Item ID                      | Review the identifier associated with the taxable item.                       |
    | Exempt Percentage            | Enter or review the exemption percentage applied to the taxable item.         |
    | Taxable Item Amount          | Enter or review the value associated with the taxable item.                   |
    | Taxable Amount               | Review the portion of the invoice amount subject to tax.                      |
    | Non Taxable Amount           | Review the portion of the invoice amount not subject to tax.                  |
    | Tax Rate Used                | Review the tax rate applied for the tax calculation.                          |
    | Exempt Amount                | Review the monetary value of the tax exemption applied.                       |
    | Tax Amount                   | Review the calculated tax amount applied to the invoice.                      |
    | Facility Name                | Select or review the facility associated with the tax record.                 |
    | City                         | Review the city associated with the taxable entity.                           |
    | Tax Type                     | Review the type of tax applied, such as state, local, or federal tax.         |
    | Grand Total                  | Review the total invoice amount including applicable taxes.                   |

3. The selected sales tax records are displayed successfully.

---

### Step 4: Review aggregated sales tax results

1. Review the summarized sales tax values displayed in the **Sales Tax Review Result** section.

     ![sales_tax_review](../system_configuration/images/sales_tax_aggregated_result.png)

2. Review the available aggregated tax details.

    | Field               | Description                                                  |
    | ------------------- | ------------------------------------------------------------ |
    | Grand Total         | Review the total invoice amount across the selected records. |
    | Taxable Item Amount | Review the total taxable item amount across the invoices.    |
    | Taxable Amount      | Review the total taxable amount across the invoices.         |
    | Non Taxable Amount  | Review the total non-taxable amount across the invoices.     |
    | Tax Rate Used       | Review the tax rate applied for the tax calculations.        |
    | Exempt Amount       | Review the total exempted tax amount across the invoices.    |
    | Tax Amount          | Review the total calculated tax amount across the invoices.  |

3. Aggregated sales tax values are displayed successfully.

---

## Key points

- Sales tax review supports compliance and audit workflows.
- Query filters help isolate tax records by LDC, billing period, and geographic region.
- Invoice-level and aggregated tax details are available for validation.
- Tax exemptions and applied tax rates can be reviewed for accuracy.
- Accurate tax validation helps reduce billing discrepancies and reporting risks.

---

## Summary

The **Sales Tax Review** screen enables users to review and validate sales tax records associated with invoices, facilities, end users, and Local Distribution Companies in **nGenue**.

By reviewing tax details, exemptions, and aggregated totals, users can support billing validation, audit preparation, compliance reporting, and financial reconciliation workflows.

---
