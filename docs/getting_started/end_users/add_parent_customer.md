# Add a parent customer

Organizations often manage multiple end users that belong to the same corporate entity. These end users may share common billing requirements, reporting structures, contractual obligations, payment arrangements, and operational relationships. Managing each customer independently can increase administrative effort and make consolidated reporting and billing more difficult.

A parent customer provides a hierarchical structure that groups multiple end users under a single corporate account. This relationship enables centralized billing, reporting, contact management, and integration management while maintaining individual end user records. Parent customer relationships also help streamline invoice processing, volume tracking, settlement activities, and financial reporting.

The **Parent Customer** screen allows users to create and manage parent customer records, configure consolidated billing settings, maintain subsidiary relationships, and track activity associated with the parent organization.

---

## Business benefits

Using the **Parent Customer** screen helps organizations:

- Consolidate multiple end users under a single corporate structure.
- Centralize billing and payment management activities.
- Simplify invoice delivery and receivable management.
- Improve visibility into subsidiary relationships.
- Standardize reporting across related customer accounts.
- Support third-party integrations and ETRM connectivity.
- Reduce administrative effort when managing large customer portfolios.

---

## Prerequisites

Before working on the **Parent Customer** screen, ensure that:

- You have permission to add or modify records in the **Parent Customer** screen.
- Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
- The required [LDC](../../ldcs/ldcs_configure.md), [LDC Pool](../../ldcs/pool_management/configure_pool_management.md), [LDC Rate Configuration](../../ldcs/ldcs_rider/configure_ldcs_riders.md), and [End User](./create_end_user.md) records are configured.
- End users that will be associated with the parent customer have already been created.

---

## Procedure to add a parent customer

### Step 1: Access the Parent Customer screen

You can access the **Parent Customer** screen using either of the following methods:

1. From the application home page:

     1. Click the `Search` icon.
     2. Enter **Parent Customer** in the search bar.
     3. Double-click `Parent Customer` from the search results.

          ![parent_customer](./images/parent_customer.png)

2. From the **End User** screen:

     1. Open the required end user record.
     2. Click the `Parent Customer` icon in the header section.

          ![parent_customer](./images/parent_customer_1.png)

3. The **Parent Customer** screen contains the following sections:

     - **Parent Corporation Query**: Allows users to search for existing parent customer records.
     - **Parent Corporation Details**: Allows users to create, edit, and maintain parent customer information, billing settings, subsidiary relationships, and activity history.

          ![parent_corporation](./images/parent_customer_2.png)

---

### Step 2: Search for existing parent customer records

1. In the **Parent Corporation Query** section, enter the required search criteria.
    * **Parent Billing Consolidation Only**: Select this option to display only parent customer records configured for consolidated billing.
    * **Search By Name (Parent Or End User Or ETRM)** | Select this option to search using the parent customer name, associated end user name, or ETRM identifier.

2. Click `Find` to load the matching parent customer records.

     ![parent_corporation_query](./images/parent_customer_3.png)

---

### Step 3: Create a parent customer record

1. Click the `Add Parent Customer Record` icon.

2. The **Parent Corporation Details** section contains the following tabs:

     - **Parent Info**
     - **Billing**
     - **Subsidiary List**
     - **Activity Log**

          ![parent_customer_record](./images/parent_customer_4.png)

---

### Step 4: Configure the Parent Info tab

1. Open the **Parent Info** tab.

2. Enter the required parent customer information.

     | Field | Description |
     | --- | --- |
     | Name | Enter the legal name or business name of the parent customer organization. |
     | Main Contact | Enter the name of the primary business contact responsible for the parent customer account. |
     | Address | Enter the primary mailing or corporate address for the parent customer. |
     | Voice | Enter the primary telephone number associated with the parent customer. |
     | Fax | Enter the fax number used for business communications. |
     | Email | Enter the primary email address used for account communications. |
     | Website | Enter the corporate website address, if applicable. |
     | Enable Billing Consolidation | Select this option to consolidate billing across all associated subsidiaries. When enabled, the **Billing** tab becomes available and consolidated billing settings can be configured. |
     | Use Parent Name On Reports | Select this option to display the parent customer name on reports instead of individual subsidiary names. |
     | 3rd Party Integration Name | Select or enter the external integration platform associated with the parent customer. |
     | Integration ID | Enter the identifier used by external systems for integration purposes. |
     | ETRM ID | Enter the identifier used by the Energy Trading and Risk Management system. |
     | NAICS Number | Enter the North American Industry Classification System code associated with the organization. |
     | DUNS Number | Enter the Dun & Bradstreet identification number used for business verification. |
     | Tax Number | Enter the tax identification number associated with the organization. |
     | Comments | Enter additional notes or business information associated with the parent customer. |

     ![parent_info](./images/parent_customer_5.png)

