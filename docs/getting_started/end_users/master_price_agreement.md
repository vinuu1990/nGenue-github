# Configure master price agreements

Master price agreements establish the pricing relationship between a supplier and one or more end users for a defined contractual period. These agreements provide a centralized mechanism for managing pricing terms, contract quantities, effective dates, special provisions, and customer participation under a single pricing structure. By consolidating multiple customer agreements into a master agreement, organizations can simplify contract administration, improve pricing consistency, and streamline reporting and audit activities.

A master price agreement can include multiple participating end users while designating a controlling end user whose pricing structure governs the agreement. This approach supports standardized pricing, improved demand forecasting, better revenue planning, and simplified contract management across customer groups.

The **Master Price Agreement List** screen allows users to create, manage, review, and maintain master price agreements and associated end users.

---

## Business benefits

Using the **Master Price Agreement List** screen helps organizations:

- Consolidate multiple customer agreements into a single master agreement.
- Improve pricing consistency across related customers.
- Simplify contract administration and maintenance.
- Support demand forecasting and supply planning activities.
- Improve revenue planning through predefined pricing structures.
- Centralize agreement tracking, reporting, and audit activities.
- Streamline management of participating and controlling end users.

---

## Prerequisites

Before working on the **Master Price Agreement List** screen, ensure that:

- You have permission to add or modify records in the **Master Price Agreement List** screen.
- Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
- The required [LDC](../../ldcs/ldcs_configure.md), [End User](./create_end_user.md), and [Facility](../../facility_management/add_facility.md) records are configured.
- The participating end users have been created and are active.
- Contract and pricing information required for the agreement is available.

---

## Procedure to configure master price agreements

### Step 1: Access the Master Price Agreement List screen

You can access the **Master Price Agreement List** screen using either of the following methods:

1. From the application home page:

     1. Click the `Search` icon.
     2. Enter **Master Price Agreement** in the search bar.
     3. Double-click `Master Price Agreement` from the search results.

          ![master_price_agreement](./images/master_price_agreement_1.png)

2. From the **End User** screen:

     1. Select the required end user.
     2. Click the `Master Price Agreement` icon.

          ![master_price_agreement_icon](./images/master_price_agreement_2.png)

3. The **Master Price Agreement List** screen contains the following sections:

     - **Master Price Agreement Query**: Allows users to search and filter existing master price agreements.
     - **Master Price Agreement Records**: Displays agreements that match the selected search criteria.

          ![master_price_agreement_screen](./images/master_price_agreement_3.png)

---

### Step 2: Search for master price agreements

1. In the **Master Price Agreement Query** section, enter the required search criteria.

     | Field | Description |
     | --- | --- |
     | LDC | Select the Local Distribution Company associated with the master agreement. |
     | Effective Date From And To | Select the effective date range used to retrieve master agreements. |
     | Contract # | Enter the contract number associated with the master agreement. |
     | End User (Active Only) | Select the active end user associated with the agreement. |
     | Controlling End Users Only | Select this option to display only agreements where the end user is designated as the controlling end user. |

2. Click `Load Master Price Agreements` to retrieve matching agreement records.

     ![master_price_agreement_query](./images/master_price_agreement_4.png)

---

### Step 3: Review master price agreement records

1. Review the records displayed in the **Master Price Agreement Records** section.

2. The section displays the following information:

     | Field | Description |
     | --- | --- |
     | Controller | Displays the controlling end user whose pricing structure governs the master agreement. |
     | End User | Displays the participating end user associated with the agreement. |
     | Account # | Displays the billing account associated with the end user. |
     | Allows Multiple End Users | Indicates whether the agreement supports multiple participating end users. |
     | Contract # | Displays the contract number associated with the master agreement. |
     | Start Date | Displays the date on which the agreement becomes effective. |
     | End Date | Displays the date on which the agreement expires. |
     | Description | Displays descriptive information associated with the agreement. |
     | Special Provisions | Displays contractual exceptions, additional terms, or special conditions associated with the agreement. |

3. Click `Load Master Price Agreements` as required to refresh the displayed information.

     ![master_price_agreement_records](./images/master_price_agreement_5.png)

