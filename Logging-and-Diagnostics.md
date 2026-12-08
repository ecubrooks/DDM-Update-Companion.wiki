# Logging, Jamf Extension Attributes, and Blueprints

DDM Update Companion writes to Apple Unified Logging with subsystem `com.ecubrooks.DDMUpdateCompanion`. The categories are `lifecycle`, `configuration`, `ddm`, `reminders`, `loginItem`, and `userAction`.

| Category | What it records |
| --- | --- |
| `lifecycle` | Application launch and termination, including the app version, build, and macOS version at launch. |
| `configuration` | Routine managed-configuration reload diagnostics and failures to persist the sanitized `diagnostics.plist` state. It records managed key names, not their configured values. |
| `ddm` | DDM refresh activity, local declaration-read results, managed-update detection/change/removal, and provider failure or recovery. Routine reads and refresh cycles are debug events. |
| `reminders` | Reminder presentation and deferral, plus debug diagnostics explaining why automatic presentation is suppressed or dismissed after a deferral. |
| `loginItem` | Launch-at-login status transitions and registration failures reported by `SMAppService`. |
| `userAction` | User selection of Show Reminder or Update Now, successful opening of Software Update or System Settings, and failures to open those destinations. |

Categories identify the part of the app that produced an event; levels identify its operational importance. A query can filter by subsystem, category, level, or a combination of them.

### Example event

The following example NDJSON record shows the important fields someone can expect after exporting a reminder-presentation event. The exact set and ordering of metadata fields can vary by macOS release and export command.

```json
{"timestamp":"2026-11-20T13:30:00.000-05:00","subsystem":"com.ecubrooks.DDMUpdateCompanion","category":"reminders","messageType":"Notice","eventMessage":"Presenting reminder; required version: 27.2.1; deadline: 2026-11-25 18:48:39 +0000"}
```

In this example:

- `subsystem` identifies DDM Update Companion.
- `category` identifies the reminder-presentation area of the app.
- `messageType` is the Unified Logging level.
- `eventMessage` contains the public update version and deadline recorded by the app.

To show recent events from that category at the default level and above:

```sh
log show --last 1h \
  --predicate 'subsystem == "com.ecubrooks.DDMUpdateCompanion" AND category == "reminders"'
```

To watch only new DDM errors:

```sh
log stream \
  --level error \
  --predicate 'subsystem == "com.ecubrooks.DDMUpdateCompanion" AND category == "ddm"'
```

The app does not create or retain an NDJSON log file. macOS owns and rotates the Unified Logging store; NDJSON is produced only when `log show` exports matching records. Consequently, retention and batch-size limits belong in the collector, not in the app.

## Logging levels and volume

The app separates routine diagnostics from events that are useful for compliance and fleet reporting:

| Level | App behavior | Normal destination |
| --- | --- | --- |
| Debug | Refresh start/completion, configuration reloads, ordinary DDM reads, repeated failures, and reminder suppression diagnostics | Local troubleshooting only |
| Notice | App lifecycle, managed-update detection/change/removal, reminder presentation, deferral, Software Update actions, and recovery from a DDM failure | Normal centralized collection |
| Error | A new DDM provider failure, login-item failure, persistence failure, or inability to open Software Update | Normal centralized collection and alerting |

When repeated DDM failures begin, they are emitted as a single error. Subsequent unchanged repetitions are recorded as debug events, while recovery is noted as a notice. Similarly, reminder-suppression diagnostics are emitted only when the reason changes. This approach prevents the generation of identical production events during every 60-second refresh, yet it preserves a debug trail for support.

This page provides an example Jamf design. Test it in a test group and replace all example URLs, credentials, intervals, and analytics-platform settings with organization-approved values.

## What each system answers

| Source | Support question |
| --- | --- |
| Jamf Blueprint declaration reporting | Did the Mac report the update declaration as processed, pending, or failed? |
| Extension Attributes | What is the Companion's current, easy-to-read state at the last inventory update? |
| Unified Logging | What happened locally and in what order? |
| Data analytics or SIEM platform | What happened over time across the fleet? |

The repository's Configuration/EA Collection folder contains the example Extension Attribute scripts. Extension Attributes function as inventory snapshots rather than log collectors. For each script, create one String EA. They intentionally return a single answer each: update observed, first observed, last update observed, deadline, last reminder shown, reminder status, and last user action. The README in that folder explains each result and when Jamf refreshes it.

## Local collection commands

Show recent history:

```sh
log show --last 1h \
  --predicate 'subsystem == "com.ecubrooks.DDMUpdateCompanion"'
```

Watch new events:

```sh
log stream \
  --predicate 'subsystem == "com.ecubrooks.DDMUpdateCompanion"' \
  --level default
```

