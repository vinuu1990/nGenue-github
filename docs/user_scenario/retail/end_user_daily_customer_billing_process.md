# Retail scenario: End user billing generation and invoice regeneration

This scenario demonstrates how to configure a Daily end user and generate billing for commodity charges, recurring fees, and LDC charges. The scenario also demonstrates how to generate invoices, print invoices, and regenerate invoices when usage volumes or pricing change after invoice generation.

The scenario covers the complete transaction lifecycle, including LDC configuration, LDC pool setup, LDC meter type configuration, end user setup, facility creation, meter configuration, daily volume entry, price agreement configuration, recurring fee setup, LDC charge configuration, billing generation, invoice generation, invoice printing, invoice regeneration, and risk management review.

By completing this scenario, users can understand how end user billing is configured, generated, reviewed, printed, and regenerated within the **nGenue** application.

---

## Business process flow

```puml
@startuml

|Configuration|

start

:Configure LDC;

:Configure LDC Pool;

:Configure LDC Meter Type;

:Configure End User;

:Configure End User Address;

:Configure Facility;

:Configure Facility Address;

:Verify Active Meter;

:Create Daily Usage Records;

:Configure Commodity Price Agreement;

:Configure Recurring Fee Agreement;

:Configure LDC Charges;

:Assign Charges to Pool;

:Assign Charges to Rate Class;

|Billing|

:Generate Billing Items;

:Review Billing Items;

:Generate Invoice;

:Print Invoice;

|Invoice Maintenance|

:Reverse Original Billing Items;

:Create Updated Billing Item;

:Generate Updated Billing Items;

:Generate New Invoice;

|Risk Management|

:Review Mark to Market;

:Review Profit and Loss;

:Review Price Exposure;

stop

@enduml
```

---

## Scenario configuration

### Step 1: Configure LDC

Configure the LDC before creating the LDC pool and end user. The LDC is required when configuring the end user record and is later referenced during price agreement setup, LDC charge assignment, billing item generation, invoice generation, invoice regeneration, and billing review activities performed in this scenario.

Screen name: **LDC Configuration**

| Field         | Value                               |
| ------------- | ----------------------------------- |
| LDC Name      | `Direct Connect - AL - ALTN`        |
| LDC Code      | `DCALALTN`                          |
| Supply Region | `AL Supply Region`                  |
| Sales Region  | `nGenue Sales Region`               |
| Business Unit | `Apex Resources Business Unit` |

For additional information, see: **LDC Configuration**

---

### Step 2: Configure LDC pool

Configure the LDC pool before creating the end user. The LDC pool is assigned as the default pool account for the end user and is later referenced when calculating pool-based LDC charges and generating billing items in this scenario.

Screen name: **LDC Pool**

| Field          | Value                             |
| -------------- | --------------------------------- |
| Account Number | `DC-16`                           |
| Account Suffix | `Default AGL Pool`                |
| Description    | `Internal Direct Connect Pool 16` |
| Pool Mgmt UOM  | `Dth-CG`                          |

For additional information, see: [LDC pool](../../ldcs/pool_management/configure_pool_management.md)

---

### Step 3: Configure LDC meter type

Configure the LDC meter type before activating the end user and facility records. The meter type defines the rate class used for customer classification and is later referenced when assigning rate-based LDC charges and calculating billing charges in this scenario.

Screen name: **LDC Meter Type**

Create a meter type record appropriate for the required rate class.

For additional information, see: [LDC meter type](../../ldcs/ldc_meter_types.md)

---

### Step 4: Configure end user

Configure the end user before creating facilities, daily usage records, price agreements, billing items, and invoices. The end user serves as the primary billing entity and is required throughout billing generation, invoice generation, invoice regeneration, and reporting activities performed in this scenario.

Screen name: **End User**

| Field                    | Value                               |
| ------------------------ | ----------------------------------- |
| Name                     | `3M`                                |
| LDC Acct Number          | `020067`                            |
| Primary Rep              | `Templeton, Tad - 14`               |
| CSR                      | `Administrator, System - 999999`    |
| LDC                      | `Direct Connect - AL - ALTN`        |
| Current Rate/Rider       | `Industrial`                        |
| Default Pool Account     | `Internal Direct Connect Pool 16`   |
| Contract Status          | `Awaiting LDC Confirmation`         |
| Acctg Group/Legal Entity | `Apex Resources, LLC`          |
| Business Unit            | `Apex Resources Business Unit` |
| Sales Region             | `nGenue Sales Region`               |
| Default Portfolio        | `BIRMINGHAM Portfolio`              |
| Default Strategy         | `B'ham Retail`                      |

