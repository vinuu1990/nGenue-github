# Retail scenario: Monthly end user billing

This scenario demonstrates how to configure a monthly end user under a Local Distribution Company (LDC) and generate billing based on monthly gas consumption. The scenario includes LDC configuration, LDC pool setup, LDC charge configuration, rate class configuration, end user and facility setup, monthly pricing agreements, monthly usage entry, billing generation, invoice generation, invoice printing, and risk management reporting.

The billing process calculates commodity charges and applicable LDC distribution charges based on the configured pricing agreement, monthly usage, and LDC charge definitions.

By completing this scenario, you can understand how monthly retail customers are configured, billed, invoiced, and reviewed within the **nGenue** application.

<!-- Demo line -->

---

## Business process flow

```puml
@startuml

|Configuration|

start

:Configure LDC;

:Configure LDC Pool;

:Configure LDC Charge Definition;

:Configure LDC Rate Class;

:Create End User;

:Configure End User Address;

:Create Facility;

:Configure Facility Address;

:Configure Active Meter;

:Activate Facility;

:Activate End User;

:Create Monthly Price Agreement;

:Configure Pricing Tier;

:Enter Monthly Usage;

|Billing|

:Generate Billing Items;

:Generate Invoice;

:Print Invoice;

|Risk Management|

:Review Mark to Market;

:Review Profit and Loss;

:Review Price Exposure;

stop

@enduml
```

---

## Step 1: Configure LDC

Configure the LDC before creating the LDC pool, rate class, and end user. The LDC acts as the core distribution entity and is required when creating the end user, assigning rate classes, and linking pool accounts. It is also referenced during billing item generation and invoice creation to determine applicable distribution charges and billing rules.

Screen name: **LDC Configuration**

| Field         | Value                              |
| ------------- | ---------------------------------- |
| LDC Name      | `TW Natural Gas Distribution`         |
| LDC Code      | `TW-NG`                               |
| Supply Region | `TW Supply Region`                 |
| Sales Region  | `TW Sales Area`       |
| Business Unit | `TW-BU`            |

![ldc configuration](../retail/images/ldc_configuration.png)

For additional information, see: [LDC Configuration](../../ldcs/ldcs_configure.md)

---

## Step 2: Configure LDC pool

Configure the LDC pool before creating the end user. The LDC pool defines pooling structure, billing defaults, and account-level configurations. It is required during end user setup as the default pool account and is later used during monthly billing to apply pool-level pricing rules and LDC charges.

Screen name: **LDC Pool**

### General

| Field          | Value    |
| -------------- | -------- |
| Account Number | `TW10001`  |
| Account Suffix | `01`  |
| Description    | `10001 Pool`  |
| Pool Mgmt UOM  | `CG-Dth` |

![ldc pool](../retail/images/ldc_pool_pooling_rules.png)

### Default Values

| Field                           | Value                              |
| ------------------------------- | ---------------------------------- |
| Bill Format                     | `Formatv19 A-Simple List by Name`  |
| Customer Service Representative | `Administrator, System - 999999`   |
| Initial Contract Status         | `Enrollment Complete`              |
| Meter Read Interval             | `Calendar Monthly`                 |
| Weather Zone                    | `TW-Weather Zone`                 |
| Accounting Group / Legal Entity | `TW-Legal Entity`             |
| Business Unit                   | `TW-BU` |

![ldc_pool](../retail/images/ldc_pool_default_values.png)

### Billing Rules

| Field                                         | Value                |
| --------------------------------------------- | -------------------- |
| Pricing Agreements for Members are Applied To | `City Gate Delivery` |

![ldc pool](../retail/images/ldc_pool_billing_rules.png)

For additional information, see: [LDC Pool](../../ldcs/pool_management/configure_pool_management.md)

---

## Step 3: Configure LDC charge definition

Configure the LDC charge definition before assigning charges to the LDC rate class. The charge definition determines how distribution charges are calculated and is required when assigning charges to rate classes or pools. These charges are automatically applied during billing item generation based on usage and pricing agreements.

Screen name: **LDC Charge Definition**

| Field             | Value                         |
| ----------------- | ----------------------------- |
| Charge Name       | `CGO Charge`                  |
| Effective From    | `01/01/2025`                  |
| Effective Through | `12/31/2025`                  |
| Charge Type       | `Multiplied Times a Variable` |
| Limitation Type   | `No Limit`                    |
| Charge Applies To | `Pool`                        |
| Charge Period     | `Monthly`                     |
| Tiering Level     | `2 Tiers`                     |

Configure the monthly charge:

| Field          | Value       |
| -------------- | ----------- |
| Monthly Charge | `30.000000` |

