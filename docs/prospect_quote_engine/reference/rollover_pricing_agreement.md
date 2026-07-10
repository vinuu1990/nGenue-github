# Pricing rollover

Pricing rollover is the process of extending or duplicating existing pricing agreements that are nearing expiration into a new contract period. It enables organizations to continue pricing terms, rate structures, and volume tiers from expiring agreements without manually recreating pricing configurations.

Pricing rollover is commonly performed when customer pricing agreements approach expiration and require renewal for the next operational or billing period. The rollover process helps maintain uninterrupted pricing continuity, ensures billing accuracy, and reduces operational effort associated with manually rebuilding pricing structures.

When a pricing rollover occurs, the newly rolled-over agreements directly influence upcoming billing calculations. Any updates to fixed prices, indexed pricing, volume tiers, agreement terms, or pricing structures are automatically reflected in future billing and settlement workflows.

The **Pricing Rollover** screen allows users to identify expiring pricing agreements, preview rollover configurations, modify rollover options, and generate new pricing agreements for future contract periods.

---

## Business benefits

* Simplifies the renewal process for expiring pricing agreements.  
* Reduces manual pricing-agreement configuration effort.  
* Improves billing continuity across contract periods.  
* Supports consistent pricing structures across renewals.  
* Minimizes operational and data-entry errors.  
* Helps organizations maintain accurate pricing and settlement calculations.  
* Supports bulk rollover processing for large agreement volumes.  

---

## Prerequisites

Before working on the **Pricing Rollover** screen, ensure that:

* You have permission to add or modify records in the **Pricing Rollover** screen. 
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* Required [LDC](../../ldcs/ldcs_configure.md) configurations are completed.  
* Required [LDC pool](../../ldcs/pool_management/configure_pool_management.md) configurations are completed.  
* Required [LDC representative](../../ldcs/ldc_representative.md) configurations are completed.  
* Required [legal entity](../../getting_started/configure_book_structure.md) configurations are completed.  
* Required [index curve definition](../../etrm/configure_indices_and_curves.md) configurations are completed.  
* Required [pricing tiers](../../getting_started/end_users/add_price_agreement.md) configurations are completed.  
* Required [rate schedules](../../ldcs/ldcs_rider/configure_ldcs_riders.md) configurations are completed.  
* Required [basis definition](../reference/price_method.md) configurations are completed.  
* Existing [pricing agreements](../../getting_started/end_users/add_price_agreement.md) contain valid expiration dates before rollover processing begins.  

---

## Procedure to manage pricing rollover

### Step 1: Access the Pricing Rollover screen

1. Log in to the **nGenue** application.  

2. Click the `Search` icon and enter *Pricing Rollover* in the search bar.  

3. Select `Pricing Rollover` from the search results.  

     ![pricing_roll_over_nav](../images/pricing_roll_over_nav.png)

4. The **Pricing Rollover** screen opens.  

5. Review the available tabs:

     * **Roll Over Expired Agreements**: Allows users to identify, preview, and roll over expiring pricing agreements.  

     * **Copy Agreement**: Allows users to copy agreement structures from one billing period to another.  

        ![pricing_roll_over_screen](../images/pricing_roll_over_screen.png)

---

### Step 2: Configure rollover criteria

1. In the **Roll Over Expired Agreements** tab, specify the **Roll Agreements That Expire Between (To)** date range.  

2. Click `Enhanced Options` to open the **Roll Pricing Agreements** screen.  

     ![Enhanced_options](../images/enhanced_options.png)

3. Review the available screen sections:

     * **Pricing Agreement Selection**: Allows users to configure rollover filters and rollover-processing options.  

     * **Price Agreement Listing**: Displays agreements available for rollover processing.  

4. Review the available tabs within the **Price Agreement Listing** section:

     * **Summary of Your Selections**: Displays a summary of rollover settings and selected configuration options.  

     * **Preview Agreements to Roll**: Displays agreements selected for rollover processing before execution.  

          ![roll_pricing_agreement_screen](../images/roll_pricing_agmt_screen.png)

---

### Step 3: Configure pricing agreement selection filters

1. In the **Pricing Agreement Selection** section, configure the required filtering options.

    | Field | Description |
    |------|-------------|
    | LDC | Select the Local Distribution Company associated with the pricing agreements. |
    | Filter by Single Pool | Select a specific pool to limit rollover processing to agreements associated with that pool. |
    | Rate/Rider | Select the applicable rate or rider associated with the agreements. |
    | Filter by Single Index | Select a specific pricing index associated with the agreements. |
    | Filter by Single Rep | Select the representative associated with the agreements. |
    | Filter by Legal Entity | Select the legal entity associated with the agreements. |
    | Roll Agreements Expiring Between (To) | Specify the expiration date range used to identify agreements eligible for rollover. |
    | Sort Preview | Select the sorting method used when displaying agreements in the preview list. |

