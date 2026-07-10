# Understand billing generation

Billing generation is the process of creating billing batches for end users based on their usage, pricing agreements, and applicable charges. In the nGenue system, billing generation calculates charges for a selected delivery month and prepares them for review, validation, and invoicing.

Billing generation ensures that all relevant charges are applied consistently and that billing data is ready for downstream financial processes.

---

## Types of charges in billing generation

Billing generation includes multiple charge types depending on configuration and business rules:

- Fixed charges 
- Rate-based charges  
- Late fees  
- LDC cashouts  
- Custom or contract-specific charges  

Each charge type is applied based on pricing agreements, contract terms, and system configuration.

---

## How billing generation works

Billing generation consolidates data from multiple sources to create a billing batch:

- Usage data (metered or calculated volumes).  
- Pricing agreements and contract terms.  
- Applicable charges and billing rules.  

The system processes this data to generate detailed billing line items for each end user. You can review these line items before finalizing the billing batch to ensure accuracy.

---

## How billing generation is used

Billing generation supports multiple steps in the billing workflow:

- **Charge calculation**: The system calculates charges based on usage, pricing agreements, and configured billing rules.

- **Batch creation**: Users generate billing batches for a selected delivery month and define which charge types to include.

- **Validation and review**: Users review generated billing line items to identify discrepancies or missing data.

- **Correction and adjustment**: Users can correct issues by updating inputs or rerunning billing generation as needed.

- **Finalization**: Once validated, billing data is finalized and used for invoicing and financial reporting.


---

## Why billing generation configuration matters

Proper billing generation configuration ensures that:

- Charges are applied consistently across all customers  
- Pricing agreements are enforced correctly  
- Billing data is accurate before invoicing  
- Errors are identified early in the billing cycle  
- Financial reporting reflects correct billing values  

Without proper configuration, billing results may be incomplete, inconsistent, or inaccurate.

---
