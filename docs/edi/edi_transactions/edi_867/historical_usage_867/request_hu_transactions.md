# Request Historical Usage (867) transactions

The **Request Historical Usage (867) transactions** process allows users to request historical consumption data from a utility for an existing end user or prospect. Historical usage data provides past consumption information that can be used for pricing analysis, forecasting, budgeting, contract evaluation, and customer onboarding activities.

Once submitted, the request is processed through the EDI framework and sent to the utility. Upon acceptance, the utility returns the historical usage information through an **867 Historical Usage** transaction, which is automatically processed and stored within the application.

---

## Business benefits

Requesting Historical Usage (867) transactions helps organizations:

* Obtain verified utility consumption history.
* Improve contract pricing accuracy.
* Support forecasting and budgeting activities.
* Analyze customer consumption trends.
* Improve proposal and quote accuracy.
* Reduce manual collection of usage information.
* Support customer acquisition activities.
* Maintain accurate facility consumption records.

---

## Prerequisites

Before requesting Historical Usage (867) transactions, ensure that:

* You have permission to add or modify records in the **End User**, **Facility**, or **Quote Engine** screens.
* Required [security user](../../../../system_configuration/security_group/security_user_configuration.md), [security group](../../../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* The applicable **LDC** is configured.
* The **end user** or **prospect** record exists.
* The associated **facility** record is configured.
* EDI communication settings are configured and active.

---

## Procedure to request historical usage for an existing end user

### Step 1: Access the End User screen

1. Log in to the **nGenue** application.
2. Click `Search`.
3. Enter *End User* in the search field.
4. Double-click `End User` from the search results.

     ![end_user](../../../images/enduser_search.png)

5. Select the required **LDC**.
6. Click `Load End Users (Includes Inactive)`.
7. Select the required facility record.

---

### Step 2: Access the Facility screen

1. Click the `Facility` icon.

     ![facility\_icon](../../../images/facility_icon.png)

2. Review the available sections:

     * **Facility Selection**: Displays all facilities associated with the selected end user.
     * **Facility Details**: Displays facility information, EDI actions, and transaction history.

         ![facility\_screen](../../../images/facility_screen.png)

---         

### Step 3: Create the Historical Usage request

1. Locate the **Pending EDI Actions** section.
2. Right-click within the section.
3. Select `Add New EDI Action For This Facility`.

     ![pending\_edi](../../../images/pending_edi_action.png)

4. Select `Historical Consumption Usage Request`.

     ![historical](../../../images/hu_request.png)

5. Specify the action date.
6. Click `Accept`.

     ![action\_date](../../../images/action_date.png)

The request is scheduled for processing by the EDI service.

---

### Step 4: Monitor the request status

After the request is submitted:

1. The EDI service processes the request on the scheduled date.
2. An outbound EDI file is generated and transmitted to the utility.
3. The transaction is recorded in the **Activity Log**.
4. The **Facility** screen updates the EDI status to **Awaiting Response**.

The status remains in this state until the utility returns a response.

---

## Procedure to request historical usage for a prospect

### Step 1: Access the Quote Engine screen

1. Open the **Quote Engine** screen.

     ![quote\_engine](../../../images/quote_engine.png)

2. Load the required prospect record.

---

### Step 2: Submit the Historical Usage request

1. Select the **Historical Usage** option.
2. Click `Request HU`.

     ![prospect](../../../images/prospect.png)

The system automatically:

* Validates the available prospect information.
* Creates the Historical Usage request.
* Schedules the EDI transaction.
* Generates a tracking identifier for monitoring purposes.

---

## Historical Usage request statuses

The request may progress through the following statuses:

| Status            | Description                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------- |
| Pending           | The request has been created and is waiting for EDI processing.                             |
| Awaiting Response | The request has been transmitted to the utility and is awaiting a response.                 |
| Accepted          | The utility accepted the request and historical usage data will be provided.                |
| Rejected          | The utility rejected the request. Review the Activity Log and associated tasks for details. |

---

## Monitoring Historical Usage requests

Users can monitor Historical Usage requests through:

* **Pending EDI Actions**
* **Activity Log**
* **Facility** screen
* EDI transaction history screens

These areas provide visibility into request creation, transmission, utility responses, and processing outcomes.

---

## Key points

* Historical Usage requests can be created for both end users and prospects.
* Requests are processed through the EDI framework.
* The utility returns historical consumption data through an inbound **867 Historical Usage** transaction.
* Accepted requests update facility consumption history records.
* Rejected requests generate Activity Log entries and review tasks.
* Historical usage data supports forecasting, pricing, and customer analysis activities.
* Request statuses can be monitored through the Facility screen and Activity Log.

---

## Summary

The **Request Historical Usage (867) transactions** process allows users to obtain historical consumption information directly from utilities. By submitting requests through either the **End User** or **Quote Engine** screens, organizations can acquire verified usage history that supports pricing, forecasting, budgeting, and customer analysis activities. Automated EDI processing ensures that requests are transmitted efficiently, responses are tracked, and historical consumption data is accurately maintained within the application.

---