---

### Step 5: Configure the Billing tab

1. Open the **Billing** tab.

    !!! note "Note"
        The **Billing** tab becomes available only after **Enable Billing Consolidation** is selected in the **Parent Info** tab.

2. Configure the required billing information.

     | Field | Description |
     | --- | --- |
     | Name | Displays or enters the billing entity name. |
     | Billing Contact | Enter the primary contact responsible for billing inquiries. |
     | Address | Enter the billing address used for invoice delivery. |
     | Email | Enter the email address used for invoice distribution and billing communications. |
     | Voice | Enter the primary billing contact telephone number. |
     | Fax | Enter the fax number used for billing communications. |
     | Mail Checks To | Select the recipient or remittance account that receives mailed payments. |
     | Wire Funds To | Select the account used to receive electronic wire payments. |
     | Consolidation | Displays the billing consolidation setting inherited from the parent customer configuration. |
     | Detail Level | Select the level of invoice detail. Options may include:<br><br> **Summary**: Provides high-level billing totals only.<br> **Detailed**: Provides line-level billing details for all associated end users and facilities. |
     | Invoice Delivery Methods | Select one or more invoice delivery methods.<br><br> **Postal Service**: Generates a printed invoice for mailing.<br> **Fax**: Delivers invoices through fax transmission.<br> **Email**: Delivers invoices electronically through email. |
     | Bill Format | Select the invoice template used when generating customer invoices. Available formats depend on system configuration. |
     | Assign Receivables To | Select the entity responsible for managing and collecting outstanding receivables. |
     | Recurring PO | Enter the recurring purchase order number applied to invoices generated for this customer. |
     | Payment Terms | Select the payment due calculation method.<br><br> **Days From Invoice Date**: Calculates the due date based on a specified number of days after invoice generation.<br> **Day Of Each Month**: Uses a fixed day of the month as the payment due date. |
     | Message On Invoice | Enter custom text that will appear on generated invoices. |
     | Hold Bills Until All Facilities Have Volumes | Select this option to delay invoice generation until volume data has been received for all associated facilities. |
     | Report Volumes In | Select the unit of measure used when displaying volume information on invoices and reports. |

     ![billing_tab](./images/parent_customer_6.png)

---

### Step 6: Review the Subsidiary List tab

1. Open the **Subsidiary List** tab.

2. Review the end users associated with the parent customer.

     | Field | Description |
     | --- | --- |
     | End User Name | Displays the name of the associated end user. |
     | Account Number | Displays the account number assigned to the end user. |
     | LDC | Displays the Local Distribution Company associated with the end user. |
     | Status | Displays the current status of the end user record. |
     | EU ID | Displays the unique identifier assigned to the end user. |

     ![subsidiary_list](./images/parent_customer_7.png)

---

### Step 7: Review the Activity Log tab

1. Open the **Activity Log** tab.

2. Review the activity history associated with the parent customer record.

3. Use the activity log to track creation, modification, and maintenance activities performed on the parent customer.

     ![activity_log](./images/parent_customer_8.png)

    For additional information, refer to the [Activity Log](./create_end_user.md#step-8-review-the-activity-log-tab) article.

---

### Step 8: Save the parent customer record

1. Click the `Save Changes To Current Parent Customer` icon to save the record.
     
     ![save_record](./images/parent_customer_9.png)
     
2. Click the `Cancel Changes To Parent Customer Record` icon to discard the pending changes.


---

## Available icons

The following icons are available in the **Parent Customer** screen:

| Icon | Description |
| --- | --- |
| ![alt text](../images/icons/add_record_icon.png) | Add a parent customer record. |
| ![alt text](../images/icons/edit_record_icon.png) | Edit the selected parent customer record. |
| ![alt text](../images/icons/save_icon.png) | Save changes to the current parent customer record. |
| ![alt text](../images/icons/edit_current_icon.png) | Cancel changes made to the current parent customer record. |
| ![alt text](../images/icons/delete_icon.png) | Delete the selected parent customer record. |

---

## Key points

- Parent customers provide a hierarchical structure for managing multiple end users under a single corporate entity.
- Billing consolidation allows invoices to be combined across multiple subsidiaries.
- Parent-level settings help standardize reporting, invoicing, and receivable management.
- Subsidiary relationships provide visibility into associated end users and facilities.
- Integration identifiers support connectivity with external systems and ETRM platforms.
- Activity logs provide a complete history of changes made to parent customer records.

---

## Summary

The **Parent Customer** screen enables organizations to manage corporate customer hierarchies, consolidate billing, centralize customer information, and maintain subsidiary relationships. By grouping related end users under a single parent account, organizations can streamline reporting, simplify invoice management, improve operational efficiency, and support enterprise-wide customer management processes.

---
