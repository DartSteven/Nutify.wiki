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

## 6) Voltage Page

![Voltage (Day 2026-03-07)](assets/sidebar_pages/06-voltage-page-2026-03-07.png)

What this page answers:

- line/input voltage behavior
- threshold behavior
- nominal vs observed stability

Use case:

- detect line instability and transfer-risk patterns
- validate high/low transfer settings with real behavior

## 7) UPS Info Page

![UPS Info](assets/sidebar_pages/07-ups-info-page.png)

Purpose:

- technical inventory and identity for active UPS

Typical fields:

- manufacturer, model, serial
- firmware and driver context
- battery technical properties
- transfer and nominal settings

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

Documentation note:

- in this wiki capture, no execution button was pressed

## 9) Settings Page (`upsrw`, Control Surface)

![Settings](assets/sidebar_pages/09-settings-page.png)

Purpose:

- read/edit writable UPS variables
- inspect variable history in UI context

Safety rule:

- writable variables can alter behavior and thresholds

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
