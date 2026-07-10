# View unassigned nominations

An unassigned nomination represents nominated gas volumes that are not fully or correctly associated with an end user, Pool, or delivery point for a given gas day. These conditions typically occur when nominations, usage, or delivery assignments are misaligned due to configuration gaps, timing differences, or missing associations within the operational setup.

It also provides a daily view of end user nominations and usage to identify discrepancies where nominations are not assigned, where assigned deliveries do not equal nominations, or where usage does not match nominated quantities.

---

## Business benefits

* Identifies mismatches between nominations, usage, and deliveries  
* Improves data accuracy before settlement  
* Helps detect configuration and assignment issues early  
* Supports efficient nomination validation and reconciliation  

---

## Prerequisites

Before you review unassigned nominations, ensure that:

- You have add or modify permissions for the **Test for Unassigned Nominations** screen.  
- Required LDC, Pool, end user, nomination, gate assignment, and usage configurations are properly set up.  
- Daily nominations and usage data have already been generated for the selected test period.  

---

## Procedure to view unassigned nominations

### Step 1: Access the Test for Unassigned Nominations screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Test for Unassigned Nominations_ in the search bar.
4. Select `Test for Unassigned Nominations (User Tools)` from the results.
     
     ![test_assigned_nominations](../user_tools/images/unassigned_nom_nav1.png)

5. The screen contains two sections:

     - **Unassigned End User Query and Settings** – Used to define filters and validation criteria.
     - **Unassigned End User Records** – Displays unassigned nomination results based on selected criteria.
         
         ![test_assigned_nominations](../user_tools/images/unassigned_nom_scrn.png)

---     

### Step 2: Load unassigned nomination data

1. In the **Unassigned End User Query and Settings** section, complete the required fields:

| Field | Description |
|------|-------------|
| LDC (Required) | Select the LDC for which unassigned nominations are evaluated. |
| Test Single Pool | Select a specific pool to limit validation results to that pool only. |
| Test That Nomination Equal Usage | Select this checkbox to identify cases where nominated volumes do not match recorded end user usage. |
| Test That Assigned Deliveries Equal Nomination | Select this checkbox to identify cases where assigned delivery volumes do not equal nominated quantities. |
| Test Period | Select the gas day or date range over which unassigned nominations are evaluated. |
| Order By | Select how the results are sorted in the output grid. |

2. Click `Load Data` to retrieve records based on the selected criteria.
3. The results are displayed in the **Unassigned End User Records** section.

---

### Step 3: Review unassigned end user records

The **Unassigned End User Records** section displays the following fields:

| Field | Description |
|------------|------------|
| End User | Displays the end user account associated with the nomination and usage data. |
| LDC Account Number | Displays the LDC-specific account identifier for the end user. |
| Date | Displays the gas day for which the nomination and usage data is evaluated. |
| Net Usage | Displays the calculated net usage volume for the end user on the specified date. |
| Nominations | Displays the total nominated volume for the end user for the specified date. |
| Gate Delivery | Displays the total volume delivered through the gate assignment for the end user. |
| Pool | Displays the pool associated with the nomination and delivery volumes. |

You may sort and filter columns to isolate specific discrepancies such as mismatched Usage, missing pool assignments, or incomplete gate deliveries.

---

### Step 4: Verify unassigned nomination results

After reviewing the results:

- Confirm that nominations are linked to the correct end user and Pool.  
- Verify that assigned deliveries match the nominated quantities.  
- Ensure that net usage aligns with recorded consumption for the selected test period.  
- Validate that LDC and Pool configurations are correctly maintained.  

---

## Summary

The **Test for Unassigned Nominations** screen is used to identify discrepancies between nominations, deliveries, and usage at the end user level. By reviewing unassigned nominations on a daily basis, users can detect configuration issues, missing assignments, or data mismatches before they impact downstream allocation, imbalance, or settlement processes.

---