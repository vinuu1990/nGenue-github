
# View end user review list

Managing end user and facility information is a critical part of retail customer administration. Business users often need to review customer account details, verify facility associations, validate billing configurations, and investigate operational issues across multiple accounts. Having a centralized view of customer and facility data helps improve accuracy, reduce troubleshooting time, and support daily business operations.

The **End User Review List** screen provides a consolidated view of end users and their associated facilities. Users can filter and review records using various criteria, such as Local Distribution Company (LDC), rate rider, pool, primary representative, and end user. The screen also provides quick access to related records, including end user details, facilities, addresses, sales contracts, and price agreements.

---

## Business benefits

Using the **End User Review List** screen helps organizations:

- Centralize end user and facility information in a single location.
- Improve visibility into customer account and facility relationships.
- Simplify account review and validation activities.
- Support billing, pricing, and operational investigations.
- Reduce time spent searching across multiple screens.
- Provide quick access to related end user, facility, contract, and pricing information.

---

## Prerequisites

Before working on the **End User Review List** screen, ensure that:

- You have permission to add or modify records in the **End User Review List** screen.
- Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
- The required [LDC](../../ldcs/ldcs_configure.md), [LDC pool](../../ldcs/pool_management/configure_pool_management.md), and [LDC Rate Configuration](../../ldcs/ldcs_rider/configure_ldcs_riders.md) records are configured.
- The required [End user](./create_end_user.md) records are configured.
- The required [Facility](../../facility_management/add_facility.md) records are configured and associated with the appropriate end users.

---

## Procedure to view end user review list

### Step 1: Access the End User Review List screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter **End User Review List** in the search bar.
4. Double-click `End User Review List` from the search results.

     ![end_user_review_list](./images/end_user_review_list.png)

5. The **End User Review List** screen contains the following sections:

     - **End User Query**: Allows users to define criteria used to retrieve end user records.
     - **End User Records**: Displays end user and facility information based on the selected criteria.

         ![end_user_review](./images/end_user_review_list_1.png)

---

### Step 2: Define end user query criteria

1. In the **End User Query** section, enter the required search criteria.

     ![end_user_query](./images/end_user_review_list_2.png)

2. Use the following fields to filter the results:

    | Field | Description |
    | --- | --- |
    | LDC | Select the Local Distribution Company used to filter end users. |
    | Rider | Select the rate rider used to filter end users associated with a specific rate classification. |
    | Pool | Select the LDC pool used to retrieve end users associated with the selected pool. |
    | End User | Select a specific end user to retrieve customer information. |
    | Primary Rep | Select the primary representative assigned to the end user. |
    | Sort By | Select the sorting method used to organize the results. |
    | Show Active Only | Select this option to display only active end user records. |

3. Click `Load List` to retrieve the matching records.

---

### Step 3: Review end user records

1. Review the results displayed in the **End User Records** section.

    The **End User Records** section automatically displays records that match the selected criteria.

2. Selecting an end user automatically loads the associated facility information.

3. The section contains the following grids:

     - **End User Grid**: Displays end user information.
     - **Facility Grid**: Displays facility information associated with the selected end user.

---

### Step 4: Review the End User Grid section

1. Review the information displayed in the **End User Grid**.

     ![end_user_grid](./images/end_user_review_list_3.png)

