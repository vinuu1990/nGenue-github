# Configure book structure

The internal book structure defines the hierarchy used for deal execution, reporting, settlement processing, and profitability tracking in **nGenue**.

This structure consists of:

- Legal entity  
- Business unit  
- Portfolio  
- Strategy  

Proper configuration ensures transactions are grouped correctly and financial performance can be analyzed at multiple levels.

---

## Prerequisites

Before you configure a book structure, ensure that:

- You have permission to add or modify records in the **Internal Book Structure** screen.

---

## Procedure to configure a book structure

### Step 1: Access the Internal Book Structure screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *book structure* in the search bar.
4. Select `Internal Book Structure` from results.

    ![navigate_book_structure1](../getting_started/images/internal_book_structure_1.png) 

5. The **Internal Book Structure** screen opens.
6. The screen contains two sections:

     - **Internal Book Structure** – Displays the hierarchy of legal entities, business units, portfolios, and strategies.
     - **Configure Selected Item** – Provides options to create, edit, save, or delete records.

        ![navigate_book_structure2](../getting_started/images/internal_book_structure_2.png)

        The **Internal Book Structure** screen is opened and ready for configuration.


7. The following action icons are available:

    | Icon | Description |
    |------|------------|
    | ![](./images/icons/add_record_icon.png) | Add a new record |
    | ![](./images/icons/edit_record_icon.png) | Edit selected record |
    | ![](./images/icons/save_icon.png) | Save record |
    | ![](./images/icons/edit_current_icon.png) | Cancel changes |
    | ![](./images/icons/delete_icon.png) | Delete record |

    ![book_structure_sections](./images/legal_entity_12.png)

---

### Step 2: Create a legal entity

A legal entity represents the registered company that conducts business, signs contracts, and performs financial reporting.

1. Click `Add a Record`.

    ![add_ a_record](./images/legal_entity_4.png)

2. Enter values in `Legal Entity Name` and `Code` field.

    !!!example
        Legal Entity Name: `ABC Legal Entity`
        Code: `ABCL`

3. The code should be concise and unique. It is used in reports and integrations where shorter identifiers are required.

4. Select `This entity is the default entity` to designate the selected entity as the default legal entity and if this legal entity will be used most frequently.

    !!! note "Why "This entity is the default entity" checkbox is important?"
        - **If selected**
            - **For wholesale**: The system pre-selects the legal entity in the [**Deal Management**](../deal_management/overview.md) screen for all new deals. If the user wants to choose a different legal entity for a specific deal, they can override the default by selecting another legal entity.
            - **For retail**: The system pre-selects the legal entity and business unit in the [**End User**](../getting_started/end_users/overview.md) screen for all new configurations. Additionally, the users can override the default by choosing a different legal entity.
        - **If not selected:**
            - No legal entity is pre-filled. Users must manually select one.

5. Click `Save`.

6. After saving:
     - An internal counterparty is created automatically and linked to the legal entity.
     - Click `Open Linked Counterparty` which takes you to the **Counterparty** screen to review.
     - In the **Counterparty** screen, you can confirm that the linked counterparty is internal by checking if the `This is an internal counterparty` checkbox is selected..

    This internal counterparty enables intercompany transactions and structured financial reporting.

---

#### Integration points

If third-party systems are integrated, certain integration fields may auto-populate. If integrations are not configured, leave these fields blank.

| Integration point | Purpose | How nGenue uses it |
|------------------|----------|--------------------|
|CRM (Customer system)| Stores customer names, contact details, and enrollment information. | Retrieves customer records to identify the correct customer. |
|ETRM (Trading system)| Records gas purchase quantities and costs. | Uses this data to calculate the supply cost. |
| GL ID (Finance system) | Manages invoices, payments, and financial reporting. | Sends billing and payment details for financial processing. |
|Sales Portal | Captures new deals created by the sales team. | Converts deals into active contracts for billing. |


---

### Step 3: Add a business unit

A business unit represents a line of business within the legal entity. It allows segmentation of operations such as retail, wholesale, or trading.

