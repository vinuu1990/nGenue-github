# View master end user data

Accurate end user master data is essential for pricing, billing, settlements, reporting, forecasting, contract management, and customer-service activities throughout nGenue. Business users frequently need to validate customer information, review pricing agreements, investigate billing discrepancies, support audit requests, and verify contract details before performing operational activities.

Because end user information is used across multiple modules, inconsistencies can impact downstream processes such as invoicing, settlement calculations, pricing validation, reporting, and customer support. Having a centralized source for reviewing master data helps organizations maintain data accuracy and operational integrity.

The **Master Data – End User** screen provides a centralized, query-driven view of end user records and associated pricing information. Users can retrieve customer data, review pricing agreements, analyze contract terms, and validate information used by downstream operational and billing workflows.

---

## Business benefits

Using the **Master Data – End User** screen helps organizations:

* Centralize end user master data review and validation activities.
* Improve visibility into pricing agreements and contract information.
* Support billing, settlement, and audit investigations.
* Verify customer configurations before performing downstream operational activities.
* Reduce troubleshooting time by providing a consolidated view of customer and pricing information.
* Improve data consistency across pricing, billing, and reporting processes.
* Support customer-service teams when investigating account inquiries.
* Validate contract and pricing information before billing cycles are executed.

---

## Common business scenarios

Organizations commonly use the **Master Data – End User** screen to:

* Investigate billing discrepancies by reviewing pricing agreements, contract dates, and accepted pricing terms.
* Validate active pricing agreements before billing is processed.
* Review contract information during customer renewal and amendment discussions.
* Support audit and compliance activities by validating customer and pricing data used in billing and settlement processes.
* Verify customer configuration details after onboarding or configuration changes.
* Confirm customer pricing information before performing operational activities.

---

## Prerequisites

Before working on the **Master Data – End User** screen, ensure that:

* You have permission to add or modify records in the **Master Data – End User** screen.
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* The required [**End User**](../../getting_started/end_users/create_end_user.md) records exist and are active.
* The required [**Price Agreements**](../end_users/add_price_agreement.md) are configured for the selected end users, if applicable.
* The selected date range aligns with the configured agreement periods.

---

## Procedure to retrieve master end user data

### Step 1: Access the Master Data – End User screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *Master Data* in the search bar.
4. Double-click `Master Data` from the search results.

     ![master\_data\_1](./images/master_data_1.png)

5. The **Master Data** screen contains the following sections:

     * **Master End User Data**: Allows users to define criteria used to retrieve end user master records.
     * **Master End User Report**: Displays retrieved end user and pricing information in a tabular format.

         ![master\_data\_2](./images/master_data_2.png)

---

### Step 2: Define master data query criteria

1. In the **Master End User Data** section, enter the required query criteria.

    | Field               | Description                                                                                                      |
    | ------------------- | ---------------------------------------------------------------------------------------------------------------- |
    | Show End Users Only | Select this option to retrieve only end user master records without associated transactional information.        |
    | Unit Of Measure     | Select the unit of measure used to display quantities, usage values, and pricing agreement information.          |
    | End Users           | Select one or more end users whose master data needs to be reviewed.                                             |
    | Price Agreements    | Select this option to include price agreement information associated with the selected end users.                |
    | Date Range          | Select the start date and end date used to retrieve master data and associated agreement records.                |

2. Click `Load` to retrieve the data and display the results in the **Master End User Report** section.

    The selected criteria allow users to narrow the scope of retrieved data and focus only on relevant end user records.

---

### Step 3: Review the Master End User Report section

1. Review the retrieved results in the **Master End User Report** section.

     ![master\_data\_3](./images/master_data_3.png)

2. The report displays end user master data and associated pricing information that matches the selected query criteria.

3. Review the following report fields:

    | Field | Description |
    | --- | ---|
    | LDC Name            | Displays the Local Distribution Company associated with the end user. This information helps users understand the utility relationship and applicable service territory. |
    | End User ID         | Displays the system-generated identifier assigned to the end user.|
    | End User Name       | Displays the legal or business name configured for the end user. |
    | Quote ID            | Displays the identifier of the pricing quote associated with the contract, if applicable. |
    | Quote Accepted Date | Displays the date on which the pricing quote was accepted by the end user. |
    | Contract            | Indicates whether a contract exists for the associated pricing record. |
    | Contract Type       | Displays the pricing structure associated with the contract. Options may include: <br><br> **Fixed Price**: Applies a fixed rate throughout the contract term. <br> **Floating Index**: Uses a market index to determine pricing. <br> **Defined Quantity**: Applies pricing to a predefined volume quantity. <br> **Unlimited Volume**: Allows pricing to apply regardless of volume limitations. |
    | Offered Terms       | Displays the pricing or quantity terms originally offered during the quoting process. |
    | Accepted Terms      | Displays the pricing or quantity terms accepted by the end user and applied during billing. |
    | Quote Start Date    | Displays the effective start date of the pricing agreement or contract.  |
    | Quote End Date      | Displays the effective end date of the pricing agreement or contract. |
    | Price               | Displays the price or rate applied during the effective period based on the selected unit of measure.|

The report enables users to compare end user master data with pricing and contract information, making it easier to investigate billing discrepancies, validate configurations, and support audit activities.

---

## How to interpret report results

When reviewing report results, users should:

* Verify that the displayed price, accepted terms, and contract type match the expected pricing structure.
* Review quote start and end dates to confirm that pricing agreements are active during the selected billing period.
* Validate that contract information aligns with accepted pricing terms and customer agreements.
* Confirm that the customer is associated with the correct LDC and operational setup.
* Compare pricing agreements and contract details with generated invoices when investigating billing discrepancies.
* Review quote and contract information to identify potential data or configuration issues.

---

## Downstream process impact

Information displayed in the **Master Data – End User** screen supports several operational processes.

| Process | Usage |
|----------|----------|
| Billing | Validates rates, contract terms, and pricing information used in invoice generation. |
| Settlements | Supports verification of agreement terms used in settlement calculations. |
| Contract Management | Assists with renewals, amendments, and customer reviews. |
| Customer Service | Provides information required to respond to customer inquiries. |
| Reporting | Supports operational and management reporting activities. |
| Audits | Provides traceability and validation of customer pricing information. |

---

## Key points

* The **Master Data – End User** screen provides a centralized view of end user master records and associated pricing information.
* Users can retrieve end user information using configurable query criteria.
* Unit of measure selections affect how pricing and quantity information is displayed.
* Price agreement information is retrieved only for the selected effective date range.
* The report supports operational validation, troubleshooting, billing review, and audit activities.
* Retrieved information can be used to verify downstream pricing and billing behavior.

---

## Summary

The **Master Data – End User** screen provides a centralized location for reviewing end user master records and associated pricing information. By combining flexible query criteria with effective-dated pricing visibility, the screen helps users validate customer configurations, investigate billing issues, review contract information, and support operational and audit activities throughout nGenue.

---