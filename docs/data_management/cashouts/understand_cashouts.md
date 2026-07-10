# Understand cash outs

The **Cash Outs** functionality in nGenue ensures that end users or facilities are billed fairly when their actual gas consumption deviates from their contractual volumes.

In gas transportation and marketing, customers may consume **more (long)** or **less (short)** gas than agreed in their contracts. The cash out mechanism reconciles these imbalances through additional charges or credits based on pricing rules defined in the system.

Cash outs can be configured as either **fixed-price** or **index-based** (for example, linked to market indices such as **Houston Ship Channel (HSC)**).

- **Long cash out** → Applied when consumption exceeds the contracted volume  
- **Short cash out** → Applied when consumption is below the contracted volume  

---

## Cash out types

| Cash Out Type | Description | Pricing Options | Effect on Invoice |
|---------------|------------|-----------------|------------------|
| **Long** | Triggered when consumption is **greater** than the contracted volume | Fixed or indexed | Added to total invoice amount |
| **Short** | Triggered when consumption is **less** than the contracted volume | Fixed or indexed | Deducted from total invoice amount |

---

## Swing tolerance

The **Swing** setting defines a tolerance range around the contracted volume. Cash outs are applied only when usage falls outside this threshold.

### Example

If:

- **Contracted volume:** 1000 MMBtu  
- **Swing tolerance:** 10%  

Then:

- Cash outs apply when usage exceeds **1100 MMBtu** or falls below **900 MMBtu**  
- Usage between **900–1100 MMBtu** is within tolerance and no cash out applies  

Swing tolerance helps reduce unnecessary adjustments caused by minor usage variations.

---

## How cash outs work

1. **Measure Actual Usage** 

    The system compares actual gas consumption with the contracted volume.

2. **Apply Swing Tolerance**  

    Determines whether the variance falls within the allowable threshold.

3. **Determine Cash Out Type**  

    - Over consumption → Long  
    - Under consumption → Short  

4. **Calculate Cash Out Value**  

    Applies fixed or index-based pricing (including markup if configured).

5. **Post to Invoice**  

    The calculated amount is applied as a charge or credit.

---

## Calculation logic

### Long (over) cash outs

When actual consumption exceeds the contracted volume:

1. Identify the **overused volume**.  
2. Retrieve the **cash out rate** (fixed or index-based + markup).  
3. Calculate daily value:  

    `Daily Cash Out = Overused Volume × (Indexed Price + Markup)`  

4. Calculate **WACOG (Weighted Average Cost of Gas)**.  

    `WACOG = Total Cash Out Value / Total Overused Volume`  

5. Apply total amount to the invoice as an **additional charge**.

---

### Short (under) cash outs

When actual consumption is below the contracted volume:

1. Identify the **underused volume**.  
2. Retrieve the **cash out rate**.  
3. Calculate daily value:  

   `Daily Cash Out = Underused Volume × (Indexed Price + Markup)`  

4. Calculate **WACOG**:  
    
    `WACOG = Total Short Cash Out Value / Total Underused Volume`  

5. Apply total amount to the invoice as a **credit (deduction)**.

---

## Invoice integration

Cash outs are reflected in invoices as separate line items:

- **Over Cash Outs (Purchases)**  

     Added to the total payable amount  

- **Under Cash Outs (Sellbacks)**  

     Displayed as a negative value and deducted from the total  

This ensures accurate reconciliation between actual usage and contractual commitments.

---

## Best practices

- Regularly review **index pricing updates** to ensure accurate calculations  
- Configure **appropriate swing tolerance values** to avoid excessive adjustments  
- Validate **WACOG calculations** monthly  
- Ensure **markup configurations** align with internal financial policies  

---

## Key points

- Cash outs reconcile **differences between contracted and actual usage**  
- Long cash outs increase invoice amounts; short cash outs reduce them  
- Swing tolerance prevents unnecessary minor adjustments  
- Accurate configuration ensures **fair billing and financial integrity**  
- Cash outs are critical for **imbalance management and settlement accuracy**  

---

## Summary

The **Cash Outs** functionality ensures fair and accurate billing when gas consumption deviates from contractual commitments.

By combining tolerance thresholds, flexible pricing models, and automated calculations, it enables precise financial reconciliation while maintaining operational balance and transparency within **nGenue**.