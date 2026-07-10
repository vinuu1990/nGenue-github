# Copying a deal

The **Copy Deal** functionality allows you to duplicate an existing deal and reuse its configuration to create a new deal.

Use this feature to create similar deals for the same counterparty, contract structure, or pricing model with minimal changes.

## Business benefits

* Reduces manual effort by reusing existing deal configurations.  
* Ensures consistency across similar deals.  
* Minimizes data entry errors.  
* Improves efficiency when creating recurring deals.  
* Speeds up deal creation for similar contract structures.  

---

## Prerequisites

{% include-markdown "../variable/etrm_prerequisities.md" %}

---

## Procedure to copy a deal

### Step 1: Access the Deal Management screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Deal management_ in the search bar.
4. Select `Deal Management` from the results.
    
    ![deal_management](./images/configure_deal_1.png)

5. The **Deal Management** screen opens.
6. The screen contains two sections:

      - **Deal Query** – Search and filter existing deals. <br>
      - **Deal Details** – View and configure deal information.
          
          ![deal_management](./images/deal_management_screen.png)

---

### Step 2: Copy the deal

1. Once the deal is located, click the **Copy** icon.
    
    ![copy_deal](./images/configure_deal_14.png)

2. When the confirmation popup appears, review the warning and click `Yes` to proceed.
    
    ![copy_deal](./images/configure_deal_15.png)

3. Next, select the **Start** date and **End** date for the copied deal. By default, the system populates these fields with values from the original deal. Update them as needed. 
    
    ![copy_deal](./images/configure_deal_16.png)

4. After submission, the system displays a confirmation popup with the new Deal ID. Click the `Deal ID` link to open the deal summary page.
    
    ![copy_deal](./images/configure_deal_17.png)

    !!!note
         The system creates the copied deal in the **Pending** status. Review and update the deal before proceeding.

---

## What gets copied

When you copy a deal, the system duplicates:

- Transaction details
- Counterparty configuration
- Report groupings
- Pricing structure
- Fee configurations
- Attached metadata and references

Review and update any fields that should not carry over to the new deal.

---

## Key points

* **Review key fields**: Update dates, quantities, and pricing terms as needed.
* **Validate LDC configurations**: Ensure rate schedules and contract rules are correct.
* **Check copied values**: Remove any unintended carryover data.
* **Verify before approval**: Confirm all copied details before submission.

---

## Summary

The **Copy Deal** functionality helps users create similar deals more efficiently by reusing existing deal configurations. It improves consistency, reduces manual effort, and speeds up deal creation.

---
