# Add a sales contract to an end user

A sales contract is used to define the commercial terms agreed with an end user, including contract type, duration, effective period, and signer details. It ensures that contract terms are captured and applied consistently for billing, reporting, and compliance processes.

The **Master Sales contract** screen is used to create and manage sales contracts. It allows users to define contract attributes, update contract language, and store supporting documents.

---

## Business benefits

- Ensures consistent capture of contract terms for billing and operational processes.  
- Supports tracking of contract duration, renewal, and termination conditions.  
- Enables storage of contract-related documents for audit and reference.  
- Helps maintain compliance with contractual and regulatory requirements.  
- Provides centralized access to contract information for reporting and review.  

---

## Prerequisites

Before creating a sales contract, ensure that:

- You have permission to add or modify records in the **Master Sales Contract** screen.  
- The [end user](../../getting_started/end_users/create_end_user.md) exists and is active.  
- Required contract details such as duration, signer information, and effective dates are available.  

---

## Procedure to add a sales contract

### Step 1: Access the Master sales contract screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *end user configuration* in the search bar.
4. Double-click `End User Configuration` from the search results to open the screen.

     ![create_end_user_1](../images/create_end_user_1.png)

5. Click the **Sales contract** icon in the header. 
     
     ![sales_contract](../../getting_started/end_users/images/sales_contract_icon.png)

---

### Step 2: Enter contract details

Enter the following details in the **Master Sales Contract** screen.

| Field | Description |
|------|-------------|
| Contract Type (Mandatory) | Select the contract type such as Fixed, Expired Month to Month, GSA, Index, Market Sensitive, Month to Month, NAESB, or NYMEX. This selection determines contract classification and pricing behavior. |
| Effective Date (Mandatory) | Enter the start date from which the contract becomes valid. |
| Termination Date (Mandatory) | Enter the date on which the contract ends. |
| Initial Term (Months) (Mandatory) | Enter the duration of the contract in months. This value is used to define contract length and renewal cycles. |
| Automatic Renewal (Months) | Select to enable automatic renewal and specify the renewal duration in months. |
| Reminder (Days Prior) | Select to configure a notification period before contract expiry. |
| Guaranteed Saving | Select to apply a savings guarantee condition to the contract. |
| Penalty Guarantee | Select to apply early termination penalty conditions. |
| Contract # | Enter a unique identifier used to track the contract. |
| First Flow Date | Review or enter the start date of service delivery. This may be system-generated after initial delivery. |
| Date | Enter the date on which the contract was signed. |
| Signer | Enter the name of the individual who signed the contract. |

 ![sales_contract](../../getting_started/end_users/images/sales_contract_screen.png)

---

### Step 3: Configure additional contract details

1. In the **Custom Language** tab, update contract language as required to reflect pricing confirmation or specific clauses.  
2. In the **Contract Documents** tab, upload and manage supporting documents such as agreements, terms, and legal attachments.  

---

### Step 4: Save the contract

1. Review all entered values.  
2. Click **Save** to store the contract.  

Once saved, the contract is available for reporting, audit, and operational use.

---

## Key points

1. A sales contract defines the commercial terms between the system and the end user.  
2. The **Effective Date** and **Termination Date** control the contract validity period.  
3. Renewal and reminder settings help manage contract lifecycle events.  
4. Contract documents are stored for audit and compliance purposes.  
5. Contract details are used in billing, reporting, and operational processes.  

---

## Summary

A sales contract is used to capture and manage contractual terms for an end user. It allows users to define contract attributes, configure language, and store related documents.

The **Master Sales Contract** screen supports this process by ensuring that contract details are recorded and applied consistently across billing, reporting, and compliance workflows.

---