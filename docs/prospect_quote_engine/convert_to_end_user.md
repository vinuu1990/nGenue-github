# Prospect conversion to end user

<!-- The Prospect to End User conversion process transitions a potential customer (prospect) into an active end user within the system. This conversion allows the end user to participate in pricing, quoting, and billing workflows. It ensures that all relevant information, such as contact details, facilities, and pricing agreements, is properly carried over to the active profile.

When a quote under a prospect record is approved and ready for activation, users can convert the prospect to an end user directly from the Quote History section. Once converted, the end user gains access to standard workflows, including creating new quotes for renewals or new service requests. -->

The **Prospect to End User Conversion** process transitions a prospect into an active end user in the system, enabling them to participate in pricing, quoting, and billing workflows, access standard system operations, and create new quotes for renewals or new services. During this conversion, the system carries over key data from the prospect record, including contact details, facilities, and pricing agreements, ensuring continuity and accuracy.

Users typically perform this conversion after approving a quote from the **Quote History** section.

## Prerequisites

<!-- Ensure the following conditions are met: -->
Before configuring a quote history, ensure that:

- A quote exists under the prospect record.
- The quote is approved and ready for activation.
- Required prospect details (contacts, facilities, pricing data) are complete.
- Meter Cycle Reads (MRC) are available and valid for the quote term.

## Procedure to convert a prospect to an end user

### Step 1: Initiate conversion from quote history

