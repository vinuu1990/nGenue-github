# View LDC representatives

An **LDC representative** is a contact associated with a Local Distribution Company (LDC). Representatives can include account managers, sales representatives, utility contacts, or operational contacts responsible for communication and coordination between the LDC and your organization.

The **View LDC representatives** screen allows users to review, create, update, and maintain representative records associated with an LDC. This screen centralizes contact information used for operational communication, contract coordination, escalation management, and administrative reference.

---

## Prerequisites

Before you view LDC representatives, ensure that:

- You have permission to add or modify records in the **LDC configuration** screen.
- [LDC](../ldcs/ldcs_configure.md) records are configured.
- Required security permissions and user configurations are completed.
- Required representative and contact information is available.

---

!!!note    
    On the Open LDC Representative screen, you can:
    
    1. **View all representatives**: Review all representatives associated with a specific LDC in one place.
    2. **Access detailed contact information**: Review phone numbers, email addresses, and other communication details for each representative. <br>
        a. **Create new representatives**: Add new representative records when onboarding new LDC contacts. <br>
        b. **Edit or delete existing representatives**: Update representative information or remove outdated records. <br>
        c. **Identify the default representative**: Review the representative marked as the default contact for the selected LDC. <br>
        d. **Maintain notes and comments**: Add or review contextual details such as availability, responsibilities, or escalation roles.

---

## Procedure to view LDC representatives

### Step 1: Access the LDC configuration screen

1. Log in to **nGenue**.
2. Open `LDC configuration`.

     ![view_ldc_representatives](./images/view_pipeline_servicing_ldc_1.png)

3. Select the required LDC record.
4. Click `Open LDC representative`.

    ![view_ldc_representatives](./images/ldc_representative_1.png)

5. The **View LDC representatives** screen opens.

6. The screen contains two sections:
     - **LDC Representatives List**: Displays representatives associated with the selected LDC.
     - **Representative Details**: Displays detailed contact and configuration information for the selected representative.

        ![view_ldc_representatives](./images/ldc_representative_2.png)

---

### Step 2: Review representative records

1. In the **LDC Representatives List** section, select the representative record to review.
2. Review the representative details available in the **Representative Details** section.

    | Field   | Description   |
    | ------- | ------ |
    | Rep Name (Last, First)     | Enter or review the representative name in `Last, First` format. |
    | Voice                      | Enter or review the primary phone number of the representative. |
    | Fax                        | Enter or review the fax number of the representative. |
    | E-Mail                     | Enter or review the representative email address.  |
    | Comment                    | Enter or review additional comments or notes associated with the representative. |
    | Default LDC Representative | Select this option to configure the representative as the default representative for the selected LDC. |

3. The selected representative details are displayed successfully.

---

### Step 3: Manage representative records

1. Select a representative record from the **LDC Representatives List** section.
2. Perform the required action:

     - Click `Add` to create a new representative record.
     - Click `Edit` to modify the selected representative record.
     - Click `Delete` to remove the selected representative record.
     - Click `Save` to apply changes made to the representative record.

3. Representative records are updated successfully.

---

## Why this screen is required

Maintaining accurate representative information is essential for operational, communication, and compliance purposes.

- **Communication clarity**: Ensure teams can quickly identify the correct representative for issues, clarifications, or escalations related to an LDC.
- **Audit and compliance support**: Maintain an official record of assigned representatives to support audit tracking and regulatory requirements.
- **Operational efficiency**: Reduce delays caused by outdated or incomplete contact information.
- **Relationship management**: Maintain visibility into key contacts such as sales representatives, administrators, and technical liaisons.

Without accurate representative records, users may experience communication gaps, delayed issue resolution, and audit or compliance challenges. 

---

## Key points

- Multiple representatives can be associated with a single LDC.
- Only one representative should be configured as the default representative for an LDC.
- Representative records support communication, escalation, and administrative workflows.
- Maintaining accurate representative information supports operational coordination activities.

---

!!!example "Example scenario"  
    - A utility company (**XYZ**) has multiple sales and account representatives.  
    - You configure one of them as the **Default LDC sales rep**.  
    - During contract setup, billing disputes, or compliance audits, the system automatically references the **default representative** to ensure consistent communication.  
    - If other team members need to escalate issues, they can access this screen to quickly locate **phone numbers, emails, or additional contacts**.  

    This improves coordination, reduces dependency on external spreadsheets, and ensures that your system of record maintains up-to-date contact details.  


---

## Summary

The **View LDC representatives** screen enables users to review and manage representative contact information associated with Local Distribution Companies in **nGenue**.

By maintaining representative records, users can support operational communication, escalation handling, billing coordination, and administrative management activities.

---
