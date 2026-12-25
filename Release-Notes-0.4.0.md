# Version 0.4.0 Release Notes

Status: **Public Testing**  
Release date: **25/12/2026**

### Upgrading

* Settings and history of version 0.3.0 are kept: back up, replace the image, and start it with the same `SECRET_KEY`. Versions before 0.3.0 still need a clean installation.

### New features

* Notifications can wait a configurable number of seconds, so short power dips are recorded without sending messages. Low battery and shutdown are always sent at once. ([#205](https://github.com/DartSteven/Nutify/issues/205))
* Notifications for output off, overload, bypass, alarm, calibration, ECO, trim, and boost, both when they begin and when they end. ([#217](https://github.com/DartSteven/Nutify/issues/217))
* Battery type, installation date, manufacture date, charger, and self-test details. Values missing from the UPS can be entered by hand. ([#184](https://github.com/DartSteven/Nutify/issues/184))
* Current, frequency, power, load, efficiency, temperature, and humidity charts for every value reported by the UPS. ([#186](https://github.com/DartSteven/Nutify/issues/186))
* The date format in the top bar can be chosen. ([#187](https://github.com/DartSteven/Nutify/issues/187))
* Full device description and management card serial number, which can be entered by hand when the UPS reports a shortened text. ([#188](https://github.com/DartSteven/Nutify/issues/188))
* Outlets and outlet groups with their state, delays, running timers, and switching where the UPS supports it. ([#219](https://github.com/DartSteven/Nutify/issues/219))
* Energy, cost, load, and CO₂ comparison between the current and previous day, week, month, and year. ([#183](https://github.com/DartSteven/Nutify/issues/183))
* Electricity prices by time of day, weekday, month, and special day. ([#202](https://github.com/DartSteven/Nutify/issues/202))
* Interface translations, starting with Simplified Chinese. The setup wizard, advanced NUT settings, messages, and reports remain in English. ([#209](https://github.com/DartSteven/Nutify/issues/209))
* Sign-in through a trusted reverse proxy such as Pangolin, Authelia, Authentik, oauth2-proxy, Cloudflare Access, or Tailscale. Off by default; see `docker-compose.proxy-auth.yaml`. ([#212](https://github.com/DartSteven/Nutify/issues/212))
* Nutify can be installed as an app and sends encrypted browser notifications, also when it is closed. HTTPS is required. ([#213](https://github.com/DartSteven/Nutify/issues/213))

### UPS commands and variables

* UPS commands and writable variables now always act on the selected UPS instead of the primary one, including UPS devices on remote NUT servers. ([#83](https://github.com/DartSteven/Nutify/issues/83))
* A variable change is reported as failed when the NUT server rejects it. ([#207](https://github.com/DartSteven/Nutify/issues/207), [#208](https://github.com/DartSteven/Nutify/pull/208))
* Variables with a fixed list of values are edited from a list, and allowed ranges are shown and checked. ([#218](https://github.com/DartSteven/Nutify/issues/218))
* Delayed commands accept an optional delay in seconds, `shutdown.stayoff` has a correct description, and driver commands are described. ([#218](https://github.com/DartSteven/Nutify/issues/218))
* The battery test follows the new test instead of ending on the result of the previous one. ([#216](https://github.com/DartSteven/Nutify/issues/216))
* UPS commands require the Command permission on the API as well as on the page, and only commands reported by the UPS are accepted. ([#220](https://github.com/DartSteven/Nutify/issues/220))
* NUT passwords written without quotes in `upsd.users` are now recognized, so commands and variable changes no longer fail with an access error.
* NUT passwords no longer appear in the process list or in debug logs, and webhook, ntfy, and Telegram addresses are masked in logs. ([#220](https://github.com/DartSteven/Nutify/issues/220))

### Events, notifications, and data

* Power and communication events detected both by Nutify and by `upsmon` are recorded and notified once, with the metrics read at the time of the event. ([#222](https://github.com/DartSteven/Nutify/issues/222))
* Fixed Telegram, ntfy, and mail delivery for events raised by `upsmon`. ([#192](https://github.com/DartSteven/Nutify/issues/192), [#203](https://github.com/DartSteven/Nutify/pull/203))
* Readings are no longer copied into unrelated thresholds, ratings, dates, or states when the UPS does not report them. ([#198](https://github.com/DartSteven/Nutify/issues/198), [#215](https://github.com/DartSteven/Nutify/issues/215), [#200](https://github.com/DartSteven/Nutify/pull/200))
* Impossible real-power readings are discarded before they reach energy totals. ([#221](https://github.com/DartSteven/Nutify/issues/221))
* A UPS added after another one was deleted no longer starts from the state of the deleted UPS.
* Reports in single-UPS mode use the same calculations as the web pages: energy, costs, currency, and power now match, nothing is filled in when the UPS does not report it, and battery health is calculated only from reported values.
* Reports can be sent through mail servers without authentication.
* When a report cannot be sent by mail, the error of the mail server is shown. Successful scheduled reports no longer log an error.
* Local accounts linked to single sign-on keep managing their own username and password.

### Interface

* New optional `Console` skin, in light and dark, next to `Classic` and `Next`: a compact layout with the pages in a bar at the top. Choose it from the palette icon.
* The home page of the Console skin has two views. `Dashboard` shows today's values with their trend, the health of the UPS and its services, power, cost by price period, load by hour, and recent events. `Status` shows how long the battery lasts now and at the highest load, the energy of the last 30 days, the mains voltage between its limits, a comparison of two weeks, and the events of the last six months.
* Classic skin: the sidebar no longer covers the page up to 1024 px and becomes a bottom bar on phones. The top status bar scrolls sideways in both skins. ([#214](https://github.com/DartSteven/Nutify/issues/214))
* Next skin: the period menu is no longer hidden behind the page header. ([#185](https://github.com/DartSteven/Nutify/issues/185))
* The chart export menu is readable in dark mode, and exported images include readable axes, values, and legend. ([#190](https://github.com/DartSteven/Nutify/issues/190))
* Cost per kWh and CO₂ factor accept any number of decimals. ([#182](https://github.com/DartSteven/Nutify/issues/182))
* Live charts draw only readings received from the UPS. They no longer open with sample curves, fill missing values, or smooth the line, and they keep the last minute when you change page.
* Values that the UPS does not report are no longer shown as 0 on pages, charts, and reports.
* Charts, periods, reports, and the API page use the time zone of the UPS, like the clock. The clock shows the zone when it differs from the one of the browser.
* The setup proposes the time zone of the browser instead of UTC.
* The battery page no longer shows a health score calculated from incomplete values.
* The Reports page has a new layout with buttons for modules and weekdays. Scheduled reports with a fixed date range can be created.
* The last database write is shown at the correct time, and log times include milliseconds.
* Small costs and emissions keep enough decimals instead of being rounded to 0.
* Realtime energy cards are labeled as current power and hourly cost and emissions. ([#183](https://github.com/DartSteven/Nutify/issues/183))

### Performance and security

* Live events for the web interface can no longer be injected from the network with a forged proxy header.
* Reduced repeated database connections, schema checks, and formula parsing that slowed down pages and polling. ([#196](https://github.com/DartSteven/Nutify/issues/196), [#199](https://github.com/DartSteven/Nutify/issues/199), [#197](https://github.com/DartSteven/Nutify/pull/197), [#201](https://github.com/DartSteven/Nutify/pull/201))
* Docker images install current Debian security updates at build time. ([#206](https://github.com/DartSteven/Nutify/issues/206))
* All Python and interface libraries updated, closing the known vulnerabilities, including those in single sign-on, image, and web server libraries.
* Docker images are based on Debian 13 with Python 3.14, or Python 3.13 on Raspberry Pi 3 and 4. The NUT source is verified before it is built.
* HTTPS is served directly by Nutify, and report charts are drawn without an embedded browser.

For complete history, see [changelog.md](https://github.com/DartSteven/Nutify/blob/main/changelog.md).