1. Right-click on the legal entity created in Step-2.
2. Select `Add Business Unit`.

    ![add_business_unit](./images/legal_entity_2.png)

3. In the **Business Unit** screen, enter:
     - `Business Unit Name`
     - `Code`
     - `Description`
     - The **Business ID** is auto-generated when saved.

4. Select `Use this Business Unit as Default` if this unit handles the majority of transactions. When selected:

     - The business unit automatically populates in wholesale and retail screens. For instance, when users perform tasks such as creating deals through [**Deal Management**](../deal_management/overview.md) screen, the default business unit will automatically populate in the relevant fields.
     - Reduces manual selection errors.
     - Ensures consistent reporting classification.

5. Click `Save`.

    ![save_business_unit](./images/legal_entity_5.png)

6. Expand the legal entity using the **(+)** icon to confirm the business unit appears.

    !!!note
        You can also create a business unit directly from the **Business Unit** screen. Search for *Business unit* from the nGenue homepage to direct you to the respective screen.

---

### Step 4: Add a portfolio

A portfolio groups deals, customers, or supply positions within a business unit. Portfolios allow performance tracking at a more granular level.

For example:

- A portfolio may represent a geographic region.
- A specific utility service area.
- A customer segment.
- A pricing strategy grouping.

#### To add a portfolio:

1. Right-click the [Business Unit](../getting_started/configure_book_structure.md#step-3-add-a-business-unit).
2. Select `Add portfolio`.

    ![Add portfolio](./images/legal_entity_7.png)

3. In the **Portfolio** screen, enter:

     - `Portfolio Name`
     - `Code`
     - `Description`
     - The **Portfolio ID** is generated automatically.

4. Confirm the correct **Business Unit** is selected in **Parent Business Group**.
5. Click `Save`.

    ![Save portfolio](./images/legal_entity_8.png)

6. Expand the **Business Unit** to confirm the portfolio appears.
    
    The portfolio is created and displayed under the **Business Unit**.
    
    !!!note
        You can also create a portfolio directly from the **Portfolio** screen. Search for *Portfolio* from the nGenue homepage to direct you to the respective screen.

---

### Step 5: Add a strategy

A Strategy defines the pricing and risk management approach applied within a portfolio.

Strategies are typically used to:
 
- Separate fixed price vs. index pricing customers.
- Distinguish hedged vs. unhedged exposure.
- Track risk performance independently.

To add a strategy:

1. Right-click the portfolio.
2. Select `Add Strategy`.

    ![Add strategy](./images/legal_entity_9.png)

3. In the **Strategy** screen, enter:

     - `Strategy Name`
     - `Code`
     - `Description`
     - **Strategy ID** is generated automatically.

4. Confirm the correct **Parent Portfolio**.
5. Click `Save`.

    ![Save portfolio](./images/legal_entity_10.png)

6. Expand the hierarchy to confirm the strategy appears under the portfolio.

    ![Expand strategy](./images/legal_entity_11.png)

    !!!note
        You can also create a strategy directly from the **Strategy** screen. Search for *Strategy* from the nGenue homepage to direct you to the respective screen.

---

## Final structure hierarchy

After configuration, the structure appears as:

Legal Entity  
  Business Unit  
    Portfolio  
      Strategy   

This hierarchy ensures:

- Clear operational segregation  
- Structured financial reporting  
- Multi-level P&L visibility  
- Accurate deal classification  
- Controlled risk management  

Properly configured book structures allow organizations to track profitability from enterprise level down to individual pricing strategies.

---

## Key points

- Legal entities represent companies for financial reporting  
- Business units segment operations  
- Portfolios group deals and positions  
- Strategies define pricing and risk approaches  
- Proper hierarchy enables accurate reporting and analysis  


---

## Summary

You configured the internal book structure by:

1. Creating a legal entity  
2. Adding a business unit  
3. Adding a portfolio  
4. Adding a strategy  

Each level builds the hierarchy used for reporting and operational workflows.

----