For additional information, see: [End users](../../ldcs/view_endusers_for_ldc.md)

!!! note
    Before billing can be generated, the end user must be placed in **Active** status and all required facility, address, meter, and pricing information must be configured.

---

### Step 5: Configure end user address

Configure the end user address before generating invoices. The address information is used when creating billing records and is later referenced during invoice delivery by email, postal mail, or fax in this scenario.

Screen name: **End User > End User Level Addresses**

| Field              | Value                               |
| ------------------ | ----------------------------------- |
| Contact            | `Accounting`                        |
| Address            | `1400 State Docks Rd; Building #17` |
| City, State        | `Decatur, AL`                       |
| Zip Code           | `35601`                             |
| E-Mail             | `jkwilson@mmm.com`                  |
| Address Applies To | Required                            |
| Delivery Methods   | Required                            |

For additional information, see: [End user addresses](../../getting_started/end_users/add_address.md)

---

### Step 6: Configure facility

Configure the facility before creating meter records and daily usage transactions. The facility is associated with the end user and provides the consumption location used during usage allocation, billing calculations, invoice generation, and invoice regeneration activities in this scenario.

Screen name: **Facility**

| Field         | Value    |
| ------------- | -------- |
| Facility Name | `3M`     |
| LDC Account   | `020067` |

For additional information, see: [Facility](../../facility_management/add_facility.md)

---

### Step 7: Configure facility address

Configure the facility address before billing generation. The facility address identifies the physical service location associated with gas consumption and is later referenced during billing review and invoice distribution activities.

Screen name: **Facility Addresses**

| Field              | Value                               |
| ------------------ | ----------------------------------- |
| Contact            | `Accounting`                        |
| Address            | `1400 State Docks Rd; Building #17` |
| City, State        | `Decatur, AL`                       |
| Zip Code           | `35601`                             |
| E-Mail             | `jkwilson@mmm.com`                  |
| Address Applies To | Required                            |
| Delivery Methods   | Required                            |

For additional information, see: [Facility addresses](../../getting_started/end_users/add_address.md)

---

### Step 8: Verify active meter

Verify the active meter before entering daily usage records. The active meter is required to record facility consumption volumes and is later referenced during commodity billing calculations and invoice generation in this scenario.

Screen name: **Facility > Meter Data**

Ensure that a meter record exists and is configured with **Active** status.

For additional information, see: [Meter data](../../ldcs/ldc_meter_types.md)

---

### Step 9: Create daily usage records

Create daily usage records before generating billing items. The daily usage volumes represent actual customer consumption and are later used to calculate commodity charges, recurring fees, LDC charges, and invoice amounts generated in this scenario.

Screen name: **End User > Daily Volumes**

1. Select `Insert Daily Records for Date Range`.

2. Enter the required calendar month date range.

3. Create daily usage records.

   The daily usage records entered at the end user level are automatically prorated to facilities.

4. To review facility usage _(optional)_:

   * Open the facility record.
   * Select `Open Daily Volumes`.

