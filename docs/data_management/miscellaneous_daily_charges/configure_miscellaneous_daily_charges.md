# Configure miscellaneous daily charges

A parameter-driven billing component that allows users to create and manage manual or exceptional billing entries outside the standard automated billing process. This functionality enables accurate inclusion of ad-hoc charges, corrections, and informational entries within **nGenue**.

**Miscellaneous Daily Charges** define how manual billing entries are created, validated, and incorporated into invoice generation. Proper configuration ensures billing completeness, financial accuracy, and transparency in revenue recognition.

---

## Prerequisites

Before you configure miscellaneous daily charges, ensure that:

- You have permission to add or modify records in the **Miscellaneous Daily Charges** screen.
- The billing cycle is open for the selected period.
- The [LDC](../../ldcs/ldcs_configure.md), [end users](../../getting_started/end_users/create_end_user.md), and [facilities](../../facility_management/add_facility.md) are configured and active.
- [Charge definitions](../../ldcs/charge_definition.md), [tax configurations](../../ldcs/ldc_sales_tax_definition.md), and [storage setups](../../ldcs/ldc_storage.md) are completed.
- Required billing data (meter reads, prior billing items) is validated.

---

## Procedure to configure miscellaneous daily charges

### Step 1: Access the Miscellaneous daily charges screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Miscellaneous daily charges_ in the search bar.
4. Select `Miscellaneous Daily Charges` from the results.

    ![miscellaneous_daily_charges_1](../images/miscellaneous_daily_charges_1.png)

5. The **Miscellaneous Daily Charges** screen opens.
6. The screen contains two main sections:

    - **Invoice Charges Query**: Filters existing records
    - **Invoice Charges Records**: Displays charge entries

        ![miscellaneous_daily_charges_2](../images/miscellaneous_daily_charges_2.png)

---

### Step 2: Configure query filters

1. The **Invoice Charges Query** section allows users to retrieve existing miscellaneous charges for review, modification, and auditing purposes.

    | Field | Description |
    | --- | --- |
    | [End User (Active Only)](../../getting_started/end_users/create_end_user.md)| Filters charges associated with a specific active end user. Use this field to review customer-specific adjustments.|
    | [Facility (Active Only)](../../facility_management/add_facility.md) | Filters records for a specific active facility to ensure the system displays charges only for operational facilities. |
    | Date Range | Filters records by billing month and year for a specific billing cycle. |
    | Sort | Sorts the results either by **Facility** or **Date**, to simplify grouped data review and analysis. |
    | Load Data | Runs the query and loads miscellaneous daily charge records based on the selected filters. |

    ![miscellaneous_daily_charges_3](../images/miscellaneous_daily_charges_3.png)

2. After applying the required filters, click `Load Data` to display matching records in the **Invoice Charges Records** section.

---

### Step 3: Review charge records

The Invoice Charges Records section displays detailed records in a tabular grid for review and validation. Each row represents a single miscellaneous daily charge entry and includes system reference values and user-readable fields required for validation, reconciliation, and troubleshooting.

Use this grid to verify the accuracy of each entry, including facility and account mapping, effective dates, volume and price calculations, calculated amounts, and message-only flags before the system processes charges for invoice generation.


| Field | Description |
| --- | --- |
| [Facility](../../facility_management/add_facility.md) | The facility name or street/location associated with the charge. Use this to confirm the physical site to which the charge applies.|
| Account| The customer account number associated with this charge. Useful to reconcile charges to customer billing records and payment history.|
| Date | The effective date of the charge. This determines the billing cycle and is validated against open/closed billing periods.|
| Volume | The measured quantity (for example, therms) associated with the charge when the charge is volume-based. If the charge is fixed, this is usually 0 or blank.|
| Price| The per-unit rate applied to the volume. When volume is provided, amount is calculated as **`Volume × Price`**.|
| Amount | The final monetary value of the line item. This is either entered directly for fixed charges or computed from **`Volume × Price`**. |
| Description| The line description or note that appears on the invoice. Should clearly explain the reason for the charge (for example, "manual correction", "daily imbalance adjustment"). |
| Message| A flag (Y/N) indicating whether the record is message-only. Message-only entries are informational and do not have a financial impact. |
| Invoice Item | Indicates whether the record has been linked to an invoice item (non-zero means it is associated with an invoice). Use this to prevent updating items that are already invoiced. |
| Facility_ID| Internal system identifier for the facility. Useful for support and troubleshooting when multiple facilities have similar names. |
| Misc_Daily_Charge_Id | Internal unique identifier for the miscellaneous daily charge record. Use this for audit, logging, or direct database lookups. |
| EU_ID| Internal end-user identifier (customer ID). Useful to cross-reference the entry with the end user record.|