2. Click `Preview Expiring Agreements` to load agreements matching the selected criteria.  

     ![preview_expiring_agreements](../images/pricing_agmt_selection_filters.png)

---

### Step 4: Configure rollover processing options

1. In the **Pricing Agreement Selection** section, configure the rollover-processing options.

    | Field | Description |
    |------|-------------|
    | Do You Want to Roll Agreements That Contain Fixed/Defined Volumes? | Select Yes or No to include or exclude agreements containing fixed or defined volumes. |
    | What Do You Want to Do with Fixed Volume Tiers? | Select how the system should handle fixed-volume tiers during rollover processing. |
    | % of Load Profile | Specify the percentage of the load profile used when generating fixed-volume tiers. |
    | Do You Want to Roll Agreements That Use a Fixed Price? | Select Yes or No to include or exclude agreements containing fixed pricing. |
    | What Do You Want to Do with the Fixed Prices? | Select how the system should process fixed-price tiers during rollover processing. |
    | What Term Do You Want to Give to New Agreements? | Select the term structure applied to the newly created agreements. |
    | How Do You Want to Handle Expired Master Agreements? | Select how the system should process expired master agreements during rollover execution. |

2. Review the available rollover-processing options:

     * Fixed-volume handling options:
          * Do Not Create the Fixed Volume Tier  
          * Replace with a Single Fixed Volume  
          * Create Using a % of Load Profile  
          * Copy the Existing Fixed Volume  

     * Fixed-price handling options:
          * Do Not Create the Fixed Price Tier  
          * Convert to an Index Price  
          * Copy the Existing Fixed Price  
          * Create but Leave Fixed Price as Zero  
          * Use the Last Used Index Price  

     * Agreement-term options:
          * Copy the Old Term  
          * Change to 1 Month  
          * Change to 1 Year  
          * Create 12 Monthly Agreements  

     * Expired-master-agreement options:
          * Extend Master End Date  
          * End the Master Agreement  
          * Do Not Roll Agreements  

         ![price_agreement_selection_grid](../images/pricing_agmt_selection_grid.png)

---

### Step 5: Preview and roll pricing agreements

1. Open the **Summary of Your Selections** tab to review the configured rollover settings.  

2. Open the **Preview Agreements to Roll** tab to review agreements selected for rollover processing.  

3. Select one or more agreements that must be rolled over.  

4. Perform one of the following actions:

     * Click `Roll All Listed Agreements` to process all displayed agreements.  

     * Click `Roll Selected Agreements` to process only the selected agreements.  

5. Click `Cancel` to return to the **Pricing Rollover** screen without processing rollover operations.  

     ![roll_over_options](../images/roll_agmts_options.png)

---

### Step 6: Copy agreements (optional)

1. Open the **Copy Agreement** tab.  

2. Specify the **Copy From** month and year.  

3. Specify the **Copy To** month and year.  

4. Enable `Copy Zero Tier Volumes Only` if only zero-tier volume agreements must be copied.  

     ![copy_agreement](../images/copy_agmt.png)

---

### Step 7: Finalize rollover processing

1. Click `Accept` to finalize and execute the pricing rollover process.  

2. Click `Cancel` to close the screen without saving changes.  

     ![accept_roll_over](../images/accept_roll_over.png)

---

## Pricing Rollover (Pricing) screen elements

| Screen Element | Description |
|------|-------------|
| Enhanced Options | Opens the Roll Pricing Agreements screen to configure advanced rollover-processing settings. |
| Preview Expiring Agreements | Loads pricing agreements matching the configured rollover criteria. |
| Roll All Listed Agreements | Rolls over all agreements displayed within the preview list. |
| Roll Selected Agreements | Rolls over only the selected agreements from the preview list. |
| Accept | Finalizes and executes rollover processing. |
| Cancel | Closes the screen without saving or processing rollover operations. |

These controls are available directly within the **Pricing Rollover** screen.

---

## Key points

* Pricing rollover helps organizations renew expiring pricing agreements efficiently.  
* Rolled-over agreements directly affect future billing and settlement calculations.  
* Fixed-price and fixed-volume handling options control how rollover agreements are generated.  
* Agreement-term settings determine the duration of newly created pricing agreements.  
* Preview functionality allows users to validate rollover settings before execution.  
* Bulk rollover processing reduces manual operational effort.  
* Review rollover-processing settings carefully before executing agreement rollovers.  

---

## Summary

The pricing rollover functionality in nGenue helps organizations automate the renewal and extension of expiring pricing agreements.

By allowing users to filter agreements, configure rollover-processing rules, preview rollover results, and generate new pricing agreements automatically, the **Pricing Rollover** screen improves pricing continuity, reduces operational effort, supports billing accuracy, and streamlines agreement-renewal workflows across retail pricing operations.

---