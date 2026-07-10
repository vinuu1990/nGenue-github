# Configure daily price agreements

Energy markets can experience significant short-term price fluctuations due to weather conditions, supply constraints, market volatility, or customer-specific business requirements. In these situations, organizations may need to apply a temporary price that differs from the customer's standard contract pricing without modifying the underlying long-term agreement.

A daily price agreement allows users to configure a customer-specific price that applies for a single day or a limited period. Unlike standard price agreements, which define long-term pricing structures, or master agreements, which establish the contractual relationship between parties, a daily price agreement acts as a temporary pricing override. When an active daily price agreement exists, the billing system automatically applies the daily rate for the specified period, ensuring accurate billing and pricing consistency.

The **Daily End User Pricing Agreement** screen allows users to create, manage, search, and maintain daily pricing agreements and associated pricing tiers for end users.

---

## Business benefits

Using the **Daily End User Pricing Agreement** screen helps organizations:

- Respond quickly to short-term market price fluctuations.
- Configure customer-specific pricing without modifying long-term contracts.
- Support temporary promotional pricing programs.
- Improve billing accuracy for short-term pricing adjustments.
- Maintain visibility into daily pricing changes and history.
- Simplify management of pricing overrides and exceptions.
- Ensure pricing consistency across billing and reporting processes.

---

## Prerequisites

Before working on the **Daily End User Pricing Agreement** screen, ensure that:

- You have permission to add or modify records in the **Daily End User Pricing Agreement** screen.
- Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
- The required [LDC](../../ldcs/ldcs_configure.md), [end User](./create_end_user.md), and [facility](../../facility_management/add_facility.md) records are configured.
- The end user has an active pricing configuration.
- The required contract and pricing information is available before creating a daily price agreement.

---

## Procedure to configure daily price agreements

### Step 1: Access the Daily End User Pricing Agreement screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *end user configuration* in the search bar.
4. Double-click `End User Configuration` from the search results to open the screen.

      ![create_end_user_1](../images/create_end_user_1.png)

2. Click the `Daily Pricing Agreement` icon.

     ![price_agreement_icon](./images/daily_price_agreement_1.png)

3. The **Daily End User Pricing Agreement** screen contains the following sections:

     - **Price Agreement Query**: Allows users to search, filter, and load existing daily price agreements.
     - **Price Agreement Records**: Allows users to create, review, and maintain daily price agreements and pricing tiers.

          ![daily_agreement_screen](./images/daily_price_agreement_2.png)

---

### Step 2: Search for existing daily price agreements

1. In the **Price Agreement Query** section, enter the required search criteria.

     | Field | Description |
     | --- | --- |
     | Agreements Dated From (And To) | Select the date range used to search for agreements based on their effective start and end dates. |
     | LDC (Required) | Select the Local Distribution Company associated with the agreement. |
     | End User (Active Only) | Select the active end user associated with the agreement. |
     | Copy Pricing To | Select the date to which the selected pricing information will be copied. |
     | Sort By | Select the field used to sort the results. Options may include **End User** or **Date**. |

2. Click `Load Price Agreement Data` to retrieve matching agreement records.

     ![daily_price_agreement_query](./images/daily_price_agreement_3.png)

---

### Step 3: Review price agreement records

1. After loading agreement data, review the records displayed in the **Price Agreement Records** section.

2. The **Price Agreement Records** section displays the following information:

     | Field | Description |
     | --- | --- |
     | End User ID | Displays the unique identifier assigned to the end user associated with the agreement. |
     | End User | Displays the name of the end user receiving the pricing agreement. |
     | Account | Displays the billing account associated with the agreement. |
     | LDC | Displays the Local Distribution Company associated with the agreement. |
     | Start Date | Displays the date on which the agreement becomes effective. |
     | End Date | Displays the date on which the agreement expires. |
     | Contract Quantity | Displays the contracted volume associated with the agreement. |
     | Contract # | Displays the contract number associated with the agreement. |
     | Contract MDQ | Displays the maximum daily quantity defined by the contract. |
     | Last Updated | Displays the date and time of the most recent update. |
     | Updated By | Displays the user who last modified the agreement. |
     | Price ID | Displays the unique identifier assigned to the pricing agreement. |

