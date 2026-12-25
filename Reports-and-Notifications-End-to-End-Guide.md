# Reports and Notifications End-to-End Guide

This guide explains how to configure and validate notifications and reporting in Nutify from start to finish.
It is designed for operators who want predictable delivery in single and multi-target setups.

## 1) Core Model (Read First)

Nutify uses a two-layer model:

1. **Global provider catalog** in `System -> Provider`
2. **Target-scoped routing** in `Settings -> Notify` and `Settings -> Reporter`

This means:

- provider definitions are created once globally
- attachments/rules are applied per target using active target context

## 2) Scope Rules You Must Remember

- `Provider` is global.
- `Notify` is target-scoped.
- `Reporter` is target-scoped.
- `PowerFlow` is target-scoped and affects time/currency context of report interpretation.

Always confirm the active target in TopBar before changing Notify/Reporter.

## 3) Architecture in One Practical Flow

1. Create provider channels globally.
2. Select target in TopBar.
3. Attach channels to target events in Notify.
4. Configure report behavior in Reporter for same target.
5. Run tests and verify delivery.
6. Repeat per target.

## 4) Step A - Create Global Providers

Open `System -> Provider` and configure channel entries.

### Mail Provider

![Provider Mail](assets/system/02-provider-mail.png)

Use when:

- you need SMTP-based notifications and report delivery

Authentication rules:

- authenticated SMTP requires both Username and Password
- auth-less relays require both fields to remain blank; Nutify sends `auth off`
- From Email is independent from Username and remains available for relay aliases
- a config can be selected by Event Matrix and Reporter even when Username is blank
- partial credentials are rejected instead of silently attempting the wrong auth mode

### Ntfy Provider

![Provider Ntfy](assets/system/03-provider-ntfy.png)

Use when:

- you want push delivery via ntfy server/topic

### Telegram Provider

![Provider Telegram](assets/system/04-provider-telegram.png)

Use when:

- you want bot-based chat delivery

### Webhook Provider

![Provider Webhook](assets/system/05-provider-webhook.png)

Use when:

- you need machine-to-machine event/report integrations

Webhook provider records contain endpoint, payload, and authentication settings.
Event enablement is controlled only by the target Event Matrix in Notify. API
responses mask saved passwords/Bearer tokens; runtime sends the decrypted value.

### Browser Notifications

Browser notifications need no provider. Register each device in `System -> App`,
then enable the **Browser** column of the event in Notify. HTTPS is required.

Provider checklist:

1. provider is saved
2. provider test action passes
3. provider has clear label and status

## 5) Step B - Attach Channels to Target Events (Notify)

Select target in TopBar, then open Notify.

![Notify View](assets/topbar/06-topbar-notify-view.png)

What to configure:

- which provider(s) this target should use
- event/channel routing behavior for this target
- **Notification Delay**: seconds to wait before sending, from 0 to 300

A condition that ends within the delay, such as a one-second power dip, is
recorded in Events but not sent. Low battery, shutdown, and forced shutdown are
always sent at once.

Besides power, battery, and communication events, the matrix includes forced
shutdown, output off, overload, bypass, alarm, calibration, ECO mode, voltage
trim, and voltage boost. Except for forced shutdown, these also notify when they
end.

The Event Matrix is the canonical routing source for Mail, Ntfy, Telegram, and
Webhook in both Single and Multi profiles. Enabling a provider alone does not
route events; select it on the event row and enable that channel.

Validation:

- trigger a test event and confirm delivery per selected channel

## 6) Step C - Configure Target Reports (Reporter)

With correct target still active, open Reporter.

![Reporter View](assets/topbar/07-topbar-reporter-view.png)

What to configure:

- report generation behavior for this target
- delivery channel(s)
- schedule and timing context
- rolling period presets: `Last 7 Days`, `Last 30 Days`, and `Last 12 Months`

Validation:

- run one on-demand report first
- then confirm scheduled delivery behavior

### Reports Page

The **Reports** page (`/reports`) also creates reports:

- **Generate or Send Report**: choose a preset or two dates, then use
  **Generate Preview** to read the report in the page or **Send Report** to mail it
- **Schedule Reports**: choose modules, weekdays, time, period, and mail
  configuration; the period can be a preset or a fixed date range

