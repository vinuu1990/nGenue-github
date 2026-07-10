# Configure LDC meter types

This guide explains how to create and manage LDC meter types using the **LDC Meter Types** screen in **nGenue**.

The **LDC Meter Types** screen allows you to define meter classifications for a **Local Distribution Company (LDC)**. These classifications are used during facility and meter setup and support reporting, billing, and operational workflows.

---

## Prerequisites

Before you configure LDC meter types, ensure that:

- You have permission to add or modify records in the **LDC Meter Types** screen. 
- The **LDC** is configured in the system. 
- You have appropriate user permissions to access the [facility](../facility_management/overview.md).
- You understand the different meter categories required for the LDC (Example, residential, commercial/industrial).

---

## Procedure to configure LDC meter types

### Step 1: Access the LDC Meter Types screen

You can access the screen using one of the following methods:

#### Step 1.1: Option A (Search)

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *LDC Meter Types* in the search bar.
4. Select `LDC Meter Types` from the results.

    ![ldc_meter_types_search](./images/ldc_meter_types_1.png)

#### Step 1.2: Option B (From LDC Configuration)

1. Open the `LDC Configuration` screen.
2. Select the required LDC.
3. Click the `Open LDC Meter Types` icon.

     ![ldc_configuration_screen](./images/ldc_meter_types_2.png)

5. The screen contains two sections:
    
     - **LDC Selection** — Allows you to select an LDC for which the meter types need to be configured.  
     - **Meter Details** — Displays and allows editing or adding of meter type names associated with the selected LDC. 

    The **LDC Meter Types** screen is opened and ready for configuration.

---

### Step 2: Add a meter type

1. In the **LDC Selection** dropdown, select the required `LDC`.
2. In the **Meter Details** section, click `Add Meter Type Record`.
3. Enter the meter type name in the _Meter Name_ field (for example, **Residential** or **Commercial/Industrial**).
4. Click `Save`.

    ![saving_ldc_meter_type](./images/ldc_meter_types_4.png)

5. Confirm that the new meter type appears in the list.

    The meter type is created and available for use.

<!-- ### Step 2: Adding the LDC meter type

1. In the **LDC selection** dropdown, select the desired **LDC**.
2. In the **Meter details** section, click on the **Add meter type record** icon.
3. Enter the meter type name (for example, residential, commercial/industrial) in the **Meter name** field. Each LDC can have multiple meter types.
4. Click the **Save** icon to store the new meter type.
    ![saving_ldc_meter_type](./images/ldc_meter_types_4.png)
5. The newly created meter type appears in the list under **LDC selection** for the selected LDC.

You can repeat the steps to add multiple meter types as required. -->

!!!example "Example"

    If you are configuring meter types for LDC **XYX**, you might define:

    * **Residential**: For household consumers.
    * **Commercial/Industrial**: For commercial or industrial consumers.

    These meter types are available when configuring meters in facilities.

---

### Step 3: Verify the configuration

1. Confirm that:
    - The meter type appears under the selected LDC. 
    - The name is accurate and consistent with business requirements.  

2. The LDC meter type configuration is verified and ready for use.

---

## Key points

- Meter types define classification for reporting and billing.  
- Multiple meter types can be configured for each LDC.  
- Consistent naming improves usability and reporting accuracy.
- Meter types are reused across facility and meter configuration.

---

## Summary

The **LDC Meter Types** screen enables you to define meter classifications for an LDC.

By configuring meter types, you ensure accurate categorization and consistent usage across facility and meter setup processes in **nGenue**.

---

## What’s next

Once LDC meter types are configured:

1. The new **LDC Meter Type** appears in the **Meter Type** dropdown when you create a meter. Access this from **Facility** screen **>** **Open Meter Data** icon.You can select this **Meter Type** when you set up or update a facility's meter.
![open_meter_data_screen](./images/ldc_meter_types_3.png)

---
