# Add pipeline, zone, and location (PZL)

<!-- This guide explains how to configure a pipeline, define zones, and assign locations within the nGenue application using the **PZL Configuration** screen.

Pipeline configuration establishes the structural framework required for nominations, scheduling, settlements, rate application, and reporting. Proper setup ensures accurate gas movement tracking and financial processing across operational workflows. -->

This guide explains how to configure a pipeline, create zones, and assign locations in nGenue.

Pipeline configurations define the structure used for nominations, scheduling, settlements, and reporting. Proper setup ensures accurate gas movement tracking and financial processing across operational workflows.

---

## Prerequisites

Before you configure a pipeline, ensure that:

- You have permission to add or modify records in the **PZL Configuration** screen.
- A [supply region](./configure_supply_region.md) is already configured.

---

## Procedure to configure a PZL

### Step 1: Access the PZL Configuration screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *PZL* in the search bar.
4. Select `PZL Configuration` from results.

    ![pzl_navigation](./images/pipeline_1.png)

5. The screen contains two main sections:

     * **Pipeline Selection** – Displays configured pipeline records and allows creation, editing, and deletion.
     * **Supporting Pipeline Configuration and Rates** – Allows configuration of zones, locations, interconnects, contracts, rates, and master data.
         ![pzl_structure](./images/pipeline_2.png)

7. Use these following action icons:

    | Icon | Description |
    |------|------------|
    | ![](./images/icons/add_record_icon.png) | Add a new pipeline record |
    | ![](./images/icons/edit_record_icon.png) | Edit the pipeline record detail |
    | ![](./images/icons/save_icon.png) | Save the pipeline record |
    | ![](./images/icons/edit_current_icon.png) | Cancel updates |
    | ![](./images/icons/delete_icon.png) | Delete a pipeline record |

    ![pzl_selection](./images/pipeline_3.png)

---

### Step 2: Create a pipeline record

Before configuring zones and locations, you must first add a pipeline record.

You can create a pipeline record from the **PZL Configuration** screen or the **Pipeline** screen. The **Pipeline** screen is recommended for entering master details.

1. Navigate to the **Pipeline** screen.
2. Click `Add a pipeline record`.

     ![pipeline_record_1](./images/pipeline_record_1.png)

3. The **Pipeline Configuration** screen opens with multiple tabs where you enter the pipeline information.

