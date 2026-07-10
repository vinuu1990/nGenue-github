# Configure LDC rate riders

A parameter-driven pricing component that applies additional charges or credits to a customer’s bill based on demand distribution (peak vs. non-peak usage), implemented as a configurable rule or rider within the rating engine. This guide explains how to create, configure, and manage rate riders in **nGenue**.

**Rate Riders** define additional pricing components, billing rules, and regulatory conditions applied to customers under a Local Distribution Company (LDC). Proper configuration ensures accurate billing, compliance, and operational efficiency.

---

## Prerequisites

Before you configure LDC rate riders, ensure that:

- You have permission to add or modify records in the **LDC Configuration** screen.
- The [LDC](../ldcs_configure.md) is configured prior to creating a new rate rider for LDC.
- Required master data (pipelines, pools, GL accounts, pricing products) is available.

## Procedure to configure LDC rate rider

### Step 1: Access the Rate/Rider Configuration screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *LDC Configuration* in the search bar.
4. Select `LDC Configuration` from the results.

     ![ldc_configure_1](../images/ldc_configure_1.png)

5. Select the required `LDC` from the list.
6. Click `Open Tariff and Rate Riders Definitions`.

     ![ldc_rider_1](../images/ldc_rider_1.png)

7. The **Rate/Rider Configuration** screen displays:
     - Existing rate riders. 
     - Options to create, edit, or delete records.

---

### Step 2: Create a rate rider

1. Click `Add` to create a new rate rider.
2. Enter the required fields in the next screen:

   - `Name` (Example: **T-94**)  
   - `Abbreviation` (Example: **T-94**)  

          ![ldc_rider_6](../images/ldc_rider_6.png)

3. The **LDC Rate Configuration** screen is divided into multiple tabs, each designed to capture specific details required to manage a rate and rider in the system. These tabs collectively help define operational, financial, compliance, and contact-related information for an LDC, ensuring smooth gas distribution, billing, and reporting processes. 

Below is a detailed explanation of each tab:

#### 1. Definition tab

The **Definition** tab allows you to define key parameters that govern the application of rate riders within nGenue. This section includes fundamental attributes such as measurement units, billing periods, delivery settings, and classification details. These fields help ensure that rate riders are configured accurately, aligning with regulatory requirements and business needs.

| Field | Description |
|---|---|
| Usage Unit of Measure | Defines the unit of measurement for gas usage applicable to the rate rider, such as **Therm, MMBTU, CCF** or **MCF**. This unit determines how gas volumes are calculated and billed. |
| Calendar Period | Specifies the billing or operational period used for rate calculations (**Calendar Month or Mid Month/Cycles**). This could be a monthly, quarterly, or annual cycle, ensuring rates align with the appropriate time frames. |
| Delivery Rounding | Determines how gas delivery quantities are rounded in calculations (**None, Therm, MM, 10 MM**). Rounding rules can impact billing accuracy and should be configured to align with regulatory or contractual requirements. |
| Delivery Priority | Sets the priority level for gas deliveries under the rate rider. This can influence gas allocation, scheduling, and supply chain decisions, especially during peak demand periods. |
| Rate Rider Type | Identifies whether the rate rider applies to **Residential** or **Commercial** customers. This classification helps define pricing structures and eligibility criteria. |
| Enable Storage Targets | Allows users to define storage-related targets, ensuring gas availability for peak demand periods. This is particularly useful for managing seasonal fluctuations in gas consumption. |
| Default Target Category | Defines the storage category. Required if storage targets are enabled. |
| Peak months | Defines specific months (e.g., 11 to 3 for winter) where peak demand pricing, adjustments, or additional charges apply. Helps utilities manage high-demand periods efficiently. |
| Default Meter Type | Sets the default classification of meters used for consumption tracking and billing. Examples include analog meters, digital meters, and smart meters, each affecting data collection and accuracy. |
| Tariff Sub-group | Categorizes customers into specific sub-groups within a tariff structure. Different sub-groups may have unique pricing models, contract terms, or regulatory considerations. |
| GL Revenue Mapping | Links revenue-related transactions associated with the rate rider to the appropriate General Ledger (GL) account. Ensures accurate financial reporting and tracking of revenue streams. |
| GL Expense Mapping | Maps expenses related to the rate rider, such as operational costs, maintenance, or administrative fees, to the appropriate GL account. Helps maintain accurate cost tracking and financial analysis. |
| Enable POR | Enables Purchase of Receivables processing where applicable. |

![ldc_configure_3](../images/ldc_rider_3.png)

