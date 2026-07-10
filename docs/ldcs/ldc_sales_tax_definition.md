# Configure sales tax definition

The **Sales Tax Definition** screen is used to define, configure, and manage tax rules for different jurisdictions such as state, county, and local authorities.

These configurations ensure accurate tax calculation, compliance with regulations, and automated application of taxes during billing in **nGenue**.

<!-- This configuration is crucial for: 

* Ensuring compliance with local, state, and federal tax regulations
* Applying the correct tax rates on gas-related charges
* Managing partial or full tax exemptions for specific customer types (e.g., military, non-profit)
* Automating tax calculations across invoicing, thus reducing manual errors and administrative overhead.

This configuration links sales tax rules to rate plans, charge codes, and customer locations, enabling seamless and accurate billing.

This article provides a detailed overview of how to configure the **sales tax definition** along with an explanation of all available fields. -->

---

## Prerequisites

Before configuring sales tax definitions, ensure that:
  
- You have permission to add or modify records in the **Sales Tax Definition** screen. 
- The [LDC](./ldcs_configure.md) is configured. 
- Tax jurisdiction details and [GL A/P codes](../system_configuration/understand_gl_transactions.md) are available.  
- Applicable tax rates, methods, and effective dates are defined.

---

## Procedure to configure sales tax definition

### Step 1: Access the Sales Tax Definition screen

1. Log in to **nGenue**.
2. Use one of the following methods:
    
    **Option A: Search**
    
     - Click the `Search` icon. 
     - Enter *Sales Tax Definition*.  
     - Select `Sales Tax Definition`.

         ![sales_tax_definition_1](./images/sales_tax_definition_1.png)

    **Option B: From LDC Configuration** 
    
     - Open the **LDC Configuration** screen.  
     - Click `Taxes for LDC Tariffs`.

         ![sales_tax_definition_2](./images/sales_tax_definition_2.png)

3. The screen contains two sections:

     - **Tax Selection**: Filter and select tax records.  
     - **Tax Details**: Configure tax information.

         ![sales_tax_definition_4](./images/sales_tax_definition_4.png)
  
4. The **Sales Tax Definition** screen is opened and ready for configuration.
5. Select a record to view its tax configuration details in the **Tax Details** section.

---

### Step 2: Create a sales tax definition

1. Select the required `LDC` from the filter in **Tax Selection** section.
2. Click the `Add` icon.
3. Enter the basic details:
    - `Description` (for example, *Texas State Tax*)  
    - `Abbreviation` (for example, *TXST*)  
    - `Taxing State`  
    - `Taxing Jurisdiction Type` (State, County, Local, General)  

         ![sales_tax_definition_6](./images/sales_tax_definition_6.png)

4. Verify auto-populated values such as:
    - [LDC](./ldcs_configure.md)  
    - [GL A/P Code](../system_configuration/understand_gl_transactions.md)  

5. The sales tax definition record is created successfully.

---

### Step 3: Configure tax calculation settings

The **Tax Calculation Method** dropdown defines how the system should calculate the sales tax amount for a given jurisdiction. The selected method determines the tax computation logic that applies during billing and invoice generation. Each option represents a distinct calculation model used by LDC or marketers depending on contractual and jurisdictional rules.

![sales_tax_definition_7](./images/sales_tax_definition_7.png)

| Dropdown | Description |
| -------- |------------ |
| Tax % x sale | Calculates the tax as a percentage of the total sale amount. This is the most commonly used method for standard sales-based taxation. The formula applied is: `Tax Amount = (Sale Amount × Tax%)`. <br><br>**Example:** If the total sale is **$1,000** and the tax rate is **5%**, the tax amount = **`1,000 × 5% = $50`**. <br><br>**Use case:** Applied in most state and local sales tax jurisdictions where taxes are calculated based on the total sale value before exemptions or discounts. |
| Flat Rate | Applies a fixed tax amount per transaction or unit, regardless of the sale value. This rate does not vary with the sale price or usage. <br><br>**Example:** If the flat rate is defined as **`$3`** per transaction, the tax will always be **`$3`**, whether the sale is **`$100`** or **`$10,000`**. |
| Rate x Usage | Calculates tax based on the customer’s consumption (usage volume), where the tax rate is multiplied by the number of units consumed. The formula applied is: **`Tax Amount = (Usage × Rate)`**. <br><br>**Example:** If a customer uses **500 MCF (thousand cubic feet)** of gas and the tax rate is **`$0.02`** per MCF, then the tax = **`500 × 0.02 = $10`**. |
| Rate x Delivery | Calculates the tax based on the volume of gas or commodity delivered to the customer. This is similar to usage-based calculation but specifically applies to delivery metrics rather than total consumption. <br><br>**Example:** If **1,000 MCF** is delivered and the tax rate is **`$0.01`** per MCF delivered, tax = **`1,000 × 0.01 = $10`**. |
| Tax % x (Usage x Index)   | Computes tax as a percentage of the product of **usage quantity** and **index price** (usually a market-based rate like NYMEX). The formula applied is: `Tax Amount = (Usage × Index Price × Tax%)`. <br><br>**Example:** If **1,000 MCF** is consumed, the index price is **`$2.50`** per MCF, and the tax rate is **`5%`**, then tax = **`(1,000 × 2.50) × 5% = $125`**. |
| Tax % x (Usage x Formula) | Calculates tax as a percentage of a derived value based on a predefined **formula**, which may include usage, delivery, cost, or additional custom parameters. The formula is defined in the **Rate formula** field when applicable. The formula applied is: `Tax Amount = (Usage × Formula Output × Tax%)`. <br><br>**Example:** Suppose the formula calculates a weighted delivery cost of **`$3.00`** per MCF for **1,000 MCF** usage, and the tax rate is **4%**, then **`tax = (1,000 × 3.00) × 4% = $120`**. |