4. In the **General Info** tab, enter the required pipeline identification and configuration details.
     
    | Field | Description |
    |---|---|
    | Pipeline ID                              | A system-generated unique identifier assigned to each pipeline record. This value is used internally by the application to maintain referential integrity across transactions, contracts, nominations, settlements, and reporting modules. Users typically cannot edit this field once the pipeline is created. |
    | Name                                     | The full descriptive name of the pipeline used throughout the application. This name appears in transaction screens, deal configuration, reporting modules, and operational workflows. A clear and consistent name helps operational users identify the correct pipeline during deal entry, nominations, and reporting. |
    | Code                                     | A short, unique code representing the pipeline. This code is often used in integrations, reporting exports, and system configurations where a shorter identifier is required instead of the full pipeline name. It may also be referenced in EDI transactions and external integrations. |
    | Contact                                  | Specifies the primary operational contact for the pipeline organization. This may represent the individual or department responsible for pipeline coordination, operational issues, or settlement inquiries. Providing a contact ensures operational teams know whom to reach when issues arise related to nominations, imbalances, or deliveries. |
    | Voice | Stores the primary phone number associated with the pipeline contact or operational desk. This number is typically used when immediate operational coordination is required, such as during nomination adjustments, scheduling issues, or imbalance resolution. |
    | E-Mail | Stores the primary email address used for communication with the pipeline operator or operational contact. This address may be used for sending notifications, settlement reports, confirmations, or operational communications. |
    | Fax                                      | Stores the fax number associated with the pipeline contact. While modern communication often relies on email or EDI, some organizations still maintain fax numbers for formal document exchange or regulatory purposes.  |
    | Home Page                                | Stores the website or portal URL for the pipeline company. This can provide quick access to the pipeline operator's official website, tariff information, scheduling systems, or operational notices. Maintaining this link helps operational users quickly access external pipeline resources when necessary. |
    | Nom Pathing Model | Defines how gas transportation paths are modeled for nominations within the pipeline network. This setting determines how the system evaluates movement from receipt locations to delivery locations. The dropdown includes the following options:<br><br>**Pathed** – Gas must move through predefined receipt-to-delivery paths configured in the system.<br><br>**Non-Pathed** – Gas movement does not require predefined paths. Receipt and delivery points can be used without routing constraints.<br><br>**Pathed Non-Threaded** – Gas movement follows defined pipeline paths, but the system does not enforce sequential threading of each path segment, allowing more flexible routing. |
    | General Ledger Vendor Link               | Associates the pipeline with a vendor record in the accounting or general ledger system. This link enables the system to map pipeline-related financial transactions, such as transportation charges or settlement invoices, to the appropriate accounting vendor.  |
    | Decimal Places                           | Defines how many decimal places the system uses when storing or displaying pipeline-related quantities or calculations. This affects volume precision in nominations, deliveries, and settlement calculations. For example, setting this to two decimal places ensures that calculations round or display values accordingly. If precision is set incorrectly, volume calculations may appear inconsistent or cause rounding discrepancies in reporting or settlement processes.                        |
    | Rounding                                 | Determines the rounding rule applied to calculated quantities for the pipeline. This setting ensures consistency in how numeric values are rounded when calculations occur, such as during volume allocation or settlement. Different pipelines may require specific rounding standards based on regulatory or operational requirements. If rounding rules are not configured correctly, calculated totals may not match external pipeline reports or settlement statements. <br>The dropdown includes:<br><br>**Standard Rounding** – Applies standard mathematical rounding rules where values of .5 or greater round up.<br><br>**Round Up** – Always rounds values upward to the next decimal value regardless of the decimal fraction.<br><br>**Round Down** – Always rounds values downward, ensuring the calculated quantity never exceeds the original value.|
    | Supply Region (Default for Supply Deals) | Defines the default supply region automatically applied when creating supply deals associated with the pipeline. The dropdown lists supply regions configured in the **Supply Region** setup. Selecting a default region helps maintain consistency when creating supply transactions and reduces manual data entry. ||
    | Default Settlement Address               | Stores the physical or mailing address used for settlement-related correspondence with the pipeline operator. This address may appear on settlement documents, payment instructions, or reconciliation reports. Maintaining this address ensures that settlement communications are directed correctly. If this field is left blank, users may need to manually reference settlement contact details outside the system.                                                                                |
    | Default Settlement Email Recipient(s)    | Defines one or more email addresses that automatically receive settlement-related communications for this pipeline. These communications may include settlement statements, reconciliation reports, or invoice notifications. Configuring this field ensures that key stakeholders automatically receive settlement information. |
    | ETRM ID                                  | Stores the identifier used to link this pipeline record to an external Energy Trading and Risk Management (ETRM) system. This mapping ensures data synchronization between the nGenue system and external trading platforms. If the ID is not configured or mismatched, integrations between systems may fail or create duplicate records.                                                                                                                                                              |
    | CRM ID | Stores the identifier used to link the pipeline record to a Customer Relationship Management (CRM) system. This mapping allows pipeline information to be synchronized with CRM platforms for customer engagement, relationship tracking, or operational coordination. If not configured, CRM integrations may not correctly recognize or associate the pipeline record.                                                                                                                                |
    | GL ID                                    | Stores the identifier used to link the pipeline record with the financial accounting or general ledger system. This identifier supports financial integrations and ensures pipeline-related charges are mapped to correct accounting structures. If the GL ID is incorrect, financial reporting or accounting postings may be misallocated.                                                                                                                                                             |
    | Sales Portal ID                          | Stores the identifier used to connect the pipeline record with external sales or customer-facing portals. This mapping ensures that pipeline information, delivery points, or availability data can be referenced within external sales platforms. If not configured, the pipeline may not appear correctly in integrated sales or customer portals. |

    ![pipeline_record_2](./images/pipeline_record_2.png)

