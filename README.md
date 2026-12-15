# MasterClock Lite
Any screen. Same time. Zero setup.

**An independent browser-based time reference for studios, control rooms, and live production environments.**


<img width="1344" height="756" alt="MasterClock Lite promo" src="https://github.com/user-attachments/assets/210bb1a9-b79f-444e-a64e-17af089061a8" />




MasterClock Lite is a lightweight, standalone HTML application designed for environments where a clear, continuous and reliable time reference is essential.

Unlike conventional clocks that simply display the computer's system time, MasterClock Lite synchronizes with external UTC time services and maintains its own internal time reference independently of subsequent operating system clock changes.

It combines synchronized time display, millisecond resolution, global time monitoring and operational synchronization diagnostics in a single browser application.

The entire application runs from a single HTML file. No dedicated server, backend, build process or additional software installation is required.

## Browser Application

**[Open MasterClock Lite](https://lojewskistudio.github.io/MasterClock-Lite/)**

MasterClock Lite runs directly in your browser. No installation, downloads or server setup are required.

Internet access is required for external time synchronization. The HTTP `Date` fallback additionally requires the application to be served over HTTP or HTTPS.

## Quick Start for OBS Studio

1. Add a **Browser** source in OBS.
2. Leave **Local file** unchecked and enter the clock URL, with the look you want:

   ```text
   https://lojewskistudio.github.io/MasterClock-Lite/?model=classic&theme=cyan&status=off
   ```

3. To change settings from inside OBS, right-click the source and choose **Interact**.

Inside OBS, the drop-down menus in Settings are shown as inline lists, because OBS Browser Source does not display native drop-down popups. Use the mouse wheel to scroll the panel.

A downloaded `index.html` also works as a **Local file**, but URL parameters cannot be added in that mode.

## Why MasterClock Lite

In distributed broadcast and live-production workflows, every participant (studio, control room, remote contributor, commentator, guest) normally reads time from their own device clock. Even when devices are NTP-synchronized, the result depends on each device's configuration, operating system, network policy and user permissions.

MasterClock Lite provides a **common UTC reference point for every device that opens the page**, anywhere in the world:

- Each instance independently acquires time from the same external UTC services over HTTPS and keeps it on the browser's monotonic clock.
- **No per-device setup**: no NTP configuration, no administrator rights, no installed software. Open the page and the clock is on the common reference.
- **Independent of the system clock**: later changes to the device's clock do not affect the displayed time.
- **Verifiable**: a discreet status light on the clock face shows the health of the reference at a glance, and Settings gives the offset from the device clock, estimated uncertainty, source and holdover state.

Studio and remote locations therefore see the same time on screen, within the uncertainty each instance reports. Each instance measures independently, so two instances can differ slightly, for example when they end up on different sources.

Devices that are already well NTP-synchronized will often show comparable time. MasterClock Lite removes the *requirement* to configure and trust every device clock individually, and makes the state of the reference visible. It is a shared operational time reference, not a frame-accurate or certified timing source (see [Important Notes](#important-notes)).

## Features

- **Nine Clock Models & Seven Themes** – From LED studio clocks and analog faces to large fullscreen digital displays. See [URL Parameters](#url-parameters).
- **OBS Studio Support** – Works as a Browser Source, with settings usable through **Interact**.
- **URL Parameters** – Set the model, theme and status light directly from the address.
- **Status Light** – A green, amber or red dot on the clock face, which can be hidden.
- **External UTC time synchronization** – Obtains a UTC time reference from external time synchronization services via HTTPS (primary source).
- **Automatic Source Failover** – Uses an alternative synchronization source when the primary source cannot provide a valid response.
- **HTTP Date Fallback** – Provides an additional time reference using the hosting server's HTTP `Date` response header when API sources are unavailable.
- **Continuous Monotonic Timekeeping** – Maintains continuous time independently of subsequent operating system clock changes.
- **Holdover Operation** – Continues running from the last valid time reference when external synchronization sources become temporarily unavailable.
- **Wake & Drift Detection** – Detects significant clock discrepancies and triggers resynchronization when necessary.
- **Automatic & Manual Resynchronization** – Periodically refreshes the time reference and allows manual synchronization on demand.
- **High-Resolution Time Display** – Displays synchronized time down to milliseconds, alongside standard hours, minutes and seconds.
- **Fullscreen Mode** – Allows the clock interface to occupy the available screen for dedicated monitoring displays.
- **Synchronization Telemetry** – Displays device clock offset, estimated uncertainty, network round-trip time (RTT), active time source and synchronization status.
- **Six-Location World Clock** – Displays a primary studio clock alongside six configurable global time zones.
- **IANA Time Zone Labels** – Offers readable Country/City labels for 137 time-zone entries, or standard IANA identifiers.
- **Automatic Time Zone Selection** – Supports automatic device time-zone detection, alongside manual time-zone selection.
- **16 Interface Languages** – Automatically detects the browser language and provides a localized interface, with manual language selection available.
- **Digital 7 Typography** – Optional DSEG7 Classic Regular digital display font, alongside the standard clock typography.
- **PWA Support** – Supports adding the application to a device's Home Screen, with a standalone display mode on supported browsers.
- **iPhone Home Screen Guidance** – Displays contextual instructions for adding MasterClock Lite to the iPhone Home Screen when appropriate.
- **Responsive Interface** – Adapts to desktop monitors, control room displays, tablets and mobile devices.
- **Persistent Preferences** – Saves configuration locally in the browser without requiring an account.
- **Cross-Tab Synchronization Coordination** – Shares recent synchronization information between tabs on the same browser origin to reduce redundant requests.
- **Request-Rate Protection** – Cooldowns, a cross-tab lease and exponential backoff prevent repeated reloads or repeated manual resynchronization from flooding the time services. See [Request-Rate Protection](#request-rate-protection).
- **Iframe Integration** – Exposes synchronized time information to external applications through a read-only `postMessage` interface.

## Time Synchronization

MasterClock Lite obtains its time reference from external UTC time services.

The synchronization system uses a primary external UTC time source, an alternative source when the primary source cannot provide a valid response, and an additional HTTP `Date` fallback when API sources are unavailable.

The application tries the time sources in priority order and establishes an internal time reference based on the browser's monotonic clock. Each API source is sampled up to three times. Failed or timed-out requests are skipped, and the valid sample with the lowest estimated uncertainty is retained. The alternative source is attempted only if the primary source cannot provide a valid sample.

Once synchronized, the clock continues running independently of subsequent changes to the computer's system clock.

If all available synchronization methods become temporarily unavailable after a valid synchronization, MasterClock Lite enters **Holdover** mode and continues operating from its last valid reference.

This allows the displayed time to remain continuous during temporary network interruptions.

Instances that are locked to different sources (for example after a temporary outage of the primary service) can differ by the combined uncertainty of both references. The active source and the estimated uncertainty are displayed whenever available.

When only the HTTP `Date` fallback is available and its estimate does not contradict the device clock (the offset is within the estimated uncertainty), the device clock is kept as the reference and the source is shown as `device clock`. In that case the reference is no longer independent of the system clock.

A reference restored from the browser cache after a page reload (up to 2 minutes old) is shown with the *holdover* marker until a new synchronization completes, because it is not a fresh measurement.

## Request-Rate Protection

To keep the clock reliable and to avoid overloading the public time services, requests are limited:

- **Page reloads** do not trigger new requests while a recent synchronization attempt exists (60-second cooldown, persisted in the browser and shared between tabs; failed attempts count too). A recent reference (up to 2 minutes old) is reused immediately.
- **Resync now** is ignored if any synchronization attempt (manual or automatic) started less than 10 seconds ago, also across reloads and tabs.
- **Several tabs** on the same origin coordinate through a lease, so normally a single tab synchronizes while the others reuse its result. This is best effort: browser storage is not atomic, so rare duplicate requests are possible.
- **Failures** use exponential backoff (1 to 15 minutes) with jitter.
- **Wake and clock-change detection** may bypass the 60-second cooldown, but never more often than once every 10 seconds.
- **Degraded conditions** (high network latency, or only the HTTP `Date` fallback available) never cause continuous polling: the refresh interval is at least 1 minute, with backoff while the API sources keep failing.
- If browser storage is unavailable (for example a blocked third-party iframe), the limits still apply per page, but cannot be shared across reloads or tabs.

## Synchronization Status

### Status Light

The clock face shows only a small coloured dot, with no warning text, so it stays clean on screens and in live output.

| Light | Meaning |
|---|---|
| Green | A valid time reference is in use, within normal operating thresholds. |
| Amber | Elevated uncertainty, holdover or a failed resynchronization. |
| Red | No time source is available, or no successful synchronization for 30 minutes. |

During a routine resynchronization the dot on the clock face keeps its colour. It pulses amber while the first time reference is being acquired.

Click the dot to open Settings. It can be hidden with the **Status light** switch or with `?status=off`. When it is hidden, nothing on the clock face warns of synchronization problems.

### Status Text in Settings

- **Locked** – A valid time reference is in use and the active source is shown next to it.
- **Connecting / Receiving / Calculating** – A synchronization is in progress.
- **Resync failed** – The last resynchronization failed; the clock keeps running from its previous reference.
- **Time source unavailable** – No valid time reference has been acquired.
- **holdover** – Marker added when a cached reference is restored, or when the active reference has not been refreshed for more than 10 minutes. The indicator turns amber after 11 minutes without a successful synchronization, and red after 30 minutes. A restored cached reference is shown amber immediately.

### Browser Console

Changes of synchronization state are logged to the browser console with the `[MasterClock]` prefix, together with offset, accuracy and RTT.

### Iframe API (`syncState`)

The `postMessage` interface exposes a normalized state value:

- `locked` – A valid external time reference has been acquired and estimated uncertainty is within normal operating thresholds.
- `warning` – The estimated uncertainty is elevated and the time reference requires attention.
- `holdover` – The clock continues operating from a previously acquired time reference while synchronization is unavailable or a resynchronization attempt has failed.
- `unavailable` – No valid time reference has been acquired.
- `error` – A synchronization error has been detected.

### Telemetry

Additional synchronization telemetry includes:

- **Offset** – Difference between the synchronized reference and the local device clock, expressed in milliseconds.
- **Accuracy / Uncertainty** – Estimated synchronization uncertainty, displayed as `±ms`.
- **RTT** – Network request round-trip time, when available.
- **Source** – Currently active time source.
- **Holdover Age** – Time elapsed since the last successful synchronization.

## Iframe Integration – postMessage API

MasterClock Lite can expose its already-calculated synchronized time to another web application through an embedded iframe.

The integration uses the browser's native `postMessage` API and does not require a separate backend or additional software.

The interface is **read-only**. It never initiates synchronization, makes additional network requests or modifies the internal time engine.

The integration is disabled by default and can be enabled using `?embed=true`.

### Basic Integration

```html
<iframe
  id="clock"
  src="https://lojewskistudio.github.io/MasterClock-Lite/?embed=true"
  title="MasterClock Lite"
  width="100%"
  height="480"
></iframe>
```

The recommended height of 480 pixels accommodates the main clock and all six configurable world-clock locations.

### Origin Security

An optional `parentOrigin` URL parameter can restrict communication to a specific embedding origin.

Example:

```text
?embed=true&parentOrigin=https%3A%2F%2Fyour-app.example
```

When specified, only messages from that origin are accepted.

Without `parentOrigin`, the origin of the first valid `MASTERclock_HELLO` handshake is recorded and used for all subsequent communication.

Replies are sent exclusively to the recorded parent origin, never to a wildcard origin.

### Integration Protocol (Version 1)

All messages contain a `type` and `version: 1`.

Messages are accepted only from `window.parent`, using the supported protocol version and an authorized origin.

| Direction | Message | Purpose |
|---|---|---|
| Parent → Clock | `MASTERclock_HELLO` | Initiates the connection |
| Clock → Parent | `MASTERclock_READY` | Confirms the handshake |
| Parent → Clock | `MASTERclock_REQUEST_TIME` | Requests an immediate time update |
| Clock → Parent | `MASTERclock_TIME` | Delivers synchronized time and status information |

The parent should resend `MASTERclock_HELLO` until `MASTERclock_READY` is received.

After a successful handshake, the clock sends periodic time updates at approximately 100 ms intervals.

Opaque origins, such as `file://` and sandboxed frames without `allow-same-origin`, are not supported.

### Available Time Data

Each `MASTERclock_TIME` message provides a structured snapshot of the existing time engine.

Example:

```javascript
{
  type: "MASTERclock_TIME",
  version: 1,
  unixMs: 1795520000123,
  synchronized: true,
  syncState: "locked",
  accuracyMs: 7.8,
  source: "utctime.app",
  holdover: false,
  holdoverAgeMs: 4210,
  seq: 42,
  monotonicMs: 51234.5
}
```

**Field descriptions:**

- `unixMs` – Current Unix timestamp in milliseconds. Calculated from the iframe's monotonic clock and the internal synchronization offset. `null` when no valid time is available.
- `synchronized` – `true` only when the synchronization state is `locked`.
- `syncState` – Current synchronization state: `locked`, `warning`, `holdover`, `unavailable` or `error`.
- `accuracyMs` – Estimated synchronization uncertainty in milliseconds. `null` when unknown.
- `source` – Name of the synchronization source associated with the active time reference.
- `holdover` – Indicates operation using a previously established time reference.
- `holdoverAgeMs` – Time elapsed since the last successful synchronization.
- `seq` – Incremental message counter.
- `monotonicMs` – The iframe's `performance.now()` value at the time of sampling.

Both `warning` and `holdover` can provide usable time values, but `synchronized` remains `false`.

`unavailable` and `error` indicate that no valid time reference is currently available.

### Integration Security & Operation

The iframe interface only reads the existing internal time reference and synchronization state.

It does not call the synchronization engine, initiate network requests or alter the clock's operation.

Communication is restricted to the embedding parent window and validated against the authorized origin.

An optional `parentOrigin` parameter allows the embedding application to explicitly define the permitted origin.

The integration is intended for applications that need access to a continuously maintained time reference without implementing their own synchronization engine.

### Integration Demo

A live integration demo, including a complete parent-side implementation, is available [here](https://lojewskistudio.github.io/MasterClock-Lite/embed-demo.html).

## URL Parameters

| Parameter | Values |
|---|---|
| `model` | `room-control`, `classic`, `world`, `analog`, `sleek-analog`, `sleek`, `bars`, `big-display`, `broadcast` |
| `theme` | `classic`, `ebu`, `amber`, `cyan`, `mono`, `velodrome`, `magicm` |
| `status` | `off` hides the status light |

Example: `?model=big-display&theme=amber`

URL parameters override saved preferences without overwriting them, and invalid values are ignored. A choice made in Settings applies immediately and is saved, but the URL value takes priority again after a reload.

## Configuration

The settings panel provides access to:

- Clock model and colour theme.
- Status light on or off.
- Time-zone label style (`Country/City` or `IANA`).
- Primary studio timezone (`AUTO`, `UTC` or an available IANA timezone).
- Six global hub timezones for world-clock monitoring.
- Interface language (`AUTO` or manual selection).
- 12-hour (`AM / PM`) or 24-hour time format.
- Clock typography (`Standard` or `Digital 7`).
- Final-ten-second visual tally pulse.
- Manual resynchronization.

All preferences are stored locally in the browser using `localStorage`.

No account or external configuration is required.

### Automatic Language Detection

When language selection is set to `AUTO`, MasterClock Lite detects the browser's preferred language and selects the corresponding interface translation when available.

Manual language selection overrides automatic detection.

The interface supports 16 languages:

- English
- Spanish
- French
- German
- Italian
- Polish
- Norwegian
- Danish
- Russian
- Chinese
- Romanian
- Dutch
- Swedish
- Turkish
- Portuguese (Portugal)
- Portuguese (Brazil)

### Time Zone Labels

The **Zone labels** setting selects how time zones are written:

- `Country/City` – Readable labels, for example `Portugal/Lisbon`. The table covers 137 entries of the IANA time-zone database, including UTC and some legacy aliases.
- `IANA` – Standard identifiers, for example `Europe/Lisbon`.

This applies to the time-zone selectors and to the studio time-zone label on the clock. World-clock cards show the city name only.

Time zones that are not in the label table are shown by their IANA identifier, with underscores replaced by spaces. Country names are localized using the browser's built-in internationalization data where supported.

### Digital 7 Clock Typography

MasterClock Lite includes an optional **DSEG7 Classic Regular** digital display font.

The font can be selected in Settings under **Clock Typography**:

- `Standard` – Uses the default browser/system typography.
- `Digital 7` – Uses the DSEG7 Classic Regular font for the clock displays.

The Digital 7 font applies only to the main clock and the hour displays in the World Clock section. The AM/PM suffix continues to use the system font.

The selected typography is saved locally in the browser. Standard typography remains the default.

**Browser compatibility note:** On Safari versions earlier than 17 (including iOS 16 and earlier), the Digital 7 digits may appear approximately 10% wider. Safari 17 or later is recommended for consistent sizing.

### Home Screen Installation

On supported browsers, MasterClock Lite can be added to the device's Home Screen and launched in a standalone display mode.

The application generates its web app manifest dynamically as a Blob. This manifest is generated only when the application is served over HTTP or HTTPS. It is not generated when opened directly using `file://` or inside an iframe.

On iPhone, the application provides contextual guidance for using Safari's **Add to Home Screen** option when the page is opened in a regular browser tab.

The Fullscreen button is hidden on iPhone.

The application uses locally provided icons and does not require a separate installation package or an external JavaScript framework.

## Technical Details

- HTML5 & CSS3
- Vanilla JavaScript (ES6+)
- Fetch API & `AbortController`
- High Resolution Time API
- Internationalization API (`Intl`)
- `requestAnimationFrame` rendering
- Web Storage API (`localStorage`, `sessionStorage`)
- Browser `postMessage` API
- Optional Screen Wake Lock API support
- Embedded WOFF2 font resource
- Runtime-generated PWA manifest

**No external JavaScript libraries or frameworks.**

## Important Notes

MasterClock Lite is a browser-based time reference, not a certified precision timekeeping instrument.

Actual synchronization performance depends on external time service accuracy, network latency, path asymmetry, browser scheduling, timer resolution and the hosting environment.

The displayed uncertainty is an estimate derived from network sampling and timing assumptions. It is not a guaranteed accuracy specification.

MasterClock Lite does not modify the operating system clock. It maintains an independent time reference inside the browser.

After a page reload, a very recent reference (up to 2 minutes old) is reused until the next synchronization completes. During that short interval the reused value assumes the system clock was not changed since that reference was stored.

It is not a substitute for dedicated NTP/PTP infrastructure, a hardware grandmaster or a GPS-disciplined oscillator (GPSDO) in safety-critical or legally binding applications.

For mission-critical broadcast, transmission and playout operations, independent verification against a primary station time reference is recommended.

## License

MasterClock Lite is released under the **MIT License**.

The bundled **DSEG7 Classic Regular** font is distributed under the **SIL Open Font License 1.1 (OFL-1.1)**.

These are two independent licenses. The MIT License applies to the MasterClock Lite application; the font remains subject to its original license and attribution requirements.

Both license texts and the applicable copyright notices are included in the [`LICENSE`](LICENSE) file.

Copyright (c) 2026 Mihai Lucian Lojewski / Lojewski Studio.

## Third-Party Font Attribution

**DSEG7 Classic Regular**

- Author: keshikan
- Version: 0.46
- Original project: [DSEG on GitHub](https://github.com/keshikan/DSEG)
- Font license: SIL Open Font License 1.1

The font is embedded in MasterClock Lite as a Base64-encoded WOFF2 resource. It is included as an optional display typography and remains distributed under its original license.

## Third-Party Services

This software uses external time services over HTTP/HTTPS to obtain time synchronization data. These services are independently operated by their respective providers and are not part of this software.

Use of these services is subject to their respective terms of service, availability policies and privacy policies.

The software author is not affiliated with, endorsed by or responsible for these third-party services.

---

**MasterClock Lite**

*An independent time reference, directly in your browser.*

Lojewski Studio · 2026
