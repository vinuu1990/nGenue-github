# Review average weather history

A parameter-driven analytical component that provides historical average daily weather metrics used in load profiling, forecasting, and degree-day–based calculations. This functionality enables users to review normalized weather patterns and validate inputs for downstream calculations within **nGenue**.

The **Average Weather History** screen defines how historical temperature and degree-day values are stored, displayed, and analyzed by weather zone. Proper review ensures accurate forecasting, reliable load profiles, and consistent analytical results.

---

## Prerequisites

Before you review average weather history, ensure that:

- You have permission to add or modify records in the **Average Weather History** screen.
- [Weather zones](../volume_management/weather_zone.md) are configured and active.
- [Historical weather data](../volume_management/actual_weather_history.md) is available for the selected zones.
- Degree day base temperature parameters are defined.

---

## Procedure to review average weather history

### Step 1: Access the Average Weather History screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Average weather history_ in the search bar.
4. Select `Average Weather History` from the results.

     ![average_weather_1](./images/average_weather_1.png)

5. The **Average Weather History** screen opens.
6. The screen contains two sections:

    - **Weather Zone Query**: Use this section to define the criteria for loading historical weather averages.
    - **Average Weather Details**: This section displays historical average weather values organized by day of year. Each row represents a specific calendar day and displays values averaged across historical years.

        ![average_weather_1](./images/average_weather_screen.png)

---

### Step 2: Select weather zone and load data

1. In the **Weather Zone Query** section, select the `Weather Zone` for which the system should retrieve average historical weather data. Weather zones typically represent geographic regions used for load profiling and forecasting.

2. Click **Load Weather Zone Averages**.

     ![average_weather_1](./images/average_weather_2.png)

3. The system loads the historical average weather data into the **Average Weather Details** grid.

---

### Step 3: Review average weather details

1. The **Average Weather Details** section displays historical average weather values organized by day of year. Each row represents a specific calendar day and displays values averaged across historical years.

    | Field   | Description     |
    | -------- | ----------- |
    | Day of Year | Displays the sequential day number within the calendar year (1–365 or 366). The system uses this value to align weather data with load profile calculations independent of the calendar year. |
    | Date        | Displays the calendar date corresponding to the day of year, such as January 1 or February 15. This field serves as a reference label and does not represent a specific year.   |
    | Avg High    | Displays the average historical daily high temperature for the selected weather zone on the specified day of the year. The system derives this value from multiple years of historical data.  |
    | Avg Low     | Displays the average historical daily low temperature for the selected weather zone on the specified day of the year.      |
    | Avg HDD     | Displays the average **Heating Degree Days (HDD)** value for the day based on the configured HDD base temperature. HDD values represent heating-related demand sensitivity.    |
    | Avg CDD     | Displays the average **Cooling Degree Days (CDD)** value for the day based on the configured CDD base temperature. CDD values represent cooling-related demand sensitivity.    |

    ![average_weather_1](./images/average_weather_3.png)

---

### Step 5: Verify the configuration

1. Confirm that:

    - Weather zone data is correctly loaded.
    - Historical averages are consistent.
    - No anomalies exist in temperature or degree-day values.

2. Weather data is validated for forecasting and load calculations.

---

## Key points

- Configure weather zones before reviewing historical weather averages.
- The displayed values represent historical averages and not actual daily weather observations.
- HDD and CDD values depend on the configured base temperatures.
- Day-of-year indexing ensures consistent alignment between weather data and load profiles.
- This screen is read-only and intended for analytical review purposes.
- Accurate weather average data is essential for downstream load profile and forecasting calculations.

---

## Summary

The **Average Weather History** screen enables you to review and validate historical weather inputs within **nGenue**.

By analyzing temperature and degree-day data, you ensure accurate forecasting, reliable load profile calculations, and improved demand modeling across operations.

---