5. In the **Details** tab, define operational settings such as commodity type, unit of measure, legal entity, and time zone.

    | Field | Description |
    | --- | --- |
    | Start Date               | Defines the date from which the pipeline configuration becomes valid in the system. Transactions, deals, nominations, or operational activities associated with this pipeline cannot be processed before this date. |
    | End Date                 | Specifies the date until which the pipeline configuration remains valid. After this date, the pipeline is considered inactive for operational activities such as deal creation, nominations, or scheduling. If this field is left blank or set far in the future, the system assumes the pipeline remains operational indefinitely. Setting an end date is useful when a pipeline contract expires, when an operational relationship ends, or when the pipeline configuration is replaced by another record.                                                                                         |
    | Active                   | Indicates whether the pipeline is currently active and available for operational use in the system. This checkbox should be selected by default. This means the pipeline becomes selectable in operational modules such as deal entry, nominations, pathing, and reporting. If this checkbox is not selected, the pipeline remains stored in the system for historical reference but cannot be used for new transactions or operational processes. |
    | Is On System | When this checkbox is selected, it represents a pipeline that is not actively used for operational processing but is maintained in the system as a **virtual** or **reference pipeline**. Such pipelines are typically created for informational purposes, reporting references, or to represent external pipeline structures that are not directly managed within the system. When creating a new pipeline record, this checkbox remains unchecked by default. This distinction helps clearly differentiate between pipelines that are actively used for operational workflows and those maintained only for reference or analytical purposes within the system. |
    | Is Enable Zones | Determines whether the pipeline operates using multiple operational zones within the system. This checkbox is selected by default, indicating that the pipeline is segmented into zones. Many pipelines divide their network into zones to support operational routing, transportation pricing structures, tariff calculations, and scheduling logic. If this checkbox is unchecked, the pipeline is treated as a single continuous operational segment, meaning zone-level configuration is not required and all pipeline locations operate under the same structure without zone differentiation. |
    | Commodity | Specifies the type of commodity transported through the pipeline. This field determines the commodity classification used for operational processing, transaction handling, and reporting associated with the pipeline. By default, **Natural Gas** is automatically populated because most pipeline configurations in the system are designed for natural gas transportation. However, if the organization manages multiple commodities, such as **Oil**, **Natural Gas**, or **Electricity**, you can select the appropriate commodity from the dropdown list based on the operational use of the pipeline. The values available in this dropdown are derived from the **Commodities** configuration screen. |
    | Peak Start MO            | Defines the starting month of the peak operational period for the pipeline. Peak periods typically represent high-demand months when transportation demand and pricing structures differ from off-peak months. When configured, the system uses this value in pricing calculations, seasonal contract logic, and operational reporting. |
    | Peak End MO              | Defines the ending month of the pipeline’s peak operational period. Together with the Peak Start MO field, this determines the full seasonal peak window used in pricing models, tariff calculations, and operational analytics. |
    | Unit of Measure (UOM)    | Defines the measurement unit used for gas quantities transported through the pipeline. Common units include Dekatherms (Dth) or other energy-based units. This configuration ensures consistency across nominations, deal volumes, settlements, and reporting. When correctly configured, the system can accurately convert and interpret gas volumes.    |
    | Default Legal Entity ID | Defines the legal entity associated with pipeline transactions by default. The dropdown values are populated from the **Internal Book Structure** screen. Selecting a default legal entity ensures that deals and operational transactions automatically align with the correct organizational entity. |
    | Currency | Defines the currency used for financial transactions related to the pipeline. The dropdown values are populated from the **Currency** configuration in the system. Examples include:<br><br>**USD – US Dollar**<br>**CAD – Canadian Dollar**<br>**EUR – Euro**<br><br>The selected currency is used for transportation charges, settlements, invoicing, and financial reporting. |
    | Default Business Unit ID | Defines the business unit responsible for operational activities associated with the pipeline. The dropdown values are derived from the **Internal Book Structure** screen. This helps organize operational responsibilities and financial reporting across business divisions. |
    | Time Zone                | Specifies the time zone used for operational activities associated with the pipeline. This configuration ensures that nominations, scheduling deadlines, transaction timestamps, and operational reports align with the pipeline’s local operating time. Correct time zone configuration is critical for scheduling and nomination cut-off times. |
    | Last Updated             | Displays the timestamp of the most recent modification made to the pipeline configuration. This field is automatically maintained by the system and helps administrators track configuration changes. It is useful for auditing purposes and identifying when configuration updates occurred. |
    | Updated By               | Displays the user account that last modified the pipeline configuration. This system-generated field supports audit tracking and accountability by identifying who made the most recent changes. It cannot typically be edited manually and helps organizations maintain change management visibility. |

    ![pipeline_record_3](./images/pipeline_record_3.png)

