# Add a facility to an end user

A facility is used to define a physical location where gas is delivered, measured, managed, and billed within the nGenue application. Facility records capture operational, billing, metering, forecasting, tax, compliance, and customer-specific information required for accurate transaction processing, gas balancing, usage forecasting, invoicing, and reporting activities.

Facilities establish the operational relationship between end users, Local Distribution Company (LDC), pools, pipeline locations, billing structures, tax jurisdictions, and gas-usage profiles. Proper facility configuration ensures accurate gas delivery tracking, operational visibility, customer billing, nomination processing, and financial reconciliation workflows throughout the system.

The **Facility** screen in nGenue is used to create, manage, update, and maintain facility configurations associated with end users. It allows administrators and operational users to configure facility attributes, assign pools and LDC relationships, maintain usage profiles, manage taxes and billing information, track meter activity, store supporting documents, and maintain operational audit history.

---

## Business benefits

* Ensures accurate tracking of gas delivery, usage, and billing at the facility level.  
* Supports proper linkage between end users, LDCs, pools, and pipeline locations.  
* Improves forecasting, nomination planning, and load-balancing accuracy.  
* Centralizes operational, billing, and customer-related facility information.  
* Supports tax compliance and jurisdiction-based billing calculations.  
* Provides auditability and traceability through logs, statistics, and document storage.  
* Improves operational visibility across metering, billing, and settlement workflows.  
* Supports accurate reporting, reconciliation, and customer-service operations.  

---

## Prerequisites

Before adding a facility, ensure that:

* You have permission to add or modify records in the **Facility** screen.  
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* [LDC](../ldcs/ldcs_configure.md), pool, and [end user](../getting_started/end_users/create_end_user.md) configurations are completed.  
* Required pipeline, nomination, and operational setup information is available before facility creation.  
* Applicable billing, tax, and forecasting requirements are reviewed before setup.  

---

## Procedure to add a facility to an end user

### Step 1: Access the Facility screen

1. Log in to the **nGenue** application.  
2. Navigate to the [End user](../getting_started/end_users/create_end_user.md) screen.  
3. Select the required end user.  
4. Click the `Facilities` icon in the header.  

     ![end_user_screen](./images/end_user_screen.png)

5. The **Facility** screen opens.  

6. Review the available sections on the screen:

     * **Facility Selection**: Displays all facilities associated with the selected end user and allows users to search, review, and select facility records.  

     * **Facility Details**: Displays detailed configuration information associated with the selected facility and is used to create, update, or manage facility records.  

        ![facility_screen](./images/add_facility_1.png)

---

### Step 2: Add a facility record

1. In the **Facility Details** section, click the `Add Record` icon.  

2. Enter the facility name.  

3. Complete the following facility details:

     * **LDC Account**: Enter or review the LDC account number associated with the facility.  

     * **Alt1 LDC ID**: Enter an alternate LDC identifier associated with the facility, if applicable.  

     * **Pool**: Select the operational pool associated with the facility for nomination and balancing activities.  

     * **Pool Start Date**: Select the date on which the facility becomes active within the selected pool.  

     * **Pool End Date**: Select the date on which the facility stops participating within the selected pool.  

     * **LDC**: Select the Local Distribution Company associated with the facility.  

     * **PNG**: Enter the pipeline nomination group or operational reference value, if applicable.  

     * **Comment**: Enter internal operational comments associated with the facility.  

     * **End User Comment**: Enter customer-facing comments or facility-specific instructions associated with the end user.  

        ![create_facility](./images/add_facility_2.png)

4. Configure the remaining facility details available under the tabs within the **Facility Details** section.  

---

### Step 3: Configure facility tabs

#### General tab

The **General** tab captures operational, billing, service, EDI, customer-service, and pipeline-related information associated with the facility. This tab acts as the primary operational configuration area for the facility and is used throughout billing, reporting, service-management, and operational workflows.

| Field | Description |
|------|-------------|
| Parent Customer Comment | Captures comments inherited from or associated with the parent customer record. These comments provide customer-level operational visibility at the facility level. |
| Customer Service Rep - Service | Identifies the customer service representative or service category associated with the facility. This field supports internal service ownership and customer-support workflows. |
| Sales Campaign (Optional) | Associates the facility with a sales or marketing campaign for operational tracking and campaign-analysis purposes. |
| SIC Code | Specifies the Standard Industrial Classification code associated with the facility business type. This classification supports reporting, segmentation, and operational analysis. |
| Cycle Billing Group | Associates the facility with a billing-cycle group used to control invoice-generation schedules and billing operations. |
| Primary City Gate | Identifies the primary city gate associated with gas delivery into the utility network for the facility. This field supports nominations, balancing, and operational tracking. |
| Primary Pipeline Location | Identifies the primary pipeline meter or operational delivery location associated with the facility. |
| Secondary City Gate | Identifies the secondary or backup delivery point associated with the facility, if applicable. |
| Secondary Pipeline Location | Identifies the backup or secondary pipeline meter location associated with the facility. |
| EDI Activity – EDI Enrollment Status | Defines the Electronic Data Interchange (EDI) enrollment status associated with the facility. This field supports automated third-party data exchanges between nGenue, LDCs, and operational systems. |
| EDI Activity – EDI Cancellation Reason | Captures the reason associated with EDI cancellation or deactivation for operational tracking and audit purposes. |
| Pipeline - Broker Sign-Up Fee History | Displays historical broker sign-up fee records associated with the facility, including representative, fee amount, creation date, and payment date information. |
| Pending EDI Actions | Displays scheduled or pending EDI activities associated with the facility, including scheduled dates, completion dates, and processing results. |
| Facility Statistics – Stat Type | Defines the statistic category associated with the facility record. |
| Facility Statistics – Stat Value | Displays the recorded value associated with the selected facility statistic. |
| Facility Statistics – Date Calculated | Displays the date and time on which the facility statistic was generated or calculated. |
| Facility Statistics – Stat Note | Captures additional comments or contextual information associated with the facility statistic. |

