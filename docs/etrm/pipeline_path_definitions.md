# Configure pipeline path definitions

The **Pipeline Path Definition** screen enables you to create and manage receipt-to-delivery paths for a selected pipeline.

A pipeline path defines how natural gas flows from a **receipt point** to a **delivery point**. These paths are essential for:

- Pipeline scheduling
- Nomination processing
- Transportation imbalance tracking
- Fuel loss calculations
- Downstream settlement and billing

A pipeline path represents a directional link:

==**Receipt Point → Delivery Point**==


You can optionally assign a **fuel loss percentage** to account for compressor fuel, shrinkage, or system losses.

---

## Prerequisites

Prerequisites

Before you configure pipeline paths, ensure that:

- You have permission to add or modify records in the **Pipeline Path Definition** screen.
- Pipeline, receipt points, and delivery points are configured in the [PZL Configuration](../getting_started/configure_pipeline.md) screen.
- Each receipt point and delivery point belongs to the selected pipeline.
- Fuel loss percentages are predefined if required by your organization.
- No duplicate path exists for the same receipt–delivery combination.

---

## Procedure to configure pipeline paths

### Step 1: Access the Pipeline Path Definition screen

1. Log in to nGenue.
2. Click `Search`.
3. Enter _Pipeline path_ in the search bar.
4. Select `Pipeline Path Definition` from the results.
 ![pipeline_path_definition_2](./images/pipeline_path_definition_1.png)

5. The **Pipeline Path Definition (Pipeline Scheduling)** screen opens.
6. The screen includes the following sections:

    - Pipeline Pathing Definitions
    - Receipt Points panel
    - Delivery Points panel
    - Fuel Loss Assignment section
    - Existing Path Definitions grid <br>
    ![pipeline_path_definition_2](./images/pipeline_path_definition_2.png)

### Step 2: Select a pipeline and refresh lists

Selecting the pipeline loads all  and  that belong to that pipeline.  Refresh Lists is used when new points have been added in the [**PZL (Pipeline-Zone-Location)**](../getting_started/configure_pipeline.md) screen and must appear on this page.

1. From the **Please Select Pipeline** dropdown, select a pipeline.
2. The system loads associated **Receipt Points** and **Delivery Points**. This ensures that path creation is restricted to valid pipeline locations.
3. If recent updates are not visible, click `Refresh Lists`.
 ![pipeline_path_definition_3](./images/pipeline_path_definition_3.png)

4. Optionally, use sorting dropdowns **Sort 1 Receipt Points By** and **Sort 1 Delivery Points By** to reorder receipt and delivery points.

### Step 3: Add and manage receipt points

**Receipt Points** represent entry locations where gas is received into the pipeline. To create a pipeline path, at least one Receipt Point must be selected.

1. Review the **Receipt Points** grid on the left panel after choosing the pipeline.
2. To add new receipt points for the pipeline, click the **Add Receipt Points** icon.
 ![pipeline_path_definition_4](./images/pipeline_path_definition_4.png)

3. In the **Receipt Point Configuration** section, fill in the following details:

    | Fields | Description |
    |------------|------------|
    | Name                                  | The descriptive name of the receipt point. Used in nominations, pathing, and reporting. Must be unique within the pipeline.                                         |
    | Point Number                          | The numeric identifier assigned by the pipeline. Often corresponds to pipeline-published receipt meter or location ID. This value is critical for EDI, scheduling, and integration. |
    | EDI DRN                               | Optional Delivery/Receipt Number used for EDI transactions. If the pipeline uses DRN-based identification, this field must match the published ID.                                  |
    | City/County                           | The geographical city or county where the receipt point is located. Used for operational metadata and audits.                                                                       |
    | State                                 | The U.S. state where the point physically resides. Dropdown values reflect system-configured state codes.                                                                           |
    | This point is a Pipeline Interconnect | Indicates whether the receipt point represents an interconnect between two pipelines. If selected, select the interconnect pipeline from the dropdown and click on **Add Pipeline** button. This allows attaching a second pipeline that intersects at this receipt point. This is required for interconnects and dual-pipeline receipt locations. |
    | Enable Pool Transactions  | When checked, the receipt point participates in pool-based commercial transactions. This is required for pooled supply, index trades, and aggregation logic.        |
    | Valuation Pool (Optional) | Links the receipt point to a valuation pool used for pricing, settlement, and value assignment. Optional but recommended when point-specific valuation rules apply. |
    | It intersects with the following Pipeline(s) | Displays pipelines that connect physically or commercially to this receipt point. Used for pathing, scheduling, and building inter-pipeline routes. Pipelines listed here are added previously using **Add Pipeline**. |

    ![pipeline_path_definition_5](./images/pipeline_path_definition_5.png)

    !!!note "About Integrations Points"
        These fields allow integration with external systems. If your organization uses ETRM, CRM, GL, or Sales Portal systems, these IDs ensure data synchronization.