6. The **LDCs Served** tab displays the Local Distribution Companies associated with the pipeline. The information in this tab is automatically populated based on configurations defined in the **LDC Configuration > Pipelines Servicing this LDC** screen. <br>

    To associate an LDC with the pipeline:
         
     1. Open the **LDC Configuration** screen.
     2. Create or edit an LDC record.
     3. Add the pipeline under **Pipelines Servicing this LDC**.

         ![pipeline_record_3](./images/pipeline_record_4.png)

     4. Save the configuration.
     5. Once saved, the pipeline-LDC relationship automatically appears in the **LDCs Served** tab.


7. The **Contacts** tab allows you to store operational contacts associated with the pipeline.<br>

    To add a contact:

     1. Click the `Add New Contact` icon.
     2. Enter the required contact information.

        | Field | Description |
        | --- | --- |
        | First Name                         | Specifies the first name of the pipeline contact person. This field identifies the individual responsible for communication related to pipeline operations, settlements, or scheduling. Providing the first name helps users quickly recognize the contact when coordinating operational issues or resolving scheduling questions. |
        | Middle Name                        | Stores the middle name or middle initial of the contact person. This field is optional and is primarily used to provide additional identity details when multiple individuals have similar names. If not provided, the system still saves the contact record without affecting system functionality.                                                                                                                                                                    |
        | Last Name                          | Specifies the last name or surname of the pipeline contact person. Together with the first name, this field uniquely identifies the contact within the pipeline configuration. Accurate entry ensures clear identification when operational teams search or reference contacts during communication. If the last name is missing, identifying the correct contact may become difficult when multiple contacts are stored.                                               |
        | Title                              | Defines the professional title or role of the contact person within the pipeline organization (for example, Operations Manager, Scheduling Coordinator, Settlement Analyst). |
        | Phone Voice                        | Stores the primary voice telephone number for the contact. This number is typically used for operational discussions such as nomination issues, scheduling coordination, or urgent operational matters. If this field is populated, users can directly call the contact for immediate assistance. If left blank, teams may need to rely on other communication channels such as email.                                                                                  |
        | Phone Cell                         | Stores the mobile or cellular phone number of the contact. This number may be used for urgent operational communication when the contact is not reachable through their office phone. Maintaining this field improves responsiveness during time-sensitive operational situations such as scheduling cutoffs or pipeline disruptions. If not provided, the contact may be harder to reach outside of office hours.                                                      |
        | Phone Fax                          | Stores the fax number associated with the contact. Although fax communication is less common today, some pipeline operators still use fax for official documentation or confirmations. If the organization does not use fax communication, this field may remain empty without affecting system functionality.                                                                                                                                                          |
        | E-Mail                             | Stores the primary email address of the contact person. This field is critical for sending operational notifications, settlement communications, confirmations, or documentation related to pipeline operations. If the email address is entered correctly, users can send messages or automated communications directly to the contact. If missing or incorrect, important operational communications may fail to reach the intended recipient.                        |
        | Address                            | Captures the mailing or business address of the contact person or their organization. This information may be used when sending official correspondence, settlement documents, or regulatory communications. Maintaining a correct address ensures physical documentation reaches the correct location. If left blank, physical document distribution may require manual lookup.                                                                                        |
        | City                               | Specifies the city associated with the contact’s mailing address. This helps complete the address record and provides geographical context for the contact. If not provided, the address information may be incomplete.                                                                                                                                                                                                                                                 |
        | State                              | Defines the state or region associated with the contact’s address. This field helps identify the geographic location of the contact, which can be useful for regulatory reporting, mailing purposes, or operational coordination. If not selected, the address record may remain incomplete.                                                                                                                                                                            |
        | Zip / Postal Code                  | Stores the postal or ZIP code corresponding to the contact’s address. This information ensures proper routing of physical mail or documentation. If omitted, postal deliveries may require manual verification of the address.                                                                                                                                                                                                                                          |
        | Send Email (Document Distribution) | When this checkbox is selected, the system identifies this contact as eligible to receive documents via email. This may include operational reports, settlement statements, confirmations, or other automated communications generated by the system. If this option is not selected, the system will not include this contact in automated email distributions.                                                                                                        |
        | Send PO (Document Distribution)    | When selected, the system designates this contact as a recipient for purchase order (PO) related communications. This is typically used when purchase orders, transaction confirmations, or procurement-related documents must be sent to a pipeline representative. If not selected, the system will not include the contact in PO-related document distributions.                                                                                                     |
        | Notes                              | Provides an area where users can record additional information about the contact, such as availability hours, communication preferences, escalation roles, or operational responsibilities. This field supports internal documentation and helps teams understand when and how to communicate with the contact. If left blank, no additional descriptive information is stored for the contact.                                                                         |
        
     3. Click `OK`.