Export one hour as newline-delimited JSON (`ndjson`) for manual inspection or testing:

```sh
log show --last 1h \
  --predicate 'subsystem == "com.ecubrooks.DDMUpdateCompanion"' \
  --style ndjson
```

These default-level queries omit debug and info records. A future production collector would choose its own lookback based on the approved schedule and destination requirements. For a time-limited troubleshooting session, include routine diagnostics explicitly:

```sh
log show --last 1h \
  --predicate 'subsystem == "com.ecubrooks.DDMUpdateCompanion"' \
  --info --debug
```

Create a one-hour Apple log archive for a support case:

```sh
log collect --last 1h --output DDMUpdateCompanion.logarchive
```

An Apple log archive contains system-wide events, not only this app's events. Preserve the archive when Apple-native investigation is needed, or export only this subsystem as NDJSON before sending data to an analytics or SIEM platform:

```sh
log show DDMUpdateCompanion.logarchive \
  --predicate 'subsystem == "com.ecubrooks.DDMUpdateCompanion"' \
  --style ndjson > DDMUpdateCompanion.ndjson
```

## Investigate a missing reminder

Use the EAs for a quick inventory snapshot, then use the log timeline for proof of event order:

1. Confirm **Update Observed** names the expected version and **Update Deadline** is populated.
2. Check **Reminder Status** for disabled popups, lead-time waiting, quiet-hours suppression, or a saved deferral.
3. Compare **Last Reminder Shown** with **Last User Action**. A later Remind Later or Update Now action can explain why the window is no longer visible.
4. In Unified Logging, correlate the `ddm`, `reminders`, and `userAction` categories to see enforcement transitions, presentation, and each recorded interaction. Add `--info --debug` to the query when suppression or individual refresh diagnostics are required.
5. Use Jamf Blueprint declaration status to confirm when the Mac processed the declaration. Do not treat that server-side status time as the time the Companion first read local DDM state.

## Service Background Tasks example

> **Example and untested:** This section is a design example, not a production-ready integration. It has not been validated against a MDM deployment, an event ingestion endpoint, or another organizational log forwarder. Do not deploy it until the receiving system, authentication method, data format, failure handling, and retention requirements have been confirmed and the complete workflow has passed a pilot.

Jamf's **Service Background Tasks** Blueprint component uses Apple's `com.apple.configuration.services.background-tasks` declaration. It is available on supervised Macs with macOS 15 or later. In this design, Jamf installs and runs a separate collector executable on an approved schedule. The task is optional: DDM Update Companion continues writing to Apple Unified Logging without it, and the Jamf Extension Attributes continue reading `diagnostics.plist` without it.

*The background task is only a deployment and scheduling mechanism. It does not provide a destination, credentials, event storage, or upload behavior. The collector executable must implement those organization-specific pieces. If no approved receiving system currently exists, do not deploy the task; use the Extension Attributes for Jamf inventory snapshots and query Unified Logging locally for troubleshooting.*

Usage:

```text
DDM Update Companion
    |-- diagnostics.plist --> Jamf Extension Attributes
    `-- Apple Unified Logging --> optional background-task collector --> approved destination
```

The background task supplements app logging; it does not change which events the app records.

### 1. Confirm the collection path

Start with the team that operates the analytics, SIEM, or endpoint-security platform. Confirm:

1. Whether an existing endpoint agent can collect Apple Unified Logging directly.
2. The accepted event format and ingestion interface.
3. How a managed Mac authenticates without embedding a shared credential in a script.
4. Required event fields, device identity, retention, and privacy controls.
5. Delivery limits, retry behavior, monitoring, and ownership when collection fails.

Use an existing managed forwarding agent if one is already available. It might collect the Companion subsystem without needing an additional Jamf task. Use a Service Background Task only when a separate on-device collector is truly necessary.

### 2. Define and test the collector

The repository does not provide a completed collector. Its behavior depends on the approved destination. A production collector would normally:

1. Query only the `com.ecubrooks.DDMUpdateCompanion` subsystem.
2. Export normal notice and error events as NDJSON, leaving debug events disabled.
3. Track a checkpoint or use a documented overlapping time window.
4. Preserve complete NDJSON records when batching.
5. Use temporary storage that is removed after success, failure, or interruption.
6. Retry according to the destination's guidance and expose failures to the responsible support team.
7. Avoid printing events, credentials, or sensitive responses into management logs.

Collection frequency, lookback, and maximum batch size should be chosen based on the destination's documented limits and the measured pilot volume. Fixed example values are unnecessary in this guide. Administrators should be able to tune collection through deployment settings, avoiding the need to rebuild DDM Update Companion. All externally supplied values must be validated before they are used in a command or arithmetic expression.

Do not place ingestion credentials or API tokens in the executable asset, launchd plist, app preferences, or this repository. Use the authentication and secret-delivery mechanism approved for the receiving platform.

### 3. Package as a Service Background Task when needed

After the collector works end to end in a test environment, package its executable and launchd configuration as assets for Jamf's Service Background Tasks component. The task identifier, paths, schedule, asset URLs, hashes, and content types must match the final tested package. Do not create or publish those assets before a functioning collector exists.

The executable asset must already have the required execute permissions before it is archived. Host all assets at a trusted HTTPS location that managed Macs can reach without interactive authentication.

#### Example launchd and Blueprint mapping

The following example shows how a completed collector could be connected to a Jamf Service Background Task. It is not a deployable collector by itself. The executable must already exist, its installed path must be verified in a test pilot, and the schedule must be selected using the receiving platform's requirements and measured event volume.

Create `com.ecubrooks.DDMUpdateCompanion.log-collector.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.ecubrooks.DDMUpdateCompanion.log-collector</string>
    <key>ProgramArguments</key>
    <array>
        <string>/var/db/ManagedConfigurationFiles/BackgroundTaskServices/Services/com.ecubrooks.DDMUpdateCompanion.log-collector/collect-ddm-companion-logs</string>
    </array>
    <key>ProcessType</key>
    <string>Background</string>
    <key>RunAtLoad</key>
    <true/>
    <key>StartInterval</key>
    <integer>900</integer>
