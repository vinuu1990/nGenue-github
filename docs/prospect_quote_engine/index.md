# Understand prospect quote engine (PQE)

The **Prospect Quote Engine (PQE)** is used to define pricing structures and generate quotes for prospects before they are converted into end users. It supports pre-contract evaluation by allowing users to configure pricing, validate calculations, and finalize commercial terms.

---

## Business benefits

* Enables accurate pricing for prospects before onboarding.
* Improves consistency in pricing structures.
* Reduces errors during customer conversion.
* Supports validation of commercial terms.
* Streamlines quote-to-contract workflow.

---

## How PQE works

The PQE workflow starts with a **prospect**, which represents a potential customer who is not yet active in the system. A quote is created for this prospect by defining pricing components such as fixed charges, variable rates, and usage-based pricing elements.

Each quote consists of multiple components that together determine the final price. These components are calculated based on predefined pricing configurations, units of measurement, and business rules. The system evaluates all components and aggregates them to derive the total quoted value.

Once the quote is generated, users can review the pricing structure, validate calculations, and make adjustments if required. After validation, the quote is shared for acceptance. Upon acceptance, the prospect is converted into an end user, and the pricing configuration becomes part of the active customer setup.

---

## PQE configuration requirements

Before generating quotes, certain configurations must be completed to ensure accurate calculations and system behavior.

1. A prospect must be created in the system with all required details such as name, address, and contact information. The prospect should be correctly classified to distinguish it from active customers.
2. Pricing components must be configured in advance. These include rate definitions, formulas, units of measurement, and any applicable adjustments. The pricing setup should align with business policies to ensure that quotes are generated correctly.
3. Units and measurement configurations must be defined to support usage-based pricing. For example, energy-based pricing requires units such as `MMBtu` or `kWh`.
4. Default values configured through global settings help reduce manual input by automatically populating frequently used fields during quote creation.

---

## Quote calculation

Quote calculation in PQE is driven by pricing components and their associated logic.

Each component contributes to the overall price based on its configuration. Fixed components remain constant, while variable components depend on usage or predefined conditions. The system applies formulas, rates, and adjustments to calculate each component.

The total quote value is derived by aggregating all components. The calculation process ensures that:

- All required components are included  
- Pricing rules are consistently applied  
- Dependencies between components are respected  

This structured calculation approach ensures accuracy and transparency in pricing.

---

## Apply overrides when required

PQE provides flexibility to override system-calculated values when business scenarios require exceptions.

Users can modify component values, rates, or total pricing based on specific conditions such as negotiated deals or special customer agreements. Overrides allow businesses to handle real-world scenarios where standard pricing may not apply.

However, overrides should be used carefully. Excessive or incorrect overrides can lead to inconsistencies between configured pricing and actual billed values. Proper validation and approval processes should be followed when applying overrides.

---

## Quote acceptance and prospect conversion

Once the quote is finalized, it is sent for acceptance.

After acceptance, the system converts the prospect into an end user. This conversion process creates the necessary customer records and enables downstream processes such as contract management, billing, and settlements.

The accepted quote serves as the baseline for future transactions, ensuring that the agreed pricing structure is consistently applied across the system.

---

## Identify system gaps

While PQE provides a structured approach to quote generation, certain gaps may exist depending on implementation.

- Limited validation controls may allow incorrect configurations  
- Override tracking may not always capture detailed audit history  
- Dependency handling between pricing components may require manual validation  
- Integration with downstream modules may need additional checks in some scenarios  

These gaps should be identified and addressed through process controls, validations, or system enhancements.

---

## Summary

PQE provides a controlled and flexible framework for managing prospect pricing and quote generation. By ensuring proper configuration, careful validation, and structured workflows, organizations can improve pricing accuracy, reduce onboarding errors, and maintain consistency across financial processes.

---