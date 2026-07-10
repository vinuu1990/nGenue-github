# Create a quote

A quote represents the pricing offer generated for a prospect based on configured LDC pricing products, volumes, and contract terms.

It is created after the prospect record is configured and is used to define pricing, contract duration, and applicable components for the customer.

---

## Prerequisites

Before creating a quote, ensure that:

- Prospect record is created.  
- LDC pricing product is configured.  
- Historical usage or estimated volumes are available.  

---

## Procedure to create a quote

### Step 1: Access the Quotes tab

1. Log in to **nGenue**.  
2. Click the `Search` icon.  
3. Enter *Prospect Quote* in the search bar.  
4. Select `Prospect Quote Engine`. 
5. Go to the **Quotes** tab.

---

### Step 2: Generate a quote

1. Fill in the below details to create a new quote in the **Quotes** tab.

    | Fields | Description |
    |--------|-------------|
    | Pricing Product(s) to compare | Select the LDC pricing product configured earlier. This determines the pricing logic applied to the quote. |
    | Est Flow Month | Select the expected gas flow start month. This is used in pricing calculations. |
    | Terms to Offer | Enter contract duration in months (for example, 12, 18, 24). Multiple terms can be provided. |
    | Quote Expires | Select the expiration date and time for the quote. After this, the quote becomes invalid. |
    | Quote Version | Select the required quote version from the dropdown list. <br> 1. **Prospect Quote**: Generates a pricing quote for a prospect using configured pricing components and contract terms.</br> <br> **Prospect NYMEX Quote**: Generates a prospect quote that references NYMEX market prices as the basis for commodity pricing. <br>  |
    | Quote UOM | Select the unit of measure (for example, CG Dth). |
    | Prices Include Commission and Broker Fees | Enable this option to include commissions and broker fees in the quote price. |

2. Click `View Current Rates` to preview pricing based on selected inputs.  
3. Click `New Quote` to generate the quote.  

---

### Step 3: Review generated quote

When you click `New Quote`, the **Customize Quote** screen is displayed. This screen allows you to review monthly pricing and apply overrides before finalizing the quote.

The number of months displayed in this screen depends on the value entered in `Terms to Offer` in the **Prospect Quote Engine** screen. For example, if `12` is selected, pricing details are shown for 12 months.

Each month’s pricing is calculated based on the LDC pricing components configured in the pricing product.

1. Review the summary section under **XX Month WACOG**.  
2. Verify `Est Vol`, `Amount`, and `Original` values.  

    - **Est Vol**: Displays estimated volume used for each month in pricing calculation.  
    - **Amount**: Displays calculated WACOG price based on all pricing components.  
    - **Original**: Displays system-calculated price before any overrides.  

3. Enter value in the `Override` field if pricing adjustments are required.  
4. Enter `Rate Code` if applicable.  
5. Select `Apply to Component` if the override should apply to a specific pricing component. If **Allow Override** is enabled in pricing product, such components appear in the dropdown.  
6. Enter `Note` to document the reason for override.  
7. Click `Distribute WACOG across the Months` to distribute the overridden price across all months while maintaining the updated WACOG value.  

8. In the **Customize Quote Price Components** section:

    - Pricing is displayed month-wise and component-wise.  
    - Each component contributes to the final WACOG value.  
    - Override values can also be applied at the component level.    

    #### Components calculation with examples

    | Components | Amount calculation | Example |
    |-----------|-------------------|---------|
    | Fixed Fee | Amount = sum of all fixed fee of each month / sum of contractual volumes | If monthly fixed fee = 10 for 12 months → total = 120. If total contractual volume = 1200 → Fixed fee = 120 / 1200 = 0.10 |
    | LDC Distribution Charge | (sum of all months (LDC rate for each month × DQ) / CQ) × CQ | If LDC rate = 2, DQ = 100 per month → monthly = 200. For 12 months → 2400. If CQ = 1200 → (2400 / 1200) × 1200 = 2400 |
    | Defined Tier Adder | Price defined in pricing adder type × CQ | If adder = 2 and CQ = 1200 → 2 × 1200 = 2400 |
    | Margin | Price defined in LDC pricing product × CQ | If margin = 5 and CQ = 1200 → 5 × 1200 = 6000 |
    | Pipeline Transport Fee | Price defined in PZL rates and fee × CQ | If pipeline fee = 1.5 and CQ = 1200 → 1.5 × 1200 = 1800 |
    | Storage Charge | Price defined in PZL rates and fee × CQ | If storage charge = 0.5 and CQ = 1200 → 0.5 × 1200 = 600 |
    | Tier 1/Contract Volume Basis | Price defined in LDC pricing product (fixed) × CQ | If basis = 3 and CQ = 1200 → 3 × 1200 = 3600 |
    | Tier 1/Contract Volume Commodity | Price defined in index screen (floating) × CQ | If index price = 4 and CQ = 1200 → 4 × 1200 = 4800 |

    ---

    #### WACOG calculation with examples

    Assume total contractual volume (CQ) = 1200  

    **Case 1: Fixed fee is not part of WACOG**

    - Sum of all component values = 2400 + 6000 + 1800 + 600 + 3600 + 4800 = 19200  
    - WACOG = 19200 / 1200 = **16.00**

    **Case 2: Fixed fee is part of WACOG**

    - Fixed fee total = 120  
    - Adjusted total = 19200 − 120 = 19080  
    - WACOG = 19080 / 1200 = 15.90  
    - Final WACOG = 15.90 + 0.10 = **16.00**

    !!!note
        1. CQ refers to total contractual volume across all months. <br>
        2. DQ refers to daily quantity used in LDC calculations.

