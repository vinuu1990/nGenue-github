# Review pipeline release contracts

The **Pipeline Release Contracts** screen enables you to configure, review, and manage capacity release agreements for pipeline transport and storage contracts.

This screen provides a centralized view of released capacity details, including release type, counterparty, contract terms, released quantities, thresholds, and audit information. It supports operational oversight, regulatory compliance, and accurate capacity tracking when capacity is released to third parties.

Use this screen to:

- Create and maintain pipeline capacity release agreements
- Define release type, duration, and released quantities
- Associate released capacity with counterparties and transport agreements
- Track released volumes over time
- Ensure compliance with pipeline and regulatory rules
- Review audit history for release activity


---

## Prerequisites

Before you review or manage **Pipeline Release Contracts**, ensure that:

- You have view or modify permissions for the **Pipeline Release Contracts** screen
- The [pipeline](../getting_started/configure_pipeline.md) is configured and active in the system
- Relevant transport or storage contracts exist and are active
- Required [counterparties](../getting_started/counterparty/counterparty.md) are configured
- Capacity release business rules are defined for the pipeline and contract type


---

## Procedure to review and manage pipeline release contracts

### Step 1: Access the Pipeline Release Contracts screen


1. Log in to nGenue.
2. Click `Search`.
3. Enter _pipeline release contracts_ in the search bar.
4. Select `Pipeline Release Contracts` from the results.

 ![pipeline_release_contract_1](./images/pipeline_release_contract_1.png)

5. The Pipeline Release Contracts screen opens.
6. The screen contains two sections:

    - **Capacity Release / AMA**: Use this section to filter contracts
    - **Contract Details**:  Use this section to view and configure release data

     ![pipeline_release_contract_2](./images/pipeline_release_contract_2.png)


### Step 2: Filter and load release contracts

1. Select a `Pipeline`.
2. (Optional) Select a `Contract Type`.
3. Select whether the contract is `Storage Based` or `Transport Based`.
4. (Optional) Enter a _Search string_.
5. Click `Load Contract Records`.

 ![pipeline_release_contract_3](./images/pipeline_release_contract_3.png)

The system displays matching release contracts with key details such as release name, counterparty, and released volume.

### Step 3: Create or update a release contract

1. Select an existing contract to review details, or click Add a release contract record.
    ![pipeline_release_contract_4](./images/pipeline_release_contract_4.png)

2. Enter or update details in the following tabs.

#### Release Information tab

This tab captures the **core definition** of the capacity release. 

| Fields                         | Description                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------- |
| ID                             | Displays the unique system-generated identifier for the release contract.       |
| Contract Release Type          | Indicates the release classification (for example, CAP-REL).                    |
| Release from / Release to      | Specifies whether the release is outgoing or incoming.                          |
| Counterparty                   | Displays the entity receiving or providing the released capacity.               |
| Contract Type                  | Indicates whether the release applies to Transport or Storage.                  |
| Transport Agreement            | Displays the underlying transport agreement associated with the release.        |
| Contract Name                  | Displays the user-defined name of the release contract.                         |
| Number                         | Displays the reference number associated with the release.                      |
| Start Date                     | Displays the effective start date of the capacity release.                      |
| End Date                       | Displays the effective end date of the capacity release.                        |
| Init Vol Released              | Displays the initial quantity of capacity released.                             |
| Maximum Threshold              | Displays the maximum allowed release threshold, if applicable.                  |
| Minimum Threshold              | Displays the minimum allowed release threshold, if applicable.                  |
| Initial MSIQ                   | Displays the initial maximum storage injection quantity, if defined.            |
| Initial MSWQ                   | Displays the initial maximum storage withdrawal quantity, if defined.           |
| Apply Daily Cashout            | Indicates whether daily cashout applies to the released capacity.               |
| Is Open for Bidding            | Indicates whether the release is available for competitive bidding.             |
| Recallable                     | Indicates whether the released capacity can be recalled by the releasing party. |
| Title Assigned to Counterparty | Indicates whether title transfers to the counterparty.                          |
| When Created                   | Displays the date and time when the release was created.                             |
| Created By                     | Displays the user who created the release.                                      |
| Last Updated                   | Displays the most recent update timestamp.                                      |
| Updated By                     | Displays the user who last updated the release.                                 |

![pipeline_release_contract_5](./images/pipeline_release_contract_5.png)

#### Monthly Quantities tab

Use this tab to review how released capacity is distributed over time.

This tab helps users validate:

* Monthly released volumes.
* Changes in release quantities over time.
* Alignment with contractual and regulatory rules.