8. Click `Save` to complete the pipeline configuration.

9. The newly created pipeline record appears in both the **Pipeline** screen and the **PZL Configuration** screen. Continue configuring zones, locations, and other pipeline operational structures further.

---

### Step 3: Create a pipeline zone

1. In **Supporting Pipeline Configuration and Rates** section, go to **Zone and Locations** tab. 
2. Click `Add Zone Record`.

    ![new_pipeline_zone](./images/pipeline_5.png)

3. Enter a name for the pipeline zone being configured and a unique identifier in the **Name** and **Code** fields, respectively.

4. Verify the **Pipeline** field is auto-populated.

5. Enter a numeric value in `Sort Order`. <br> The **Sort Order** field is used to determine the display or processing order of zones in a pipeline. This field allows you to assign a numerical value to each zone, defining its priority or sequence relative to other zones. <br> **For example**, if you have three pipeline zones, **Zone A** with sort order 1, **Zone B** with sort order 2, **Zone C** with sort order 3, then the zones will appear or be processed in the order: **Zone A → Zone B → Zone C.**

6. Enter optional details in `Comments`.

7. Click `Save`.

    ![save_pipeline_zone](./images/pipeline_6.png)

    The pipeline zone is created and linked to the pipeline.

8. The zone appears in **Pipeline Zones** and also under the **Supporting Pipeline Configuration and Rates** section.

    ![preview_pipeline_zone](./images/pipeline_7.png)

---

### Step 4: Create a pipeline location

1. Navigate to `Supporting Pipeline Configuration and Rates > Locations`.
2. Click `Add Location Record`.

    ![new_pipeline_location](./images/pipeline_8.png)