</dict>
</plist>
```

The `900`-second interval is an example value, not a recommendation. Replace it with the schedule approved for the completed integration. Keep `RunAtLoad` only if the collector safely handles an immediate run, overlapping lookback windows, and duplicate delivery methods.

Validate and hash the final plist:

```sh
plutil -lint com.ecubrooks.DDMUpdateCompanion.log-collector.plist
shasum -a 256 com.ecubrooks.DDMUpdateCompanion.log-collector.plist
```

Host the plist at a trusted HTTPS URL as an asset separate from the executable ZIP. After both final assets have been hosted, the corresponding Jamf fields would resemble:

| Jamf field | Example value |
| --- | --- |
| Task type | `com.ecubrooks.DDMUpdateCompanion.log-collector` |
| Description | `Collects DDM Update Companion Unified Logging events for support.` |
| Executable asset → Data URL | `https://downloads.example.org/ddm/DDMCompanionLogCollector.zip` |
| Executable asset → SHA-256 hash | The lowercase 64-character hash of the final ZIP |
| Executable asset → Content type | `application/zip` |
| Launchd asset → Data URL | `https://downloads.example.org/ddm/com.ecubrooks.DDMUpdateCompanion.log-collector.plist` |
| Launchd asset → SHA-256 hash | The lowercase 64-character hash of the final plist |
| Launchd asset → Content type | `application/xml` |
| Launchd asset → Context | `daemon` |

This task type functions as a deployment-specific reverse-DNS identifier rather than an Apple constant, and it must align with the tested package's task identifier and path. Apple mandates that files within the executable ZIP possess correct POSIX permissions and loads managed launchd configurations from a protected location. Before expanding the scope, verify the actual executable location and launch behavior on a pilot Mac.

### 4. Test Pilot

Scope the completed task to a small pilot group first:

1. Confirm the Service Background Tasks declaration is successful in Jamf.
2. Verify the app's events locally with `log show`.
3. Confirm the expected records and device identity arrive at the destination.
4. Test delayed runs, duplicate windows, network outages, retries, and oversized batches.
5. Verify temporary files are removed and failures are visible to the responsible team.
6. Confirm that removing the task from scope stops and removes the managed collector.

Document the final collection schedule, limits, authentication owner, destination owner, retention policy, and troubleshooting procedure before expanding deployment.

## Add Blueprint context to an analytics or SIEM platform

DDM reporting is useful as a second event source. A server-side integration can query Jamf's Platform declaration-reporting API for fleet reporting, or the Jamf Pro endpoint below for the latest device status report:

```text
GET /api/v1/ddm/{clientManagementId}/status-items
```

Send those records to the destination platform with a source such as `jamf:blueprint`, while Companion events use a source such as `macos:ddm-update-companion`. Correlate them using the Jamf device identity and timestamps. This produces a readable sequence without presenting Jamf's status time as the time the Companion displayed a reminder.

Keep Jamf API client credentials in the server-side integration. Never deploy them to endpoint scripts.

## Privacy

The app's EA state and public log message fields include update version, deadline, app state, reminder state, and interaction timestamps. The app's message payloads do not include the configured custom message, support URL, logo path, username, raw declaration, or raw managed preference values. Apple Unified Logging and exported NDJSON may still attach system metadata, including process and user identifiers. Collection should retain the subsystem predicate to prevent unrelated system events from being uploaded, and the destination owner should review all exported metadata during the pilot.