**Choose how the tax period is applied:**

1. **Flow Month**: Applies tax based on the month in which the commodity or service physically flowed or was consumed.
    * Use this when tax liability should be recognized according to actual usage, independent of the billing schedule. 
    * **Common scenario**: Natural gas or electricity usage where tax is applied for the month the energy was consumed, even if the bill is generated later.  

2. **Bill Month**: Applies tax based on the month in which the invoice or bill is generated.  
    * Use this when tax liability is recognized according to the billing date rather than the consumption date.  
    * **Common scenario**: Subscription services or utilities that invoice at the end of the month, regardless of when the service was consumed.

3. **Cycle Mo/Year**: Applies tax according to a specific billing cycle defined by month and year.  
    * Use this when the billing cycle does not align exactly with calendar months, for example, if your cycle runs from the 15th of one month to the 14th of the next month.  
    * Ensures that taxes are calculated consistently for each defined cycle, which is useful for reporting and reconciliation purposes.
        
         ![sales_tax_definition_8](./images/sales_tax_definition_8.png)

**Fill in the remaining optional fields.** 

These optional fields provide additional controls for applying taxes accurately based on specific scenarios such as facility, location, calculation priority, or tiered rates. Configuring these correctly ensures precise tax computation and reporting.

| Field | Description |
|---|---|
| This Is Custom Tax For A Few Select Facilities | Check this if the tax should only apply to specific facilities. Use this when certain locations have unique tax requirements that differ from the standard tax rules. |
| This Tax Is Taxed By Other Taxes | Enable this to allow multi-level taxation, where this tax is calculated on top of another tax. Useful in jurisdictions where taxes are compounded or layered on one another. |
| This Tax Is County Specific | Check this if the tax applies only at the county level. This ensures that taxes are calculated correctly for transactions based on the county in which the facility or customer is located. |
| This Tax Is City Specific | Check this if the tax applies only at the city level. This is important for cities that impose local taxes in addition to state or county taxes. |
| Calculation Order | Defines the sequence in which multiple taxes are applied. Proper calculation order is critical when taxes are interdependent or when multi-level taxation is enabled. |
| Enable Tiered Rates | Check this to define multiple tax tiers based on usage, amount, or other criteria. Useful when tax rates vary for different ranges of consumption or transaction value. |
| Rate Formula | Allows a formula-based tax calculation, if applicable. This field when enabled, it provides flexibility to calculate tax based on complex rules beyond standard fixed or percentage rates. |

### Step 3: Save the configuration

1. Click `Save`.

     ![sales_tax_definition_9](./images/sales_tax_definition_9.png)

2. Save the configuration to generate the following information under **Tax Selection**.

    | Field | Description |
    | ----- | ------------ |
    | ST | Displays the state abbreviation based on the **Taxing State** selection. |
    | Name | Displays the short name or abbreviation for the tax jurisdiction. |
    | Description | Describes the tax jurisdiction, e.g., *Allen Co*, *Ashland Co*. |

---

### Step 4: Define tax rates

1. Open the **Tax History** tab.
2. Click `Add New Tier`.

     ![sales_tax_definition_10](./images/sales_tax_definition_10.png)

3. Enter the required details:

    | Field | Description |
    | ----- | ------------ |
    | ST Tax ID | System-generated tax identifier for the record. |
    | Effective Date | The start date when the tax rate becomes active. |
    | End Date | The end date after which the tax rate is no longer valid. |
    | Rate | Enter the tax rate percentage as a whole number (e.g., *1.1%* should be entered as **1.1**). |
    | Tier 1 / Tier 2 / Tier 3 | Define tiered rate values if **Enable Tiered Rates** is selected. |
    | Up to | Defines the limit for each tier. |
    | Tax Ty / Tax Ra / Max Ta | Internal references used for tax type, rate, and maximum tax configurations. |

3. Click `Save` to store the details under the **Tax Rate History** tab.

    !!!note "Key points to remember"
        1. Enter all percentages as whole numbers. For example, to enter **5.5%**, type **5.5**.
        2. Define multiple rate changes by specifying different start dates.

---

### Step 5: Assign tax to charge types

1. Click `Apply this tax to multiple invoice item types`.

     ![sales_tax_definition_11](./images/sales_tax_definition_11.png)

