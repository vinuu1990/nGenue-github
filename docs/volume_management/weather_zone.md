# Configure weather zone

A parameter-driven configuration component that defines geographic weather groupings used for weather-sensitive calculations such as load profiling, forecasting, and usage analysis. This functionality enables users to create, manage, and associate weather zones with facilities within **nGenue**.

The **Weather Zones** screen define how facilities are grouped for temperature-driven calculations and forecasting workflows. Proper configuration ensures accurate weather-based usage calculations, reliable forecasting, and consistent operational analysis.

---

## Prerequisites

Before you configure weather zones, ensure that:

- You have permission to add or modify records in the **Weather Zone** screen.
- Required **State** are configured and active.
- [Facilities](../facility_management/add_facility.md) exist and are available for association.
- Weather station reference data is available where applicable.

---

## Procedure to configure weather zone

### Step 1: Access the Weather Zone screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Weather zone_ in the search bar.
4. Select `Weather Zone` from the results.

    ![weather_zone_1](./images/weather_zone_1.png)
    
5. The **Weather Zone** screen opens.
6. The screen contains two sections:

    - **Weather Zone Query**: Used to search and retrieve existing weather zones.
    - **Weather Zone Details**: Used to create, view, and modify weather zone configurations.

         ![weather_zone_2](./images/weather_zone_2.png)

---

### Step 2: Search for existing weather zones

1. Use the **Weather Zone Query** section to locate existing weather zones.

    | Field                  | Description                                                      |
    | ---------------------- | ---------------------------------------------------------------- |
    | State                  | Select the state used to filter weather zones.                   |
    | String Search          | Enter text to search weather zone descriptions or abbreviations. |
    | Load Weather Zone Data | Click to retrieve weather zones matching the selected criteria.  |


2. Click `Load Weather Zone Data` to retrieve records.

    ![weather_zone_3](./images/weather_zone_3.png)

3. Select a record from the results grid to load its details in the **Weather Zone Details** section.

---

### Step 3: Define weather zone details

Create or update weather zone information within the **Weather Zone Details** section.

1. Click the `Add a Weather Zone Record` icon to create a new weather zone.
2. Enter the required details in the **Define Weather Station** tab as described below.

    | Field | Description |
    | --- | --- |
    | Description| A descriptive name for the weather zone. This should clearly represent the geographic area, operational region, or grouping logic of the facilities included. |
    | Abbreviation | Short code used to reference the weather zone across the system. |
    | State| The state with which the weather zone is associated. This determines the geographic context of the zone. |
    | Zone Type| Indicates how the weather zone is determined. A value of **Calculated** means the zone is derived based on configured rules or associations. |
    | Zone ID| System-generated unique identifier for the weather zone. This value is read-only.|
    | Station Name | Name of the weather station associated with the zone. |
    | WMO Number | World Meteorological Organization (WMO) identifier used to uniquely identify the weather station. |
    | Station ID | Internal or external identifier used to reference the weather station in data feeds.|
    | Data Source| Identifies the source of weather data used for this zone (for example, vendor feeds or internal sources). |

     ![weather_zone_4](./images/weather_zone_4.png)

3. Click `Save` to record your changes.

---

### Step 4: Associate facilities with the weather zone

1. Open the `Facilities` tab.

    The **Facilities** tab displays one or more facilities linked to the selected weather zone. Facility details are automatically retrieved from the **Facility** > **Profile** tab.

2. Review the list of associated facilities.

    Associating facilities ensures that weather-driven calculations are consistently applied across all linked locations.

    ![weather_zone_5](./images/weather_zone_5.png)

    ![weather_zone_6](./images/weather_zone_6.png)

3. Confirm that:

    - Facilities are correctly linked.
    - Weather calculations apply to all associated facilities.

    !!! note "Note"
        - Associated facilities inherit weather-driven calculations from the zone.
        - Facility associations directly impact forecasting, load profiling, and usage calculations.

---

### Step 5: Step 5: Configure composite members (if applicable)

Use the **Composite Members** tab to configure composite weather zone relationships. From this tab, you can add or review composite member records.

Composite weather zones:

- Combine multiple individual weather zones into a single logical grouping.
- Support regional forecasting and aggregated reporting.
- Enable consolidated weather analysis for broader trend evaluation.

     ![weather_zone_7](./images/weather_zone_7.png)

---

### Step 6: Verify the configuration

1. Confirm that:

    - Weather zones are configured correctly.
    - Station details are accurate.
    - Facilities are properly associated.

2. Weather zones are ready for operational use.

---

## Key points

- Weather zones are critical inputs for temperature-based load profiling and forecasting.
- Facility associations determine how weather data influences usage calculations.
- Accurate weather station configuration ensures reliable downstream volume and calculation results.
- Composite zones support regional analysis, aggregation, and consolidated reporting.
- Changes to weather zone configuration can impact forecasts, load profiles, and settlement outcomes.

---

## Summary

The **Weather Zone** screen enables you to define and manage weather-driven facility groupings within **nGenue**.

By configuring weather stations and associating facilities accurately, you ensure reliable forecasting, consistent load profiling, and accurate weather-based volume calculations across operational workflows.

---