4. Click `Save` to record the changes.
5. Return to the main screen **Pipeline Path Definition (Pipeline Scheduling)** screen click `Refresh Lists`.
6. The **Receipt Points** grid is populated with fields such as *Receipt Point #*, *Receipt Point Description*, and *RECEIPT_POINT_ID*.
7. If you need to re-sort the grid for visibility, use the **Sort 1 Receipt Points By** dropdown.

    !!!note "Note"
        * Only receipt points associated with the selected pipeline can be added.
        

### Step 4: Add and manage delivery points

**Delivery Points** represent exit locations where gas leaves the pipeline. Every created path must have at least one delivery point selected as the destination.

1. Review the **Delivery Points** grid on the left panel after choosing the pipeline.
2. To add new delivery points for the selected pipeline, click the `Add Delivery Points` icon.
 ![pipeline_path_definition_6](./images/pipeline_path_definition_6.png)

3. In the **Delivery Point Configuration** section, fill in the following details:

| Fields | Description |
|------------|------------|
| Name                                         | The descriptive name of the delivery point. Used in scheduling, reporting, balancing, and pipeline transactions.                                                              |
| Station #                                    | A pipeline-designated identifier representing the physical meter station or delivery location. Required for interconnects and for mapping to pipeline operator documentation. |
| EDI DRN                                      | The *Electronic Delivery Receipt Number* used when communicating nominations via EDI. This must match the DRN used by the pipeline for automated transaction exchange.        |
| City/County                                  | The jurisdictional location for the delivery point. Used for regulatory reporting and aligning with LDC service territories.                                                  |
| State                                        | The U.S. state where the delivery point resides. Impacts tax rules, regulatory jurisdiction, and certain LDC interactions.                                                    |
| This point is a Pipeline Interconnect        | Enables tagging the delivery point as an interconnect between two pipelines. This activates the **intersecting pipelines** section.                                           |
| It intersects with the following Pipeline(s) | Displays pipelines that physically or contractually interconnect at this delivery point. Used for tracking upstream/downstream flows and inter-pipeline balancing.            |
| Add Pipeline                                 | Allows users to attach an additional intersecting pipeline to the delivery point.                                                                                             |
| LDC City Gate?                               | When checked, identifies the delivery point as the official city gate for an LDC. This impacts how volumes are allocated and passed through for billing and balancing.        |
| LDC                                          | Specifies the Local Distribution Company associated with the city gate. Determines where deliveries flow in downstream measurement and balancing modules.                     |
| Allow Imbalance Injections                   | Allows users to apply imbalance adjustments (positive or negative) at the delivery point. Used for balancing after actualizations or cashed-out imbalances.                   |
| Imbalance Is Contract Specific               | Dictates whether imbalance rules apply globally or vary by contract. Enables granular control for multi-contract shippers.                                                    |
| Enable Pool Transactions                     | Allows the delivery point to participate in pool-based allocation, pricing, and balancing. Required if the LDC or pipeline uses pooling structures.                           |
| Valuation Pool (Optional)                    | Assigns a pool used for cost/price valuation of deliveries. Highly relevant for gas cost accounting, pool-level settlements, and retail pricing.                              |