3. Enter required fields:

     ![pipeline_location](./images/pipeline_16.png)

    | Field | Description |
    | --- | --- |
    | ID| System-generated unique identifier assigned to each pipeline location record. This value is automatically created when the location is saved and is used internally by the system to uniquely reference the location in transactions, nominations, contracts, pathing rules, and reporting modules. |
    | Nick Name| Enter the descriptive name of the pipeline location. This represents the physical or logical point where gas can be received, delivered, stored, or transferred within the pipeline network. The location name appears in operational screens such as **Deal Management, Nominations, Scheduling, and reports**, allowing users to clearly identify the point where gas flows into or out of the pipeline. |
    | Abbrev| Enter a short abbreviation that uniquely identifies the pipeline location. This abbreviation is often used in operational grids, reports, and integration messages where shorter identifiers improve readability. |
    | Meter # | Enter the meter number associated with the pipeline location. This is an optional field. Meter numbers represent the measurement device used to track the actual gas volume entering or leaving the pipeline at that point. This field supports reconciliation between measured gas quantities and scheduled or nominated volumes.|
    | EBB Name| Enter the Electronic Bulletin Board (EBB) name used by the pipeline operator. The EBB name is the identifier used in external pipeline scheduling systems for nominations, confirmations, and gas scheduling communications.|
    | Pipeline| Select the pipeline to which this location belongs. The dropdown values are populated from the **PZL Configuration** screen. Selecting the pipeline links this location to a specific transportation system and ensures that nominations and pathing rules are correctly associated with that pipeline. |
    | Pipeline Zone | Select the pipeline zone where this location resides. The dropdown values are populated from the **PZL Configuration** screen. Zones divide the pipeline network into operational segments used for scheduling, transportation tariffs, and operational constraints.|
    | Up Down Name| Enter the upstream or downstream identifier for the location. This name helps define the direction of gas flow relative to other pipeline locations and may be used when defining pipeline paths or scheduling routes. This is an optional field. |
    | Pipeline Location Type| Select the operational type of the location. The selected type is used for reference purposes and does not determine how the system treats the location in scheduling, pathing, or trading workflows.<br><br>**Point** – physical injection or withdrawal location.<br>**Pool** – aggregation point where gas is pooled before distribution.<br>**Citygate** – delivery point to an LDC.<br>**Interconnect** – connection point between two pipelines.<br>**Storage** – gas storage facility.<br>**Gathering** – collection point for gas from wells.<br>**Virtual** – logical point used for balancing or accounting purposes. |
    | Pipeline Loc Sub Group| Select the subgroup classification for the pipeline location. This field is hard-coded in the application and is optional. Subgroups help categorize locations for operational reporting or configuration segmentation. |
    | LDC | This field is enabled when **Pipeline Location Type** is selected as **Citygate**, where gas is delivered from the pipeline to a distribution utility. Select the Local Distribution Company associated with the pipeline location. The dropdown values are populated from the **LDC Configuration** screen.|
    | LDC Pool (Optional) | This field is enabled when **Pipeline Location Type** is selected as **Citygate**. Pools represent aggregation points where gas volumes are grouped for allocation or settlement. Select the LDC pool associated with the location. The dropdown values are populated from the **LDC Pool Configuration** screen. |
    | City| Enter the city where the pipeline location exists. This information provides geographic context for the location and may be used for regulatory or operational reporting. |
    | County| Enter the county where the pipeline location exists. County information may be used for regional classification, compliance reporting, or geographic analysis.|
    | State | Select the state where the pipeline location is located. This field helps categorize locations geographically and may be used for regulatory reporting or jurisdictional classification.|
    | Supply Region | Select the supply region associated with the location. The dropdown values are populated from the **Supply Region** screen. Supply regions group pipeline locations into broader sourcing or delivery regions for gas supply analysis and reporting.|
    | Mile Marker | Enter the mile marker indicating the exact physical point along the pipeline. Mile markers are used by pipeline operators to identify the geographic position of assets and assist with maintenance, inspections, and operational mapping. This is an optional field. |
    | Valuation Pool| Select the valuation pool used for financial valuation of transactions at this location. The dropdown values are populated from the **Supply Valuation Pools** screen. Valuation pools group locations that share common pricing references for settlement and financial calculations.|
    | By Default Include in Transport Agmt Valuations | When selected, the system automatically includes this location in the **Pipeline Contracts** screen and selects the **Enable Transport Valuation** checkbox. The receipt and delivery points associated with this location are automatically populated. If this checkbox is not selected, users must manually define receipt and delivery points when configuring transportation agreements.|
    | Active| Indicates whether the pipeline location is currently active in the system. This checkbox is selected by default whenever a new pipeline location is added. This field is primarily used for reference purposes. |
    | Allow Delivery| Determines whether the pipeline location can be selected as a delivery point when creating deals, nominations, or pipeline contracts. This checkbox is selected by default and is primarily used for reference purposes. |
    | Allow Receipt | Determines whether the location can be selected as a receipt point where gas enters the pipeline network. This checkbox is selected by default and is primarily used for reference purposes. |
    | Commonly Used | This feature is currently not in use. Selecting or clearing the checkbox has no effect in the system. |
    | Enable Forecasts| This is an optional field. When selected and the record is saved, the **Forecast** tab becomes available. Users can create forecast records for the location to estimate gas volumes expected during peak and off-peak months.|
    | Traded| When selected, the pipeline location is displayed in the **Deal Management** screen and can be used in trading deals, pricing calculations, and exposure reports. If unchecked, the location is hidden from trading activities but may still be used for operational scheduling.|
    | Start Date| Specifies the date when the pipeline location becomes operationally active. Transactions and nominations referencing this location cannot occur before this date. |
    | End Date| Specifies the date when the pipeline location becomes inactive. After this date, the location cannot be used for new operational transactions.|
    | Market Areas| Select the market area associated with the location. The dropdown values are configured in **PZL → Master Data → Market Areas**. Market areas group locations for regional reporting and trading analysis. This is an optional field. |
    | Operational Areas | Select the operational area associated with the location. The dropdown values are configured in **PZL → Master Data → Operational Areas**. Operational areas help organize locations for scheduling and operational management. This is an optional field.|
    | Last Updated| Displays the timestamp indicating when the pipeline location record was last modified. This value is automatically generated by the system and supports configuration auditing. |
    | Updated By| Displays the username of the user who last modified the pipeline location configuration. This helps track configuration ownership and maintain audit transparency.|
    | ETRM ID | External identifier used to link this location with records in an **Energy Trading and Risk Management (ETRM)** system. This mapping supports integration between operational and trading platforms.|
    | CRM ID| Identifier used to associate the pipeline location with records in the **Customer Relationship Management (CRM)** system. |
    | GL ID | General Ledger identifier used to map financial transactions related to this location to accounting records in the finance system.|
    | Sales Portal ID | Identifier used to link this pipeline location to external **sales or customer portals**, allowing customers or sales teams to reference the location in external platforms.|

