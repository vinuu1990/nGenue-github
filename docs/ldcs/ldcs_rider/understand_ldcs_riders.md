# Understand LDC rate riders

Local Distribution Company (LDC) rate riders define pricing structures for natural gas services based on customer type, usage, and service conditions.Rate riders categorize customers (e.g., Residential, Commercial) and determine how rates are applied based on usage, time periods, and customer types.

Rate rider configuration is a critical part of the retail setup process. It ensures that each LDC has clearly defined rate structures that align with regulatory requirements and business strategies. Proper configuration of rate riders enables accurate billing, customer segmentation, and flexible pricing models tailored to different market segments.

Each rate rider typically covers:

 * Who the customer is (residential, commercial, industrial)
 * How much gas they use
 * How and when they use the gas (seasonal, peak demand, off-peak)
 * Specific services provided (like storage, delivery, balancing).

---

## Business benefits

- Ensures accurate pricing based on customer type and usage  
- Supports regulatory compliance for rate structures  
- Enables customer segmentation and service differentiation  
- Improves revenue tracking and cost recovery  
- Supports flexible pricing models across services and periods  

---

## Key components of a LDC rate rider

| Component | Description |
|---------------|------------------|
| Customer type | Specifies whether the class is for residential, small business, large industrial, etc. |
| Usage volume | Defines usage thresholds like low, medium, or high-volume users. |
| Service type | Describes services covered, such as basic delivery, firm transportation, interruptible transportation, storage. |
| Pricing structure | Defines if pricing is flat rate, tiered, or based on time of use (e.g., winter vs. summer rates). |
| Regulatory notes | Includes any government-imposed rules that affect how rates are charged (such as taxes, green energy fees). |
| Special conditions (riders) | Additional charges or discounts applied under special circumstances (for example, energy efficiency programs). |

---

## Simple scenario example

Suppose you live in **Dallas, Texas**. You are a residential customer, so your gas provider (an LDC) puts you under the **Residential Firm Service (RFS)** rate class.

1. You pay a **fixed charge** of `$25/month` for access to gas service.
1. Plus, you pay `$0.50 per therm` for the amount of gas you actually use.
1. In winter, there may be a **winter rider** that adjusts your rate slightly higher due to higher demand.

At the same time, a large bakery down the street would be classified under the **Small Commercial Firm Service (SCFS)** class with different rates and terms.

!!!note "Note"
    * One customer can sometimes fall into multiple rate classes based on different services (e.g., firm transportation for normal usage and interruptible service for peak periods).
    * Rate classes can change based on seasonal usage patterns or contractual changes.

---

## System behavior

- Rate riders are associated with LDC configurations.  
- Billing calculations use the rate rider assigned to the customer.  
- Changes to rate rider configuration impact future billing.  
- Multiple rate riders may apply based on services used.  

---

## Summary

An **LDC rate rider** is used to define pricing rules for different customer categories within an LDC. It supports billing, customer classification, and application of rates based on usage and service type.

---