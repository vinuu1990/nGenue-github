# Review LDC charges summary

An LDC charge represents billing-related charges associated with a Local Distribution Company (LDC), Pool, End User, or Rate Rider. These charges are used during billing, reconciliation, reporting, and financial analysis processes.

The **LDC Charges** screen allows users to review, filter, and analyze charge records associated with LDCs and related billing entities. This screen supports operational and financial workflows by providing detailed charge visibility across invoices, Pools, facilities, and End Users.

---

## Prerequisites

Before you review LDC charges summary, ensure that:

- You have permission to add or modify records in the **LDC Charges** screen.
- [LDC](./ldcs_configure.md), [Pool](./pool_management/configure_pool_management.md), and [End User](../getting_started/end_users/create_end_user.md) records are configured.
- [Rate Riders](./ldcs_rider/understand_ldcs_riders.md) and pooling fee configurations are available.
- Required billing cycle and charge definition data is configured in the system.

---

## Procedure to review LDC charges summary

### Step 1: Access the LDC Charges screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *LDC charges* in the search bar.
4. Select `LDC Charges` from the results.

     ![ldc_charges_1](./images/ldc_charges_1.png)

5. The **LDC Charges** screen opens.
6. The screen contains the following sections:

    - **LDC Charge Def Query**: Defines filter criteria used to retrieve LDC charge records.
    - **LDC Charge Def**: Displays detailed LDC charge information based on selected filters.

     ![ldc_charges_2](./images/ldc_charges_2.png)

---

### Step 2: Filter LDC charge records

1. In the **LDC Charge Def Query** section, enter the required filter criteria.
2. Click `Execute Report` after selecting filters.

3. Complete the required fields available in the **LDC Charge Def Query** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Select Month | Select the month and year used to filter LDC charge records for reporting, comparison, and period-based analysis. |
    | LDC | Select the Local Distribution Company used to retrieve charge records. |
    | Pool | Select the pool used to filter charges by grouped facilities, regions, or cost centers, when applicable. |
    | LDC Charge Def | Select the predefined LDC charge definition used to filter specific charge types such as transportation, delivery, or storage charges. |
    | Execute Report | Click to run the query using the selected filters and display matching charge records in the **LDC Charge Def** section. |

     ![ldc_charges_3](./images/ldc_charges_3.png)

4. Charge records matching the selected filters are displayed in the **LDC Charge Def** section.

---

### Step 3: Review LDC charge details

1. In the **LDC Charge Def** section, review the displayed charge records.

2. Complete the required review activities available in the table below:

    | Field | Description |
    |--------|-------------|
    | Invoice Number | Review the unique invoice identifier used for tracking and reconciliation purposes. |
    | Price | Review the unit price applied to the charge. |
    | Description | Review the short description associated with the charge. |
    | Start Date | Review the date from which the charge becomes applicable. |
    | End Date | Review the date until which the charge remains applicable. |
    | Gen Source Code | Review the source system or code that generated the charge record. |
    | LDC Abbrev | Review the abbreviated name of the Local Distribution Company. |
    | Description_1 | Review the additional description associated with the charge or Pool. |
    | Pool Account | Review the financial account associated with the Pool. |
    | Rate Rider | Review the Rate Rider category associated with the charge. |
    | Rate Rider Abbrv | Review the abbreviated form of the Rate Rider. |
    | End User | Review the End User associated with the charge record. |
    | End User Acc Num | Review the unique account number assigned to the End User. |
    | Facility Name | Review the facility associated with the charge or service delivery. |
    | Facility Acc Num | Review the account number associated with the facility. |
    | Facility_ID | Review the system-generated unique identifier associated with the facility. |
    | EU_ID | Review the system-generated unique identifier associated with the End User. |
    | LDCID | Review the internal system identifier associated with the LDC. |
    | LDC_POOLING_ID | Review the identifier associated with the pooling configuration. |
    | LDC_RR_ID | Review the identifier associated with the applied Rate Rider. |
    | LDCHARGEID | Review the unique identifier associated with the LDC charge record. |
    | Volume | Review the usage quantity or units associated with the charge. |
    | Amount | Review the total monetary value associated with the charge. |
    | Delivery Year | Review the year in which the charge is applicable. |
    | Month | Review the month in which the charge applies. |
    | LDC Name | Review the full name of the Local Distribution Company. |
    | LDC Charge Name | Review the name of the specific LDC charge associated with the record. |

     ![ldc_charges_4](./images/ldc_charges_4.png)

3. The selected charge records are displayed successfully.

---

### Step 4: Export and validate charge records

1. Review the displayed invoice, volume, and amount information in the **LDC Charge Def** section.
2. Click `Excel` to export the displayed charge records for external reporting or reconciliation activities.
3. Verify that the displayed charges match the expected LDC, Pool, and End User charge values.

     ![ldc_charges_5](./images/ldc_charges_5.png)

4. LDC charge records are validated successfully.

---

## Key points

- LDC charges support billing, reconciliation, and financial reporting processes.
- Charge records can be filtered by month, LDC, Pool, and charge definition.
- Detailed invoice, facility, and End User information is available for review.
- Exported reports support audit, reconciliation, and regulatory reporting activities.
- Accurate charge validation helps prevent billing discrepancies and reporting issues.

---

## Summary

The **LDC Charges** screen enables users to review and analyze charge records associated with Local Distribution Companies in **nGenue**.

By filtering, reviewing, and validating LDC charge data, users can support billing operations, financial reconciliation, invoice verification, and reporting workflows.



---

<!-- 
## What’s next

After querying and reviewing LDC charges, the following steps help ensure data accuracy, proper configuration, and seamless integration with downstream processes:

- **Validate charges:**  
  Carefully review the charges displayed in the **LDC charge def** grid against the applicable contracts, pooling agreements, or historical data. Check for anomalies in price, volume, or rate riders. Validation helps prevent billing errors, avoids disputes with end users, and ensures compliance with regulatory requirements.

- **Adjust configurations:**  
  If any discrepancies or errors are identified during validation, update the relevant LDC charge definitions, rate riders, or pool assignments. This may include modifying start/end dates, correcting rates, or adjusting charge applicability. Accurate configuration ensures that future charges are calculated correctly and consistently.

- **Integrate with billing:**  
  Once charges are validated and configured, verify that the charge data flows correctly into the billing system. This ensures invoices reflect accurate charges and reduces manual intervention. Check mappings to end user accounts, facilities, and pools to prevent misbilling.

- **Reporting:**  
  Export the validated LDC charge data to generate management reports, regulatory filings, or internal summaries. Use the reporting data to monitor charge trends, analyze costs by LDC or pool, and support decision-making. This step helps maintain transparency and provides insights for operational or financial planning.
 -->