5. Click `Save`.

    ![save_pipeline_location](./images/pipeline_9.png)

    The pipeline location is created and available for scheduling and transactions.

6. The location appears in **Pipeline Location** and also under the **Supporting Pipeline Configuration and Rates** section.

    ![view_pipeline_location](./images/pipeline_10.png)

---

## Additional configurations

### Step 5: Interconnects

**Interconnects** are vital points in the natural gas pipeline infrastructure where multiple pipeline systems converge to transfer, exchange, or reroute gas. These connections enable seamless integration across regional or interstate networks, ensuring efficient gas transportation from producers to end-users.

1. Navigate to the `Interconnects` tab.
2. Click `Add Pipeline Interconnect Record`.

    ![new_interconnect](./images/pipeline_11.png)

3. Enter a name of the interconnect.
4. Select the **Pipeline** and the **Pipeline Locations** from the dropdown in **Location 1** and **Location 2** fields.

5. Additional checkboxes:
     1. **Interconnect Allows Receipts**: This checkbox is selected by default. When enabled, the system allows natural gas to be received into the pipeline system through this interconnect. This means gas can enter the pipeline from the connected pipeline or network. If this checkbox is not selected, the interconnect cannot be used as a receipt point during nominations or scheduling.
     2. **Interconnect Allows Delivery**: This checkbox is selected by default. When enabled, the system allows natural gas to be delivered out of the pipeline system through this interconnect to the connected pipeline. If this checkbox is not selected, gas cannot exit the pipeline through this interconnect.
     3. **Commonly Used**: This feature is currently not in use. Selecting or clearing this checkbox does not affect system behavior. 

6. Click **Save**.

    ![save_interconnect](./images/pipeline_12.png)

    !!!note
        Two pipelines with configured zones and locations must exist before creating an interconnect.

---

#### Rate schedules