![ldc_charge_definition](../retail/images/ldc_charge_definition.png)

![ldc_charge_definition_1](../retail/images/ldc_charge_definition_1.png)

For additional information, see: [LDC Charge Definition](../../ldcs/charge_definition.md)

---

## Step 4: Configure LDC rate class

Configure the LDC rate class before creating the end user. The rate class defines the billing structure and pricing applicability for customers. It is required during end user creation to assign the correct rate rider and is later used during billing calculations to determine applicable charges and pricing logic.

Screen name: **LDC Rate Configuration**

| Field | Value                   |
| ----- | ----------------------- |
| Name  | `Commercial/Industrial` |

Additional configuration:

* Configure **POR** so it can be used as the pricing product.
* Assign the **CGO Charge** charge definition to the rate class.

   ![ldc_charge_rate_class](../retail/images/ldc_pool_rate_class.png)

For additional information, see: [LDC Rate Class](../../ldcs//ldcs_rider/configure_ldcs_riders.md#step-2-create-a-rate-rider)

---

## Step 5: Configure end user

Configure the end user before creating facilities, price agreements, monthly usage, and billing records. The end user represents the customer being billed and requires configuration of legal entity, business unit, portfolio, rate class, and pool account. These details are used during price agreement creation, billing calculations, invoice generation, and reporting.

Screen name: **End User Configuration**

| Field                | Value                              |
| -------------------- | ---------------------------------- |
| Name                 | `TW Properties LLC`               |
| End User Account     | `20391498-001`                     |
| Primary Rep          | `Mcmillen, Justin - 21`                 |
| Consultant           | `Kinect Energy`                    |
| Legal Entity         | `TW-Legal Entity`             |
| Business Unit        | `TW-BU` |
| Sales Region         | `TW-SalesArea`                  |
| Default Portfolio    | `TW-Portfolio` |
| Rate Rider           | `Commercial/Industrial`            |
| Default Pool Account | `7853`                            |

### Configure end user address

Configure the end user address before activating the customer. The address information is required for invoice delivery and communication and is later used during invoice generation and printing.

Select **End User Level Addresses**.

| Field              | Value                                               |
| ------------------ | --------------------------------------------------- |
| Contact            | `ACCOUNTS PAYABLE`                                  |
| Address            | `Block 123, Flat 12345, WESTLAKE, CG, WESTLAKE`     |
| Address Applies To | `Facility Contact, Gas Usage Contact, Agency Bills` |
| Delivery Methods   | `Postal Service`                                    |

![ldc_charge_rate_class](../retail/images/ldc_pool_end_user.png)

For additional information, see: [End User](../../getting_started/end_users/navigate.md)

---

## Step 6: Configure facility

Configure the facility before entering monthly usage and activating the customer. The facility represents the physical consumption location and is required for meter setup and usage tracking. It is later used during monthly usage entry, billing calculations, and invoice generation.

Screen name: **Facility**

### General

| Field           | Value                   |
| --------------- | ----------------------- |
| Facility Name   | `26185 CENTER RIDGE RD` |
| Pool Start Date | `01/01/2025`            |
| Pool End Date   | `12/31/2025`            |

### Physical address

| Field          | Value                                |
| -------------- | ------------------------------------ |
| Street Address | `Block 123, Flat 12345, Test Valley` |
| City           | `Westlake`                           |
| State          | `CG`                                 |
| ZIP Code       | `44145`                              |
| County         | `Cuyahoga`                           |

### Profile

| Field             | Value              |
| ----------------- | ------------------ |
| Weather Zone      | `TW-Weather Zone` |
| Metering Interval | `Cycle Monthly`    |

### Active meter

Configure the meter before entering monthly usage. The active meter is required to capture consumption data and is later used to calculate commodity charges during billing.

| Field        | Value                   |
| ------------ | ----------------------- |
| Name         | `26185 CENTER RIDGE RD` |
| Meter Number | `20391498-001`          |
| Status       | `Active`                |
| Meter Type   | `C/I`                   |

### Facility address

Select **Facility Addresses**.

| Field              | Value                                               |
| ------------------ | --------------------------------------------------- |
| Contact            | `ACCOUNTS PAYABLE`                                  |
| Address            | `Block 123, Flat 12345, WESTLAKE, CG, WESTLAKE`     |
| Address Applies To | `Facility Contact, Gas Usage Contact, Agency Bills` |
| Delivery Methods   | `Postal Service`                                    |

!!! note
    This scenario uses existing contacts when configuring the facility address.

<!-- *Add Facility screenshots.* -->
<!-- For additional information, see: [Facility](../) -->

---

## Step 7: Activate facility and end user

Activate the facility before activating the end user. Activation is required to make the facility available for usage entry and to enable the end user for billing. Without activation, monthly usage cannot be recorded and billing items or invoices cannot be generated.

### Activate facility

Screen name: **Facility**

| Field          | Value        |
| -------------- | ------------ |
| Toggle         | `ON`         |
| Status         | `Active`     |
| Effective Date | `01/01/2025` |

### Activate end user

Screen name: **End User**

| Field  | Value |
| ------ | ----- |
| Toggle | `ON`  |

After activation:

* The facility is available for monthly usage entry.
* The end user becomes eligible for billing.
* Monthly price agreements can be applied.
* Billing items and invoices can be generated later in this scenario.

For additional information, see: [End User](../../getting_started/end_users/navigate.md)

## Transaction execution

### Step 8: Configure price agreement

Configure the price agreement before entering monthly usage and generating billing. The price agreement defines how the end user's commodity charges are calculated. It references the business unit, portfolio, strategy, and pricing methodology, which are later used during billing item generation and invoice calculations.

Screen name: **End User > Price Agreements**

#### Price agreement

| Field                   | Value                              |
| ----------------------- | ---------------------------------- |
| Apply Term To           | `Cycle Monthly`                    |
| Business Unit           | `TW-BU` |
| Portfolio               | `TW-Portfolio` |
| Strategy                | `TW-Portfolio` |
| UOM                     | `CG Dth`                           |
| Monthly Contract Volume | `4000`                             |

*Add Price Agreement screenshot.*

#### Configure pricing tier

Configure the pricing tier after creating the price agreement. The pricing tier defines how commodity pricing is calculated based on contract volume and is later referenced during billing generation to calculate commodity charges.

Screen name: **Pricing Tier**

| Field                  | Value                            |
| ---------------------- | -------------------------------- |
| Price Methodology      | `Fixed Price, % of Contract Qty` |
| Derived Volume From    | `Percentage of Contract Qty`     |
| % of Contract Quantity | `100`                            |
| Fixed Price            | `2.00000`                        |
| Simple Adder           | `1.00000`                        |

After the pricing tier is created successfully, it is automatically associated with the price agreement and is used during monthly billing calculations.

<!-- *Add Pricing Tier screenshot.* -->

<!-- For additional information, see: [Price Agreements] -->

---

### Step 9: Create monthly usage

Create monthly usage after the facility, meter, and price agreement are configured. Monthly usage represents the customer's actual gas consumption and is required to calculate commodity charges during billing generation.

Screen name: **End User > Monthly Volumes**

| Field          | Value                   |
| -------------- | ----------------------- |
| Facility       | `26185 CENTER RIDGE RD` |
| Cycle Month    | `JUN 2025`              |
| Start Date     | `06/01/2025`            |
| End Date       | `06/30/2025`            |
| Volume         | `5000.00`               |
| UOM            | `MCF-BT`                |
| Converted UOM  | `CG Dth`                |
| Source         | `Volume to Invoice`     |
| Billing Status | `Ready to Bill`         |

1. Select the active facility.
2. Select the required cycle month.
3. Enter the monthly usage.
4. Save the record.

   After the monthly usage is recorded, the usage becomes available for billing item generation.

<!-- *Add Monthly Volumes screenshot.*

For additional information, see: **Monthly Volumes** -->

---

### Step 10: Generate billing items

Generate billing items after monthly usage, pricing agreements, and LDC charge configurations are complete. Billing generation combines commodity pricing, monthly usage, and applicable LDC charges to create invoice-ready billing records.

Screen name: **Generate Billing Items**

| Field                  | Value                |
| ---------------------- | -------------------- |
| Current Delivery Month | `JUN 2025`           |
| End User               | `TW Properties LLC` |
| Batch                  | `2121`               |

1. Select `Current Month Deliveries`.
2. Select `Generate`.
3. Wait for the billing process to complete.
4. Select `Review`.

   The generated billing records can now be reviewed before invoice generation.

<!-- *Add Generate Billing Items screenshot.*

For additional information, see: **Generate Billing Items** -->

---

### Step 11: Review billing items

Review billing items before generating invoices. Reviewing the billing items validates that monthly usage, commodity pricing, and applicable LDC charges have been calculated correctly before customer invoices are created.

Screen name: **Review Invoice Item Batch Details**

Verify the following:

* Commodity charges are generated.
* LDC distribution charges are generated.
* Monthly usage is correct.
* Pricing reflects the configured price agreement.
* Invoice Number is `0`.

After validation is complete, proceed to invoice generation.

<!-- *Add Review Billing Items screenshot.* -->

---

### Step 12: Generate invoice

Generate invoices after billing items have been reviewed successfully. Invoice generation converts billing items into customer invoices that can be reviewed, printed, and distributed.

Screen name: **Generate Invoices**

| Field                    | Value                  |
| ------------------------ | ---------------------- |
| Select Single LDC        | `TW Natural Gas Distribution` |
| Delivery Month-Year      | `JUN 2025`             |
| Select a Single End User | `TW Properties LLC`   |

1. Select `Validation`.

   Review the validation statistics to ensure that no processing errors exist.

2. Select `Generate Invoices`.
3. Review the generated invoice in **Review Invoice Item Batch Details**.

The generated invoice includes all commodity charges and applicable LDC distribution charges calculated during billing generation.

<!-- *Add Generate Invoices screenshot.*

For additional information, see: **Generate Invoices** -->

---

### Step 13: Print invoice

Print the invoice after invoice generation is complete. Invoice printing produces the customer-facing billing document that includes commodity charges, LDC charges, and usage details calculated during the billing process.

Screen name: **Print Invoices**

| Field                    | Value                  |
| ------------------------ | ---------------------- |
| Select Single LDC        | `TW Natural Gas Distribution` |
| Delivery Month-Year      | `JUN 2025`             |
| Select a Single End User | `TW Properties LLC`   |

1. Select `Display Invoice List That Will Print`.
2. Review the invoice list.
3. Right-click the invoice record.
4. Select:

   `Printing → Preview Selected Item`

The invoice preview is displayed and is ready for printing or distribution.

- *Add Print Invoice screenshot.*
- *Add Invoice Preview screenshot.*

For additional information, see: **Print Invoices**

## Risk management

### Step 14: Review mark to market

Review Mark to Market after invoice generation is complete. The report uses the commodity pricing agreements, monthly usage, and billing information created in this scenario to evaluate the financial impact of the end user's contract and identify exposure to market price movements.

Screen name: **Mark to Market**

Review the report using the applicable reporting period and pricing information for the monthly customer.

The report enables you to:

* Review the current market value of the end user's pricing agreement.
* Compare contract pricing with current market prices.
* Analyze unrealized gains or losses.
* Validate the financial impact of commodity pricing for the generated billing period.

<!-- *Add Mark to Market screenshot.*

For additional information, see: **Mark to Market** -->

---

### Step 15: Review profit and loss

Review the Profit and Loss report after billing and invoice generation are complete. The report uses the pricing agreement, monthly usage, billing records, and invoice information created in this scenario to analyze customer profitability.

Screen name: **Profit and Loss**

Review the report using the applicable delivery month and reporting period.

The report enables you to:

* Review commodity revenue.
* Review distribution charges.
* Analyze customer margins.
* Compare billed revenue against commodity costs.
* Evaluate the profitability of the monthly retail customer.

<!-- *Add Profit and Loss screenshot.*

For additional information, see: **Profit and Loss** -->

---

### Step 16: Review price exposure

Review Price Exposure after invoice generation is complete. The report uses commodity pricing information and customer contracts to evaluate financial exposure resulting from market price fluctuations. Although this scenario uses fixed pricing, the report provides visibility into pricing exposure and is particularly useful when managing index-priced agreements.

Screen name: **Price Exposure**

Review the report using the applicable reporting period.

The report enables you to:

* Review commodity price exposure.
* Analyze open pricing positions.
* Evaluate future pricing risks.
* Monitor exposure associated with retail customer contracts.

<!-- *Add Price Exposure screenshot.*

For additional information, see: **Price Exposure** -->

---

## Scenario outcome

After completing this scenario:

* A Local Distribution Company (LDC) is configured.
* An LDC pool is configured with billing rules and default values.
* Monthly LDC charge definitions are configured.
* An LDC rate class is configured and associated with the applicable charges.
* A monthly end user is created.
* End user and facility addresses are configured.
* A facility and active meter are configured.
* The facility and end user are activated.
* A monthly commodity price agreement and pricing tier are configured.
* Monthly gas usage is recorded.
* Billing items are generated using commodity pricing and applicable LDC distribution charges.
* Customer invoices are generated and printed.
* Mark to Market, Profit and Loss, and Price Exposure reports can be reviewed to validate billing results and analyze financial performance.

---

## Summary

This scenario demonstrated how to configure and bill a monthly retail customer from initial LDC setup through invoice generation.

By completing this scenario, you can understand how to configure LDCs, pools, rate classes, end users, facilities, monthly pricing agreements, monthly usage records, billing items, invoices, and financial reporting within the **nGenue** application. The scenario also demonstrates how the configured customer, pricing agreements, and usage records are referenced throughout the billing lifecycle to generate accurate invoices and support financial and risk management analysis.

