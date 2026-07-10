# Terminate an end user

End user termination is used to change the lifecycle status of an end user when the customer is no longer active in the system. This includes terminating the end user and optionally terminating associated price agreements based on defined effective dates.

The **Terminate End User** screen is used to perform this action. It supports controlled status transitions that impact billing, pricing, and downstream operational processes.

---

## Business benefits

- Ensures controlled lifecycle management of end users.  
- Prevents billing and pricing from being applied to inactive customers.  
- Supports accurate termination of associated price agreements.  
- Maintains consistency across operational and financial processes.  
- Prevents incorrect transactions after service discontinuation.  

---

## Prerequisites

Before using the **Terminate End User** screen, ensure that:

- You have permission to add or modify records in the **Terminate End User** screen.  
- The [LDC](../../ldcs/ldcs_overview.md) and [Pool](../../ldcs/pool_management/configure_pool_management.md) are configured and active, if applicable.  
- The [end user](./overview.md) exists and is currently active.  
- All dependent operational and billing considerations are reviewed.  

---

## Procedure to terminate an end user

### Step 1: Access the Terminate End User screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon.  
3. Enter *Terminate* in the search bar.  
4. Select `Terminate End User` from the results.  

     ![terminate_end_users_1](../end_users/images/terminate_end_users_1.png)

5. In the **Terminate End User** screen, use the **Change End User Status** section to define the scope of the status change.

     - **LDC**: Select the LDC to filter end users based on the selected Local Distribution Company.  
     - **Pool**: Select the pool to filter end users associated with the selected pool.  
     - **End Users (Active Only)**: Select the active end user whose status you want to change.  

6. Specify the dates that control when the status change and related actions take effect:

     - **Effective Date**: Enter the date on which the end user status change becomes effective.  
     - **Terminate Price Agreements As Of**: Enter the date on which all associated price agreements should be terminated. This field is enabled when **Termination** status is selected.  

---

### Step 2: Select new end user status

1. In the **Change Status To** section, select the required status:

     - **Setup / Pending**: Select to mark the end user as in setup and not active.  
     - **Credit Hold**: Select to place the end user on credit hold and restrict certain activities.  
     - **Termination**: Select to terminate the end user as of the specified effective date.  
     - **Prospect**: Select to mark the end user as a prospective customer.  

    !!!note
        Selecting **Termination** enables termination-related options and validates the effective date.

---

### Step 3: Confirm the status change

1. Review all selected values to ensure correctness.  
2. Click `Accept` to apply the status change.  
3. Click `Cancel` to exit without saving changes.  

     ![terminate_end_users_2](../end_users/images/terminate_end_users_2.png)

4. Once accepted, the system updates the end user status based on the selected effective date.

---

## Key points

* Terminating an end user impacts billing, pricing, and settlement processes.  
* The **Effective Date** determines when the status change is applied across the system.  
* The **Terminate Price Agreements As Of** date controls termination of associated pricing records.  
* Only active end users can be selected for termination.  
* Review status changes before applying them.  
* Changes may not be reversible after billing processes are executed for the effective period.  

---

## Summary

End user termination is used to update the lifecycle status of a customer when the account is no longer active. It allows users to apply status changes using effective dates and optionally terminate associated price agreements.

The **Terminate End User** screen supports this process by ensuring that status changes are applied consistently across billing, pricing, and operational workflows.

---