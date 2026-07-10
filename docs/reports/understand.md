# Understanding reporting core capabilities

The **nGenue** application supports multiple reporting approaches to meet different business, operational, and technical needs. Whether a client requires highly formatted invoices, operational dashboards, ad hoc data extracts, or advanced analytical reports, nGenue provides flexible reporting options.

At a high level, nGenue supports three primary reporting methods:

1. **Microsoft SQL Server Reporting Services (SSRS)**
2. **Built-in application reports**
3. **Direct SQL query reporting**

Each method differs in complexity, flexibility, development effort, and level of integration with the application.

Let's understand each reporting method in detail.

---

## Method 1: SSRS reports (recommended approach)

nGenue provides out-of-the-box reports developed using **Microsoft SQL Server Reporting Services (SSRS)**. These reports run within the client’s SSRS environment and operate independently of the nGenue application interface.

SSRS reports connect directly to the nGenue database. They do not require navigation through the application screens to execute. Instead, users access them through the SSRS web portal.

![report_homepage_1](./images/report_homepage_1.png)

### How does SSRS work?

* Reports are developed in your organization’s SSRS environment.
* The report connects to the nGenue database.
* Users run the report directly in SSRS.
* Security is controlled through database permissions and user roles.

    !!!note 
        To run an SSRS report, a user must have:<br>
        1. **Security** access to the nGenue database.<br>
        2. **Permission** to access the relevant data within that database.

Because SSRS operates outside the application layer, report execution does not depend on application workflows. This separation provides flexibility and allows reporting changes without modifying the core nGenue product.

<!-- SSRS reports are typically used for:

* Operational summaries
* Financial reporting
* Regulatory extracts
* Formatted outputs such as invoices
* Client-specific custom reporting -->

### Why is SSRS recommended?

SSRS strikes a strong balance between flexibility and efficiency:

* Faster development compared to built-in reports.
* Client ownership and control.
* No product deployment required for report changes.
* Suitable for formatted outputs such as invoices and financial statements.

A typical SSRS report can often be developed or modified within half a day, depending on complexity.

### Can SSRS reports be accessed from within nGenue?

**Yes**. If a client prefers to initiate SSRS or other external reports directly from within the nGenue application interface, there are two supported methods.

1. **Add a report trigger** <br>
    Clients may request a product enhancement to add a report trigger (such as a button) to a specific nGenue screen. Selecting the trigger launches the associated report.<br>
    
    This approach provides tighter integration between application workflows and external reporting.

2. **Add reports to the reports dashboard**<br>
    Clients may register external reports in the Reports Dashboard by adding an entry in a configuration table within the application database. The application reads this table dynamically and generates the Reports Dashboard accordingly. Any updates to the configuration table are automatically reflected in the dashboard interface.<br>
    
    This method allows clients to manage report listings without requiring application code changes.

### Invoice generation within SSRS

nGenue uses SSRS for the generation of all system invoices, including:

* Retail invoices
* Wholesale invoices.

Invoices are designed, rendered, and stored within the SSRS environment. This ensures consistency in formatting, output structure, and long-term storage of invoice documents.

![report_homepage_2](./images/report_homepage_2.png)

Because invoices are business-critical artifacts, SSRS provides the necessary formatting control and distribution capabilities.

### Flexibility with external reporting tools

Although SSRS is recommended, clients are not restricted to a single reporting platform. nGenue supports integration with third-party reporting tools including **Crystal Reports**, **Microsoft Power BI**, **Holistics**, **Domo**, **Tableau**, and many more.
When using external reporting tools, reports are created and executed within those tools’ respective environments. nGenue does not limit client choice in reporting technology.   

<!-- ### Client control and professional services

Clients retain full control over how reports are developed and maintained. They may:

* Develop and manage reports internally within SSRS or other tools.
* Engage nGenue Professional Services to design, build, and maintain reports.

Professional services support is available for clients who require structured report development, advanced logic, or ongoing maintenance. -->

---

## Method 2: Built-in reports

**Built-in reports** are developed directly within the nGenue product. These reports appear as dedicated screens inside the application and are fully integrated into the user workflow.

Built-in reports are typically designed for:

* Complex business processes.
* Multi-step operational workflows.
* Scenarios requiring deep integration with application logic.
* Reports that depend on system calculations or business rules.

Because built-in reports require product-level development, they involve greater design, testing, and deployment effort compared to SSRS reports. However, they provide tighter integration and may support more complex system-driven behavior.

### Where can I access built-in reports?

Built-in reports are accessed through the **Reporting Home Page** screen, which serves as the centralized hub for all operational and financial reports within nGenue.

![report_homepage_4](./images/report_homepage_4.png)

This screen allows users to:

* Browse reports by functional category
* Configure report-specific parameters
* Execute reports using the configured reporting engine (for example, Crystal Reports)
* Preview, print, or export report output