![general_tab](./images/add_facility_3.png)

---

#### Physical Address and Sales Tax tab

The **Physical Address and Sales Tax** tab manages the facility’s physical location information and tax-related configurations. This information is used to determine tax jurisdictions, validate service locations, manage exemption certificates, and ensure accurate sales-tax calculations during billing operations.

| Field | Description |
|------|-------------|
| Street Address | Defines the physical street address associated with the facility location. |
| State | Identifies the state associated with the facility location and tax jurisdiction. |
| City | Defines the city associated with the facility location. |
| Zip Code | Defines the ZIP code associated with the facility address and taxation region. |
| County | Identifies the county associated with the facility location for tax and jurisdictional processing. |
| Add Tax Certificate | Allows users to upload or attach tax exemption certificates associated with the facility. |
| Add Custom Tax to This Facility | Enables facility-specific tax configurations that override or supplement standard tax rules. |
| Tax Exemptions and Overrides - Display Past History of Exemptions and Rates | Displays historical exemption and tax-rate information associated with the facility. |
| Tax Exemptions and Overrides - Applicable Sales Taxes | Displays all sales taxes applicable to the facility, including tax types, rates, jurisdictions, and effective dates. |
| Tax Exemptions and Overrides - Facility Sales Tax Exemptions | Displays configured tax exemptions and overrides associated with the facility, including exemption rates, marketer exemptions, and LDC exemptions. |

![salestax_tab](./images/add_facility_4.png)

---

#### Profile tab

The **Profile** tab manages gas-usage forecasting, estimation, projection, and load-profile information associated with the facility. This configuration is critical for balancing operations, nomination planning, forecasting calculations, and operational reporting.

| Field | Description |
|------|-------------|
| Weather Zone | Identifies the weather zone associated with the facility location for forecasting and seasonal consumption analysis. |
| Est Annual Usage | Displays the estimated annual gas usage associated with the facility. This value is used throughout forecasting, reporting, and operational-planning workflows. |
| Profile/Projection Calculation Method | Defines the calculation methodology used to generate projected facility usage estimates. |
| Metering Interval (End User) | Defines how frequently meter readings are captured for the facility. |
| Recalculate Annual Estimate | Recalculates estimated annual usage values based on updated forecasting and operational data. |
| Based on History Through [Date] | Defines the historical usage period used for projection and estimation calculations. |
| Estimated Volumes (Jan-Dec) | Displays estimated monthly usage volumes associated with the facility. |
| Facility Uses Gas for Heating | Indicates whether the facility uses gas for heating operations. |
| Facility Uses Gas for Cooling | Indicates whether the facility uses gas for cooling operations. |
| Daily Minimum/Base Load | Defines the facility’s baseline daily gas usage requirements. |
| Maximum Process Load | Defines the maximum operational gas load associated with the facility. |
| Meters – Active | Displays the number of active meters associated with the facility. |
| Meters – All | Displays the total number of active and inactive meters associated with the facility. |
| Weekday Load Profiles | Defines usage-distribution patterns used for forecasting and operational-planning calculations. |

![profile_tab](./images/add_facility_5.png)

---

#### Activity Log tab

The **Activity Log** tab provides a complete audit trail associated with the facility record. This tab tracks operational changes, configuration updates, user activities, timestamps, and modification history associated with the facility. The activity log supports operational troubleshooting, auditing, regulatory review, and historical traceability requirements.

![activity_log](./images/add_facility_6.png)

---

#### Alternate Energy / Custom Fields tab

The **Alternate Energy / Custom Fields** tab is used to capture alternate energy-source information and custom facility-specific data points. This tab provides operational flexibility by allowing organizations to extend standard facility tracking with additional configurable attributes.

| Field | Description |
|------|-------------|
| Alternative Energy Sources | Identifies alternate energy sources associated with the facility, including electricity, propane, solar, wind, methane, diesel generators, fuel oil, and other energy sources. |
| Comments Regarding Alternative Energy Sources | Captures operational notes or comments associated with alternate energy usage at the facility. |
| Custom Facility Data Points – Data Point | Defines the custom facility field name associated with the record. |
| Custom Facility Data Points – Value | Stores the configured value associated with the custom data point. |
| Custom Facility Data Points – When Created | Displays the date and time the custom data point was created. |
| Custom Facility Data Points – Data Source | Identifies the source associated with the custom data value. |
| Custom Facility Data Points – Data Type | Defines the type of value stored within the custom data point. |
| Custom Facility Data Points – Edit | Allows modification of the selected custom data point. |

