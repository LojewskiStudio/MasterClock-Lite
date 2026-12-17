# MasterClock Lite

**ANY SCREEN - SAME TIME - ZERO SETUP**

**An independent browser-based time reference for studios, control rooms and distributed live-production teams.**

![MasterClock Lite](https://github.com/user-attachments/assets/210bb1a9-b79f-444e-a64e-17af089061a8)

## PTP is for machines. MasterClock is for people.

Professional broadcast facilities use dedicated timing infrastructure to synchronize equipment. But the people working within those productions often operate across different locations, devices and networks.

A field reporter, a commentator, a remote production team, a producer in the studio, or an operator in the control room — all need a common reference to the exact same moment in time.

Yet each normally looks at a different device clock.

**MasterClock Lite provides a common UTC time reference that anyone can access through a web browser.**

No dedicated hardware. No NTP configuration. No administrator rights. No software installation.

Just open a browser.

## Where It Fits

MasterClock Lite is designed for broadcast, live production and distributed teams.

**In the studio**
- A common time reference for production teams and control rooms.
- Dedicated clock displays on monitors and wall screens.
- A practical operational reference during live productions.

**In the field**
- Reporters and correspondents can access the same UTC reference on their phones.
- Remote crews can refer to a common time without additional equipment.
- No special application or configuration is required.

**Across remote production teams**
- Producers, commentators, guests and technical operators can all refer to a common UTC time.
- Useful for coordinating live contributions across different locations and time zones.
- Accessible wherever an internet connection and a browser are available.

The objective is simple: reduce dependence on individually configured device clocks and make a common operational time reference accessible to everyone.


## Open MasterClock Lite

**[Launch MasterClock Lite](https://lojewskistudio.github.io/MasterClock-Lite/)**

MasterClock Lite runs directly in a web browser.

It is a standalone HTML application. No account, installation, dedicated server or additional software is required.

A downloaded copy of `index.html` can also be opened locally.

Internet access is required for external time synchronization.

## What It Offers

MasterClock Lite combines a continuously running time display with synchronization monitoring and flexible display options.

- Independent browser-based UTC time reference.
- External time synchronization over HTTPS.
- Primary and alternative time sources, with HTTP `Date` fallback.
- Automatic source failover.
- Continuous monotonic timekeeping.
- Holdover operation during temporary network interruptions.
- Automatic and manual resynchronization.
- Wake and clock-change detection.
- Estimated synchronization uncertainty and device clock offset.
- Network round-trip time (RTT) diagnostics.
- Visual synchronization status.
- Multiple clock display models and themes.
- Fullscreen display mode.
- Configurable world-clock locations.
- Countdown timer with a visual final-seconds indication.
- Automatic language and time-zone detection.
- Responsive desktop, tablet and mobile interface.
- Progressive Web App (PWA) support.
- Screen Wake Lock support on compatible browsers.
- Locally stored preferences.
- URL-based display configuration.
- Read-only iframe integration through the native browser `postMessage` API.

## How Time Synchronization Works

MasterClock Lite obtains its time reference from external UTC time services.

The synchronization system uses a primary source, an alternative source when the primary cannot provide a valid response, and an additional HTTP `Date` fallback when API sources are unavailable.

API sources are sampled independently. Failed or timed-out requests are skipped, and valid measurements are evaluated using their estimated uncertainty.

The selected reference is mapped onto the browser's monotonic clock (`performance.now()`).

This allows the clock to continue running independently of subsequent operating system clock adjustments.

In the special case where only the HTTP `Date` fallback is available, the application may retain the device clock as its reference if the two are compatible within the estimated uncertainty. In that situation, the reference is no longer independent of the system clock.

### Continuous Operation

Once a valid time reference has been acquired, MasterClock Lite continues operating even when external synchronization services become temporarily unavailable.

The application retains its last valid reference and enters **Holdover** mode.

The clock continues displaying time while the estimated uncertainty increases with the age of the reference.

When network conditions allow, synchronization resumes automatically.

A recently stored reference can also be reused temporarily after a page reload while fresh synchronization is acquired. Such a reference is identified as holdover until synchronization completes.

### A Common Time Reference Across Devices

Traditional NTP synchronization is generally configured and maintained individually on each device. Different servers, network conditions and system configurations can result in different time references.

MasterClock Lite takes a different approach.

Each browser independently acquires its time reference from the same primary external UTC time service, with alternative sources available when needed, and maintains it using its own monotonic clock.

By using the same external UTC reference, MasterClock Lite gives people a shared basis for referring to the same moment in time — without requiring individual NTP configuration or changes to system clocks.

All instances use the same UTC reference, while synchronization accuracy may vary depending on individual network conditions.

## Synchronization Status

A small indicator on the clock face communicates the current synchronization condition without adding warning text to the display.

| Indicator | Meaning |
|---|---|
| Green | Valid time reference operating within normal thresholds. |
| Amber | Elevated uncertainty, holdover or a failed resynchronization. |
| Red | No available time reference or prolonged synchronization failure. |

The indicator can be hidden through Settings or with `?status=off`.

When hidden, synchronization warnings are no longer visible on the clock face.

Clicking the indicator opens Settings.

### Status Information & Diagnostics

The settings panel provides additional information about the current synchronization state:

- **Locked** — A valid time reference is in use.
- **Connecting / Receiving / Calculating** — Synchronization is in progress.
- **Resync failed** — The latest attempt failed, but the previous reference remains available.
- **Time source unavailable** — No valid time reference has been acquired.
- **Holdover** — The clock continues from a previously acquired reference.

Available diagnostics include:

- **Offset** — Difference between the synchronized reference and the local device clock.
- **Accuracy / Uncertainty** — Estimated synchronization uncertainty, expressed in milliseconds.
- **RTT** — Network request round-trip time.
- **Source** — Active time reference source.
- **Holdover Age** — Time elapsed since the last successful synchronization.

The displayed uncertainty is an estimate, not a guaranteed accuracy specification.

Synchronization state changes are also logged in the browser console under `[MasterClock]`.

## Request-Rate Protection

MasterClock Lite includes request-rate protection to avoid unnecessary traffic to public time services.

- Page reloads respect a 60-second synchronization cooldown.
- Recent synchronization information can be reused for up to two minutes.
- Manual resynchronization requests are subject to a 10-second cooldown.
- Multiple tabs coordinate synchronization through a shared browser-storage lease.
- Failed requests trigger exponential backoff, with jitter.
- Wake and clock-change detection can trigger earlier synchronization, subject to retry limits.
- Degraded network conditions do not cause continuous polling.

Cross-tab coordination is best effort. Browser storage limitations can occasionally allow duplicate requests.

When browser storage is unavailable, protection remains active within the individual page, but cannot be shared across reloads or tabs.

## Displays, Overlays & Projections

MasterClock Lite can be used as a standalone clock display in:

- Studio wall displays.
- Production monitors.
- Projection screens.
- Dedicated fullscreen displays.
- Broadcast overlays.

The initial appearance can be configured directly through URL parameters, without opening Settings.

For example:

```text
https://lojewskistudio.github.io/MasterClock-Lite/?model=classic&theme=cyan&status=off
```

This opens the Classic model with the Cyan theme and the synchronization indicator hidden.

Available parameters:

| Parameter | Available values |
|---|---|
| `model` | `room-control`, `classic`, `world`, `analog`, `sleek-analog`, `sleek`, `bars`, `big-display`, `broadcast` |
| `theme` | `classic`, `ebu`, `amber`, `cyan`, `mono`, `velodrome`, `magicm` |
| `status` | `off` hides the status light |

Example:

```text
?model=big-display&theme=amber
```

URL parameters override saved preferences without overwriting them. Invalid values are ignored.

A configuration selected in Settings is saved locally, but URL parameters take priority again after a reload.

Preferences are stored locally in the browser using `localStorage`.

No account or external configuration is required.

### Home Screen Installation

On supported browsers, MasterClock Lite can be added to a device's Home Screen and launched in standalone display mode.

On iPhone, contextual instructions are provided for Safari's **Add to Home Screen** option.

The application generates its web app manifest dynamically when served over HTTP or HTTPS.

The Fullscreen button is hidden on iPhone.

## Iframe Integration — postMessage API

MasterClock Lite can expose its existing synchronized time reference to another web application through an embedded iframe.

The integration uses the native browser `postMessage` API.

It is read-only. It does not initiate synchronization requests, modify the internal time engine or interfere with the clock's operation.

Integration is disabled by default and can be enabled using:

```text
?embed=true
```

### Basic Integration

```html
<iframe
  id="clock"
  src="https://lojewskistudio.github.io/MasterClock-Lite/?embed=true"
  title="MasterClock Lite"
  width="100%"
  height="480">
</iframe>
```

The recommended height accommodates the main clock and all six world-clock locations.

### Origin Security

An optional `parentOrigin` parameter restricts communication to a specified embedding origin.

Example:

```text
?embed=true&parentOrigin=https%3A%2F%2Fyour-app.example
```

Without an explicit origin, the first valid `MASTERclock_HELLO` handshake establishes the permitted parent origin.

Subsequent communication is restricted to that origin. Replies are never sent to a wildcard origin.

### Integration Protocol — Version 1

All messages contain a `type` and `version: 1`.

| Direction | Message | Purpose |
|---|---|---|
| Parent → Clock | `MASTERclock_HELLO` | Initiates connection |
| Clock → Parent | `MASTERclock_READY` | Confirms connection |
| Parent → Clock | `MASTERclock_REQUEST_TIME` | Requests an immediate update |
| Clock → Parent | `MASTERclock_TIME` | Delivers time and synchronization information |

After a successful handshake, periodic updates are sent at approximately 100 ms intervals.

Opaque origins, including `file://` and sandboxed frames without `allow-same-origin`, are not supported.

### Available Time Data

Each `MASTERclock_TIME` message provides a snapshot of the existing time engine.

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

| Field | Description |
|---|---|
| `unixMs` | Current Unix timestamp in milliseconds. |
| `synchronized` | `true` only when synchronization state is `locked`. |
| `syncState` | `locked`, `warning`, `holdover`, `unavailable` or `error`. |
| `accuracyMs` | Estimated uncertainty in milliseconds. |
| `source` | Active time reference source. |
| `holdover` | Indicates operation using a previously acquired reference. |
| `holdoverAgeMs` | Time elapsed since successful synchronization. |
| `seq` | Incremental message counter. |
| `monotonicMs` | Iframe's `performance.now()` value at sampling. |

Both `warning` and `holdover` can provide usable time values, but `synchronized` remains `false`.

`unavailable` and `error` indicate that no valid time reference is available.

### Integration Demo

A live integration demo, including a parent-side implementation, is available here:

**[Open Embedding Demo](https://lojewskistudio.github.io/MasterClock-Lite/embed-demo.html)**

## Technical Details

- Single-file HTML application.
- HTML5 and CSS3.
- Vanilla JavaScript (ES6+).
- Fetch API and `AbortController`.
- High Resolution Time API.
- Internationalization API (`Intl`).
- `requestAnimationFrame`.
- Web Storage API.
- Browser `postMessage` API.
- Optional Screen Wake Lock API.
- Embedded WOFF2 font resource.
- Runtime-generated PWA manifest.

**No external JavaScript libraries or frameworks.**

## Important Notes

MasterClock Lite is an operational time reference for people working in broadcast and live production.

It is not a frame synchronization system, a certified precision timekeeping instrument or a replacement for professional NTP/PTP infrastructure.

Displayed milliseconds represent time resolution, not guaranteed synchronization accuracy.

Actual synchronization performance depends on external time service accuracy, network latency, path asymmetry, browser scheduling, timer resolution and the hosting environment.

The displayed uncertainty is an estimate derived from network sampling and timing assumptions. It must not be interpreted as a guaranteed measurement of the actual difference from UTC.

MasterClock Lite does not modify the operating system clock.

After a page reload, a recently stored reference may be reused temporarily. During that interval, its restoration assumes the system clock has not changed since the reference was stored.

For mission-critical broadcast, transmission and playout operations, independent verification against a primary station time reference is recommended.

## Open Source & License

MasterClock Lite is free to use, modify and share.

The application is released under the **MIT License**.

Copyright (c) 2026 Mihai Lucian Lojewski / Lojewski Studio.

### Third-Party Font Attribution

**DSEG7 Classic Regular**

- Author: keshikan
- Version: 0.46
- Original project: [DSEG on GitHub](https://github.com/keshikan/DSEG)
- License: SIL Open Font License 1.1.

The font is embedded as a Base64-encoded WOFF2 resource and remains subject to its original license and attribution requirements.

The application and the font are distributed under separate licenses.

See [`LICENSE`](https://github.com/LojewskiStudio/MasterClock-Lite/blob/main/LICENSE) for the applicable license texts and copyright notices.

### Third-Party Services

MasterClock Lite uses external time services over HTTP/HTTPS to obtain synchronization data.

These services are independently operated by their respective providers and are not part of this software.

Their availability and use are subject to their respective terms and policies.

The software author is not affiliated with, endorsed by or responsible for these third-party services.

---

**MasterClock Lite**

*PTP is for machines. MasterClock is for people.*

**Lojewski Studio · 2026**
