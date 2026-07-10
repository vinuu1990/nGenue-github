# Configure transport contracts

<!-- This guide explains how to create and manage a transport contract in the nGenue application using the **Pipeline Contracts** screen.

A transport contract defines the operational, commercial, and financial structure governing pipeline capacity, scheduling, rates, and settlements. Proper configuration ensures accurate nomination processing, billing, and reporting across workflows. -->


This guide explains how to create and manage a transport contract in **nGenue**.

A transport contract defines pipeline capacity, scheduling, rates, and settlement rules used across operational and financial workflows. Proper configuration ensures accurate nomination processing, billing, and reporting across workflows.


---

## Prerequisites

Before you configure a transport contract, ensure that:

- You have permission to add or modify records in the **Pipeline Contracts** screen.
- Required [pipelines](./configure_pipeline.md), including configured locations and rates, are active.

---

## Procedure to configure transport contracts

### Step 1: Access the Pipeline Contracts screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *pipeline contracts* in the search bar.
4. Select `Pipeline Contracts` from the results.

    ![Pipeline_contract](../etrm/images/transport_contracts_1.png)

    !!!note
        Avoid using the `Pipeline Contracts (Legacy)` screen for transport contract configuration. Always use the `Pipeline Contracts` screen.

5. The screen contains two main sections:
     * **Pipeline Contracts** – Displays a comprehensive list of configured pipeline contracts with filtering capability.
     * **Pipeline Contract Details** – Allows you to create, edit, and manage contracts across multiple tabs.

          ![Transport_Screen](../etrm/images/transport_contracts_2.png)

          The Pipeline Contracts screen is opened and ready for configuration.

---

### Step 2: Create a transport contract

