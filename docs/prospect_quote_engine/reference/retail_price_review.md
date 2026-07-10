# Review retail prices

Retail price agreements define the pricing structures, commodity indexes, tiers, fees, and contractual pricing terms associated with end users and facilities within nGenue.

Reviewing retail price agreements regularly helps organizations validate pricing accuracy, maintain billing consistency, monitor contract compliance, and ensure operational pricing structures remain aligned with customer agreements and LDC configurations.

The **Retail Price Review** screen provides a centralized interface to search, filter, review, edit, and manage retail price agreements configured within the application.

---

## Business benefits

* Provides centralized visibility into retail pricing agreements.  
* Simplifies review and management of pricing records.  
* Improves pricing consistency across end users and facilities.  
* Supports efficient filtering and retrieval of pricing agreements.  
* Helps organizations validate pricing structures and tiers.  
* Improves operational oversight of retail pricing workflows.  
* Supports accurate pricing and billing operations.  

---

## Prerequisites

Before reviewing retail prices, ensure that:

* You have permission to access the **Retail Price Review** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* The required [LDC](../../ldcs/ldcs_configure.md) is configured.  
* Required [LDC pool](../../ldcs/pool_management/configure_pool_management.md) configurations are completed.  
* Required [price agreement](../../getting_started/end_users/add_price_agreement.md) configurations are completed.  
* Required [end user](../../getting_started/end_users/create_end_user.md) records are configured.  
* Required [facility](../../facility_management/add_facility.md) records are configured and associated with the appropriate end users.  

---

## Procedure to review retail prices

### Step 1: Access the Retail Price Review screen

1. Log in to the **nGenue** application.  

2. Click the `Search` icon and enter *Retail Price Review* in the search bar.  

3. Select `Retail Price Review` from the results.  

     ![Retail_price_review](../../getting_started/images/retail_price_review_1.png)

4. The **Retail Price Review** screen opens.  

5. Review the available screen sections:

     * **Retail Price Agreement Filters**: Allows users to search and filter retail price agreements using operational and pricing-related criteria.  

     * **Retail Price Agreements**: Displays retail price agreement records that match the selected filters. Selecting an end user automatically loads the associated facility information.  

        ![Retail_price_review_screen](../../getting_started/images/retail_price_review_2.png)

---

### Step 2: Load retail price agreements

1. In the **Retail Price Agreement Filters** section, configure one or more filters to retrieve the required price agreements.

    | Field | Description |
    |------|-------------|
    | LDC | Select the Local Distribution Company associated with the retail price agreement. |
    | Rate | Select the LDC rate rider associated with the agreement. |
    | Pool | Select the LDC pool associated with the retail price agreement. |
    | Service Rep (Active Only) | Select the active service representative associated with the agreement. |
    | Primary Rep (Active Only) | Select the active primary representative associated with the agreement. |
    | Filter by Index(s) | Select the commodity index or pricing index associated with the agreement. |
    | Price Structure | Select the pricing structure used for the retail price agreement. |
    | Date Range | Specify the effective date range used to retrieve retail price agreements. |
    | Tier | Select the pricing tier associated with the agreement. |
    | Search String | Enter a keyword or partial value to locate specific price agreements quickly. |
    | Hide if Review Complete | Enable this option to exclude agreements already marked as reviewed. |

2. Click `Load` to retrieve retail price agreements matching the selected criteria.  

     ![load](../../getting_started/images/retail_price_review_3.png)

3. The system loads matching records into the **Retail Price Agreements** section.  

---

### Step 3: Review retail price agreement records

1. The **Retail Price Agreements** section displays detailed pricing information associated with the retrieved agreements.

2. The following columns are available within the results grid.

    | Column | Description |
    |------|-------------|
    | LDC Name | Displays the full name of the Local Distribution Company associated with the agreement. |
    | Pool Name | Displays the associated LDC pool name and pool number. |
    | Rate Class | Displays the rate category associated with the retail price agreement. |
    | Primary Rep | Displays the primary representative associated with the end user account. |
    | Service Rep | Displays the active service representative associated with the agreement. |
    | Start Date / End Date | Displays the effective start date and end date associated with the retail price agreement. |
    | Tier Volume Source | Displays the configured tier source associated with the agreement. |
    | Review / Review Notations | Displays the review status and associated review notes for the agreement. |
    | Fixed Fee Description | Displays the configured fixed-fee information associated with the agreement. |
    | Tier # / Tier Description | Displays the configured pricing tier number and associated description. |
    | Price Type | Displays the pricing methodology associated with the agreement, such as fixed, index, or blended pricing. |
    | End User Name / Account # | Displays the customer name and associated account number linked to the agreement. |
    | Commodity Index / Simple Adder | Displays the configured commodity index and simple-adder pricing information. |
    | Buyback / Simple Buyback Index | Displays buyback pricing details and associated buyback indexes. |
    | Flat Monthly Amount | Displays the configured flat monthly amount associated with the agreement. |
    | Price Status | Displays the current operational or approval status associated with the retail price agreement. |

     ![Retail_price_agreements](../../getting_started/images/retail_price_review_4.png)

---

### Step 4: Edit retail price agreements (optional)

1. In the **Retail Price Agreements** section, select the retail price agreement that must be modified.  

2. Click the `Edit` icon associated with the selected record.  

3. The system opens the **Price Agreement** screen.  

4. Update the required pricing details such as:

     * Rates  
     * Tiers  
     * Commodity indexes  
     * Pricing structures  
     * Pricing adders  

5. Save the updated pricing configuration.  

     ![edit_retail_price_agreement](../../getting_started/images/retail_price_review_5.png)

---

### Step 5: Delete retail price agreements (optional)

1. Select the retail price agreement record that must be removed.  

2. Click the `Delete` icon.  

3. The system permanently removes the selected retail price agreement record.  

     ![delete_retail_price_agreement](../../getting_started/images/retail_price_review_6.png)

---

### Step 6: Edit tier pricing (optional)

1. Select the retail price agreement associated with the required pricing tier.  

2. Click the `Edit` icon under the **Tier** column.  

3. The system opens the **Add/Edit Market Tier** screen.  

4. Modify the required tier structure or pricing components.  

5. Save the updated tier configuration.  

     ![edit_retail_tier](../../getting_started/images/retail_price_review_7.png)

---

## Key points

* Retail price agreements are retrieved from configured price-agreement workflows.  
* Filters help users quickly retrieve pricing records associated with specific operational criteria.  
* Tier structures, pricing indexes, and pricing methods are visible within the review grid.  
* Editing pricing agreements directly impacts downstream billing and pricing workflows.  
* Deleting retail price agreements should be performed carefully to avoid operational inconsistencies.  
* Tier pricing can be modified independently through the Add/Edit Market Tier screen.  
* Regular pricing reviews help maintain pricing accuracy and operational consistency.  

---

## Summary

The **Retail Price Review** screen in nGenue provides a centralized interface for reviewing, filtering, editing, and managing retail pricing agreements across operational workflows.

By allowing users to retrieve pricing records using LDC, pool, tier, representative, and pricing-related filters, the feature helps organizations maintain pricing consistency, improve operational visibility, support accurate billing workflows, and streamline retail pricing management activities.

---