# Allocate a child deal

The **child deal allocation** feature is used to divide a parent physical deal into multiple child deals for better volume management and operational control.

This feature is commonly used to allocate gas volumes across buyers, delivery locations, or time periods without modifying the original contract.

---

## Business benefits

* Enables precise tracking of allocated volumes across locations and buyers.  
* Simplifies reconciliation and auditing of contract volumes.  
* Supports complex contracts involving multiple delivery points or clients.  
* Improves downstream processes such as billing and scheduling.  
* Provides clear audit trails for volume adjustments.  

!!!info "Information"
    Child deal allocation is applicable only for **physical deals**.

---

## Prerequisites

{% include-markdown "../variable/etrm_prerequisities.md" %}


## Procedure to allocate a child deal

### Step 1: Access the Deal Management screen

1. Log in to nGenue.
2. Click the `Search` icon.
3. Enter _Deal management_ in the search bar.
4. Select `Deal Management` from the results.
     
     ![deal_management](./images/configure_deal_1.png)

5. The **Deal Management** screen opens.
6. The screen includes:

      - **Deal Query** – Search and filter existing deals.
      - **Deal Details** – View and configure deal information.
             
         ![deal_management](./images/deal_management_screen.png)

---

### Step 2: Enable child deal allocation checkbox in the Deal Management screen

1. Open the required [Physical Deal](../deal_management/types_of_deal/physical_deal.md).
2. Select the **Child deal allocation** checkbox.

     ![child_deal](./images/child_deal_1.png)

3. Click `Save`to enable the feature.

---

### Step 3: Add a new child deal

1. Click `Add a new child deal`.

     ![new_child_deal](./images/child_deal_2.png) 
  
2. In the **Add Child Deal** popup, enter the required details:

    - **Pipeline**: Select the appropriate pipeline
    - **Pipeline location**: Choose the delivery or receipt point 
    - **Volume**: Enter the gas allocation volume 
    - **Volume date**: Select the start date for allocation 
    - **Number of days**: Enter the allocation duration
         
         ![child_deal_info](./images/child_deal_3.png)

    !!!example "Example"
        If the volume is `500 MMBtu`, start date is 01-Jan-2022, and number of days is `5`:  
        → `500 units/day` will be allocated from 01-Jan-2022 to 05-Jan-2022  
        → A total of `2,500 MMBtu` will be subtracted from the parent deal and assigned to the child deal.
        
        ![child_deal_example](./images/child_deal_4.png)

3. After entering all the child deal details, click **Process volume adjustment**.  
4. The system updates the parent deal volume and reflects the assigned amount in the child deal section.  

    !!!note "Note" 
        The system deducts the allocated volume from the parent deal and assigns it to the individual child deal.

---

### Step 4: Verify allocation

1. Navigate to the **Deal Volumes** section.
2. Open the **View by BAV** tab.
3. Verify:
    - Parent deal remaining volume
    - Allocated child deal volumes

1. Check both the parent and child deal volumes using the **View by BAV** tab in the **Deal Volumes** section.  
2. Ensure the total volume adjustments match your allocation entries.  

---

#### Parent deal verification

As shown in the screenshot below, under the **View by BAV** tab in the **Deal volumes** section, the Contractual quantity is **5500.** Out of this, **5000** has been allocated as *planned and unscheduled Volume,* and the remaining volume has been transferred to the child deal.

![parent_deal_example](./images/child_deal_5.png)

#### Child deal verification

Displays each child deal along with its volume and allocation parameters.

![child_deal_example](./images/child_deal_6.png)

!!!Note "Note" 
    1. All mandatory fields must be completed before clicking **Process volume adjustment** on the **Add child deal** popup screen.  
    1. Allocation changes are applied only after the adjustment process is executed.    
    1. Child deal allocation is applicable only for **physical deals**.

---

## Key points

* **Validate allocation values**
    Ensure volume, dates, and duration match contract requirements.

* **Check remaining volume**
    Confirm the parent deal has sufficient unallocated volume before creating child deals.

* **Review after processing**
    Always verify allocations in the Deal Volumes section.

* **Avoid overlap**
    Ensure child deal date ranges do not unintentionally overlap unless required.

