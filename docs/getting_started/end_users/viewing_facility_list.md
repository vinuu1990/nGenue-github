# View facility list

The **Facility List** screen in nGenue provides a centralized view of facility-related operational, customer, billing, metering, and pool-assignment information. The screen allows users to search, filter, review, and manage facilities configured within the application. 

The screen displays comprehensive facility details such as facility identifiers, end-user information, LDC relationships, account status, meter counts, pool details, pricing methods, rate riders, billing configurations, and operational classifications. 

---

## Business benefits

* Provides centralized visibility into facility-related operational information.  
* Supports quick search and filtering of facility records.  
* Improves operational and billing data validation.  
* Helps monitor customer, pool, and LDC relationships.  
* Supports accurate reporting and operational analysis.  
* Improves visibility into metering and billing configurations.  
* Simplifies facility-management and troubleshooting activities.  

---

## Prerequisites

Before viewing the facility list, ensure that:

* You have permission to access the **Facility List** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* The relevant [LDC](../../ldcs/ldcs_configure.md) is configured.  
* Required [LDC pool](../../ldcs/pool_management/configure_pool_management.md) configurations are completed.  
* Required [LDC rate rider](../../ldcs/ldcs_rider/configure_ldcs_riders.md) configurations are completed.  
* Required [LDC charge definition](../../ldcs/charge_definition.md) configurations are completed.  
* [End user](./create_end_user.md) records are configured.  
* [Facility](../../facility_management/add_facility.md) records are configured within the application.  

---

## Procedure to view facility list

### Step 1: Access the Facility List screen

1. Log in to the **nGenue** application.  

2. Click the `Search` icon and enter *Facility List* in the search bar.  

3. Select `Facility List` from the results.  

     ![facility](./images/facility_list.png)

4. The **Facility List** screen opens.  

5. Review the available sections on the screen:

     * **Facility Query**: Used to filter and retrieve facility records based on operational criteria.  

     * **Facility List**: Displays facility records that match the selected query filters.  

        ![facility_screen](../end_users/images/facility_list_1.png)

---

### Step 2: Configure facility query filters

1. The **Facility Query** section is used to search and filter facility records using operational, customer, pool, and account-related criteria.

2. Complete one or more of the following filters:

    | Field | Description |
    |------|-------------|
    | LDC | Filters facility records based on the selected Local Distribution Company. |
    | Rate/Rider | Filters facility records using the configured LDC rate rider. |
    | Pool | Filters facilities associated with the selected LDC pool. |
    | End User (Active Only) | Retrieves records associated with a specific active end user. |
    | Facility (Active Only) | Retrieves records associated with a specific active facility. |
    | Rate Code | Filters facility records associated with the selected pricing or rate code. |
    | Search String | Searches facility records using configured values such as facility name, account number, or address information. |
    | Active Only | Displays only active facility records when enabled. |

3. After selecting the required filters, click `Load Facilities`.  

     ![facility_query_section](../end_users/images/facility_list_4.png)

2. The system retrieves and displays matching facility records in the **Facility List** section.  

---

### Step 3: Review facility list records

1. The **Facility List** section displays detailed operational, customer, billing, and facility information associated with the retrieved records.