Dates and times use the time zone of the UPS. Values that the UPS does not report
are left out of the report.

## 7) Step D - Validate PowerFlow Context

Open PowerFlow for same target.

![PowerFlow View](assets/topbar/08-topbar-powerflow-view.png)

Why this matters:

- timezone and currency context affect chart/report interpretation
- nominal power and formulas influence computed insights shown in reports
- prices by period change the costs shown in charts and reports

## 7.1) Optional Script Actions

Script Actions can run a saved shell script for a target event or battery
threshold, for example an SSH-based shutdown workflow.

Behavior:

- conditions are target-scoped and evaluated after each successful poll
- a matching action runs once while the condition remains active
- it rearms only after status or threshold recovery
- `OL DISCHRG` is not treated as On Battery without an explicit NUT battery state
- execution has a 30-second timeout and does not inherit application secrets

Use an unprivileged script, a restricted SSH key, fixed destinations, and an
idempotent shutdown command. Test the script from the UI before enabling it.

## 8) End-to-End Validation Checklist (Per Target)

For each target, confirm:

1. topbar active target is correct
2. provider entries exist and pass test
3. notify attachments are saved for target
4. reporter settings are saved for target
5. on-demand report works
6. at least one channel receives expected output

## 9) Report Output Example

Example report rendering:

![Report Example](assets/reports_notify/01-report-example.png)

Use report output to validate:

- target identity is correct
- time window is correct
- values and derived metrics look coherent

## 10) Alert/Notification Example

Example compact alert rendering:

![Alert Example](assets/reports_notify/02-alert-example.png)

Use alert output to validate:

- channel formatting is readable
- message reflects expected target and event

## 11) Multi-Target Operational Pattern

In multi profile:

1. configure providers once globally
2. select target A in TopBar and configure Notify/Reporter
3. switch to target B and repeat
4. do not assume target B inherited target A routing unless explicitly configured

## 12) API Note for Multi-Target Reports

Nutify exposes multi-target reporting API:

- `GET /api/multi-nut/report`

Typical query parameters:

- `scope=selected|all`
- `target_id=<id>` when scope is selected
- `hours=<window>`
- `download=true` for attachment-style response

Use API when integrating with external automation systems.

## 13) Common Failure Patterns and Fixes

### No notification received

Check:

1. provider credentials/topic/token/url validity
2. provider is enabled
3. provider is attached in target Notify
4. active target was correct during save
5. event row channel is enabled, not only the provider itself

For an auth-less SMTP relay, verify Username and Password are both blank and
From Email is a relay-accepted sender. For a webhook, verify the saved provider
is selected in Event Matrix; legacy provider-level `notify_*` flags are not used.

If the event is in Events but was not sent, also check **Notification Delay**: a
condition shorter than the delay is recorded without a message.

### Browser notification not received

Check:

1. Nutify is open through HTTPS
2. the device is listed in `System -> App` and its **Test** succeeds
3. the **Browser** column is enabled for the event on the correct target
4. the operating system allows notifications for the browser

### Report generated but not delivered

Check:

1. report generation succeeded in logs
2. selected delivery channel is valid
3. reporter schedule/time context is correct

### Delivery goes to wrong channel/target

Check:

1. topbar target before save
2. provider labels to avoid confusion
3. notify/reporter entries per target

### Provider test succeeds but real events do not send

Check Event Matrix routing first. Real events use the same target-scoped matrix
in Single and Multi profiles. If no event is recorded, investigate NUT state and
polling; if the event is recorded but delivery is absent, inspect channel logs.

## 14) Security and Reliability Practices

- keep provider secrets protected
- rotate tokens/passwords periodically
- test delivery after credential rotation
- keep one fallback channel for critical alerts
- avoid silent failures by reviewing logs regularly

## 15) Weekly Operations Checklist

1. run one notification test on critical channel
2. run one on-demand report per critical target
3. review failed deliveries in logs
4. remove or disable stale provider entries

## 16) New Operator Quick Procedure

If you join a new Nutify environment:

1. inspect Provider catalog
2. switch through all targets in TopBar
3. inspect Notify and Reporter for each target
4. run one test notification
5. run one test report
6. document channel ownership and expected delivery destinations
