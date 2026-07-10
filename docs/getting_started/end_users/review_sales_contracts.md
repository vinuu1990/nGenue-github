# Review sales contracts

Sales contracts define the commercial terms, pricing arrangements, renewal conditions, and contractual obligations between the organization and its customers. Business users often need to review contract details, verify renewal settings, validate approval information, investigate contract status, and access related pricing information associated with end users.

The **Review Sales Contracts** screen provides a centralized location for searching, reviewing, and managing sales contracts associated with end users. Users can filter contracts using multiple criteria, review contract lifecycle information, analyze renewal settings, monitor contract status, and access related end user, facility, address, and pricing records.

---

## Business benefits

Using the **Review Sales Contracts** screen helps organizations:

- Centralize contract review and management activities.
- Improve visibility into contract terms, renewal settings, and approval information.
- Support contract auditing and compliance reviews.
- Simplify access to related customer and pricing information.
- Improve accuracy when validating contract records.
- Reduce time spent locating contract information across multiple screens.

---

## Prerequisites

Before working on the **Review Sales Contracts** screen, ensure that:

- You have permission to add or modify records in the **Review Sales Contracts** screen.
- Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
- The required [LDC](../../ldcs/ldcs_configure.md), [LDC pool](../../ldcs/pool_management/configure_pool_management.md), and [LDC rate configuration](../../ldcs/ldcs_rider/configure_ldcs_riders.md) records are configured.
- At least one [Sales contract](./add_sales_contract.md) record exists in the system.

---

## Procedure to review sales contracts

### Step 1: Access the Review Sales Contracts screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter **Review Sales Contracts** in the search bar.
4. Double-click `Review Sales Contracts` from the search results.

     ![review_sales_contracts](./images/review_sales_contract.png)

5. The **Review Sales Contracts** screen contains the following sections:

     - **Sales Contract Query**: Allows users to define criteria used to retrieve sales contracts.
     - **Sales Contracts**: Displays the contracts that match the selected criteria.

---

### Step 2: Define sales contract query criteria

1. In the **Sales Contract Query** section, enter the required search criteria.

     | Field | Description |
     | --- | --- |
     | LDC | Select the Local Distribution Company associated with the sales contracts to retrieve. |
     | Primary Rep | Select the primary representative responsible for the end user accounts. |
     | End User | Select the end user whose contracts need to be reviewed. |
     | Effective Month & Year | Select the contract effective month and year used to filter contract records. |
     | Termination Month & Year | Select the contract termination month and year used to filter contract records. |
     | Pool | Select the pool associated with the end user contracts. |
     | Rider | Select the rate rider associated with the contracts. |
     | Sort By | Select how the results should be sorted. Available options include name-based and account-based sorting. |

2. Click `Load End Users (Active Only)` to retrieve matching sales contracts.

     ![load_end_users](./images/review_sales_contract_2.png)

3. The **Sales Contracts** section displays the contracts that match the selected criteria.

     | Field | Description |
     | --- | --- |
     | EU ID | Displays the unique identifier assigned to the end user. |
     | Name | Displays the end user's name. |
     | Account No | Displays the LDC account number associated with the end user. |
     | Status | Displays the current status of the end user or contract. |
     | LDC ID | Displays the unique identifier of the LDC. |
     | LDC | Displays the name of the Local Distribution Company. |
     | Sales Account | Displays the sales account associated with the end user. |
     | LDC Pooling ID | Displays the identifier of the associated LDC pool. |
     | Pool | Displays the pool associated with the end user. |
     | LDC RR ID | Displays the identifier of the configured rate rider. |
     | Rider | Displays the rate rider associated with the contract. |
     | Rep ID | Displays the unique identifier of the assigned representative. |
     | Rep Name | Displays the name of the assigned representative. |

---

### Step 3: Review contract information

1. Select an end user from the **Sales Contracts** section.

2. The contract details are displayed in the following tabs:

     - **Information**
     - **Comments**

         ![information_and_comment_tabs](./images/review_sales_contract_1.png)

---

### Step 4: Review the Information tab

1. Open the **Information** tab.