1. Create a **[New Quote](../prospect_quote_engine/quote_process.md#step-2-generate-a-quote)** for the prospect.
2. Go to the **Quote History** section.
3. Right-click the selected quote.
4. Select `Convert to Active End User`.

    ![convert_to_active_end_user](./images/convert_to_end_user.png)

5. The system updates the prospect status to **Converted to End User**.

### Step 2: Create and process a new quote

After conversion:

1. Create a new quote for: 

    - Renewal, or 
    - New Service
    <!-- (information needs to be added / elaborated) -->

2. Accept the `Quote`.
3. Right-click the `Accepted Quote`.
4. Click `Push Quote Renewal to Price Agreement`.

    ![push_quote_renewal_to_price_agreement](./images/push_quote_renewal_to_price_agreement.png)

    The system generates a price agreement for the renewal.

    !!!note "Note"  
         1. When you add a new facility, the system automatically triggers an enrollment request.
         2. The system requires valid Meter Cycle Reads (MRC) for the entire quote term.
         3. You cannot accept the quote without valid MRC data.

### Step 3: Review and save end user details

1. Verify that the system correctly carries over all prospect details.
2. Review:
    <!-- - Contact information
    - Facility data
    - Pricing details -->
3. Click `Save`.

    ![create_new_end_user_wizard](./images/create_new_end_user_wizard.png)

    The system converts the prospect into an end user.

    ![converted_to_end_user](./images/converted_end_user.png)


### Step 4: Activate end user and facility

After conversion, activate both the end user and associated facilities.


#### Activate the end user

1. Go to the **End User Configuration** screen.
2. Click the `Activate End User` icon.

    ![Activate_end_user](./images/activate_end_user.png)

3. The system updates the status to **Active**.

    ![end_user_status_activated](./images/end_user_status_activated.png)

4. If validation errors appear:
    - Review missing fields
    - Update required configurations
    - Retry activation

        ![validation_failed](./images/validation_failed.png)

#### Activate the facility

1. Go to the **Facility** screen.
2. Click the `Change Facility Status` icon.

    ![facility_status](./images/facility_activation.png)

3. Enter the **Effective Date**.
4. Click `Accept`.

    ![effective_date](./images/facility_activation_1.png)

5. When prompted, click `Yes` to confirm

    ![warning_message](./images/effective_date_warning.png)

    The system updates the facility status to **Active**.

    ![facility_activated](./images/facility_activated.png)

### Step 5: Verify configuration after conversion

After activation, validate all following configurations to ensure accuracy.

1. **End user address**: Confirm that the address is complete and valid
2. **Facilities**: Go to **File** and uncheck `Hide Inactive Facilities` to view all facilities
3. **Price agreements**: Ensure agreements are created and reflect correct pricing
4. **Tier structure**: Verify that pricing tiers are correctly associated
5. **Components**: Confirm all required pricing components are assigned
6. **Computed price**: Ensure the calculated price reflects correct product and override values


## Key points

- Conversion enables prospects to participate in full system workflows
- Quote approval is required before conversion
- MRC validation is mandatory for quote acceptance
- Activation is required for both end users and facilities
- Post-conversion validation ensures data accuracy and pricing integrity

## Summary

The **Prospect Conversion to End User** process activates a prospect for operational use in the system. It ensures that all relevant data is transferred and enables full participation in pricing, quoting, and billing workflows.

Proper execution and validation ensure:

- Accurate data migration
- Successful quote processing
- Correct pricing and agreement setup
- Smooth transition into active system usage

---







<!-- 
## Procedure to convert a prospect to an end user

Follow these steps to initiate the conversion:

1. After creation of New Quote. 
1. Right-click on a selected quote in the **Quote history** section.  
2. Select **Convert to active end user** from the context menu.

    ![convert_to_active_end_user](./images/convert_to_end_user.png)

3. Once a prospect is converted to an end user and their status is updated to **Converted to end user**, they can follow the standard process to create a new quote whether for a renewal or a new purchase. 
4. After the new quote is accepted, right-click on the quote and select **Push quote renewal to price agreement** to generate the price agreement for the renewal.

    ![push_quote_renewal_to_price_agreement](./images/push_quote_renewal_to_price_agreement.png)

    !!! note "Note"  
        1. If a new facility is added, the system automatically triggers an enrollment request.  
        2. **Meter Cycle Reads (MRC)** are required and must be valid for the full quote term. The quote cannot be accepted without valid MRCs.

5. Ensure the system carries over all prospect details correctly.  
6. Click the **Save** button.

    ![create_new_end_user_wizard](./images/create_new_end_user_wizard.png)

7. The system converts the prospect into an end user. 

    ![converted_to_end_user](./images/converted_end_user.png)

### Activating end user and facility

#### Activate end user

To activate an end user, follow the steps below:

1. Go to the **End user** screen.  
2. Click the **Activate end user** icon.

    ![Activate_end_user](./images/activate_end_user.png)

3. The system updates the end user status to **Active**.

    ![end_user_status_activated](./images/end_user_status_activated.png)

4. If any contact details or mandatory configurations are missing, a validation warning appears. Ensure all missing details are updated before proceeding.

    ![validation_failed](./images/validation_failed.png)

#### Activate facility

To activate a facility, follow the steps below:

1. Navigate to the **Facility** screen.  
2. Click the **Change facility status** icon.

    ![facility_status](./images/facility_activation.png)

3. Enter the **Effective date** and click **Accept**.

    ![effective_date](./images/facility_activation_1.png)

4. A warning message is displayed. Click **Yes** to proceed.

    ![warning_message](./images/effective_date_warning.png)

5. The facility status changes to **Active**.  

    ![facility_activated](./images/facility_activated.png)

## Verify additional details  

- **Address validation:** Confirm the correctness of the **End user address**.  
- **Facilities:** Uncheck **Hide inactive facilities** to view all associated facilities.  
- **Price agreements:** Check whether the system reflects price agreements correctly.  
- **Tiers:** Verify the correct association of the tier structure with the **End user**.  
- **Components:** Ensure the system lists all necessary components.  
- **Computed price:** Confirm that the computed price reflects accurate product and override values.  
    ![verify_additional_details](./images/verify_additional_details.png)

## Confirm validated configurations

After the conversion, validate the following elements to ensure all configurations are complete:

* **End user address**: Confirm correct and valid address information.
* **Facilities**: Click **File** and uncheck **Hide inactive facilities** to review all associated facilities.
* **Price agreements**: Ensure pricing details are updated and agreements are reflected correctly.
* **Tier structure**: Verify correct tier association with the end user.
* **Components**: Check that all required components are assigned and listed.
* **Computed price**: Confirm that the computed price reflects accurate product and override values.
-->