8. Click `Finish` to finalize the quote.  
9. The newly created quote appears in the **Quote History** section.

---

## Manage and process quotes

After creating a quote, you can share, review, modify, and finalize it using options available in the **Quote History** section.

### Share quote with customer

**Create email with attached quote**

1. Right-click the selected quote in **Quote History**.  
2. Select `Create Email with Attached Quote`.  

The system generates an email draft with the quote document attached.

---

**Schedule automated quote delivery**

1. Right-click the selected quote in **Quote History**.  
2. Select `Schedule Automated Quote Delivery`.  
3. By default, the system schedules delivery **1 hour** after quote creation.  
4. Click `OK` to confirm.  

---

### Review or manage quote

**Preview quote**

1. Right-click the selected quote in **Quote History**.  
2. Select `Preview Quote`.  

The system opens the quote in a new window for review before submission.

---

**Remove quote**

1. Right-click the selected quote.  
2. Select `Remove Quote`.  

The system deletes the quote after confirmation.

---

### Quote extension and re-quote

**Extend quote**

1. Right-click the selected quote in **Quote History**.  
2. Select `Extend Quote for 7 more days`.  
3. Click `Yes` in the confirmation window.  

!!!note
    You can extend the quote expiration multiple times.

---

**Re-quote**

Quotes expire daily at 15:00 IST if not accepted.

1. Right-click the selected quote.  
2. Select `Re-quote`.  
3. Select `Flow Month`.  
4. Click `Accept`.  

---

### Accept quote

1. Right-click the selected quote.  
2. Select `Accept Quote`.  
3. In the **Quote acceptance** screen, select `Term/Price Accepted`.  
4. Click `Accept`. The system marks the quote as **Accepted**.

!!!note
    Accepting the quote creates an enrollment request in the **Facility** screen under **Pending EDI actions**.

---

#### View accepted quote details

1. Right-click the accepted quote.  
2. Select `View Accepted Quote Details`.  

The system opens the **Customize Quote** screen in read-only mode.

---

### Process signed contract

1. Right-click the selected quote.  
2. Select `Process Signed Contract`.  
3. Enter `Signature Date` and `Signed By`.  
4. Click `...` and upload the signed contract.  
5. Click `Accept`.  

!!!note
    The `Convert to End User` option is enabled only after uploading the signed contract.

---

### Send contract

**Create email with attached contract**

1. Right-click the selected quote.  
2. Select `Create Email with Attached Contract`.  

---

**Schedule automated contract delivery**

1. Right-click the selected quote.  
2. Select `Schedule Automated Contract Delivery`.  
3. By default, delivery is scheduled after **1 hour**.  
4. Click `Yes` to confirm.  

---

**Print contract**

1. Right-click the selected quote.  
2. Select `Print Contract`.  

---

## Key points

- Quote creation depends on the configured LDC pricing product, prospect details, and usage data.  
- `Terms to Offer` determines the number of months displayed in the Customize Quote screen.  
- Monthly pricing is calculated using configured pricing components such as commodity, basis, adders, margin, and fees.  
- WACOG is derived from the aggregation of all pricing components across contractual volumes.  
- Fixed fee inclusion or exclusion impacts the final WACOG calculation.  
- Override values can be applied at both summary level and component level.  
- The `Apply to Component` option is available only when override is enabled in the pricing product.  
- The `Distribute WACOG across the Months` option adjusts monthly values to maintain the overridden price.  
- Quotes are stored in the **Quote History** section and can be reviewed or modified.  
- Quotes expire at the defined time and can be extended or regenerated using re-quote.  
- Accepting a quote finalizes pricing and creates an enrollment request.  
- Contract processing must be completed before converting the prospect to an end user.  

---

## Summary

The quote creation process begins after configuring the prospect record and required pricing components. Users define key parameters such as pricing product, flow month, contract terms, and expiration details to generate a quote.

Once generated, the system calculates pricing for each month based on configured LDC pricing components. These include commodity, basis, adders, margin, transportation, storage, and fixed charges. The calculated values are aggregated to derive the WACOG value, which represents the effective pricing across the contract duration.

The **Customize Quote** screen allows users to review calculated values and apply overrides when required. Overrides can be applied at summary level or at individual component level, depending on configuration. The system also provides an option to distribute overridden values across all months to maintain consistency.

After validation, the quote is finalized and stored in the **Quote History** section. Users can then perform additional actions such as previewing, sharing, extending, or regenerating the quote. Once accepted, the quote is locked and used for contract processing.

The final steps include processing the signed contract, generating contract documents, and initiating enrollment. These steps ensure that the pricing agreed during quote creation is carried forward into execution.

---