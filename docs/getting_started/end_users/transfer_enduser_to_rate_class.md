# Transfer end user to new rate class

Transferring an end user to a new rate class is used to update the pricing structure applied to the customer based on changes such as customer type, usage pattern, or regulatory requirements. This process ensures that billing, pricing, and associated calculations reflect the correct rate classification from the defined effective date.

The **Transfer End User to New Rate Class** screen is used to perform this action. It allows users to change the rate class or rider while preserving historical data and applying the change only from the specified effective period.

---

## Business benefits

- Ensures correct rate application for end users based on updated conditions.  
- Prevents incorrect billing due to outdated rate classifications.  
- Supports controlled and effective-dated rate transitions.  
- Maintains consistency in pricing and billing calculations.  
- Helps align rate changes with operational and regulatory requirements.  

---

## Prerequisites

Before performing the rate class transfer, ensure that:

- You have permission to add or modify records in the **Transfer End User to New Rate Class** screen.  
- The [LDC](../../ldcs/ldcs_overview.md) is configured and active.  
- The [end user](../../getting_started/end_users/create_end_user.md) exists and is currently active.  
- Both the current and target [rate classes / riders](../../ldcs/ldcs_rider/configure_ldcs_riders.md) are configured.  
- Billing and regulatory implications of the rate change have been reviewed.  

---

## Procedure to transfer an end user to a new rate class

### Step 1: Access the Transfer End User to New Rate Class screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon.  
3. Enter *Transfer End User* in the search bar.  
4. Select `Transfer End User to New Rate Class` from the results.  

     ![transfer_enduser_to_new_rate_class_1](./images/transfer_enduser_to_new_rate_class_1.png)

5. The **Switch Rate / Rider** screen is displayed.  

     ![transfer_enduser_to_new_rate_class_2](./images/transfer_enduser_to_new_rate_class_2.png)

---

### Step 2: Select end user to switch

1. In the **Select End User to Switch** section, provide the following details to identify the end user.

     - **LDC**: Select the LDC to filter end users and load applicable rate classes and riders.  
     - **Filter by Rate Rider**: Select the current rate rider to filter and identify relevant end users.  
     - **End Users (Active Only)**: Select the active end user whose rate class or rider you want to change.  

---

### Step 3: Define new rate rider selection

1. In the **New Rate Rider Selection** section, configure the new rate class and effective period.

     - **Current Rate Rider**: Review the existing rate class or rider assigned to the end user.  
     - **Change To**: Select the new rate class or rider to be applied to the end user.  
     - **Effective**: Enter the date from which the new rate class should be applied.  
     - **No Ending Date**: Select this option to apply the new rate class indefinitely until another change is performed.  

    !!!note
        The effective date ensures that historical billing and usage calculations remain unchanged prior to the transition.

---

### Step 4: Confirm and apply the rate class change

1. Review the selected end user, current rate rider, new rate rider, and effective date.  
2. Verify that the selected values align with billing cycles and operational requirements.  
3. Click **Accept** to apply the rate class change or click **Cancel** to exit without saving changes.  

     ![transfer_enduser_to_new_rate_class_3](./images/transfer_enduser_to_new_rate_class_3.png)

Once accepted, the system applies the new rate class from the specified effective date.

---

## Key points

1. Rate class changes impact pricing, billing, and settlement calculations.  
2. The **Effective** date determines when the new rate is applied.  
3. Historical data remains unchanged before the effective date.  
4. Only active end users are available for selection.  
5. Changes should be aligned with billing cycles to avoid incorrect calculations.  
6. Rate transitions are recorded for audit and tracking purposes.  

---

## Summary

Transferring an end user to a new rate class is used to update the pricing structure applied to the customer. It allows users to apply effective-dated rate changes while maintaining historical accuracy.

The **Transfer End User to New Rate Class** screen supports this process by ensuring that rate transitions are applied consistently across billing, pricing, and operational workflows.

---