For additional information, see: [Daily volumes](../../getting_started/end_users/daily_volumes.md#step-3-enter-daily-metered-usage)

---

### Step 10: Configure commodity price agreement

Configure the commodity price agreement before generating billing items. The price agreement defines the commodity pricing methodology applied to daily usage volumes and is later referenced during billing item generation, invoice generation, invoice regeneration, and risk management reporting in this scenario.

Screen name: **End User > Price Agreements**

Create a price agreement with the following configuration:

| Field                | Value                |
| -------------------- | -------------------- |
| Price Agreement Type | `Commodity Pricing`  |
| Pricing Method       | `Tier Index Pricing` |

For additional information, see: [Price agreements](../../getting_started/end_users/daily_price_agreement.md)

---

### Step 11: Configure recurring fee agreement

Configure the recurring fee agreement before generating billing items. The recurring fee agreement defines fixed or variable service charges that are later included in billing item calculations and invoice generation activities performed in this scenario.

Screen name: **End User > Price Agreements**

Create a price agreement with the following configuration:

| Field                | Value                    |
| -------------------- | ------------------------ |
| Price Agreement Type | `Recurring Fee`          |
| Fee Type             | `Variable Recurring Fee` |

---

### Step 12: Configure LDC charges

Configure LDC charges before generating billing items. The charge definitions determine how utility delivery charges are calculated and are later assigned to pools and rate classes that are referenced during billing item generation and invoice processing in this scenario.

Screen name: **LDC Charge Definition**

| Field             | Value        |
| ----------------- | ------------ |
| Charge Name       | `Apex charge` |
| Effective From    | `06/01/2024` |
| Effective Through | `06/30/2024` |
| Charge Type       | `Flat Fee`   |
| Limitation Type   | `No Limit`   |
| Charge Applies To | `Pool`       |
| Charge Period     | `Daily`      |
| Tiering Level     | `None`       |
| Charge Amount     | `$5.60`      |

For additional information, see: [LDC charge definition](../../ldcs/charge_definition.md)

---

### Step 13: Assign LDC charges to pool

Assign the configured LDC charge to the pool before generating billing items. The pool assignment determines which pool-based LDC charges are applied during billing calculations for the end user and are later included in invoice generation activities performed in this scenario.

Screen name: **LDC Pool**

1. Select the configured pool.

   | Field             | Value        |
   | ----------------- | ------------ |
   | Account Number    | `DC-16` |
   | Description       | `Internal Direct Connect Pool 16` |

2. Select `View or Assign LDC Charges to this Pool`.

3. Assign `Apex charge`.

---

### Step 14: Assign LDC charges to rate class

Assign the configured LDC charge to the rate class before generating billing items. The rate class assignment determines which rate-based LDC charges are applied during billing calculations and are later included in invoice generation activities performed in this scenario.

Screen name: **LDC Rate Class**

1. Select the configured rate class.

2. Select `Assign LDC Charges to this Tariff`.

3. Assign `Apex charge`.

---

## Transaction execution

### Step 15: Generate billing items

Generate billing items after all usage, pricing, recurring fee, and LDC charge configurations are complete. Billing item generation consolidates commodity charges, recurring fees, pool-based LDC charges, and rate-based LDC charges into invoice-ready records that are later used during invoice generation and billing review activities in this scenario.

Screen name: **Generate Billing Items**

| Field                  | Value                        |
| ---------------------- | ---------------------------- |
| Current Delivery Month | `JUN 2024`                   |
| LDC                    | `Direct Connect - AL - ALTN` |
| End User               | `3M`                         |
| Batch                  | `Configured Local Path`      |
| Billing Items          | Required                     |

1. Select the required billing item types.
2. To generate commodity and recurring fee charges, select the appropriate billing item options.
3. To generate LDC charges, enable:

   - Pool Based Charges
   - Rate Based Charges

4. Select `Generate`.

5. After successful generation, select `Review`.

   !!! note
      - To generate LDC charges, enable both **Pool Based Charges** and **Rate Based Charges** before generating billing items. </br>
      - If billing items are not generated successfully, select `Error Log` to review processing errors. </br>
      - The facility effective date must fall within the selected billing period.

For additional information, see: [Generate billing items](../../prospect_quote_engine/billing_configuration.md#step-4-generate-billing-items)

---

### Step 16: Review billing items

Review billing items after generation and before invoice creation. Billing item review validates usage volumes, pricing, recurring fees, and LDC charges before they are converted into customer invoices.

Screen name: **Review Invoice Item Batch Details**

Verify that:

* Billing items exist.
* Invoice Number equals `0`.
* Pricing and volume details are correct.

After validation is complete, proceed to invoice generation.

---

### Step 17: Generate invoice

Generate invoices after billing items have been reviewed and validated. Invoice generation converts the calculated billing items into customer invoice records that can be reviewed, printed, distributed, and regenerated if pricing or volume changes occur later in this scenario.

Screen name: **Generate Invoices**

| Field               | Value                                |
| ------------------- | ------------------------------------ |
| Delivery Month-Year | `JUN 2024`                           |
| Single LDC          | `Direct Connect - AL - ALTN`         |
| Single End User     | `3M`                                 |
| Invoice Option      | `Invoices This Month's Items Only`   |
| Customer Selection  | `Generate Non-Budget Bill Customers` |

1. Select `Validation`.
2. Review validation results.
3. Select `Generate Invoices`.
4. Review generated invoice records.

#### Invoice calculations

##### Commodity charge

| Field  | Value   |
| ------ | ------- |
| Volume | `4514`  |
| Price  | `$3.24` |

Calculation:

```text
Total Amount = Volume × Price
Total Amount = 4514 × 3.24
Total Amount = $14,625.36
```

##### Recurring fee

| Field  | Value     |
| ------ | --------- |
| Volume | `500`     |
| Price  | `$2.9557` |

Calculation:

```text
Total Amount = Volume × Price
Total Amount = 500 × 2.9557
Total Amount = $1,477.85
```

---

### Step 18: Print invoice

Print the invoice after invoice generation is complete. Invoice printing provides a customer-facing document containing all billing items generated during the billing process.

Screen name: **Print Invoices**

| Field          | Value                    |
| -------------- | ------------------------ |
| Invoice Number | Generated Invoice Number |

1. Enter the invoice number.
2. Select `Display Invoice List That Will Print`.
3. Locate the invoice record.
4. Right-click the invoice record.
5. Select:

   `Printing → Preview Selected Item`

The invoice preview appears and can be reviewed before printing or distribution.

---

## Invoice regeneration

### Step 19: Reverse original billing items

Reverse previously generated billing items before creating updated invoice records. The reversal process offsets previously invoiced charges and ensures that revised billing calculations can be generated accurately when pricing or volume changes occur in this scenario.

Screen name: **Review Invoice Item Batch Details**

1. Select the original billing item.
2. Select the record.
3. Right-click the record.
4. Select:
   
   `Reversals → Reverse Selected Item`

The system creates a reversal transaction for the original invoice item.

---

### Step 20: Create updated billing item

Create a new billing item using revised pricing or volume information. The updated billing item replaces the original billing calculation and is later included in the regenerated invoice.

Screen name: **Input Billing Item Details**

| Field             | Value                        |
| ----------------- | ---------------------------- |
| LDC               | `Direct Connect - AL - ALTN` |
| End User          | `3M`                         |
| Facility          | `3M`                         |
| Month-Year        | `JUN 2024`                   |
| Metering Interval | `06/01/2024 - 06/30/2024`    |
| Invoice Item Type | `PMA`                        |
| MMBTU             | `4514`                       |
| Per MMBTU         | `2.6`                        |
| Line Description  | `PMA`                        |

Select `Save This Invoice Item`.

A new PMA billing item is created using the updated pricing information.

---

### Step 21: Generate updated invoice

Generate a new invoice after reversal and updated billing item creation are complete. Invoice regeneration combines reversal records and revised billing items to produce an updated invoice reflecting the latest pricing information.

Screen name: **Generate Invoices**

Use the same invoice generation parameters used previously.

1. Select `Validation`.
2. Select `Generate Invoices`.
3. Review the regenerated invoice.

The regenerated invoice includes a reversal billing item, a recurring fee billing item, an updated PMA billing item, and a new invoice number.

#### Updated invoice calculations

##### Reversal line item

```text
Total Amount = -(4514 × 3.24)
Total Amount = -$14,625.36
```

##### Recurring fee

```text
Total Amount = 500 × 2.9557
Total Amount = $1,477.85
```

##### Updated PMA charge

```text
Total Amount = 4514 × 2.60
Total Amount = $11,736.40
```

---

## Risk management

### Step 22: Review mark to market

Review Mark to Market after billing generation and invoice processing are complete. The report uses commodity pricing information and billing activity to evaluate market exposure and the financial impact of customer pricing agreements created in this scenario.

Screen name: **Mark To Market**

Review the applicable commodity pricing positions, market valuations, and customer exposure information.

<!-- For additional information, see: [Mark to market](../../etrm/configure_mark_to_market.md) -->

---

### Step 23: Review profit and loss

Review profit and loss after billing and invoice generation are complete. The report uses customer billing activity and pricing information to analyze revenue, commodity costs, and margin performance associated with the end user configured in this scenario.

Screen name: **Profit and Loss**

Review the applicable revenue, commodity costs, gross margin, and customer profitability information.

For additional information, see: [Profit and loss](../../etrm/review_profit_loss.md)

---

### Step 24: Review price exposure

Review price exposure after invoice generation is complete. The report uses commodity pricing agreements and market index information to evaluate exposure resulting from index-priced customer contracts configured in this scenario.

Screen name: **Price Exposure**

Review the applicable index exposure, open positions, market risk, and future pricing impact information.

For additional information, see: [Price exposure](../../etrm/review_price_exposure.md)

---

<!-- ## Scenario outcome

After completing this scenario:

* An LDC is configured.
* An LDC pool is configured.
* An end user and facility are created.
* Daily usage records are entered.
* Commodity pricing agreements are configured.
* Recurring fee agreements are configured.
* LDC charges are configured and assigned.
* Billing items are generated.
* Invoices are generated and reviewed.
* Invoices are printed.
* Billing items can be reversed and regenerated when pricing changes.
* Updated invoices reflect revised pricing and usage information.
* Risk management reports can be reviewed for exposure analysis. -->


## Summary

This scenario demonstrated how to configure an end user and generate billing using commodity pricing, recurring fees, and LDC charges.

By completing this scenario, users can understand how to configure LDCs, pools, end users, facilities, usage records, pricing agreements, LDC charges, billing items, invoice generation, invoice regeneration, invoice printing, and risk management reporting within the **nGenue** application.