By centralizing report execution, the system ensures consistency, auditability, and controlled access to business-critical data.

#### Reporting home page layout

The **Reporting Home Page** screen is divided into two primary sections:

1. The **Report Selection** section organizes reports by functional business area.
2. When a report is selected, its metadata appears in the **Report Details** section.

![report_homepage_3](./images/report_homepage_3.png)

This layout allows users to select reports from categorized lists and configure them before execution.

##### Report Selection section

The **Report Selection** section organizes reports by functional business area. Common categories may include:

* Accounting
* Billing
* Forecasting
* Pricing
* Nominations
* Operational analytics

The available options are:

| Fields         | Description                                                                     |
| ---------------------- | ------------------------------------------------------------------------------- |
| Show Hidden Reports    | Displays reports that are otherwise hidden based on configuration or user role. |
| Refresh Report Listing | Reloads the report list from system configuration.                              |
| Report Categories      | Groups reports by functional area for easier navigation.                        |

**Example workflow:** 
To run **Revenue By State** report:

1. Expand the **Accounting** category.
2. Select **Revenue By State**.
3. Click **Run Selected Report**. 

The system then opens the report configuration window.

##### Report Details section

When a report is selected, its metadata appears in the **Report Details** section.

| Fields                        | Description                                                |
| ---------------------------- | ---------------------------------------------------------- |
| Report Name                  | Name of the selected report.                               |
| Report Engine                | Reporting engine used (for example, Crystal Reports 8.5).  |
| Report ID                    | System-generated unique identifier for the report.         |
| Options Unit / Preview Image | Associated configuration settings and preview information. |

After selecting **Run Selected Report**, the system opens a **Report Options** window specific to the chosen report.

For example, the **Revenue By State** report may include:

| Fields                 | Description                                                |
| --------------------- | ---------------------------------------------------------- |
| Revenue Dated Between | Defines the start and end date range for revenue data.     |
| Pipeline              | Filters output by selected pipeline or LDC.                |
| Delivery Point        | Limits results to a specific delivery location.            |
| Filter By State       | Filters data by state selection (All or specific state).   |
| Printer (Default)     | Displays the selected printer or PDF output configuration. |

![report_homepage_5](./images/report_homepage_5.png)


Within the **Report Options** window, the following execution controls are available:

| Action              | Description                                                   |
| ------------------- | ------------------------------------------------------------- |
| Print               | Sends the report directly to the configured printer.          |
| Print Preview       | Opens the report for review before final output.              |
| Print Setup         | Configures printer properties and output settings.            |
| Export (if enabled) | Exports the report to supported formats such as PDF or Excel. |

![report_homepage_6](./images/report_homepage_6.png)

Reports open in a new window or tab for viewing, printing, or export.

---

### Why do built-in reports matter?

Built-in reports are best suited for:

* Reports tightly integrated with application workflows.
* Outputs dependent on system calculations and business rules.
* Operational processes requiring controlled execution.
* Structured financial and regulatory reporting.

Because they are embedded within the application, built-in reports provide:

* Strong workflow integration.
* Controlled security enforcement.
* Standardized execution processes.
* Consistent formatting across users.

However, they require product-level development, testing, and deployment for changes, making them more structured and governed compared to SSRS reporting.

---

## Method 3: SQL query reports

nGenue also supports direct SQL query execution within the application for users with the appropriate technical skills and permissions.

Using this method, users can enter SQL `SELECT` statements directly into a reporting screen within nGenue. The system executes the query against the database and returns results in a grid view.

![sql_query_3](../system_configuration/images/sql_query_3.png)


![sql_query_4](../system_configuration/images/sql_query_4.png)



This method is best suited for:

* Ad hoc data extraction.
* Data validation.
* Quick analytical needs.
* Custom reporting by technically proficient users.

Key characteristics of SQL query reporting:

* No application development is required.
* No core team involvement is necessary.
* Results are returned in a structured grid.
* Output can be exported if needed.

Access to SQL reporting is controlled by application security. Depending on role permissions, this functionality may be restricted.

Clients who require assistance with query creation may engage nGenue professional services for support.

---

## How to choose the right reporting method

Use the following guidance when deciding:

* Choose **SSRS** when you need formatted output, invoices, regulatory reports, or client-facing documents.
* Choose **SQL reporting** when you need fast, ad hoc data extraction.
* Choose **built-in reports** when you require advanced analytics tightly integrated with application workflows.

For most new reporting needs, SSRS is the recommended starting point due to its flexibility, lower development effort, and client ownership.

---

## Summary

nGenue reporting is designed to support both independence and control. You can:

* Build and manage reports within your own reporting environment.
* Integrate reports into the application experience.
* Leverage external business intelligence platforms.
* Use powerful in-system analytics for operational and financial insight.

This layered approach ensures that reporting scales with your organization, from quick data checks to enterprise-grade financial reporting, without forcing a single reporting model on every use case.

---