![pipeline_path_definition_7](./images/pipeline_path_definition_7.png)

    !!!note "About Integrations Points"
        These fields allow integration with external systems. If your organization uses ETRM, CRM, GL, or Sales Portal systems, these IDs ensure data synchronization.

4. Click `Save`.
5. Return to the main screen and click `Refresh Lists` to find your latest receipt point added within the **Delivery Points** panel.
6. The **Delivery Points** grid displays *Delivery Point #*, *Delivery Point Description*, *Gate*, *LDC*, and *DELIVERY_POINT_ID*.
7. Use the **Sort 1 Delivery Points By** dropdown to reorganize the list based on **Delivery Point #** or **Delivery Point Description**.

### Step 5: Assign fuel loss to selected paths

Fuel Loss represents the percentage of gas consumed or lost while traveling from the receipt point to the delivery point. Assigning a fuel loss at this step allows the system to automatically apply shrinkage or compressor fuel deductions to path volumes.

1. Go to the **Fuel Loss To Assign To Selected Paths** section below the main grids.
2. Use the **Sort Paths By** dropdown to organize how the newly created path combinations will be displayed. This sorting feature makes it easier for schedulers, analysts, and configuration users to review and validate large sets of path combinations. The following sort options are available:
    * **Receipt Point**: Sorting by **Receipt Point** arranges the path rows based on the numeric **Receipt Point #** assigned to each receipt location.
         * Receipt Points are typically numeric identifiers assigned during pipeline configuration.
         * Sorting by this field groups all paths starting from the same receipt point together.
         * Within each receipt point group, the delivery points remain in their default order.
         * **When to use it**:
             * When you want to review all paths originating from a specific meter, station, or upstream supply point.
             * Useful for verifying that all expected delivery combinations were generated from each receipt point.
         * **Example**: If you selected three receipt points (100, 105, 200), all paths from **100** will appear first, followed by **105**, followed by **200**.

    * **Receipt Point Name**: Sorting by **Receipt Point Name** arranges the paths alphabetically based on the descriptive name of each receipt point.
         * Sorting alphabetically improves readability when the numeric identifier does not convey operational meaning.
         * **When to use it**:
             * When reviewing paths by operational or business terminology rather than numeric IDs.
             * When searching for a receipt point with a long or descriptive name.
         * **Example**: Names such as “Auburn Receipt”, “Midwest Upstream”, “Zane Gate” are sorted alphabetically:
                        A → M → Z.

    * **Delivery Point #**: Sorting by **Delivery Point #** arranges the paths based on the numeric identifier of each delivery point.
         * **Delivery Points** are also assigned numeric identifiers in the pipeline configuration.
         * Sorting by this field groups all paths that deliver to the same point together, regardless of which receipt point they originate from.
         * **When to use it**:
             * When validating delivery-side completeness.
             * When ensuring that a specific delivery meter has all expected receipt pairings.
             * When checking fuel loss uniformity across delivery points.
         * **Example**: If delivery points 50, 60, and 75 were selected, paths will appear grouped in this order:
                        50 → 60 → 75.

    * **Delivery Point Name**: Sorting by **Delivery Point Name** arranges the paths alphabetically based on the descriptive name assigned to the delivery location.
         * Delivery point names often reflect customer meters, downstream systems, or exit zones.
         * Sorting alphabetically is useful when numeric identifiers are not intuitive.
         * **When to use it**:
             * When validating paths for customer delivery locations.
             * When grouping paths by end-user or downstream entity.
         * **Example**: Delivery names such as “Alpha Delivery”, “Midstream Plant”, “Z-Exit Gate” will display in alphabetical order: A → M → Z.

    * **Fuel Loss Rate**: Sorting by **Fuel Loss Rate** arranges the paths based on the applied fuel percentage assigned during the path creation process.
         * **When to use it**:
             * When auditing fuel loss changes across multiple new or existing paths.
             * When verifying consistency and identifying paths with unusual or incorrect fuel rates.
             * When preparing to update fuel rates for contract periods.
         * **Example**: If paths have fuel loss of 0.00%, 2.50%, 5.00%, sorting will list them in numeric order:
                        0.00 → 2.50 → 5.00.

