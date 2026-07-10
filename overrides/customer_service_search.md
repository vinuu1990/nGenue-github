# Customer service search

The **Customer service search** in nGenue is a centralized inquiry screen used to locate end users and related natural gas service information. This screen enables to search across multiple data points such as names, addresses, account numbers, phone numbers, invoice numbers, and invoice amounts and then navigate directly to downstream operational screens to perform authorized actions.

---

## Prerequisites

Before working on the **Customer Service Jobs** screen, ensure the following prerequisites are met: 

- Ensure the **nGenue** application is installed and use valid login credentials to log into the application.
- Configure the user permissions including [**User type**](../system_configuration/security_group/user_types.md), [**Security user**](../system_configuration/security_group/security_user_configuration.md), [**Security group**](../system_configuration/security_group/security_group_configuration.md), [**Security assign user**](../system_configuration/security_group/security_group_assign_users.md), and [**Security assign permissions**](../system_configuration/security_group/security_group_assign_permissions.md) in their respective screens to enable access to the **Customer Service Job (User Tools)** screen.
- Ensure that [**LDC**](../ldcs/ldcs_configure.md), [**Pool**](../ldcs/pool_management/configure_pool_management.md), [**Rate rider**](../ldcs/ldcs_rider/configure_ldcs_riders.md) and [**End user**](../getting_started/end_users/create_end_user.md) account are properly configured.

---

## Procedure to search customer service

### Step 1: Navigate to the Customer Service Search screen

1. Log in to **nGenue** application.
2. Click the **Search** icon and enter *Customer Service Search* in the search bar.
3. Double-click **Customer Service Search** to open the respective screen. 

    ![customer_service_search](../user_tools/images/customer_service_search_nav1.png)

4. In **Customer Service Search (User Tools)** screen, there are two sections:
   
    1. **Search within nGenue**
    1. **Search Results and Actions**

        1. **Search Results**

            ![customer_service_search](../user_tools/images/customer_service_search.png)

### Step 2: Execute the search query

1. In the **Search within nGenue** section, enter a **Search String**.
2. Select the appropriate **Search Criteria**, such as:

    - **Names**, **addresses**, **account numbers**, **phone #s**
    - **Invoice #**
    - **Invoice Amount**

2. Click **Search for End Users** to retrieve matching records based on the selected criteria. This flexible search capability allows to quickly identify customers and related service records.

### Step 3: View search results and related actions

1. After executing the search, matching records are displayed in the **Search Results** tab with the following fields:

    | Fields | Description |
    |------------|------------|
    | Acc No. | Specifies the end user account number associated with the natural gas service. |
    | LDC | Specifies the Local Distribution Company providing gas service to the account. |
    | Pooling Acc | Specifies the pooling account under which the end user volumes are aggregated. |
    | Representative | Specifies the assigned sales or account representative for the end user. |
    | Service representative | Specifies the customer service representative responsible for the account. |
    | Status | Specifies the current status of the end user account (for example, Active or Inactive). |
    | Internal tag | Specifies internal classification or tagging used for operational tracking. |
    | Optional ID | Specifies an alternate identifier used for reference or integration purposes. |
    | EU Add | Specifies the service address of the end user. |
    | EU city | Specifies the city of the end user service location. |
    | EU state | Specifies the state of the end user service location. |
    | EU contact | Specifies the primary contact name for the end user account. |
    | EU voice | Specifies the primary contact phone number for the end user. |
    | Fac Acc No. | Specifies the facility account number linked to the end user. |
    | Fac Add | Specifies the service address of the facility. |
    | Fac city | Specifies the city where the facility is located. |
    | Fac state | Specifies the state where the facility is located. |
    | Fac contact | Specifies the primary contact name for the facility. |
    | Fac voice | Specifies the primary contact phone number for the facility. |
    | Meter No. | Specifies the meter number used to measure natural gas consumption. |
    | Invoice No. | Specifies the invoice number generated for natural gas billing. |
    | Invoice amount | Specifies the total billed amount on the invoice. |

2. Select a record to enable contextual actions. The following actions allow navigation to related operational and billing screens:

    | Actions for selected entity | Description |
    |------------|------------|
    | Create a new event for this end user | Specifies the action to create a customer service or operational event associated with the selected end user. |
    | Event history | Specifies the action to view all historical events recorded for the selected end user. |
    | End user | Specifies the action to navigate to the end user configuration screen for managing customer details. |
    | Billing history | Specifies the action to view historical invoices and billing transactions for the selected end user. |
    | Facility | Specifies the action to navigate to the facility configuration associated with the selected end user. |
    | Meter reads | Specifies the action to view and manage meter read history linked to the selected end user or facility. |
    | Daily volumes | Specifies the action to view daily natural gas consumption and delivery volumes for the selected end user. |
    | Contracts | Specifies the action to view transportation, storage, or supply contracts associated with the end user. |
    | End user price agreements | Specifies the action to view pricing agreements applicable to the selected end user. |
    | End user MDQ | Specifies the action to view or manage Maximum Daily Quantity limits for the end user. |
    | Facility MDQ | Specifies the action to view or manage Maximum Daily Quantity limits at the facility level. |
    | EU address | Specifies the action to view or edit the service address details of the end user. |
    | Facility address | Specifies the action to view or edit the service address details of the facility. |
    | Load profile | Specifies the action to view the load profile used for estimating natural gas consumption. |
    | Meter setup | Specifies the action to view or configure meter setup details for the selected facility. |
    | Search for comments | Specifies the action to search and review comments associated with the selected end user or facility. |

    ![customer_service_search](../user_tools/images/customer_service_search.png)

---

## Summary

The **Customer Service Search** screen in nGenue serves as a critical entry point for customer service and operational support in natural gas management. By allowing to search across customer, facility, meter, and invoice data using flexible criteria, it significantly reduces time and improves service efficiency. The ability to seamlessly navigate from search results to downstream operational screens ensures accurate handling of inquiries, billing reviews, consumption analysis, and service related actions within the system.

---