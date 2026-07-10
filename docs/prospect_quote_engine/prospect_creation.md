# Create prospect record

A prospect record represents a potential customer in the system and is the starting point for quote creation in the Prospect Quote Engine (PQE).

It captures key information such as customer details, LDC, pool, rate class, and contact information. This record is required before creating and managing quotes.

---

## Prerequisites

Before creating a prospect record, ensure that:

- LDC is configured.  
- LDC pool is configured.  
- LDC rate class is configured.  
- LDC pricing product is configured.  

For detailed configuration steps, refer to the **[Configure PQE prerequisites](./configuration_requirements.md)** topic.

---

## Procedure to create prospect record

### Step 1: Access the Prospect Quote Engine screen

1. Log in to **nGenue**.  
2. Click the `Search` icon.  
3. Enter *Prospect Quote* in the search bar.  
4. Select `Prospect Quote Engine`. 

     ![add_prospect_record_1](./images/add_prospect_record_1.png)

---

### Step 2: Create a prospect record

1. Click `Add`.  
2. Enter required values in the **Prospect Information** tab.  

    | Fields | Description |
    |--------|-------------|
    | Prospect End User Name | Enter the name of the customer. This name is used across quotes, contracts, and reporting. |
    | LDC Acct Number | Enter the utility account number. This is used for mapping billing and usage data. |
    | Converted To Enduser ID | Displays system-generated ID after conversion the prospect to an end user. |
    | First Price Agreement | Select the start date of the pricing agreement. |
    | Bill Type | Select billing readiness status as **Rate Ready**. |
    | Parent Customer Name | Select or create a parent customer for grouping. |
    | LDC | Select the LDC. This drives available pools and pricing configurations. |
    | Pool Account | Select the pool associated with the LDC. |
    | Rate / Rider | Select the rate class configured earlier. |
    | Prospect Status | Select the current status (for example, Prospect). |
    | Buyers Group | Select the buyers group for segmentation. |

     ![add_prospect_record_2](./images/add_prospect_record_2.png)
        

---    

### Step 2: Configure Commissions and brokers details

The **Commissions and brokers** tab defines margin, commission, broker participation, and fee-related pricing inputs.

| Fields | Description |
|--------|-------------|
| Sales Channel Ref | Select the sales channel (for example, Direct). This determines how the deal is sourced. |
| Primary Rep | Select the primary representative responsible for the deal. |
| Default Margin Rate | Displays the system-derived default margin. This is auto-populated based on configuration. |
| Margin Rate | Enter the margin percentage applied to the quote. This directly impacts final pricing. |
| Commission % | Enter the commission percentage applicable to the primary rep. If not applicable, kindly leave it blank. |
| UOM (Primary Rep) | Select the unit of measure applicable for margin and commission calculation. |
| Consultant/Sales Broker | Select the broker or consultant associated with the deal. |
| Default Margin Rate (Broker) | Displays default margin applicable for the broker, if configured. |
| Margin Rate (Broker) | Enter margin specific to the broker. |
| Commission % (Broker) | Enter commission percentage applicable to the broker. |
| UOM (Broker) | Select the unit of measure for broker calculations. |
| Sum of All Rep/Broker Rates Converted | Displays the aggregated margin and commission values after conversion. This is system-calculated. |
| Include Fees in Quote Price | Enable to include margin and commission within the final quoted price instead of separate charges. |
| Default Fee | Displays predefined fee if configured in the system. |
| One-Time Signup Fee | Enter any one-time onboarding or signup fee applicable to the customer. |
| Contract Type | Select the pricing type (for example, Fixed or Index). This determines how pricing components behave in the quote. |
| Contract Signed By | Enter the name of the person responsible for signing the contract. Used for tracking and audit purposes. |
| Signature Date | Select the date on which the contract is signed. This is used for contract lifecycle tracking. |
| Complex Pricing Enabled | Enable to allow advanced pricing logic such as multiple pricing components and layered calculations. |
| Pricing Task Owner | Select the user responsible for managing pricing activities for this prospect. |
| Contact Name | Enter the primary contact person for the prospect. |
| Contact Title | Enter the designation of the contact person (for example, Manager, Director). |
| Phone | Enter the contact phone number. |
| Email | Enter the contact email address. |
| Address | Enter the primary address of the customer location. |
| Address 2 (Optional) | Enter additional address details if applicable. |
| State | Select the state where the customer is located. |
| City | Select the city corresponding to the address. |
| Zip Code | Enter the postal code for the address. |
| County | Select the county for geographical classification and reporting. |
| Prospect Comments | Enter any additional notes, observations, or internal remarks related to the prospect. This information is not used in pricing but helps in internal tracking. |

     ![add_prospect_record_3](./images/add_prospect_record_3.png)

---

### Step 3: Save the Prospect record

1. Click `Save` to add the prospect record.
2. After saving the prospect record, create a new facility or multiple facilities for the created prospect.

---

### Step 4: Add or import a facility

A facility represents a location associated with the prospect.

#### Add a facility

1. Click the `Add Facilities` icon.  

     ![add_prospect_record_4](./images/add_prospect_record_4.png)

