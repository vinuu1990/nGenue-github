# Unit of measurement (UOM) conversion

A Unit of Measurement (UOM) conversion allows users to generate quotes using a unit of measurement that is different from the pricing product’s default UOM. This helps users quote products in the required measurement unit while ensuring that prices, volumes, contractual quantities, and LDC charges are recalculated accurately.

This functionality helps maintain pricing accuracy when the quote UOM differs from the pricing product UOM.

---

## Business benefits

* Allows users to quote in a UOM different from the pricing product’s default UOM.
* Ensures prices and volumes are converted accurately during quote generation.
* Helps users review converted volumes before generating the quote.
* Maintains consistency of original WACOG values between initial quote creation and subsequent quote views.
* Displays contractual quantities as whole numbers in the **Quote Engine** screen.
* Ensures LDC charge unit rates are calculated correctly based on price and volume conversion.
* Reduces manual conversion effort and helps avoid calculation errors.

---

## Prerequisites

Before using UOM conversion, ensure that:

* You have permission to add or modify records in the **Quote Engine** screen. 
* The required prospect is available in the system.
* The pricing product is configured with its default **UOM**.
* The required alternate UOM is available for selection in the **Quote** tab.
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.

---

## Procedure to convert unit of measurement

### Step 1: Access the Quote Engine screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter `Quote Engine` in the search bar.
4. Select `Quote Engine` from the search results.
5. The **Quote Engine** screen opens.
6. Select the required prospect.
7. Open the **Quote** tab.
8. Select the UOM other than the pricing product’s default UOM, such as **DTH-CG**.

     ![uom](../images/uoms_1.png)

---

### Step 2: Review converted UOM details

1. Open the **Prospect Information** screen.
2. Open the **Converted UOM** tab.
3. Review the converted volume values based on the selected quote UOM.
4. Verify that the converted values are correct before generating the quote.

---

### Step 3: Generate the quote

1. Return to the **Quote Engine** screen.
2. Generate the quote using the selected UOM.
3. Review the contractual quantities displayed in the **Quote Engine** screen.
4. Verify that contractual quantities display as whole numbers.
5. Verify that the original WACOG values remain consistent between the initial quote creation and subsequent quote views.

     ![uom_original](../images/uom_2.png)

---

### Step 4: Review LDC charge conversion

1. Review the converted price and volume values in the quote.
2. Verify that the LDC charge unit rate is calculated correctly based on the selected UOM.
3. Confirm that the converted volume and charge values are aligned with the selected quote UOM.

     ![volume_conversion](../images/uom_3.png)

---

## Calculation example

The following example explains how the system calculates the converted LDC charge unit rate.

### Initial values

* **DQ Value**: `5`
* **LDC Charges**:
    * **March**: `5.5`
    * **April**: `8.5`
    * **May**: `10.5`

The system converts the values based on the selected quote UOM, such as **CCF-BT**.

### Converted values

* **DQ Value**: `47.8261`
* **LDC Charges**:
    * **March**: `0.575`
    * **April**: `0.8886`
    * **May**: `1.0977`

### Calculation

| Month | Calculation | Amount |
|------|-------------|--------|
| March | `47.8261 × 0.575` | `27.500` |
| April | `47.8261 × 0.8886` | `42.4983` |
| May | `47.8261 × 1.0977` | `52.4987` |

**Total Demand Dollars** = `27.500 + 42.4983 + 52.4987 = 122.497`

**Unit Rate** = `122.497 / 143 = 0.85667`

---

## Key points

* Users can select a quote UOM that is different from the pricing product’s default UOM.
* Converted volume values can be reviewed in the **Converted UOM** tab before quote generation.
* Converted prices and volumes are applied at the time of quote creation.
* Contractual quantities display as whole numbers in the **Quote Engine** screen.
* Original WACOG values remain consistent between initial quote creation and subsequent quote views.
* LDC charge unit rates are calculated based on converted price and volume values.

---

## Summary

Unit of measurement conversion allows users to quote products in a UOM different from the pricing product’s default UOM while maintaining accurate price and volume calculations.

By reviewing converted UOM values before quote generation and validating converted LDC charges after quote creation, users can ensure that quote amounts, contractual quantities, WACOG values, and unit rates remain accurate and consistent.

---