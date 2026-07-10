# Review actual weather history

A parameter-driven analytical component that provides daily actual weather observations used for load profiling, forecasting, and operational analysis. This functionality enables users to review, import, and validate real weather data across defined weather zones within **nGenue**.

The **Actual Weather History** screen defines how observed weather data such as temperature, degree days, and environmental conditions are captured and analyzed. Proper review ensures accurate demand modeling, reliable forecasting, and consistent operational calculations.

---

## Prerequisites

Before you review actual weather history, ensure that:

- You have permission to add or modify records in the **Actual Weather History** screen.
- [Weather zones](../volume_management/weather_zone.md) are configured and active.
- [Historical weather data](../volume_management/actual_weather_history.md) is available for the selected date range.
- External weather data files are available if importing data.

---

## Procedure to review actual weather history

### Step 1: Access the Actual Weather History screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Actual weather history_ in the search bar.
4. Select `Actual Weather History` from the results.

    ![actual_weather_1](./images/actual_weather_1.png)

5. The **Actual Weather History** screen opens.
6. The screen contains two sections:

    - **Weather Zone Selection**: Use this section to define which actual weather records the system displays.
    - **Weather Detail**: This section displays daily actual weather records in a tabular format. Each row represents one calendar day of observed weather data for the selected weather zone.

        ![actual_weather_1](./images/actual_weather_screen.png)

---

### Step 2: Configure weather selection criteria

1. The **Weather Zone Selection** section controls which actual weather records the system retrieves and displays for review.

    | Field   | Description |
    | ------- | ------|
    | List Single Zone    | Select this option to display weather data for a single weather zone.  |
    | Weather Zone        | Select the weather zone for which the system retrieves actual weather data. Weather zones typically represent geographic or climatic regions. |
    | Date Range          | Specify the start and end dates for retrieving actual weather data.     |
    | Load Weather        | Loads actual weather data for the selected weather zone and date range.      |
    | Import Weather Data | Imports actual weather data from an external file source.   |

2. After selecting the required criteria, click `Load Weather` to retrieve the corresponding records.

    ![actual_weather_1](./images/actual_weather_2.png)

---

### Step 3: Review weather detail data

1. The **Weather Detail** section displays daily actual weather records in a tabular format. Each row represents one calendar day of observed weather data for the selected weather zone.

    | Field | Description |
    | --- | --- |
    | Weather Zone| Displays the selected weather zone associated with the weather record.|
    | Date| Displays the calendar date for which weather data is recorded.|
    | Day | Displays the day of the week corresponding to the date. |
    | High| Displays the actual recorded high temperature for the day.|
    | Low | Displays the actual recorded low temperature for the day. |
    | HDD (Heating Degree Days) | Displays the number of heating degree days calculated based on the base temperature configured in the system. HDD values indicate heating demand. |
    | CDD (Cooling Degree Days) | Displays the number of cooling degree days calculated for the day. CDD values indicate cooling demand.|
    | AvgHDD| Displays the historical average heating degree days for the same calendar day, used for comparison. |
    | AvgCDD| Displays the historical average cooling degree days for the same calendar day.|
    | AvgHigh | Displays the historical average high temperature for the day. |
    | AvgLow| Displays the historical average low temperature for the day.|
    | Variance| Displays the difference between actual and average values, helping identify abnormal weather patterns.|
    | Est | Indicates whether the weather data is estimated (`Y`) or actual (`N`).|
    | DT Imported | Indicates whether the record was imported via an external data file.|
    | File Date | Displays the file date associated with the imported weather data. |
    | AM Wind Speed | Displays recorded morning wind speed values, if available.|
    | PM Wind Speed | Displays recorded afternoon or evening wind speed values. |
    | Low Wind Chill| Displays the lowest wind chill recorded for the day, if applicable. |
    | High Heat Index | Displays the highest heat index recorded for the day. |
    | Max Air Temp| Displays the maximum observed air temperature for the day.|

    ![actual_weather_1](./images/actual_weather_4.png)

    These values provide a comprehensive daily weather snapshot that directly supports load forecasting and usage modeling.

---

### Step 4: Verify the configuration

1. Confirm that:

    - Weather data is correctly loaded.
    - Values are accurate and consistent.
    - No anomalies or errors exist.

2. Weather data is validated for forecasting and load calculations.

---

## Key points

- Provides actual observed daily weather data
- Supports import of external weather data
- Enables comparison with historical averages
- HDD/CDD values drive demand modeling
- Critical for forecasting and load profile accuracy

---

## Summary

The **Actual Weather History** screen enables you to review and validate real weather data within **nGenue**.

By analyzing observed conditions and comparing them with historical averages, you ensure accurate forecasting, improved demand modeling, and reliable operational decision-making.

---