3. Review the agreement information before creating or modifying pricing tiers.

     ![daily_price_agreement_records](./images/daily_price_agreement_4.png)

---

### Step 4: Review price agreement tiers

1. Select the required agreement record.

2. Review the pricing tiers associated with the selected agreement.

3. The **Price Agreement Tiers** section displays the following information:

     | Field | Description |
     | --- | --- |
     | Mo-Year | Displays the month and year associated with the pricing tier. |
     | Start Date | Displays the effective start date of the pricing tier. |
     | End Date | Displays the effective end date of the pricing tier. |
     | Tier | Displays the tier level associated with the pricing structure. |
     | Price Method | Displays the pricing methodology used for the selected tier. |
     | Description | Displays notes or additional information associated with the tier. |
     | Fixed Volume | Displays the volume covered by the fixed-price arrangement. |
     | Fixed Price | Displays the fixed price assigned to the tier. |
     | Commodity Index | Displays the market index used for index-based pricing calculations. |
     | Adder | Displays any additional charge added to the base commodity price. |
     | All In Price | Displays the total effective price including index values, adders, and adjustments. |
     | Enable Details | Indicates whether detailed pricing information is available for the selected tier. |
     | Market Tier ID | Displays the system-generated identifier assigned to the pricing tier. |
     | Price ID | Displays the identifier linking the tier to the parent price agreement. |
     | Lock In Date | Displays the date on which the price was locked. |
     | Commodity Fix Price Date | Displays the date on which the commodity portion of the pricing was finalized. |

4. Use the available options to add, modify, save, or delete pricing tiers as required.

---

### Step 5: Create a daily price agreement

1. Click the `Add A Price Agreement Record` icon.

2. The system opens the **Price Agreement** screen.

3. Configure the agreement information and pricing details.

4. Select the appropriate default metering interval for the end user.

5. Save the agreement record.

     For detailed configuration instructions, refer to the [Add Price Agreement](../end_users/add_price_agreement.md) article.

---

### Step 6: Lock a daily price agreement

1. Select the required pricing tier.

2. Click the `Lock On A Fixed Price` icon.

3. The system opens the **Lock Price Agreement** screen.

4. Complete the lock pricing process.

5. Save the changes.

     For detailed instructions, refer to the [Lock and Liquidation](../../prospect_quote_engine/lock_liquidation.md) article.

---

## Available icons

The following icons are available in the **Daily End User Pricing Agreement** screen:

| Icon | Description |
| --- | --- |
| ![alt text](../../getting_started/images/icons/add_record_icon.png) | Add a price agreement record. |
| ![alt text](../../getting_started/images/icons/edit_record_icon.png) | Edit the selected price agreement record. |
| ![alt text](../../getting_started/images/icons/save_icon.png) | Save changes to the current price agreement record. |
| ![alt text](../../getting_started/images/icons/edit_current_icon.png) | Cancel changes made to the current price agreement record. |
| ![alt text](../../getting_started/images/icons/delete_icon.png) | Delete the selected price agreement record. |
| ![alt text](./images/icons/daily_price_agreement_5.png) | Lock the selected agreement on a fixed price. |

---

## Key points

- Daily price agreements provide temporary pricing overrides for specific customers.
- Daily pricing takes precedence over standard pricing agreements during the effective period.
- Pricing tiers support both fixed-price and index-based pricing structures.
- Locking a price agreement secures the selected price for billing purposes.
- Daily pricing adjustments help organizations respond quickly to market conditions.
- Agreement records and pricing tiers are maintained independently from long-term contract pricing.

---

## Summary

The **Daily End User Pricing Agreement** screen enables organizations to configure temporary customer-specific pricing without modifying existing contract structures. By managing daily pricing agreements and pricing tiers, users can respond to changing market conditions, support short-term pricing strategies, maintain billing accuracy, and ensure that the correct pricing is applied throughout the agreement's effective period.

---