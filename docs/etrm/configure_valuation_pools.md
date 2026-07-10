# Configure supply valuation pool

Supply valuation pools determine how gas volumes are valued within the nGenue system. A valuation pool groups specific pipeline locations and associates them with a defined market index or pricing curve.

This configuration enables consistent market valuation of gas positions and supports accurate mark-to-market (MTM) calculations, reporting, and financial analysis. Proper configuration ensures that valuation logic is applied consistently across pricing, settlements, and financial reporting processes.

<!-- 
Supply valuation pools play an important role in determining how gas volumes are valued within the nGenue system. A valuation pool groups together specific pipeline locations and associates them with a defined market index or pricing curve. This configuration allows the system to consistently calculate market values for gas positions, supporting accurate mark-to-market (MTM) calculations, reporting, and financial analysis.

The **Supply Valuation Pool** screen enables users to define valuation pools, assign market indices, and associate pipeline points with those pools. Proper configuration ensures that valuation logic is applied consistently across pricing, settlements, and financial reporting processes. -->

---

## Prerequisites

Before you configure a supply valuation pool, ensure that:

- You have permission to add or modify records in the **Supply Valuation Pool** screen.

---

## Procedure to configure a supply valuation pool

### Step 1: Access the Supply Valuation Pool screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *supply valuation pool* in the search bar.
4. Select `Supply Valuation Pool`.
    
    ![navigate_supply_valuation_pool](./images/valuation_pool_1.png)

5. The screen is divided into two sections:

     - **Valuation Pool Selection** – Displays a list of existing valuation pools.
     - **Valuation Pool Configuration** – Displays the details of the selected pool and allows you to create, edit, or update configurations.
       
          ![supply_valuation_pool](./images/valuation_pool_2.png)

          The Supply Valuation Pool screen is opened and ready for configuration.

6. The **Valuation Pool Configuration** section includes the following action icons.

    ![valuation_pool_configuration](./images/valuation_pool_3.png)

    | Icon | Description |
    |------|-------------|
    | ![alt text](./images/icons/add_record_icon.png) | Add a new record |
    | ![alt text](./images/icons/edit_record_icon.png) | Edit the record detail |
    | ![alt text](./images/icons/save_icon.png) | Save the record |
    | ![alt text](./images/icons/edit_current_icon.png) | Cancel the updates being made to the record |
    | ![alt text](./images/icons/delete_icon.png) | Delete a record |

---

### Step 2: Configure a valuation pool

1. In the **Valuation Pool Configuration** section, click the `Add` icon.

2. Enter the required information under the **Valuation Pool Definition** tab.

    | Field | Description | 
    |---|---|
    | Val Pool ID | An auto-generated identifier assigned when the valuation pool configuration is saved. | Auto-generated | Y | Auto-generated | N/A |
    | Valuation Pool Name | A user-defined name to describe the valuation pool. | String | Y | User input | Pipeline location |
    | Description | Optional field for providing additional context or details about the valuation pool. | String | N | User input | N/A |
    | Commodity | The specific commodity associated with the valuation pool, selected from a predefined dropdown list. | Dropdown | Y | Commodities screen | N/A |
    | Market Index/Curve | A dropdown list allowing selection of the applicable market index or curve for valuation. | Dropdown | Y | Index curve definition screen | MTM screen |
    | Effective Date | The date when the valuation pool becomes active. | Date | Y | User input | N/A |
    | End Date | The expiration date for the valuation pool; can be left blank if the pool is to remain active indefinitely. | Date | N | User input | N/A |

3. Click `Save`.

    The valuation pool is created and available for assigning pipeline locations.

---

### Step 3: Configure pipeline points

1. Click the `Pipeline Points` tab.
2. Click `Assign Points To`.
    
    ![Assign_points](./images/valuation_pool_4.png)

3. Enable the `Pipeline` checkbox.
4. Select the required pipeline from the dropdown.
5. Click `Load Location` to display available pipeline locations.
   
    ![Load_location](./images/valuation_pool_5.png)

6. Add locations using the following options:

     - Click `>>` to include all locations.
     - Click `>` to include selected locations.

7. Remove locations using the following options if required:

     - Click `<<` to remove all assigned locations.
     - Click `<` to remove selected locations.

8. Click `Accept` to save the configuration.
   
    ![accept_changes](./images/valuation_pool_6.png)

9. After saving, the system displays the assigned valuation pool under the **Valuation Pool** section on the **Location** screen.

---

### Step 4: Verify the configuration

1. Navigate to the **Location** screen.
2. Select a configured location.
3. Confirm that the valuation pool appears under the **Valuation Pool** section.

---

## Key points

- Valuation pools group locations for consistent pricing  
- Market index or curve drives valuation logic  
- Proper configuration ensures accurate MTM calculations  
- Location assignment determines valuation scope  
- Incorrect configuration may impact financial reporting

---

### Step 4: Verify the configuration

1. Navigate to the **Location** screen.
2. Select a configured location.
3. Confirm that the valuation pool appears under the **Valuation Pool** section.

---

## Key points

- Valuation pools group locations for consistent pricing  
- Market index or curve drives valuation logic  
- Proper configuration ensures accurate MTM calculations  
- Location assignment determines valuation scope  
- Incorrect configuration may impact financial reporting


---

## Key points

- Valuation pools group pipeline locations for pricing and valuation.  
- Each pool is linked to a market index or curve.  
- Proper configuration ensures accurate MTM calculations.  
- Pipeline locations must be assigned for valuation logic to apply.  
- Valuation pools are used across reporting, pricing, and settlement processes.

---

## Summary

The **Supply Valuation Pool** screen enables organizations to group pipeline locations under a common valuation structure and associate them with a defined market index.

Proper configuration ensures:

- Accurate valuation of gas positions  
- Consistent MTM calculations  
- Reliable financial reporting  
- Alignment with market pricing structures  

A well-configured valuation pool ensures that pricing logic is applied consistently across all relevant system workflows.

---