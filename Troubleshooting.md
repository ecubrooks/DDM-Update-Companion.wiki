# Troubleshooting

## Nothing appears

Open the app again or launch it with `--preferences`. `HideIconWhenInactive` defaults to true. Check status and choose Refresh Now. For example:

```sh
open -a "DDM Update Companion" --args --preferences
```

A settings profile alone does not schedule an OS update. Confirm a software update enforcement declaration has reached the Mac and targets a version/build newer than the installed one. The app does not show optional catalog updates.

## Preferences are locked

The lock label means the key is forced by management. Change or remove the relevant MDM profile. Save does not override it. A previous local value may return after removal.

## Preferences seem ignored

Save the form; profile changes can take up to the next 60-second refresh. Use Reload for form fields and Refresh Now for DDM. Remove a `--support-url` launch override when testing local support changes. Forced keys always take precedence.

## Logo or support link missing

Use an absolute readable image path, maximum 5 MB. Deploy the image separately. The URL must be HTTPS with a host. Invalid managed values fall back safely.

## DDM read error

Preferences displays the error and last successful DDM read time. The countdown keeps using the last known deadline while current profile rules still apply. A missing file has a three-consecutive-check grace period before clearing an existing reminder; parsing/permission errors do not count as missing checks. Check that the system file is readable in the logged-in session, and verify macOS compatibility. The app logs read failures using subsystem `com.ecubrooks.DDMUpdateCompanion` and category `ddm`:

```sh
log show --last 15m --predicate 'subsystem == "com.ecubrooks.DDMUpdateCompanion" AND category == "ddm"'
```

Do not change permissions or modify the system file as a routine workaround. If the issue persists, report it with sanitized diagnostics.

## Popup returns after Update Now

Opening Software Update does not start installation automatically. The ten-minute pause ends while the target remains pending. macOS handles actual installation and enforcement.

## App does not start at login

For the recommended Service Management deployment, verify all of the following:

1. The app is installed at `/Applications/DDM Update Companion.app` and is signed with the expected Team ID.
2. `LaunchAtLogin = true` and `LaunchAtLoginMode = serviceManagement` are effective in the app's managed preference domain.
3. A `com.apple.servicemanagement` Managed Login Items device profile matches bundle identifier `com.ecubrooks.DDMUpdateCompanion` and the signing Team ID.
4. The app has run once in the affected user's GUI session. If installation occurred with no user logged in, run the repository's bootstrap script from a login-triggered policy.

Check Preferences for **Enabled via Service Management** or the temporary **Waiting for user approval** state. Useful diagnostics include:

```sh
sfltool dumpbtm
codesign -dv --verbose=4 "/Applications/DDM Update Companion.app"
log show --last 15m --predicate 'subsystem == "com.ecubrooks.DDMUpdateCompanion" AND category == "loginItem"'
log show --last 15m --predicate 'subsystem == "com.apple.backgroundtaskmanagement" AND category == "mcx"'
```

Do not install or run the external LaunchAgent when using Service Management. If Preferences reports a configuration conflict, remove one startup mechanism so the app launches only once.
