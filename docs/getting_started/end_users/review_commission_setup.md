# Review commission setups

Commission setups define how commissions are calculated and paid to sales representatives and consultants. These configurations determine the calculation method, applicable rates, overrides, effective periods, payment restrictions, and commission eligibility criteria associated with specific end users, pools, and Local Distribution Companies (LDCs).

Reviewing commission setups is an important validation activity that helps ensure commission calculations align with contractual agreements, compensation plans, and business rules. By reviewing commission configurations before or after commission processing, organizations can identify configuration issues, validate commission logic, and ensure accurate commission payments.

The **Review Commission Setups** screen provides a centralized location for reviewing, validating, and auditing commission setup records across the organization. Users can filter commission records, review commission calculation methods, validate effective dates, and open commission setup records for further maintenance and updates. 

---

## Business benefits

- Validate commission configurations before commission processing.
- Audit commission setup records for accuracy and compliance.
- Verify commission calculation methods and rates.
- Review commission eligibility and payment restrictions.
- Improve transparency of commission calculations.
- Simplify troubleshooting of commission-related issues.
- Support reporting, auditing, and reconciliation activities.

---

## Prerequisites

Before you review commission setups, ensure that:

- You have permission to add or modify records in the **Commissions** screen.
- Required security configurations, including [user type](../../system_configuration/security_group/user_types.md), [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), [security assign user](../../system_configuration/security_group/security_group_assign_users.md), and [security assign permissions](../../system_configuration/security_group/security_group_assign_permissions.md), are configured.
- [Local Distribution Company (LDC)](../../ldcs/ldcs_configure.md), [pool](../../ldcs/pool_management/configure_pool_management.md), [end user](../../getting_started/end_users/create_end_user.md), sales representative, and retail consultant records are configured.
- Relevant [billing](../../data_management/billing_generation/configure_billing_generation.md) and [invoices](../../data_management/invoice_generation/configure_invoice_generation.md) have been generated.
- [Sales commission](../../getting_started/end_users/create_sales_commission.md) configurations and commission rules are configured.
- [Commissions](../end_users/calculate_commissions.md) have been calculated.

---

## Procedure to review commission setups

### Step 1: Access the Review Commission Setups screen

1. Log in to **nGenue**.
2. Click `Quick Access` in the upper-right corner of the application.

    ![quick_access](../../assets/images/icons/new_ui/quick_access.png)

3. Enter _Commissions_ in the search field.
4. Select `Commiss Review` from the results.

    ![review_commission_setups](../end_users/images/new_ui_enduser/commiss_review_search.png)

5. The **Review Commission Setups** screen opens.

6. The screen contains the following sections:
    
    - **Commission Query**: Enables you to filter commission setup records for specific LDCs, pools, sales representatives, and effective dates.
    - **Commission Records**: Displays commission setup records that match the selected query criteria.

        ![review_commission_setups](../end_users/images/new_ui_enduser/commiss_review_results.png)

---

### Step 2: Load commission setup records

1. In the **Commission Query** section, configure the required filters.
2. Complete the fields listed in the table below:

    | Field   | Description           |
    | ---------- | --------------------- |
    | LDC     | Select the LDC used to filter setup records. The system displays only setup records associated with the selected LDC. |
    | Pool    | Select the pool used to filter setup records associated with the selected pool.   |
    | Sales Representative  | Select the sales representative used to filter commission setups associated with the selected representative.  |
    | Covering Deliveries On  | Enter the date used to filter commission setups that cover deliveries on the specified date. |
    | Percentage              | Select this option to display commission setups calculated as a percentage.   |
    | Set Fee   | Select this option to display commission setups configured with a fixed fee.  |
    | Simple Override     | Select this option to display commission setups that use a simple override calculation.   |
    | % of Estimated Margin   | Select this option to display commission setups calculated as a percentage of the estimated margin. |
    | % of GM on Contract Price   | Select this option to display commission setups calculated as a percentage of gross margin on the contract price.   |
    | Fixed Margin    | Select this option to display commission setups configured with a fixed margin.      |
    | Specific Tier Instruction   | Select this option to display commission setups that use tier-based instructions.  |
    | Custom Override Instruction | Select this option to display commission setups that use custom override instructions. |

    ![load_commission_setup](../end_users/images/new_ui_enduser/commiss_review_query.png)