2. The **Information** tab contains the following sections:

     - **Contract**
     - **Renewal**
     - **Approved**
     - **Guaranteed**

---

#### Contract section

1. Review the contract information.

     | Field | Description |
     | --- | --- |
     | Type | Displays the contract type. Common contract types include:<br><br> **Fixed**: Applies a fixed price throughout the contract term.<br> **GSA**: Represents a Gas Supply Agreement with predefined commercial terms.<br> **Index**: Uses market index pricing.<br> **Market Sensitive**: Pricing varies based on market conditions.<br> **Month To Month**: Automatically renews on a monthly basis.<br> **NAESB**: Uses standardized industry gas supply contract terms.<br> **NYMEX**: Pricing is based on NYMEX market values. |
     | Contract Number | Displays the unique contract identifier. |
     | Effective Date | Displays the date on which the contract becomes active. |
     | Termination Date | Displays the date on which the contract expires or terminates. |
     | Initial Term | Displays the original contract duration in months. |

---

#### Renewal section

1. Review the renewal information.

     | Field | Description |
     | --- | --- |
     | Automatic | Indicates whether the contract automatically renews when it reaches its termination date. |
     | Reminder | Indicates whether renewal reminder notifications are generated before expiration. |
     | Term | Displays the renewal term in months. |
     | Notice | Displays the number of days' notice required before renewal or termination. |

---

#### Approved section

1. Review the approval information.

     | Field | Description |
     | --- | --- |
     | Signed Date | Displays the date on which the contract was signed. |
     | Signor | Displays the name of the individual who signed the contract. |

---

#### Guaranteed section

1. Review the guaranteed contract information.

     | Field | Description |
     | --- | --- |
     | Penalty | Displays penalty provisions associated with the contract. Examples include late delivery penalties, minimum volume commitments, and early termination fees. |
     | Savings | Displays savings provisions associated with the contract. Examples include indexed pricing reductions, bulk purchase discounts, and negotiated savings arrangements. |

---

### Step 5: Review the Comments tab

1. Open the **Comments** tab.
2. Review any comments entered during the sales contract creation process.

    !!! note "Note"
        The system displays contract information only when a sales contract exists for the selected end user. Contract details and related information are available only for end users that have associated sales contracts.

---

## Available icons

The following icons are available in the **Review Sales Contracts** screen:

| Icon | Name | Description |
| --- | --- | --- |
| ![end_user](./images/end_user_icon.png) | View End User Details | Opens the selected end user's detailed information. For more information, refer to the [End User](./create_end_user.md) article. |
| ![facility](./images/facility_icon.png) | View Facility Details | Opens the facility associated with the selected end user. For more information, refer to the [Facility](../../facility_management/overview.md) article. |
| ![Address](./images/address_icon.png) | View Address Information | Displays address information associated with the selected end user or facility. For more information, refer to the [Add Address to End User or Facility](./add_address.md) article. |
| ![sales_contracts](./images/sales_contract_icon_1.png) | View Sales Contracts | Opens the sales contracts associated with the selected end user. For more information, refer to the [Sales Contracts](./add_sales_contract.md) article. |
| ![price agreements](./images/price_agreements_icon.png) | View Price Agreements | Displays price agreements associated with the selected end user. For more information, refer to the [Price Agreements](./add_price_agreement.md) article. |

---

## Key points

- The **Review Sales Contracts** screen provides centralized access to sales contract records.
- Users can filter contracts using LDC, rider, pool, representative, end user, and date criteria.
- Contract details are organized into Contract, Renewal, Approved, Guaranteed, and Comments sections.
- Related end user, facility, address, and pricing information can be accessed directly from the screen.
- Contract review activities support compliance, auditing, account management, and operational investigations.
- The screen provides visibility into contract lifecycle information and renewal settings.

---

## Summary

The **Review Sales Contracts** screen provides a centralized location for reviewing and managing sales contracts throughout their lifecycle. By combining flexible filtering capabilities with detailed contract information, users can efficiently validate contract terms, review renewal settings, investigate contract status, and access related customer and pricing information while maintaining contract visibility and auditability across the organization.

---