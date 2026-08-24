# Version 0.2.2 Resolved Issues

This page maps Nutify `0.2.2` behavior to verified community reports. For the
full release history, see the repository `changelog.md`.

## NUT and Target Management

- [#147 Raspberry Pi 3 support](https://github.com/DartSteven/Nutify/issues/147):
  added a 32-bit ARMv7 image tag; Pi 3 requires a 32-bit OS.
- [#151 Target editing](https://github.com/DartSteven/Nutify/issues/151): fixed
  null nominal-power handling and editor-local feedback.
- [#152 Polling frequency](https://github.com/DartSteven/Nutify/issues/152):
  metadata/polling saves no longer require a connection test unless identity or
  connection fields changed.
- [#157 SNMPv3](https://github.com/DartSteven/Nutify/issues/157): added complete
  SNMPv3 security fields, explicit UPS endpoint validation, and correct
  Linux/macOS NUT path selection.

## Notifications and Automation

- [#129 Missing TopBar/notification metrics](https://github.com/DartSteven/Nutify/issues/129):
  added target-aware notification metrics, separate Input/Output values, strict
  proxy-origin configuration, and authenticated HTTP fallback.
- [#132 Mail routing](https://github.com/DartSteven/Nutify/issues/132): fixed
  target-aware Event Matrix rows, MIME structure, encoding, and event subjects.
- [#135 Password recovery](https://github.com/DartSteven/Nutify/issues/135):
  added rate-limited administrator recovery using the persistent runtime secret.
- [#136 Webhook configuration](https://github.com/DartSteven/Nutify/issues/136):
  Event Matrix is now the only webhook routing source.
- [#137 Script actions](https://github.com/DartSteven/Nutify/issues/137): added
  target-scoped, threshold-aware, one-shot shell actions with rearm, timeout, and
  secret-isolated execution.
- [#141 Auth-less SMTP](https://github.com/DartSteven/Nutify/issues/141) and
  [#164 From Email](https://github.com/DartSteven/Nutify/issues/164): blank
  credential pairs use `auth off`; From Email is independent and no-auth configs
  remain selectable for events/reports.
- [#154 Masked webhook token](https://github.com/DartSteven/Nutify/issues/154) and
  [#162 real webhook events](https://github.com/DartSteven/Nutify/issues/162):
  secrets remain masked in APIs but decrypt correctly for provider tests and real
  target-scoped dispatch.
- [#158 false power events](https://github.com/DartSteven/Nutify/issues/158) and
  [#159 Energy-triggered events](https://github.com/DartSteven/Nutify/issues/159):
  added communication debounce, state validation, duplicate suppression, and
  metric-dimension checks.

## Reports and Charts

- [#133 Report periods](https://github.com/DartSteven/Nutify/issues/133): added
  rolling 7-day, 30-day, and 12-month periods with full date/time axes.
- [#134 Light-mode chart text](https://github.com/DartSteven/Nutify/issues/134):
  shared chart theme colors now update with light/dark mode.
- [#145 Outlet-group power](https://github.com/DartSteven/Nutify/issues/145):
  arbitrary NUT `outlet*.realpower` metrics are discovered and graphed.
- [#150 Energy/date range](https://github.com/DartSteven/Nutify/issues/150) and
  [#159 rollup performance](https://github.com/DartSteven/Nutify/issues/159):
  long-range queries use materialized rollups while current partial periods remain
  up to date.

## Deployment and UI

- [#149 logging label](https://github.com/DartSteven/Nutify/issues/149): renamed
  the user-facing option to `HTTP Access Logs`.
- [#156 secure Compose default](https://github.com/DartSteven/Nutify/issues/156):
  removed privileged mode, broad device mounts/rules, and dangerous capabilities
  from default deployment. Direct serial access uses the optional
  `docker-compose.hardware.yaml` override and is independent from Single/Multi
  monitoring profile selection.
