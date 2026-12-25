# Sidebar Data Pages Guide

This guide explains the daily operational pages available from the left sidebar:

- Energy
- Power
- Battery
- Voltage
- UPS Info
- Command
- Settings
- Events

## 1) How to Use the Sidebar Correctly

The sidebar is your operational navigation.

![Sidebar Overview (Home)](assets/sidebar_pages/00-sidebar-overview-home.png)

Correct sequence:

1. choose active target in TopBar
2. open page from sidebar
3. interpret values in current target context

If target context is wrong, page interpretation is wrong.

In the `Console` interface the same pages are in the bar at the top. On phones
the `Classic` sidebar becomes a bar at the bottom.

Two rules apply to every page:

- a value that the UPS does not report is left out or shown as missing, never as 0
- live charts draw only readings received from the UPS, so they start empty and
  fill up; an interruption of the connection leaves a gap

## 2) Read vs Write Pages (Important)

Read-oriented pages:

- Energy, Power, Battery, Voltage, UPS Info, Events

Write/control pages:

- Command, Settings (`upsrw`)

Operational discipline:

- monitor first, control second
- use control pages intentionally and only when required

## 3) Energy Page

![Energy (Day 2026-03-07)](assets/sidebar_pages/01-energy-page-2026-03-07.png)

What this page answers:

- how much energy was consumed
- cost estimate for selected period
- load behavior over time
- estimated CO2 impact

Main components:

- KPI cards (energy, cost, load, CO2)
- trend chart (time series)
- distribution bars by period slices

Documentation date reference:

- `2026-03-07`

### Period Comparison

The **Period Comparison** table shows energy, cost, average load, and CO₂ of the
current and previous day, week, month, and year.

Costs use the cost per kWh of the target, or its **Prices by Period** when they
are enabled in PowerFlow. See
[Prices by Period](System-Settings-Guide#121-powerflow---prices-by-period).

### Drill-down Modal 1 (Bar -> Hourly Window)

Clicking a trend bar opens interval details.

![Energy First Modal (Hours Detail)](assets/sidebar_pages/02-energy-first-modal-hours.png)

Use case:

- identify which hours produced the highest consumption/cost

### Drill-down Modal 2 (Hour -> Minute Window)

Clicking a bar in modal 1 opens finer detail.

![Energy Second Modal (Minutes Detail)](assets/sidebar_pages/03-energy-second-modal-minutes.png)

Use case:

- isolate short spikes and micro-patterns inside one hour

## 4) Power Page

![Power (Day 2026-03-07)](assets/sidebar_pages/04-power-page-2026-03-07.png)

What this page answers:

- real-time power behavior and trend
- min/max vs current comparison
- possible overload or unstable draw patterns

How to read quickly:

- compare current value to recent min/max
- look for repeated spikes or long high-load plateaus
- cross-check with nominal power assumptions

Below the main chart, the page adds a chart for each power, load, efficiency,
current, and frequency value reported by the UPS, and the state of its outlets. An outlet can be
switched here when the UPS supports it; otherwise it is marked **Not switchable**.

## 5) Battery Page

![Battery (Day 2026-03-07)](assets/sidebar_pages/05-battery-page-2026-03-07.png)

What this page answers:

- current battery charge and trend
- runtime evolution
- battery voltage and related fields (if provided by UPS)

How to use operationally:

- verify runtime headroom under current load
- detect unusual oscillations in charge/runtime
- review battery indicators before maintenance windows

### Battery Details

This card shows type, installation date, manufacture date, charger, and last
self-test. When the UPS does not report a value or reports a wrong one, an
administrator can enter it with **Edit**. Leave a field empty to use the value
reported by the UPS.

## 6) Voltage Page

![Voltage (Day 2026-03-07)](assets/sidebar_pages/06-voltage-page-2026-03-07.png)

What this page answers:

- line/input voltage behavior
- threshold behavior
- nominal vs observed stability

Use case:

- detect line instability and transfer-risk patterns
- validate high/low transfer settings with real behavior

Charts for voltage, current, and frequency are added for every value reported by
the UPS.

## 7) UPS Info Page

![UPS Info](assets/sidebar_pages/07-ups-info-page.png)

Purpose:

- technical inventory and identity for active UPS

Typical fields:

- manufacturer, model, serial
- firmware and driver context
- battery technical properties
- transfer and nominal settings
- delays and running timers
- management card: description and serial number, which can be entered by hand
  when the UPS shortens them
- temperature and humidity charts, when reported

Use this page for:

- asset inventory
- ticket creation and diagnostics
- driver/firmware context checks

## 8) Command Page (Control Surface)

![Command](assets/sidebar_pages/08-command-page.png)

Purpose:

- execute NUT commands exposed by active UPS

Safety rule:

- commands can alter UPS behavior and may affect workload continuity

Good to know:

- commands always act on the active target, including a UPS on a remote NUT server
- only commands reported by the UPS are accepted
- commands that support a delay accept it in seconds; leave it empty for the default
- the user needs the Command permission

Documentation note:

- in this wiki capture, no execution button was pressed

## 9) Settings Page (`upsrw`, Control Surface)

![Settings](assets/sidebar_pages/09-settings-page.png)

Purpose:

- read/edit writable UPS variables
- inspect variable history in UI context

Safety rule:

- writable variables can alter behavior and thresholds

Good to know:

- variables with a fixed list of values are edited from that list, and the
  allowed range is shown and checked
- a change refused by the NUT server is reported as failed

Documentation note:

- in this wiki capture, no action button was pressed

## 10) Events Page

![Events](assets/sidebar_pages/10-events-page.png)

Purpose:

- event timeline and event operations

What you can do:

- inspect recent/critical event history
- filter by type/time/search
- mark events as seen
- remove selected entries when cleanup is intentional

Use this page as:

- operational audit trail
- first stop after anomalies

## 11) Practical Daily Checklist

1. confirm active target in TopBar
2. check Power, Battery, Voltage for immediate health
3. check Energy for cost/consumption patterns
4. check Events for alarms and transitions
5. open UPS Info for hardware/identity context when needed
6. use Command/Settings only for explicit operations

## 12) Typical Beginner Confusions

- reading data from wrong target because topbar was not switched
- expecting control changes to apply to all targets
- treating control pages like monitoring pages
- forgetting that charts reflect selected date/time range

## 13) Fast Incident Triage Pattern

When something looks wrong:

1. open Events to identify timeline trigger
2. open Power and Voltage for source behavior
3. open Battery to assess autonomy impact
4. open UPS Info for hardware context
5. only then decide whether Command/Settings actions are needed