Each row represents a month within the release period and shows the quantity of capacity released for that month.

#### Contract History tab

The **Contract History** tab provides a full audit trail of released capacity usage and supports reconciliation, compliance checks, and dispute resolution.

This includes:

* Field-level changes.
* Old and new values.
* User who made the change.
* Date and time of modification.

| Fields        | Description                                               |
| ------------ | --------------------------------------------------------- |
| ID #         | Unique identifier for usage record                        |
| BAV Type     | Balancing account volume classification (e.g., CQ, UNSCH) |
| Release Date | Date of capacity usage                                    |
| Volume Used  | Quantity used on the specified date                       |

![pipeline_release_contract_6](./images/pipeline_release_contract_6.png)


#### Cost tab

In the **Cost** tab, add any cost-related configuration associated with the release, such as fees or financial impacts tied to released capacity. 

1. Click the **Add a New Contract Cost** button.
2. Fill in the details as mentioned in the table below:

    | Fields                             | Description                                     |
    | --------------------------------- | ----------------------------------------------- |
    | Description                       | Description of the cost entry                   |
    | Volume                            | Volume to which the cost applies                |
    | Price Per Unit                    | Cost per unit of volume                         |
    | Amount                            | Calculated total cost                           |
    | Start Date                        | Cost applicability start date                   |
    | End Date                          | Cost applicability end date                     |
    | Due Date                          | Due date for cost settlement                    |
    | Pipeline Contract Release Cost Id | System-generated cost record ID                 |
    | Rate Period Type                  | Frequency of cost application (Daily / Monthly) |

3. Click **Save**.
    ![pipeline_release_contract_7](./images/pipeline_release_contract_7.png)

    !!! note "Note:"
        1. **Daily Costs** are applied per operational day.
        2. **Monthly Costs** are prorated or applied based on contract rules.

#### Charges tab

In the **Charges** tab, the user can assign the charge, including recurring or transactional charges, to the pipeline release contract. 

1. Click `Assign Charges`.
2. In the **Pipeline Release Charges** popup screen, assign the pipeline charges eligible from **Available** to the **Selection** grid using the **>** and **<** arrow keys.
    1. **Available** grid: Lists all pipeline charges eligible for release
    2. **Selected** grid: Lists charges applied to the release.

3. Click **Close** to save the changes. The selection charge definition will now list down under the **Charges** tab.

    | Fields           | Description                               |
    | --------------- | ----------------------------------------- |
    | Charge Name     | Pipeline charge applicable to the release |
    | Negotiated Rate | Rate negotiated for the release           |
    | Start Date      | Charge effective start date               |
    | End Date        | Charge effective end date                 |
    | Rate Period     | Indicates **Daily** or **Monthly** application    |

    ![pipeline_release_contract_8](./images/pipeline_release_contract_8.png)


### Review the changes

Once all the fields are filled in, click **Save** to record your changes. 

---

## Data interpretation

Once a release contract is loaded:

* Released volumes reduce available capacity on the original contract.
* Released capacity becomes available to the counterparty during nominations and scheduling.
* Recallable releases can be reversed based on contract terms.
* Thresholds help prevent over-release or underutilization.
* Monthly quantities provide time-based control over released capacity.

All release data directly impacts **nominations, scheduling, valuation, and compliance reporting**.

---

## Verify the configuration

1. Click `Save` after entering or updating contract details.
2. Reload the contract using `Load Contract Records`.
3. Verify that:
    - Contract details display correctly
    - Released volumes and dates are accurate
    - Costs and charges are applied as expected
    - Audit history reflects updates

---

## Key points

- Pipeline selection is required to load contracts
- Release contracts can be transport-based or storage-based
- Released capacity is controlled by start and end dates
- Recallable releases allow capacity to be reclaimed
- Monthly quantities define time-based allocation
- Audit history ensures traceability

---

## Summary

The **Pipeline Release Contracts** screen enables you to manage pipeline capacity releases by defining release terms, assigning counterparties, and tracking released volumes over time.

It ensures accurate capacity allocation, supports regulatory compliance, and provides complete visibility into release activity across pipeline operations.


---

## User scenario

A pipeline operator needs to review a capacity release agreement for a counterparty.

1. The operator opens the Pipeline Release Contracts screen.
1. They select a pipeline and click Load Contract Records.
1. They choose a release contract from the list.
1. In the Release information tab, they verify contract details and release quantities.
1. In the Monthly quantities tab, they review how capacity is distributed across months.
1. In the Contract history tab, they confirm recent updates.
1. The operator validates costs and charges before finalizing the review.