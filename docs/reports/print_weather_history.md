# Print weather history report

Weather data plays a significant role in gas operations, particularly in load forecasting, imbalance calculations, index-driven pricing, and seasonal demand analysis. Historical weather records help operational and risk teams validate load drivers, compare actual usage trends against temperature patterns, and support settlement reviews.

The **Print Weather History** screen allows users to generate historical weather data reports for selected weather zones and date ranges. It also provides an option to include extended weather details to support forecasting validation, operational analysis, and settlement review workflows.

---

## Prerequisites

Before you print weather history report, ensure that:

- You have permission to add or modify records in the **Print Weather History** screen.
- [Weather zones](../volume_management/weather_zone.md) are configured in the system.
- Weather records exist for the selected reporting period.
- Weather station data feeds are maintained properly.

---

## Procedure to print weather history report

### Step 1: Access the Print Weather History screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Weather History* in the search bar.
4. Select `Print Weather History` from the results.

     ![weather_history_1](./images/weather_history_1.png)

5. The **Print Weather History** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required weather filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Filter by Weather Zone | Select the weather zone used to retrieve weather records associated with the selected geographic area. |
    | Date Range to Print | Select the start and end dates used to retrieve weather history records for the selected reporting period. |
    | Show Extended Weather Details | Select this option to display additional weather attributes such as averages, degree days, station-level details, or temperature breakdowns. |

3. Additional detail options increase report depth and may increase report processing time.

     ![weather_history_2](./images/weather_history_2.png)

---

### Step 3: Preview and print the report

1. Review the selected weather zone and date range.
2. Use the available report actions:

     * `Print` - Send the report directly to the configured printer.
     * `Print Preview` - Open the report in preview mode before printing.
     * `Print Setup` - Open printer configuration settings.

          ![weather_history_3](./images/weather_history_3.png)

3. Confirm the report output before distributing or storing the report.

!!! note
    When `Print` or `Print Preview` is selected, the report opens in a new window for review.

---

## Key points

* Weather zone filters help align weather analysis with operational geography.
* Date range filters determine the historical weather records included in the report.
* Extended weather details provide deeper analytical visibility into forecasting data.
* Large date ranges may increase report processing time.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Weather History** screen enables users to generate historical weather reports within **nGenue**.

By reviewing historical weather records, weather zones, and extended weather details, users can support forecasting validation, operational analysis, settlement review, and seasonal demand analysis workflows.

---