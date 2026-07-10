# Configure remit and wire instruction

Remit and wire instructions define how payments are issued, received, routed, and processed between **nGenue** and external entities such as customers, suppliers, brokers, counterparties, or financial institutions. These instructions control electronic wire transfers, remittance mailing details, settlement-payment routing, and financial communication workflows used throughout operational and accounting processes.

The **Remit and Wire Instruction** screen in **nGenue** is used to create, manage, update, and maintain payment-routing instructions associated with settlement processing, invoice payments, broker fees, accounts payable, and accounts receivable workflows.

Proper remit and wire instruction configuration helps organizations maintain accurate payment processing, reduce settlement delays, improve financial traceability, and support consistent accounting and operational workflows.

---

## Business benefits

* Supports accurate electronic-payment and remittance-processing workflows.  
* Improves settlement consistency across accounting operations.  
* Reduces payment-routing and reconciliation errors.  
* Supports multiple payment methods including wire transfers and mailed checks.  
* Improves financial traceability and operational auditability.  
* Centralizes payment-routing and remittance-management processes.  

---

## Prerequisites

Before configuring remit and wire instructions, ensure that:

* You have permission to add or modify records in the **Remit and Wire Instruction** screen.  
* Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* Required banking, remittance, and mailing information is available before configuration.  
* Accounting, settlement, and payment-processing workflows are established before setup.  

---

## Procedure to configure remit and wire instruction

### Step 1: Access the Remit and Wire Instruction screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Remit and Wire Instruction* in the search bar.  
3. Select `Remit and Wire Instruction` from the results.  

     ![remit_wire_nav](../images/remit_wire_inst_nav.png)

4. The **Remit and Wire Instruction** screen opens.  

5. Review the available sections on the screen:

     * **Wiring Instructions Configuration**: Used to configure electronic wire-transfer details and beneficiary payment-routing information.  

     * **Remittance Instructions Configuration**: Used to configure mailing addresses and remittance-processing information for physical payment workflows.  

         ![remit_wire_screen](../images/remit_wire_inst_screen.png)

---

### Step 2: Configure wiring instructions

1. In the **Wiring Instructions Configuration** section, click the `Add a New Record` icon.  

2. Complete the following fields:

     * **Description**: Enter a descriptive name associated with the wiring instruction. This description is used during settlement and payment-selection workflows.  

     * **Wire Funds To**: Enter the banking information, beneficiary details, routing information, and wire-transfer instructions associated with electronic payment processing.  

3. Click the `Save Changes to Current Record` icon to store the configuration.  

     ![wiring_instructions](../images/remit_wire_inst_wiring.png)

4. The system creates and stores the new wiring-instruction record.  

---

### Step 3: Edit a wiring instruction (optional)

1. In the **Wiring Instructions Configuration** section, select the required wiring-instruction record.  

2. Click the `Edit Current Record` icon.  

3. Update the required wiring details and payment-routing information.  

4. Click the `Save Changes to Current Record` icon to apply the updates.  

5. The system updates the selected wiring-instruction record.  

---

### Step 4: Delete a wiring instruction (optional)

1. In the **Wiring Instructions Configuration** section, select the required wiring-instruction record.  

2. Click the `Delete Current Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected wiring-instruction record.  

    !!!note "Note"
        Deleted wiring instructions are no longer available for settlement-processing or payment-routing workflows.

---

### Step 5: Configure remittance instructions

1. In the **Remittance Instructions Configuration** section, click the `Add a New Record` icon.  

2. Complete the following fields:

     * **Description**: Enter a descriptive name associated with the remittance instruction for payment-reference workflows.  

     * **Mail Checks To**: Enter the mailing address used for physical check delivery and remittance-processing workflows.  

3. Click the `Save Changes to Current Record` icon to store the configuration.  

     ![remittance_instructions](../images/remit_wire_inst_remittance.png)

4. The system creates and stores the new remittance-instruction record.  

---

### Step 6: Edit a remittance instruction (optional)

1. In the **Remittance Instructions Configuration** section, select the required remittance-instruction record.  

2. Click the `Edit Current Record` icon.  

3. Update the required mailing and remittance-processing details.  

4. Click the `Save Changes to Current Record` icon to apply the updates.  

5. The system updates the selected remittance-instruction record.  

---

### Step 7: Delete a remittance instruction (optional)

1. In the **Remittance Instructions Configuration** section, select the required remittance-instruction record.  

2. Click the `Delete Current Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected remittance-instruction record.  

    !!!note "Note"
        Remittance instructions are typically used for payment-processing workflows involving physical check distribution instead of electronic wire transfers.

---

## Key points

* Remit and wire instructions control how payments are routed and processed within settlement workflows.  
* Wiring instructions support electronic fund-transfer and banking workflows.  
* Remittance instructions support physical check and mailing workflows.  
* Centralized payment-routing configurations improve accounting consistency and auditability.  
* Proper configuration reduces settlement delays and payment-routing errors.  
* Review remit and wire instructions regularly to maintain payment accuracy and operational consistency.  
* Avoid deleting instructions currently associated with active settlements or financial-processing workflows.  

---

## Summary

The **Remit and Wire Instruction** screen is used to create, manage, and maintain payment-routing and remittance-processing configurations within **nGenue**.

By configuring wiring instructions, remittance details, beneficiary information, and payment-routing settings, organizations can improve settlement accuracy, streamline payment-processing workflows, support accounting consistency, and maintain reliable financial operations across operational and settlement activities.

---