2. The grid displays the following fields:

    | Field | Description |
    | --- | --- |
    | EU_ID | Displays the unique end user identifier assigned by the system. |
    | Account Number | Displays the LDC account number associated with the end user. |
    | Name | Displays the full name of the end user. |
    | Status | Displays the current end user status. Options may include: <br><br> **Active**: The end user is active and operational. <br> **Setup/Pending**: The end user setup is not yet complete. <br> **Prospect**: The customer is still in the prospect stage. <br> **Credit Hold**: The account is restricted because of credit-related issues. <br> **Terminated**: The account is no longer active. |
    | Remit ID | Displays the remit address identifier associated with the end user. |
    | Wire ID | Displays the wire transfer identifier associated with the end user. |
    | Rep ID | Displays the identifier of the primary representative assigned to the account. |
    | LDC ID | Displays the identifier of the associated LDC. |
    | LDC_RR_ID | Displays the identifier of the configured rate rider. |
    | Billing Breakdown | Displays billing breakdown information associated with the account. |
    | Billing Hold | Indicates whether billing generation is currently on hold. |
    | Start Hold | Displays the start date of the billing hold period. |
    | End Hold | Displays the end date of the billing hold period. |
    | Recurring PO | Displays the recurring purchase order number configured for the account. |
    | Agency Status | Displays the current agency status associated with the end user. |
    | Invoice Message | Displays the message configured to appear on invoices. |
    | Customer ID | Displays the unique customer identifier associated with the end user. |
    | LDC Pooling ID | Displays the LDC pool identifier associated with the account. |
    | Internal Tag | Displays the internal classification identifier assigned to the account. |
    | Sales Account | Displays the sales account associated with the end user. |
    | Short Name | Displays the abbreviated name configured for the end user. |
    | Reporting Unit | Displays the reporting unit associated with the account. |
    | Payment Terms | Displays the payment terms configured for the account. |
    | Pool Name | Displays the pool name associated with the end user. |
    | Rider Name | Displays the configured rate rider name. |
    | Rep Name | Displays the full name of the assigned primary representative. |
    | Parent Name | Displays the parent customer associated with the end user, if applicable. |
    | Service Rep | Displays the assigned service representative identifier. |

---

### Step 5: Review the Facility Grid section

1. Review the information displayed in the **Facility Grid**.

     ![facility_grid](./images/end_user_review_list_4.png)

2. The grid displays the following fields:

    | Field | Description |
    | --- | --- |
    | Facility ID | Displays the unique facility identifier assigned by the system. |
    | EU_ID | Displays the identifier of the associated end user. |
    | LDC ID | Displays the identifier of the associated LDC. |
    | LDC Pooling ID | Displays the pool identifier associated with the facility. |
    | Zone ID | Displays the pipeline zone identifier associated with the facility. |
    | Name | Displays the facility name. |
    | Account Number | Displays the LDC account number associated with the facility. |
    | Usage Type | Displays the usage classification assigned to the facility. |
    | Status | Displays the current facility status. |
    | Transfer Date | Displays the transfer or final billing date, if applicable. |
    | State Tax Rate | Displays the state tax rate applied to the facility. |
    | Local Tax Rate | Displays the local tax rate applied to the facility. |
    | Usage Tax Rate | Displays the usage-based tax rate applied to the facility. |
    | Comments | Displays additional notes or comments associated with the facility. |
    | Meters | Displays the total number of active meters associated with the facility. |

---

## Available icons

The following icons are available in the **End User Review List** screen:

| Icon | Name | Description |
| --- | --- | --- |
| ![end_user](./images/end_user_icon.png) | View End User Details | Opens the selected end user record. For more information, refer to the [**End User**](./create_end_user.md) article. |
| ![facility](./images/facility_icon.png) | View Facility Details | Opens the facility associated with the selected end user. For more information, refer to the [**Facility**](../../facility_management/overview.md) article. |
| ![Address](./images/address_icon.png) | View Address Information | Displays address information associated with the selected end user or facility. For more information, refer to the [**Add Address to End User or Facility**](./add_address.md) article. |
| ![sales_contracts](./images/sales_contract_icon_1.png) | View Sales Contracts | Opens sales contracts associated with the selected end user. For more information, refer to the [**Sales Contracts**](./add_sales_contract.md) article. |
| ![price agreements](./images/price_agreements_icon.png) | View Price Agreements | Displays price agreements associated with the selected end user. For more information, refer to the [**Price Agreements**](./add_price_agreement.md) article. |

---

## Key points

- The **End User Review List** screen provides a centralized view of end users and associated facilities.
- Users can filter records by LDC, rider, pool, primary representative, and end user.
- Selecting an end user automatically displays associated facility information.
- The screen provides quick access to related end user, facility, address, contract, and pricing records.
- The **End User Grid** displays customer, billing, and account-related information.
- The **Facility Grid** displays facility, tax, operational, and meter-related information.

---

## Summary

The **End User Review List** screen provides a consolidated view of end user and facility information within nGenue. By combining flexible filtering options with detailed account and facility data, the screen enables users to efficiently review customer records, validate billing configurations, investigate operational issues, and access related customer information from a single location.

---