2. The **Prospect Facility** window opens. Some fields are auto-populated based on the values entered while creating the prospect record.  
3. Enter the required values.  

    | Fields | Description |
    |--------|-------------|
    | Prospect Facility Name | Auto-populated based on the **Prospect End User Name**. Modify if required. |
    | LDC Acct Number | Auto-populated based on the value entered in the prospect record. |
    | Contact Name | Auto-populated from the prospect contact details. |
    | Contact Title | Auto-populated from the prospect record. |
    | Email | Auto-populated from the prospect contact details. |
    | Phone | Auto-populated from the prospect contact details. |
    | Address | Auto-populated from the prospect address. |
    | Address 2 (Optional) | Enter additional address details if applicable. |
    | State | Auto-populated based on the prospect address. |
    | City | Auto-populated based on the prospect address. |
    | Zip Code | Auto-populated based on the prospect address. |
    | County | Auto-populated based on the prospect address. |
    | Sales Tax Exemption (Ex: 100%) | Enter the applicable tax exemption percentage. |
    | SPID | Enter the service point identifier. |
    | Cycle Billing Group | Select the billing cycle group. |
    | Facility ID | Auto-generated after saving the facility. |
    | Date Converted | Auto-generated if the facility is converted. |
    | Weather Zone | Select the weather zone associated with the facility. |
    | Profile/Projection Calculation Method | Select the method used for consumption calculation. The available options are: <br><br> - **Daily Profile – Using Degree Day Data**: Calculates consumption based on weather-driven degree day data. Suitable for heating or cooling driven usage. <br> - **Daily Profile – Use Last Year Mo Averages**: Uses last year’s monthly averages and distributes them into daily values. <br> - **Daily Profile – Use 3 Year Mo Averages**: Uses averaged monthly data from the past three years for more stable projections. <br> - **Simple Daily Load Profile**: Applies a basic, uniform daily distribution without advanced adjustments. <br> - **Daily Load Profile – Adj for Week Day Loads**: Adjusts daily consumption based on weekday and weekend usage patterns. <br> - **Machine Learning – Artificial Intelligence**: Uses system-driven predictive models to estimate consumption based on historical patterns and trends. <br> - **Monthly Cycle Profile – Latest 12 Reads**: Uses the most recent 12 billing cycles to derive monthly consumption patterns. <br> - **Monthly Cycle Profile – 3 Year Average**: Uses a three-year average of billing cycles to generate stable monthly projections. |
    | Calculation Notes | Enter additional notes if required. |
    | Facility Uses Gas for Heating | Enable if applicable. |
    | Facility Uses Gas for Cooling | Enable if applicable. |
    | Daily Minimum/Base Load | Enter the minimum daily usage when there are no degree days. |
    | Maximum Process Load | Enter the maximum process load. |

4. Enter estimated consumption values for each month.

    | Fields | Description |
    |--------|-------------|
    | Jan – Dec | Enter estimated monthly consumption values for each month. |
    | Annual | Displays the total annual consumption based on monthly values. |

     ![add_prospect_record_5](./images/add_prospect_record_5.png)

5. Click `Accept`.  

---

#### Import facilities

1. Click the `Import facility` icon. 

     ![add_prospect_record_6](./images/add_prospect_record_6.png)

2. Upload the facility template file.  
3. After upload, the system displays `Import process completed`.  
4. Click `Yes`.  

!!!note
    The system displays an error if duplicate `LDC Acct Number` values are uploaded.

---

### Step 5: Configure historical usage

Historical usage is used to define past consumption values for the prospect.

1. Navigate to the **Historical Usage** tab.  
2. Go to **Normalize Volume** tab.  
3. Click `Calculate Normalize Volume`.  The system populates monthly records with default values.

     ![add_prospect_record_7](./images/add_prospect_record_7.png) 

4. In the **Override** column, enter the required volume for each month.  
5. Enter `Description` for each row where Override value is entered.  

    | Fields | Description |
    |--------|-------------|
    | Month | Displays the month for which usage is defined. Auto-populated. |
    | Year | Displays the corresponding year. Auto-populated. |
    | UOM | Displays the unit of measure. Auto-populated based on configuration. |
    | Calendarized HU | Displays calculated historical usage. Auto-generated. |
    | Normalized Volume | Displays normalized consumption values. Auto-generated. |
    | Override | Enter the usage value to override the system-calculated value. |
    | Description | Enter a description for the override. Required when Override is entered. |

!!!note
    Enter `Description` whenever a value is entered in the `Override` column. The system requires a description for overridden values.

6. Click `Save`.
7. You can view the normalize and overridden values in the **Annual Volumes** tab. The details are auto-populated.

     ![add_prospect_record_8](./images/add_prospect_record_8.png) 

8. Similarly, values are auto-fetched or populated in the **DQ Values**, **Credit Details**, **Converted UOM's** tabs.

---

### Step 6: Add documents

Documents can be attached to the prospect record to store supporting files such as agreements, identification details, or internal reference documents.

1. Navigate to the **Documents** tab.  
2. Click the `Add` icon.  
3. The **End User Document** window opens.  

     ![add_prospect_record_9](./images/add_prospect_record_9.png) 

4. Enter the required values and select the file to upload.  

    | Fields | Description |
    |--------|-------------|
    | End User | Auto-populated based on the selected prospect. |
    | Facility | Select the facility associated with the document, if applicable. |
    | Document Description | Enter a description for the document. |
    | Document Category | Select the document category (for example, Prospects). |
    | Original File Name | Click `...` and select the file to upload from the local system. |
    | Added By | Auto-populated with the logged-in user and timestamp. |
    | Permanent Storage Path | Auto-generated after the document is saved. |
    | Stored File Name | Auto-generated system file name after upload. |

5. Click `Accept` to save the document.  

---

## Summary

The **Prospect Quote Engine** screen enables users to create and manage prospect records that serve as the foundation for quote creation.

By configuring customer details, pricing inputs, commissions, and usage data across tabs, the system ensures:

- Accurate pricing calculations  
- Proper linkage with LDC configurations  
- Consistent quote generation  
- Structured customer data management  

---

## What's next

After creating the prospect record:

- Navigate to the **Quotes** tab.  
- Create a new quote.  
- Apply the configured LDC pricing product.  

The detailed procedure to create a quote is explained in **[Create a quote](./quote_process.md)** topic.

---