2. The following fields are available within the facility list.

    | Field | Description |
    |------|-------------|
    | Facility | Displays the facility name or operational identifier associated with the gas-delivery location. The system populates this value from the [Facility](../../facility_management/add_facility.md) configuration screen. |
    | Account | Displays the customer billing account number associated with the facility. This generally represents the LDC account number. |
    | Optional ID 1 | Displays an additional facility identifier configured within the facility record. |
    | Optional ID 2 | Displays another optional facility identifier configured within the facility record. |
    | Street Address | Displays the physical service location associated with the facility. |
    | Status | Displays the operational status associated with the facility. Examples include Active, Inactive, Pending, or Terminated. |
    | Facility ID | Displays the system-generated unique identifier associated with the facility record. |
    | Group 1 | Displays the organizational grouping category associated with the facility. |
    | Grouped Object | Displays related objects or entities grouped operationally with the facility. |
    | EU ID (End User ID) | Displays the unique identifier associated with the end user linked to the facility. |
    | End User | Displays the customer name associated with the facility. |
    | End User Acct | Displays the billing account number associated with the end user. |
    | LDC | Displays the configured LDC code associated with the facility. |
    | LDC Name | Displays the full name associated with the configured LDC. |
    | Pool | Displays the operational pool associated with the facility. |
    | Optional ID2 | Displays an additional optional identifier associated with the end user. |
    | Optional EU1 | Displays another optional end-user identifier associated with the customer record. |
    | EU Status | Displays the operational status associated with the end user account. |
    | LDC ID | Displays the unique system-generated identifier associated with the LDC. |
    | Pool Name | Displays the descriptive name associated with the configured operational pool. |
    | Last Pool | Displays the most recently associated pool linked to the facility. |
    | Rate Rider Abbrev | Displays the abbreviated rate rider code associated with the facility. |
    | Rate Rider Name | Displays the full name associated with the configured rate rider. |
    | Zone ID | Displays the operational or regulatory zone classification associated with the facility. |
    | Weather Zone Name | Displays the weather zone associated with the facility for forecasting and consumption calculations. |
    | Customer Name | Displays the customer name associated with the account. |
    | Supply Region ID | Displays the supply-region identifier associated with the facility. |
    | Meter Interval | Displays the configured meter-reading interval associated with the facility. |
    | Delivery Billing Level | Displays the billing level associated with the facility, such as customer-level or facility-level billing. |
    | Meter Interval Str | Displays the text-based description associated with the configured meter interval. |
    | Agency Status | Displays the operational status associated with any third-party agency relationships linked to the facility. |
    | Cycle Billing | Indicates whether the facility participates in cycle-billing workflows. |
    | Pool Billing Source | Displays the billing source associated with the configured operational pool. |
    | Meter Count | Displays the total number of configured meters associated with the facility. |
    | Meter Count Active | Displays the number of active meters associated with the facility. |
    | Oldest Invoice Age | Displays the calculated age of the oldest outstanding invoice associated with the facility. |
    | FAC ALT ID1 Caption | Displays an alternate facility identifier used within reports and operational workflows. |
    | FAC ALT ID2 Caption | Displays another alternate facility identifier associated with the facility record. |
    | Pool Start Date | Displays the effective start date associated with the configured pool assignment. |
    | Pool End Date | Displays the effective end date associated with the configured pool assignment. |
    | Price ID | Displays the identifier associated with the configured pricing agreement. |
    | Effective Date | Displays the effective date associated with the pricing or rate configuration. |
    | Pricing Method | Displays the configured pricing methodology associated with the facility. |
    | LDC Rate Code ID | Displays the identifier associated with the configured LDC rate code. |
    | Rate Code | Displays the pricing category or rate code associated with the facility. |

     ![facility_list_section](../end_users/images/facility_list_3.png)

---

### Step 4: Create a new facility (optional)

1. Click the `Add Facility` icon from the toolbar.  
2. The **Facility** screen opens.  
3. Configure the new facility record by following the steps provided in the [Add Facility](../../facility_management/add_facility.md) article.  

---

## Facility List screen elements

The **Facility List** screen provides toolbar actions that allow users to navigate directly to related facility-management screens.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![end user](./images/end_user_icon.png) | End User | Opens the selected end user record, including customer-account and contact information. For more information, refer to the [**End user**](./create_end_user.md) article.|
| ![meter reads](../end_users/images/meter_reads_icon.png) | Meter Reads | Opens the **[Monthly/Cycle Meter Read History](../../getting_started/end_users/overview.md)** screen associated with the selected facility. |
| ![facility_mdq](../end_users/images/facility_mdq_icon.png) | Facility MDQ | Opens the [**Facility MDQ**](../end_users/mdq_values.md) screen associated with the selected facility. |
| ![address](../end_users/images/address_icon.png) | View Address Information | Displays the [physical address](./add_address.md) information associated with the selected facility or end user. |
| ![alt text](../images/icons/add_record_icon.png) | Add Facility | Opens the interface used to create a new facility record. |
| ![alt text](../images/icons/edit_record_icon.png) | Edit Facility | Opens the selected facility record for modification. |

---

## Key points

* The Facility List screen provides centralized visibility into facility operational data.  
* Query filters help users quickly retrieve specific facility records.  
* Facility records include customer, billing, pool, metering, and pricing information.  
* Active-only filtering helps simplify operational searches.  
* Toolbar actions provide direct access to related operational workflows.  
* Accurate facility records improve reporting, billing, and operational analysis.  
* Review facility data regularly to maintain operational accuracy and consistency.  

---

## Summary

The **Facility List** screen in nGenue serves as a centralized operational hub for reviewing, filtering, and managing facility information across the application.

By combining advanced query filters, detailed operational visibility, and direct access to related workflows, the screen helps organizations improve facility management, maintain accurate operational records, support billing and reporting activities, and streamline day-to-day natural gas operational processes.

---