The **Rate Schedules** tab defines the rate schedules and applicable charge types for the selected pipeline. Detailed setup steps are available in the [Define rate schedule](./configure_rates_tariffs.md#step-3-setup-rate-schedules) section.

---

#### Fuel and rates

The **Fuel and Rates** tab captures applicable charges and in-kind fuel percentages. Detailed configuration steps are available in the [Defining fuel and rates](./configure_rates_tariffs.md#step-4-setup-fuels-and-rates) section.

---

#### Charge definitions

The **Charge Definitions** tab lists and defines the various charges applicable to a selected pipeline. The data captured in this tab is the basis for defining how a rate schedule is applied to nominations and settlements. The details help determine when a charge is applied: seasonally, against usage, as a fixed fee, as part of storage or transport, etc.

The procedure to define a new charge definition is described in the [how to add a charge definition for a pipeline](./configure_rates_tariffs.md#step-2-define-the-charge-definitions) section.

---

#### Contracts

The **Contracts** tab is designed to maintain and manage all agreements that relate to how gas is transported, stored, or transacted through a pipeline. This is an essential area for any company dealing with the movement or sales of natural gas, as it defines the contractual framework under which gas flows are managed and commercial activities are executed.

This contracts tab is subdivided into three key sub-tabs: **Storage Contracts**, **Transport Agreements**, and **Counterparty Contracts**. Together, they form the backbone of pipeline-related commercial operations.

![contracts_tab](./images/pipeline_14.png)

These tabs serve different but interrelated purposes:

* **[Storage Contracts](../counterparty_contract/configure_counterparty_contract.md)**: This tab focuses on agreements with pipeline or third-party storage providers, enabling gas injection and withdrawal services across different time periods. This is useful in managing seasonal imbalances or take advantage of price fluctuations.
  
* **[Transport Agreements](../etrm/pipeline_contracts.md#transport-agreement-tab)**: This tab documents contracts that grant the right to move gas across a specific route within a pipeline network. These can be firm (guaranteed capacity) or interruptible (available if space permits), and they ensure that distributors or suppliers operates within contractual limits when nominating gas flows.
  
* **[Counterparty Contracts](../counterparty_contract/configure_counterparty_contract.md)**: This tab handles commercial agreements between your company and external trading partners, such as marketers, utilities, LDCs, or producers. These agreements govern the sale, purchase, or exchange of gas using a pipeline as a transit route, but they are independent of the pipeline operator.

Configuring each of these tabs accurately ensures that nGenue can properly validate transactions, enforce limits, apply charges, and streamline financial settlement processes.

---

#### Master data

The **Master Data** tab supports accurate modeling, operation, and reporting within the system. It provides the building blocks that other modules (like deal management, nomination, scheduling, and billing) rely on to operate correctly. 

This tab is divided into four sub-tabs: **Market Areas**, **Operational Areas**, **Storage Types**, and **Pipeline Constants**. These are not contracts or transactional data, but rather setup data that define the pipeline’s physical layout, functional categorization, and configuration logic.

![master_data_tab](./images/pipeline_15.png)

These sub-tabs are essential for creating a digital twin of the pipeline’s infrastructure and market operation. Each component supports different aspects of pipeline configuration:

* **Market Areas** categorize geographic or commercial areas where gas is bought or sold.
* **Operational Areas** divide the pipeline into segments for internal scheduling and movement of gas.
* **Storage Types** define the categories or classifications of storage (e.g., firm, interruptible).
* **Pipeline Constants** configure key fixed values such as conversion factors, losses, or capacity limits.

Configuring this tab correctly ensures smoother transaction processing, correct charge calculations, and gas balancing.

---

## Key points

- Pipelines define the structure for nominations and scheduling  
- Zones divide pipelines into operational segments  
- Locations represent receipt and delivery points  
- Proper configuration ensures accurate scheduling and settlement  
- Zones and locations must be configured before creating contracts

----

## Summary

The **PZL Configuration** screen defines the structural backbone of pipeline operations in nGenue.

Proper configuration ensures:

- Accurate nominations and scheduling.  
- Structured zone segmentation.  
- Correct rate application.  
- Seamless contract validation.  
- Proper financial settlement and reporting.  

A well-configured pipeline structure supports consistent and reliable system workflows.

---