3. Enter the desired fuel loss percentage in the fuel input box (for example, enter **5.5** for 5.5%).
4. If no fuel loss applies, leave the value as **0.00**.
5. Review the entered percentage to ensure accuracy before creating paths.
6. The **Create Path(s)** button becomes fully active when at least one receipt and one delivery are selected.

### Step 6: Create paths and review existing path definitions

Creating paths generates the official Receipt → Delivery combinations used by scheduling, nominations, and transportation accounting. Each created path is stored with an assigned Fuel Loss and unique identifier.

1. Select one or multiple `Receipt Points`.
2. Select one or multiple `Delivery Points`.
3. Enter the _Fuel Loss percentage_ as needed.
4. Click `Create Path(s)` to generate all applicable combinations.
5. Review the newly created paths in the **Existing Path Definitions** grid at the bottom of the screen.
6. Validate the **Receipt Point Number**, **Delivery Point Number**, **Fuel Loss**, and assigned **IDs**.
7. If everything is correct, click `Accept` to save the created paths permanently.
8. If you want to discard the operation, click `Cancel`.

### Step 7: Review existing path definitions

All paths created appear in the **Existing Path Definitions** grid.

| Fields                | Description                                             |
| --------------------- | ------------------------------------------------------- |
| Receipt Point Number  | Receipt point identifier selected during path creation. |
| Receipt Description   | Full description of the receipt point.                  |
| Delivery Point Number | Delivery point identifier mapped to the receipt point.  |
| Delivery Point Name   | Full description of the delivery point.                 |
| Fuel Loss             | Percentage fuel loss assigned to the path.              |
| PIPELINEPATHID        | System-generated internal ID for path.                  |
| PIPELINE_ID           | Pipeline identifier associated with the path.           |
| RECEIPT_POINT_ID      | Internal mapped receipt point ID.                       |
| DELIVERY_POINT_ID     | Internal mapped delivery point ID.                      |

1. Click `Accept` to save the created paths or click `Cancel` to discards unsaved changes and exits the screen.
2. You can also click on Update Fuel Rates for Contract Periods** icon to open a screen to bulk-update fuel percentages for existing paths across contract periods.

    !!!note "About Integrations Points"
        These fields allow integration with external systems. If your organization uses ETRM, CRM, GL, or Sales Portal systems, these IDs ensure data synchronization.

---

## Example scenarios

### Scenario 1: Create a single pipeline path

**Requirement:** Gas flows from **Receipt Point #1** to **Delivery Point #12** with no fuel loss.

1. Select **Pipeline: Pipeline ABC**
2. From **Receipt Points** → select **Receipt Point #1**
3. From **Delivery Points** → select **Delivery Point #12**
4. Enter **Fuel Loss = 0%**
5. Click **Create Path(s)**
6. Click **Accept**

**Result:** One path is created linking **RP #1 → DP 12** with **0%** loss.


### Scenario 2: Create multiple paths with different receipt points

**Requirement:** Delivery Point #12 receives gas from Receipt Points 1, 2, and 3.

1. Select **Receipt Points 1, 2, 3**
2. Select **Delivery Point #12**
3. Enter **Fuel Loss = 2.5%**
4. Click **Create Path(s)**
5. Accept changes

**Result:**

Three paths created:

* RP1 → DP12
* RP2 → DP12
* RP3 → DP12

All with **2.5%** loss.

---

# Key points to remember

1. **At least one receipt and one delivery point must be selected** to create paths.
2. Receipt and delivery points must belong to the selected pipeline.
3. **Fuel loss is optional**, but recommended for accurate forecasting.
4. Sorting helps manage large pipelines with many nodes.
6. Paths are used downstream in nominations, scheduling, and imbalances.

---

# Summary

The **Pipeline Path Definition** screen allows you to configure flow paths between receipt and delivery points for a given pipeline.
These paths are critical for:
    * Scheduling gas movements
    * Applying fuel loss rules
    * Accurate modeling in market and pipeline operations
    * Downstream cost allocation and balancing

By following this procedure, you can efficiently create and manage pipeline paths for reliable system operations.
---