![miscellaneous_daily_charges_4](../images/miscellaneous_daily_charges_4.png)

---

### Step 4: Create a miscellaneous daily charge

To add a new one-time charge or credit, perform the following steps:

1. In the **Miscellaneous Daily Charges** screen, click `Add Invoice Charges Record`.

    ![miscellaneous_daily_charges_5](../images/miscellaneous_daily_charges_5.png)

2. The Add/Edit **Miscellaneous Daily Charge** screen opens.

    ![miscellaneous_daily_charges_6](../images/miscellaneous_daily_charges_6.png)    

3. Complete all required fields, then click `Accept` to save the record.

    | Field | Description |
    | --- | --- |
    | [End User (Active Only)](../../getting_started/end_users/create_end_user.md)| Selects the customer account associated with the charge.|
    | [Facility (Active Only)](../../facility_management/add_facility.md) | Selects the facility to which the charge applies. The system displays only active facilities.|
    | Date | The effective date of the charge, typically within the open billing period.|
    | Message Only (Do Not Calculate Amounts)| Marks the entry as informational only and excludes it from financial calculations. Use this option for system messages or non-billable notes. |
    | Volume | The quantity of gas (in therms) associated with the charge. Use this field for volume-based charges. |
    | Price | The rate per unit applied to the **Volume** entered. |
    | Amount | Displays the final calculated charge amount. The system automatically calculates this value as **`Volume × Price`**. |
    | Description | Enter a clear description of the charge. This text appears on the customer invoice to improve clarity and transparency. Clearly identify the purpose of the charge, such as "manual correction", "late adjustment", or "credit refund". |

4. The entry appears in the **Invoice Charges Records** section.

    ![miscellaneous_daily_charges_7](../images/miscellaneous_daily_charges_7.png)

---

### Step 5: Edit or delete charge records

1. Select a record to modify:
    
    - Click `Edit` to update details.
    - Click `Delete` to remove entry.

2. Update fields such as:

    - Amount
    - Description
    - Charge type

3. Select the `Message Only (Do Not Calculate Amounts)` checkbox to convert a financial charge entry into an informational note when the charge was added incorrectly.

4. Click `Accept` to save changes.

The system automatically validates all changes to ensure data consistency and prevent duplicate or invalid entries.

---

### Step 6: Verify the configuration

1. Confirm that:

    - Charges are correctly created
    - Amounts and descriptions are accurate
    - Records are properly linked to billing

2. Charges are ready for invoice generation.

---

## Key points

- Supports manual and ad-hoc billing entries.
- Ensures billing completeness and accuracy.
- Allows informational (non-financial) entries.
- Integrates with invoice generation process.
- Provides audit trail for adjustments.

---

!!!example "Example Scenario"

    A **billing analyst**, Sarah, needs to reconcile charges for the **October 2025** billing cycle for the LDC facility **ABC Gas**.
    During her review, she discovers that a **daily imbalance adjustment** fee for one of the industrial customers was missed in the automated billing process.

    To correct this, Sarah opens the **Miscellaneous daily charges** screen and follows these steps:

    * **Delivery month/year:** October 2025
    * **Facility:** ABC Gas
    * **Price:** `$125.00`
    * **Description:** “Manual addition of daily adjustment charge for October 2025.”

    After saving, the charge appears in the summary grid and will be automatically included in the next invoice generation.
    Sarah then verifies that the adjustment correctly reflects in the [**Review invoice item batch details**](../invoice_generation/review_invoice_batch.md) screen before the billing cycle closes.

---


## Summary

The **Miscellaneous Daily Charges** configuration enables you to manage non-standard billing entries within **nGenue**.

By creating and maintaining manual charges, you ensure accurate billing, improved transparency, and complete financial representation of all transactions.

---

## What’s next

After adding or reviewing miscellaneous daily charges:

* Proceed to [**Review invoice item batch details**](../invoice_generation/review_invoice_batch.md) to confirm inclusion of the charge.
* Validate all entries through the [**Invoice generation**](../invoice_generation/configure_invoice_generation.md) process.
* Export the list of miscellaneous daily charges for audit or internal reporting.
* Review the **Billing summary report** to ensure the manual entries are properly accounted for in totals and revenue recognition.

---