---

## Example scenarios

The following examples illustrate how child deal allocation works in different scenarios.

### Example 1: Allocating to different delivery locations

This scenario demonstrates how a single parent deal can be split into multiple child deals based on delivery points. This is particularly useful when a supplier needs to deliver to different cities or facilities using the same contract.

**Parent deal configuration**

* **Contracted volume**: `5,500 MMBtu`  
* **Pipeline**: Generic pipeline  
* **Delivery period**: 01-Jan-2022 to 31-Jan-2022  

The objective is to deliver part of the contracted volume to **Houston** and the remainder to **Dallas** during two different periods within the contract term.

#### Child deal A - Allocation to Houston

* **Pipeline**: ABC pipeline  
* **Location**: Houston  
* **Allocated volume**: `3,000 MMBtu`  
* **Delivery dates**: 01-Jan-2022 to 10-Jan-2022  
* **Number of days**: 10  
* **Daily allocation**: `300 MMBtu` per day  

==This child deal ensures that **3,000 MMBtu** is delivered evenly over **10 days** to the **Houston** delivery point using the ABC pipeline.==

#### Child deal B - Allocation to Dallas

- **Pipeline**: ABC pipeline  
- **Location**: Dallas  
- **Allocated volume**: `2,000 MMBtu`  
- **Delivery dates**: 11-Jan-2022 to 20-Jan-2022  
- **Number of days**: 10  
- **Daily allocation**: `200 MMBtu` per day  

==This deal facilitates delivery to **Dallas** immediately following the **Houston** allocation, using the same pipeline but at a different location.==

#### Result and system behavior

* The total allocated volume is **5,000 MMBtu**, broken down between two child deals.  
* The system deducts these volumes from the parent deal accordingly.  
* The **remaining 500 MMBtu** in the parent deal is still unallocated and can be used later for additional child deals or volume adjustments.  
* Users can view these allocations in the **Deal volumes** section to verify that each child deal has received its respective volumes.

---

### Example 2: Allocating by buyer

In this scenario, the parent deal is associated with a broker who wishes to allocate the purchased volume to two different end clients. This is common in wholesale energy transactions where brokers operate on behalf of multiple customers.

**Parent deal configuration**

* **Total volume**: `10,000 MMBtu`  
* **Primary buyer**: Broker A  
* **Delivery period**: 01-Jan-2022 to 10-Jan-2022 

Broker A wants to distribute this volume between two of their clients, **Company X** and **Company Y**, over specific timeframes.

#### Child deal X - Allocation to Company X

* **Buyer**: Company X  
* **Allocated volume**: `6,000 MMBtu`
* **Delivery dates**: 01-Jan-2022 to 06-Jan-2022  
* **Number of days**: 6  
* **Daily allocation**: `1,000 MMBtu` per day  

==This child deal ensures that Company X receives the first part of the delivery, evenly spread over the first six days of the contract.==

#### Child deal Y - Allocation to Company Y

* **Buyer**: Company Y  
* **Allocated volume**: `4,000 MMBtu`  
* **Delivery dates**: 07-Jan-2022 to 10-Jan-2022  
* **Number of days**: 4  
* **Daily allocation**: `1,000 MMBtu` per day  

==This deal guarantees Company Y receives their volume immediately after the delivery to Company X is completed.==

---

#### Result and system behavior

* The **entire 10,000 MMBtu** from the parent deal is distributed across two child deals.  
* The system updates the parent deal to reflect zero remaining volume.  
* Each child deal is now independently manageable, allowing for separate scheduling, billing, and reporting activities.  
* The allocations can be reviewed and verified in the **Deal Management** dashboard.

---

## Key points

* **Validate allocation values**: Ensure volume and dates match contract requirements.  
* **Check remaining volume**: Confirm sufficient parent volume before allocation.  
* **Review after processing**: Verify allocations in the Deal Volumes section.  
* **Avoid overlap**: Ensure child deal dates do not overlap unintentionally.  

---

## Summary

Child deal allocation enables granular control over physical gas deals by dividing a parent deal into smaller allocations. It improves operational accuracy, simplifies contract management, and supports downstream processes such as billing and scheduling.

---