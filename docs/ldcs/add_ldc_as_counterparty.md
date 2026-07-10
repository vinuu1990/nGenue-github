# Add LDC as a new counterparty

A **Counterparty** represents an external entity with which your organization performs commercial transactions, such as buying, selling, transporting, or storing gas. Local Distribution Companies (LDCs) can be registered as counterparties to support commercial, billing, settlement, and reporting workflows.

The add LDC as a new counterparty feature allows users to create a counterparty record directly from an existing LDC configuration. This feature helps maintain consistency between operational and commercial records while reducing duplicate data entry.

---

## Prerequisites

Before you add an LDC as a new counterparty, ensure that:

- You have permission to add or modify records in the **Counterparty** screen.
- [LDC](./ldcs_configure.md) records are configured and active.
- Required counterparty and commercial configuration data is available.
- [Counterparty](../getting_started/counterparty/create_counterparty.md) configurations are enabled in the system.

---

## Procedure to add LDC as a new counterparty

### Step 1: Access the LDC configuration screen

1. Log in to **nGenue**.
2. Open `LDC Configuration`.

    ![add LDC](./images/view_pipeline_servicing_ldc_1.png)

3. Select the required LDC record.
4. Click `Add as a New Counterparty`.

     ![add new counterparty icon](./images/add_ldc_as_counterparty.png)

5. The system creates a new counterparty record using the selected LDC details.
6. The **Counterparty** screen opens with the `Counterparty Type` set to `LDC`.

     ![add new counterparty icon](./images/add_ldc_as_counterparty_1.png)

---

### Step 2: Review counterparty details

1. Review the generated counterparty information in the **Counterparty** screen.
2. Verify that the selected LDC details are populated correctly.
3. The generated counterparty record is displayed successfully.

---

### Step 3: Update and save the counterparty record

1. Modify or enrich the counterparty record as required.
2. Enter additional commercial, contact, or operational details if applicable.
3. Click `Save` to apply the changes to the counterparty record.
4. The counterparty record is saved successfully.

---

<!-- 
## Why should an LDC be created as a counterparty?  
While an LDC configuration record is primarily technical (focused on operational attributes like pools, pipelines, and rates), designating it as a counterparty elevates its role in the commercial layer.  

Key reasons include:  

- **Commercial recognition** – Transactions require a counterpart on the other side. Without creating an LDC as a counterparty, it cannot formally participate in contracts or settlements.  
- **Seamless integration** – Having the LDC both as a configuration record and as a counterparty ensures data consistency between operational and financial modules.  
- **Reduced duplication** – Prevents re-entering the same entity details separately in the counterparty module.

---

## Typical use cases  
- **Engaging in contracts** – When you need to sign agreements with an LDC, it must exist as a counterparty in the system.  
- **Billing and settlements** – Charges like tariffs, storage, or balancing fees require the LDC to be a counterparty.  
- **Audit preparation** – To demonstrate all external parties with whom transactions occur, LDCs must appear in counterparty reports.  
- **Data governance** – Prevents discrepancies where an LDC exists operationally but not in the financial transaction layer.   -->

---

## Key points

- LDCs participating in commercial transactions should be configured as counterparties.
- Creating an LDC as a [counterparty](../getting_started/counterparty/create_counterparty.md) helps maintain consistency between operational and financial modules.
- The [counterparty](../getting_started/counterparty/create_counterparty.md) record can be maintained independently after creation.
- Changes made in the counterparty record do not overwrite the original LDC configuration.
- This feature reduces duplicate data entry across modules.

---

## Summary

The add LDC as a new counterparty feature enables users to create counterparty records directly from existing LDC configurations in **nGenue**.

By linking LDC and counterparty records, users can support commercial transactions, billing operations, settlement workflows, and reporting activities while maintaining consistent data across the system.

---