---

### Step 4: Create a master price agreement

1. Click the `Add A New Master Price Agreement` icon.

2. Click `Yes` in the confirmation dialog box.

     ![add_a_new_master_price_agreement](./images/master_price_agreement_6.png)

3. In the **End User Lookup** window, search for and select the required end user.

4. Click `Accept`.

     ![end_user_lookup](./images/master_price_agreement_7.png)

5. The **Master Price Agreement** screen opens.

6. In the **Details** tab, enter the required information.

     | Field | Description |
     | --- | --- |
     | Contract # | Enter the contract number associated with the master agreement. |
     | Billing Point | Select the billing location used for settlement and invoicing activities. Options may include:<br><br> **City Gate**: Billing occurs at the utility delivery point.<br> **Receipt Point**: Billing occurs at the gas receipt location.<br> Additional billing points may be available depending on system configuration. |
     | Start Date | Select the date on which the agreement becomes effective. |
     | End Date | Select the date on which the agreement expires. |
     | Master Agreement Description | Enter descriptive information that identifies the agreement and its purpose. |

7. Click `Save Master Agreement` to save the agreement.

---

### Step 5: Configure covered end users

1. Open the **Covered End Users** tab.

2. Use the available options to manage participating end users.

     | Option | Description |
     | --- | --- |
     | Refresh Participating End User List | Reloads the list of participating end users associated with the agreement. |
     | Add Another End User To This Master Agreement | Adds an additional participating end user to the agreement. |
     | Make The Selected End User Controller Of This Master Agreement | Designates the selected end user as the controlling end user for the agreement. |
     | Remove End User From Master Agreement | Removes the selected end user from the agreement. |

3. Assign the required participating end users.

4. Designate a controlling end user before finalizing the agreement.

     ![covered_end_users](./images/master_price_agreement_8.png)

---

### Step 6: Review master agreement details

1. Review the agreement details associated with the selected master agreement.

2. The **Master Price Agreement** section displays the following information:

     | Field | Description |
     | --- | --- |
     | Start Date | Displays the effective start date of the agreement. |
     | End Date | Displays the agreement expiration date. |
     | Mo/Year | Displays the pricing month and year associated with the agreement. |
     | Tiers | Displays the pricing tier associated with the agreement. |
     | Contract MDQ | Displays the maximum daily quantity defined by the contract. |
     | Contract Quantity | Displays the total contracted quantity associated with the agreement. |
     | Fixed Price Quantity | Displays the quantity covered under fixed pricing. |
     | Floating Quantity | Displays the quantity priced using market-based pricing. |
     | Estimated Market Sensitive | Displays the quantity exposed to market price fluctuations. |
     | Cashouts Enabled | Indicates whether cash-out provisions are enabled for the agreement. |
     | WASP Enabled | Indicates whether the Weighted Average System Price (WASP) methodology applies to the agreement. |
     | Price Agreement ID | Displays the identifier of the associated price agreement. |
     | Master ID | Displays the identifier of the parent master agreement. |
     | Contract Quantity As Pct | Displays the contracted quantity as a percentage of the overall agreement quantity. |

     ![master_agreement_price_agreement](./images/master_price_agreement_9.png)

    !!! note "Note"
        - You can modify existing master agreements directly from the **Master Price Agreement List** screen.
        - Assign a controlling end user before saving the agreement.
        - Verify that agreement dates do not overlap with other active agreements.
        - Review participating end users to ensure pricing is applied correctly.

---

## Key points

- Master price agreements centralize pricing management for multiple end users.
- A controlling end user governs pricing for participating end users within the agreement.
- Multiple end users can be associated with a single master agreement.
- Covered end users can be added, removed, or reassigned as controllers.
- Master agreements improve pricing consistency and simplify contract administration.
- Effective dates should be reviewed carefully to avoid overlapping agreements.

---

## Summary

The **Master Price Agreement List** screen provides a centralized location for creating, managing, and reviewing master pricing agreements. By consolidating multiple customer relationships under a single agreement structure, organizations can improve pricing consistency, simplify contract administration, support demand forecasting, and maintain greater visibility into contractual pricing arrangements across participating end users.

---