3. Click `Load` to retrieve commission setup records.
4. The system displays matching records in the **Commission Records** section.

---

3. Review the returned records to verify that the selected filters are correct.

---

### Step 3: Review commission setup details

1. Review the commission setup records displayed in the **Commission Records** section.
2. Review the information listed in the table below:

    | Field | Description |
    |-------------|-------------|
    | LDC | Review the Local Distribution Company associated with the commission setup. |
    | End User | Review the end user associated with the commission setup. |
    | End User Account | Review the account number associated with the end user. |
    | Primary Rep | Review the primary representative assigned to the end user account. |
    | Sales Representative | Review the sales representative associated with the commission setup.   |
    | Commission Rep | Review the representative eligible to receive commission for the account. |
    | Start Date | Review the date when the commission setup becomes effective. |
    | End Date | Review the date when the commission setup expires. |
    | Calculation Method | Review the calculation method used to determine commissions. |
    | Multiply Rate Times | Review the unit, volume, or metric used in commission calculations. |
    | Rate | Review the commission rate applied during calculations. |
    | Hold for Non-Payment | Review whether commissions are withheld when payment has not been received. |
    | Custom Procedure | Review any custom commission calculation procedure assigned to the setup. |
    | COMMSETUPID | Review the unique identifier assigned to the commission setup record. |
    | EU_ID | It is identifier for the end user. |
    | LDCID | It is a unique identifier for the LDC. |
    | LDC_Pooling_ID | Identifier linking the LDC to a pooling arrangement, if applicable. |
    | End User Abbrev | Abbreviated name or short code for the end user. |
    | Pool | Review the pool associated with the commission setup. |

    ![review_commission_setup_records](../end_users/images/new_ui_enduser/commiss_review_records.png)

3. Double-click a commission setup record to open the corresponding record in the **Sales Commission** screen.
4. Review or modify the commission setup as required.

---

## Key points

- Commission setup records define how commissions are calculated for end users, sales representatives, and pools.
- Query filters help isolate commission setups by LDC, pool, representative, and effective date.
- Calculation methods, rates, and override instructions determine commission outcomes.
- Reviewing commission setups helps validate calculated commissions before settlement and reporting.
- Double-clicking a record opens the associated sales commission configuration for detailed review.

3. Verify that:

     - Effective dates are correct.
     - Commission representatives are assigned correctly.
     - Commission rates align with contractual agreements.
     - Calculation methods match business requirements.
     - Payment restrictions are configured correctly.
     - Applicable pools and end users are associated with the setup.

---

### Step 4: Open a commission setup record

1. Select the required commission setup record.
2. Double-click the selected record.
3. The system opens the associated **Sales Commission** screen.
4. Review or update the commission configuration as required.
5. Save any modifications if changes are necessary.

---

## Key points

- Commission setups determine how commission calculations are performed.
- Commission configurations can be reviewed before or after commission processing.
- Multiple commission calculation methods are supported.
- Effective dates control the period during which commission rules remain active.
- Commission setup records can be opened directly from the review screen.
- Reviewing commission configurations helps ensure accurate commission payments.
- Commission audits support compliance, reporting, and reconciliation activities.

---

## Summary

The **Review Commission Setups** screen enables you to audit, validate, and confirm commission configurations across end users, sales representatives, and pools within **nGenue**.

By reviewing commission setup records, you can ensure that commission calculations are accurate, aligned with contractual agreements, and properly reflected in billing and settlement processes. This review supports transparency, compliance, and accurate commission reporting.

---