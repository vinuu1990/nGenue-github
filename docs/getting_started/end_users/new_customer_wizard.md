# Create new end user wizard

Creating a new end user defines customer details, pricing, contracts, and activation within the system. It ensures all required configurations are completed before onboarding is finalized.

The **New End User Wizard / End User Snapshot** screen is used to perform this process. It provides a guided workflow to enter required details, configure related entities, and complete the onboarding of an end user record.

---

## Business benefits

- Ensures consistent onboarding of end users with all required configurations.  
- Reduces manual errors by guiding users through structured steps.  
- Supports accurate billing and pricing setup at the time of creation.  
- Enables centralized configuration of customer, facility, pricing, and contracts.  
- Improves data consistency across operational and billing workflows.  

---

## Prerequisites

Before creating a new end user wizard, ensure that:

- You have permission to add or modify records in the **New Customer Wizard** screen.  
- The **nGenue** application is accessible with valid login credentials.  
- Security configurations such as **User Type**, **Security User**, **Security Group**, **Security Assign User**, and **Security Assign Permissions** are configured.  
- [LDC](../../ldcs/ldcs_configure.md) is configured and available.  
- [LDC Pool](../../ldcs/pool_management/configure_pool_management.md) is configured and associated with the LDC.  
- [LDC Rate Configuration](../../ldcs/ldcs_rider/configure_ldcs_riders.md) is defined and available.  

---


## Procedure to create a new end user wizard

### Step 1: Access the New Customer Wizard screen

1. Log in to the **nGenue** application.
2. Access the **New Customer Wizard** screen using one of the following options:

    - **Option 1**:
        1. Click the `Search` icon.
        2. Enter *New Customer Wizard* in the search bar.
        3. Double-click `New Customer Wizard` from the search results.

            ![new_customer_wizard](./images/new_customer_wizard_1.png)

    - **Option 2**:
        1. Access the [**End User**](./create_end_user.md) screen.
        2. Select the required end user from the **End User Query** section.
        3. Click the `End User Snapshot` icon.

            ![end_user_snapshot](./images/new_customer_wizard_2.png)

---

### Step 2: Create a new end user record

1. Click the `Add A New End User Record` icon.
2. Enter the following end user details:

    | Field | Description |
    |------|-------------|
    | ID | Review the system-generated identifier used to track the end user record. |
    | End User Name | Enter the name of the end user or customer account. |
    | LDC Account | Enter the LDC account number associated with the end user. |
    | LDC | Select the LDC from the dropdown list. |
    | Pool | Select the LDC pool associated with the end user. |
    | Rate/Rider | Select the applicable rate or rider used for pricing and billing. |
    | Retail Billing Method | Select the billing method used to generate invoices for the end user. |
    | Description | Enter a short description of the end user or contract. |
    | Est. Start Date | Select the estimated start date for service. |
    | Term | Enter the contract term in months. |
    | Annual Usage | Enter the expected annual usage volume used for pricing and forecasting. |
    | Sales Tax Exemption | Enter the applicable sales tax exemption percentage. Enter **0** if no exemption applies. |
    | Meter History | Select this option to import historical meter data for tracking and reporting. |
    | Requires Enrollment | Select this option to flag the end user for enrollment processing with the LDC. |
    | Define Pricing | Select this option to enable the **Pricing** tab for configuring pricing details. |
    | Primary Rep | Select the internal sales representative responsible for the account. |
    | Consultant | Select the external consultant, if applicable. |
    | Default Comm | Review or define the default commission structure. |
    | Default Rate | Review or define the default pricing rate. |
    | Margin Rate | Enter the margin rate applied to pricing. |
    | Commission % | Enter the commission percentage applied to the contract. |
    | UOM | Select the unit of measure used for pricing and billing. |
    | One-Time Signup Fee | Enter the one-time signup fee, if applicable. |

    ![end_user_snapshot](./images/new_customer_wizard_3.png)

---

### Step 3: Configure the Contact Information tab

1. Open the **Contact Information** tab.
2. Enter the following contact details:

    | Field | Description |
    |------|-------------|
    | Service Address 1 / 2 / 3 | Enter the service address where gas is delivered. If billing details are different, enter them separately in the billing fields. |
    | State / City / Zip / County | Enter the geographical location details used for billing, tax, and regulatory purposes. |
    | Contact Name / Title | Enter the name and title of the contact person responsible for communication. |
    | Phone / Email Address | Enter valid contact details used for notifications, billing communication, and operational updates. |

     ![contact_information](./images/new_customer_wizard_4.png)