2. Move required charges **Available Charge Taxes** to the selected list **Selected Charge Taxes** using **> or >>**.

    ![sales_tax_definition_12](./images/sales_tax_definition_12.png)

    !!!note
         The Available Charge Taxes data comes preconfigured in the nGenue application.

3. Click `Accept` to view the applicable charges in the **Item Types Taxed** tab.

     ![sales_tax_definition_13](./images/sales_tax_definition_13.png)

---

### Step 6: Assign tax to rate riders

1. Click `Apply this Tax to Rate Riders`.

     ![sales_tax_definition_14](./images/sales_tax_definition_14.png)

2. Select applicable rate riders from the **Available Charge Taxes** to the **Selected Charge Taxes** using **>** or **>>**.

    ![sales_tax_definition_15](./images/sales_tax_definition_15.png)

    !!!note
        Configure the data under **Available Charge Taxes** in the [LDC rate configuration](./ldcs_rider/configure_ldcs_riders.md) screen of the nGenue application.

3. Click `Accept` to display the selected taxes under the **Rate/Riders Taxed** tab.

    ![sales_tax_definition_16](./images/sales_tax_definition_16.png)


    
---

### Step 7: Assign tax to LDC charges

1. Click `Tax definition for LDC charges`.

    ![sales_tax_definition_17](./images/sales_tax_definition_17.png)

2. In the next pop-up window, select the applicable charges. Move LDC-specific charges from **Available Charge Taxes** to **Selected Charge Taxes** using **>** or **>>**.

    ![sales_tax_definition_18](./images/sales_tax_definition_18.png)

    !!!note "Note"
        Configure the data under Available charge taxes in the Open LDC charge definitions screen of the nGenue application.

3. Click `Accept` to display the selected LDC charges under the **LDC Charges Taxed** tab.

---

### Step 8: Configure tax exemptions

1. Navigate to the **Facility** screen.
2. Open **Applicable Sales Taxes**.
3. Add exemptions as required:

     - Enter exemption percentages  
     - Define effective dates

    !!!note "Note"
        Some users qualify for partial or full tax exemptions based on their classification or applicable state or local regulations. Configure these exemptions to ensure accurate tax calculation for billing, reporting, and compliance. This step is especially important for facilities or customers who are legally exempt from certain sales taxes or eligible for reduced rates.

        State or local laws typically govern tax exemptions and apply them to specific customer categories. Set up these exemptions accurately to maintain compliance and avoid incorrect billing.

        **Common examples include:**

        **Military facilities**: Often exempt from state and local taxes. <br>
        **Non-profit organizations**: Exempt based on registered status. <br>
        **Educational institutions**: May qualify for partial or full exemptions depending on jurisdiction. <br>
        **Senior citizens**: May receive special exemptions in some states.

        If you configure exemptions incorrectly, you risk overcharging exempt customers or underpaying taxes, which can lead to compliance issues and require later corrections.

4. Right-click a listed tax entry and select one of the following options based on your requirement:

     - **Add Exemption for Selected Tax**: Apply the exemption to the selected tax item only.  
     - **Add Exemption for All Taxes**: Apply the exemption to all applicable tax types.

         ![sales_tax_definition_19](./images/sales_tax_definition_19.png)
    
5. The selected tax will now appear in the **Sales Tax Exemptions** section.  
4. Specify the exemption details by entering:
    1. **Marketer Exemption Percent**: Define the portion of the tax exempted for the marketer. 
    1. **LDC Exemption Percent**: Define the exemption percentage applicable from the LDC side.

         ![sales_tax_definition_20](./images/sales_tax_definition_20.png)

5. Enter the effective period for both the tax rate and the exemption to align with the legal or contractual exemption duration.
6. The exempted tax defined for the facility reflects under the **Exemptions** tab.
    
     ![sales_tax_definition_21](./images/sales_tax_definition_21.png)

---

### Step 9: Verify the configuration

1. Confirm that:

     - The tax definition appears in the list  
     - Rates and assignments are correct  
     - Taxes are applied at the facility level 

---

## Key points

- Tax definitions control jurisdiction-based billing  
- Calculation methods determine tax computation logic  
- Tiering supports variable tax rates  
- Assignments link taxes to charges and riders  
- Exemptions ensure regulatory compliance 

---

## What's next

### Verify the sales tax at the facility level

Let's verify the sales tax that you've configured at the facility level. To do so;

1. Navigate to the [facility](../facility_management/add_facility.md) screen.
2. Go to the **Physical Address and Sales Tax** tab.
3. Ensure the **Applicable Sales Taxes** section lists the correct taxes for the customer's location.
    
     ![sales_tax_definition_22](./images/sales_tax_definition_22.png)

This confirms that the system is applying tax rules correctly at the **Facility** level.

## Summary

The **Sales Tax Definition** screen enables you to configure jurisdiction-based tax rules, calculation methods, and assignments.

By defining tax rates, assigning them to charges, and configuring exemptions, you ensure accurate billing and compliance across **nGenue**.

---