1. Click `Add New Record`.
2. In the **Transport Agreement** tab, enter required fields:

    | Field | Description |
    |---|---|
    | ID | The ID field is a unique identifier for each transport contract. | Auto-generated | Y | Auto-generated | N/A |
    | [Pipeline](configure_pipeline.md) | The name of the pipeline associated with the contract. | Dropdown | Y | Pipeline screen | Displayed on multiple screen. Example: Pipeline scheduling screen |
    | Firm or IT | Specifies whether the agreement guarantees firm capacity or allows for interruptions based on availability. | Dropdown | Y | System-generated | N/A |
    | Nom Path Model | The following fields define how transport contracts manage capacity and scheduling in pipeline systems: <br> 1. **Pathed:** Follows a fixed route from the receipt point to the delivery point. Capacity is allocated along the entire path, and constraints along the route may impact scheduling. <br> 2. **Non-pathed:** Does not require a predefined route. Receipt and delivery points can be selected independently, providing greater flexibility in capacity management. <br> 3. **Pathed non-threaded:** Uses a defined path but offers more scheduling flexibility. Unlike pathed contracts, it does not strictly bind receipt and delivery points in a fixed sequence. | Dropdown | Y | TBA | TBA |
    | Name | A freeform field to provide additional details alongside the contract number. | String | Y | User input | Pipeline scheduling screen |
    | Contract # | A reference number assigned to the contract for tracking purposes. | String | Y | User input | Nomination settings screen |
    | Primary Manager | The internal owner responsible for planning and managing the transportation contract. | Dropdown | N | Employee screen | N/A |
    | Start Date and End Date | Defines the time frame during which the contract remains active. | Date | Y | User input | Pipeline scheduling screen |
    | Transportation Contract Type | Select the **Transport contract type** from the dropdown menu. | Dropdown | Y | TBA | N/A |
    | [Pipeline Rate Schedule](./configure_rates_tariffs.md) | Defines the rate schedule for a pipeline | Dropdown | Y | PZL configuration screen | N/A |
    | Primary Citygate Delivery Point | Retail delivery designation. | Dropdown | N | TBA | TBA |
    | [Legal Entity](configure_book_structure.md#step-2-create-a-legal-entity) | Responsible organization. | Dropdown | N | Internal book structure | N/A |
    | [Business Unit](./configure_book_structure.md#step-3-add-a-business-unit) | Unit managing the contract. | Dropdown | N | Internal book structure | N/A |
    | Nom Side | Choose the nomination type | Dropdown | Y | TBA | Pipeline scheduling screen |
    | [Master Counterparty Contract](../counterparty_contract/configure_counterparty_contract.md) | TBA | Dropdown | Y | Counterparty contracts | TBA |
    | MDQ (Maximum Daily Quantity) Violation Action | Configurable warning options (e.g., Popup warning). | Dropdown | User input | warning popup in the Pipeline schedling screen |
    | Default MDQ | MDQ set in the contract. | Decimal | Y | ME | Pipeline scheduling screen |

3. (Optional) Enter additional fields such as:

    - Primary Manager  
    - Legal Entity  
    - Business Unit  
    - Primary Citygate Delivery Point 

4. Click `Save`.

    The transport contract is created and available for further configuration.

---

### Step 3: Configure additional tabs

After saving the transport contract, configure additional tabs as needed.

---

#### Contract Periods tab

1. The **Contract Periods** tab defines contract duration and MDQ details to align terms with operational and billing requirements.

    ![Contract_periods](../etrm/images/transport_contracts_3.png)

2. The **Contract Periods tab** automatically populates contract details in the upper grid, while the lower grids display nominations and capacity release data.

---

#### Capacity Release and AMA tab

1. This tab manages capacity release transactions and AMA (Asset Management Arrangements) to optimize pipeline and storage capacity usage.

    ![Capacity_release_and_AMA](../etrm/images/transport_contracts_5.png)

2. Double click on `CAP-REL` to open the **Capacity Release and AMA** screen.

3. The screen contains two main sections:

     * **Capacity Release/AMA** – Capacity Release refers to the process where a primary capacity holder (shipper) releases all or part of their contracted capacity to another shipper (replacement shipper) in the pipeline transportation system.
     * **Contract Details** – This screen provides a comprehensive view of transport contract information.

          ![Capacity_release_and_AMA](../etrm/images/transport_contracts_6.png)

        | Field | Description | 
        |---|---|
        | ID | Unique identifier for the contract. | Auto-generated | Y | Auto-generated | TBA |
        | Counterparty | Party involved in the transaction. | Dropdown | Y | Counterparty screen | TBA |
        | Start and End Date | Duration of the release. | Date | Y | User input | N/A |
        | Int Volume Released | Capacity released for external use. | Decimel | N | User input | N/A |
        | Is Open for Bidding | Specifies if the release is open to bidding. | Checkbox | N | User input | N/A |

        !!!note
            Ensure that the data is configured in the **Pipeline Release Contracts** screen before populating this tab.

4. `Save` changes.
5. Capacity release details are configured.

---

#### Rates and Fees tab

1. This tab lists applicable transportation costs, surcharges, and other expenses.

    ![Rates_and_fees](../etrm/images/transport_contracts_7.png)

    | Field | Description | 
    |---|---|
    | Rate Path Type | The fields in this tab are dropdown menus, allowing you to select the appropriate options. <br> 1.**Global:** Provides a comprehensive list of all available options across different categories, ensuring flexibility in selection. <br> 2. **Point-to-Point:** Offers specific choices based on predefined start and end points, typically used for targeted selections within a defined range. | Dropdown | Y | System-generated | Pipeline scheduling |
    | Rate Type | Type of fee applied. | Dropdown | Y | System-generated | N/A |
    | Peak/Off-peak Rates | Rates based on demand. Default is set to 0. | Decimel/Percentage | Y | User input | Pipeline scheduling, settlement, and customer invoice report. |
    | Start/End Date | Rate validity period. | Date | Y | User input | N/A |

    !!!note
        Configure rates in the **PZL** screen before using this tab.

    Rates are applied for settlement and billing.

---

#### Notification Recipients tab

1. This tab allows users to configure notification recipients for contract notifications.

    ![Nominations_recipients](../etrm/images/transport_contracts_8.png)

    | Field | Description | 
    |---|---|
    | Recipient | Person receiving notifications. | Dropdown | N | Counterparty contacts screen | N/A |
    | Settle/Confirm | Checkbox options for notification type. | Checkbox | N | User input | N/A |
    | Contact Email | The email address where the notifications will be sent. | String | N | User input | N/A |
    | Pipeline Transport Contract Recipient ID | Unique identifier | Auto-generated | Y | Auto-generated | N/A |
    | Pipeline Transport AGMT | Unique identifier | Auto-generated | Y | Pipeline contract > Transport agreements tab | N/A |

    Notifications are configured.

    !!!note
        Configure contacts in the **Retail Contacts** screen before adding recipients.

---

#### Nominations tab

1. This tab displays and manages the nominations linked to the transport contract, ensuring accurate scheduling and utilization.

    ![Nominations](../etrm/images/transport_contracts_9.png)

    | Field | Description |
    |---|---|
    | [Pipeline](./configure_pipeline.md) | Pipeline associated with the nomination. | Auto-generated | Y | Pipeline screen | N/A |
    | [Supplier](./end_users/create_end_user.md) | Name of the supplier linked to the nomination. | Auto-generated | Y | Counterparty screen | N/A |
    | Transport Agmt | Linked transport agreement. | Auto-generated | Y | Pipeline contract > Transport agreements tab | N/A |
    | Start/End Date | Nomination duration. | Date (Auto-generated) | Y | Pipeline scheduling screen | N/A |
    | Nom Type | Type of nomination. | Auto-generated | Y | Pipeline scheduling screen | N/A |
    | Delivery/Receipt Volume | Amount of gas delivered or received. | Auto-generated | Y | Pipeline scheduling screen | N/A |

    !!!note
        The system auto-populates this tab based on nominations from pipeline scheduling used for tracking delivery and receipt volumes.

----

## Key points

- A transport contract defines pipeline capacity, scheduling, and billing rules  
- Contracts must be configured before scheduling nominations  
- Additional tabs become available after saving the contract  
- Each tab supports a specific function such as rates, capacity release, or notifications  
- Proper configuration ensures accurate scheduling, billing, and reporting

----

## Summary

The **Pipeline Contracts** screen enables organizations to configure and manage transport contracts that govern pipeline capacity, nominations, rates, and settlements within nGenue.

By properly defining the **[Transport Agreement](../etrm/pipeline_contracts.md#transport-agreement-tab)**, contract periods, capacity release arrangements, applicable rates and fees, notification recipients, and linked nominations, the system ensures:

* Accurate pipeline scheduling and capacity utilization
* Controlled MDQ monitoring and violation handling
* Correct rate application during settlement and invoicing
* Proper linkage to counterparties and internal book structure
* Seamless operational and financial reporting

<!-- A well-configured transport contract strengthens coordination between scheduling, trading, accounting, and reporting functions, ensuring compliance with contractual obligations and operational efficiency across the pipeline lifecycle. -->

A well-configured transport contract ensures consistent operational and financial workflows across nGenue.

---