![custom_field_tab](./images/add_facility_7.png)

---

#### Invoices tab

The **Invoices** tab displays invoice history associated with the facility, including invoice records, billed amounts, due dates, balances, and invoice statuses. This information supports billing validation, customer-service operations, financial reconciliation, and payment tracking workflows.

---

#### Cash Receipts tab

The **Cash Receipts** tab displays payment and receipt information associated with invoices generated for the facility. This tab supports payment tracking, customer-account balancing, financial visibility, and operational reconciliation activities.

---

#### Meter Reads tab

The **Meter Reads** tab is used to manage current and historical meter-reading information associated with the facility. Accurate meter-read information is critical for billing accuracy, usage calculations, forecasting, and operational reporting workflows.

![meter_reads_tab](./images/add_facility_8.png)

---

#### Documents tab

The **Documents** tab stores facility-related electronic documents such as contracts, correspondence, agreements, tax certificates, and operational reports. Centralized document storage improves accessibility, audit readiness, and customer-service efficiency.

---

#### BTU Rates tab

The **BTU Rates** tab manages British Thermal Unit (BTU) rates associated with facility pools. These rates are used during billing calculations, operational processing, and reporting workflows.

| Field | Description |
|------|-------------|
| Specific Pool | Identifies the operational pool associated with the configured BTU rate. |
| BTU Start Date | Defines the effective start date associated with the BTU rate. |
| BTU End Date | Defines the expiration date associated with the BTU rate. |
| BTU Rate | Defines the BTU conversion value used for billing and operational calculations. |
| Date Updated | Displays the date and time the BTU rate was last updated. |
| LDCID | Displays the identifier associated with the LDC linked to the BTU rate. |
| LDC_POOLIT | Displays the internal identifier associated with the LDC pool relationship. |
| LDC_BTU_R | Displays the reference identifier associated with the BTU-rate configuration record. |
| FACILITY_ID | Displays the unique facility identifier associated with the BTU-rate record. |

---

#### Fuel % Rates tab

The **Fuel % Rates** tab manages fuel-percentage rates associated with gas transportation and delivery activities for the facility. These rates support allocation of transportation fuel costs, billing transparency, operational accounting, and reconciliation activities.

---

### Step 4: Save the facility configuration

1. Review all configured facility information.  
2. Click the `Save` icon to store the facility configuration.  
3. The system creates and saves the facility record.  

---

## Facility screen elements

The **Facility** screen contains toolbar icons used to manage facility records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![alt text](../assets/images/icons/add_record_icon.png) | Add Record | Creates a new facility record. |
| ![alt text](../assets/images/icons/edit_record_icon.png) | Edit Record | Opens the selected facility record for modification. |
| ![alt text](../assets/images/icons/save_icon.png) | Save Record | Saves newly created or modified facility records. |
| ![alt text](../assets/images/icons/edit_current_icon.png) | Cancel Changes | Discards unsaved changes associated with the facility record. |
| ![alt text](../assets/images/icons/delete_icon.png) | Delete Record | Permanently removes the selected facility record. |
| ![alt text](../assets/images/icons/validate_a_facility.png) | Validate Facility Is Ready to Activate | Validates whether the facility meets all requirements necessary for activation. |
| ![alt text](../assets/images/icons/activate_facility.png) | Change Facility Status | Changes the operational status associated with the facility. |
| ![alt text](../assets/images/icons/transfer_facility.png) | Transfer Facility to Another End User | Transfers ownership of the facility to another end user. |
| ![alt text](../assets/images/icons/adjust_load_profile.png) | Adjust Load Profile Incrementally | Adjusts facility load-profile information incrementally for forecasting and operational purposes. |

These toolbar actions are available directly within the **Facility** screen.

---

## Key points

* A facility represents the physical location where gas delivery, billing, and operational tracking occur.  
* Facility configuration impacts billing, forecasting, nominations, balancing, and reporting workflows.  
* LDC and pool relationships determine how gas is delivered, allocated, and balanced operationally.  
* Forecasting and load-profile configurations influence gas-demand projections and operational planning.  
* Tax and jurisdiction configurations affect billing accuracy and compliance requirements.  
* Meter reads, invoices, and receipts support accurate operational and financial reconciliation.  
* Activity logs and document storage provide operational traceability and audit readiness.  
* Accurate facility setup is critical for reliable billing, forecasting, and operational processing.  

---

## Summary

A facility is used to define and manage the physical location where gas delivery, billing, forecasting, and operational processing occur within nGenue.

The **Facility** screen supports comprehensive facility management by enabling organizations to configure operational details, forecasting information, tax relationships, usage profiles, billing records, metering data, and customer-service information within a centralized operational workflow.

Proper facility configuration helps ensure accurate billing, operational consistency, forecasting reliability, regulatory compliance, and transparent reporting across gas-delivery and customer-management processes.

---