---

### Step 4: Configure the Pricing tab

1. Open the **Pricing** tab.

    !!! note "Note"
        The **Pricing** tab is enabled only when the **Define Pricing** checkbox is selected.

2. Enter the following pricing details:

    | Field | Description |
    |------|-------------|
    | UOM | Select the unit of measure used for pricing calculations. |
    | Pricing Methodology | Select the pricing method. Options include: <br><br> **Fixed**: Enables fixed price entry for the end user. <br> **Index**: Enables index-based pricing and adder-based pricing. |
    | Rate Code | Select the predefined rate code, if applicable, to apply standard pricing structures. |

3. Click `Save Current End User Record`. The saved record appears in the **Wizard Results** tab under the **End User And Facility Configuration** section.

      ![Pricing_tab](./images/new_customer_wizard_5.png)


---

### Step 5: Review the Wizard Results tab

1. Open the **Wizard Results** tab.
2. Review the validation status of the configured end user.

      - **✓** indicates successful configuration.
      - **✕** indicates missing or incomplete setup.

3. Click `View End User` to open the [**End User**](./navigate.md) screen for further configuration.

      ![wizard_results](./images/new_customer_wizard_6.png)


---

### Step 6: Configure the End User Contacts tab

1. Open the **End User Contacts** tab.
2. Review or configure contact details associated with the end user.
3. Click `Add New End User Contacts` to open the **End User Address** screen.

      ![end_user_contacts](./images/new_customer_wizard_7.png)

---

### Step 7: Configure the Facilities tab

1. Open the **Facilities** tab.
2. Review or configure facility-related details.
3. Use the following sub-tabs, as required:

      - **Facility Contacts**
      - **Meter Configurations**
      - **Meter Reads**

4. Configure the facility contact details.
5. Click `Save` to update the **Facility Contacts** details.

      ![facilities](./images/new_customer_wizard_8.png)

    !!! note "Note"
        To configure meters and meter reads, refer to the [**Add facility**](../../facility_management/add_facility.md) article.

---

### Step 8: Configure the Sales Contracts tab

1. Open the **Sales Contracts** tab.
2. Click `Add New Sales Contract` to open the **Master Sales Contracts** screen.
3. Define the required contract details, such as duration, pricing applicability, and renewal conditions.

      ![sales_contracts](./images/new_customer_wizard_9.png)

    !!! note "Note"
        For detailed steps, refer to the [**Add Sales Contract**](./add_sales_contract.md) article.

---

### Step 9: Configure the Commodity Price Agreements and Other Fees tabs

1. Open the **Commodity Price Agreements** tab or **Other Fees** tab.
2. Click the `Price Agreement` icon to create a price agreement or add other fees.
3. Click the `Lock` icon to lock the price, if required.

      ![commodity_price_agreements_and_other_fees](./images/new_customer_wizard_10.png)

    !!! note "Note"
        For detailed steps, refer to the [**Add Price Agreement**](./add_price_agreement.md) and [**Lock and Liquidation**](../../prospect_quote_engine/lock_liquidation.md) articles.

---

### Step 10: Configure the Commissions tab

1. Open the **Commissions** tab.
2. Click the `Add A New Sales Commissions` icon to create sales commissions.

      ![commissions](./images/new_customer_wizard_11.png)

    !!! note "Note"
        For detailed steps, refer to the [**Create Sales Commission**](./create_sales_commission.md) article.

---

## Key points

- The **New Customer Wizard** screen provides a structured workflow for creating end users.
- The **Define Pricing** option controls whether the **Pricing** tab is available for configuration.
- Contact and facility configurations become available after the end user record is saved.
- Validation indicators in the **Wizard Results** tab help identify completed and incomplete configurations.
- Related entities such as contacts, facilities, sales contracts, price agreements, other fees, and commissions can be configured within the wizard workflow.

---

## Summary

Creating a new end user defines the customer, pricing, contract, facility, and commission details required for operational and billing workflows. The **New Customer Wizard** screen supports this process by providing a guided setup flow that helps users complete required configurations before the end user is activated.

After the end user record is saved, users can review validation results, configure contacts and facilities, add sales contracts, create price agreements, define other fees, and configure commissions as part of the onboarding workflow.

---