#### 2. Misc. Requirements tab

The **Misc. Requirements** tab provides additional settings that help manage contract reminders, consumption estimate alerts, and collection letter preferences. These configurations ensure accurate communication with end users, prevent potential billing issues, and streamline supply deal assignments.

| Field | Description |
|---|---|
| Show Tariff Message on Billings | Enables a tariff-based message to appear on invoices, providing end users with relevant regulatory or contractual information about their rate rider. |
| Message Effective Date | Specifies the date when the tariff message becomes active on invoices. This field is enabled only when the tariff message option is selected. |
| Tariff-based message on invoice | Defines the content of the message displayed on customer invoices. |
| Require Contract Reminder (Days Prior) | Allows users to set up an automated contract renewal reminder a specified number of days before the contract's expiration. This helps in proactive contract management and reduces the risk of service interruptions. |
| Alert when consumption estimates deviate more than (%) from actual | Triggers an alert when the estimated gas consumption deviates by a specified percentage from the actual usage. Helps detect anomalies, prevent billing disputes, and improve forecast accuracy. |
| By default, prevent end users from receiving collection letters | When enabled, prevents end users from being sent collection letters automatically. This can be useful for customers with special agreements or those on payment plans. |
| Preferred Supply Deal Assignment Method | Defines whether supply deals should be assigned manually or automatically. <br>**Manual**: Requires users to assign supply deals manually, offering more control over allocations. <br>**Automatic**: System assigns the most suitable deal based on predefined logic, minimizing manual effort and improving efficiency. |

![ldc_configure_4](../images/ldc_rider_4.png)

#### 3. End Users tab

The **End Users** tab allows users to associate specific customers with the configured rate or rider. This ensures that the correct pricing, surcharges, and tariff conditions apply to designated end users. The tab provides options to add, remove, or modify end-user assignments, ensuring flexibility in rate application.

#### 4. Notes tab

The **Notes** tab provides a space to capture important details, comments, or justifications related to the rate or rider configuration. Users can document explanations for rate adjustments, internal approvals, or any specific considerations that may affect future rate modifications. Keeping detailed notes ensures transparency and consistency in rate administration.  

#### 5. Special Clauses tab

The **Special clauses** tab is used to define any additional terms, conditions, or exceptions that apply to the rate or rider. This can include contractual obligations, regulatory compliance clauses, or customer-specific agreements. Special clauses help in maintaining legal and operational clarity regarding the application of the rate/rider.  

#### 6. Annual Load Allocation tab

The **Annual load allocation** tab is used to define how the total annual gas consumption is distributed across different months. This tab helps in forecasting, scheduling deliveries, and managing seasonal demand fluctuations. By configuring monthly allocation percentages, users can ensure that gas supply and billing align with actual usage patterns. This is particularly useful for adjusting supply during peak winter months when heating demand is high or reducing allocations in summer months with lower consumption. Proper configuration of this tab enhances operational efficiency and prevents supply imbalances. 

| Field | Description |
|---|---|
| Monthly Allocation (Jan-Dec) | Defines the percentage of total annual consumption assigned to each month. |
| Total Load Allocation | Displays the total of all monthly percentages and validates allocation completeness. |


![ldc_configure_5](../images/ldc_rider_5.png)

Review all details to ensure accuracy and click on `Save changes to current LDC Tariff Definition` button to finalize the LDC creation.

---

### Step 3: Save the configuration

1. Review all configured tabs.
2. Click `Save`.
3. The rate rider configuration is saved successfully.

---

### Step 4: Verify the configuration

1. Confirm that:

      - The rate rider appears in the list  
      - All required fields are populated  
      - Assigned users and configurations are correct  

     The rate rider is verified and ready for operational use.

---

## Key points

- LDC configuration controls billing, allocation, and reporting
- Default values reduce manual errors
- Rates directly impact financial calculations
- GL mappings ensure accurate accounting
- Pools and pricing enable flexible billing

---

## Summary

The **LDC Configuration** screen enables you to define the operational, financial, and regulatory structure of a Local Distribution Company in nGenue.

By configuring rate riders and assigning users, you ensure accurate billing, compliance, and efficient gas distribution management in **nGenue**.

---



<!-- ### Next steps

1. Add the rate rider charge definition customer charge
1. Add the rate rider charge definition administrative charge
1. Add the rate rider charge definition distribution charge
2. Add charges to the configured charge definitions
2. Add charge definitions to the rate rider
2. Add contract demands to the rate rider
2. Update rate rider for end user
2. Configure rate schedule.

--- -->

