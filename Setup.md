# Setup and startup

## Requirements

- macOS 15 or later.
- A logged-in user session for the menu bar and reminder window.
- An MDM-delivered DDM update enforcement policy with a pending target and deadline. See [compatibility](DDM-Integration.md).

## Install

1. Obtain the app ZIP or installer from the project's published release assets. The automatic source-code download is not an installable app.
2. Deploy the installer through your management tool, or extract the app ZIP and install `DDM Update Companion.app` in `/Applications`.
3. Deploy the [app settings profile](Managed-Configuration.md), the Service Management approval profile described below, and any custom logo separately.
4. Choose one startup method below.
5. Optional: Review [testing checklist](Testing.md).

## Start at login

Choose exactly one startup model. The recommended model for a normal Jamf Pro deployment is the app's built-in macOS Service Management login item.

### Recommended: Service Management login item

Deploy these managed preferences in domain `com.ecubrooks.DDMUpdateCompanion`:

```xml
<key>LaunchAtLogin</key>
<true/>
<key>LaunchAtLoginMode</key>
<string>serviceManagement</string>
```

Also deploy Apple's **Service Management: Managed Login Items** device profile. The repository includes a ready-to-customize [profile](https://github.com/ecubrooks/DDM-Update-Companion/blob/main/Configuration/DDMUpdateCompanion.service-management.mobileconfig) with these matching rules:

| Field | Value |
| --- | --- |
| Payload type | `com.apple.servicemanagement` |
| Rule type | `BundleIdentifier` |
| Rule value | `com.ecubrooks.DDMUpdateCompanion` |
| Team identifier constraint | `9W9ZZE92D9` |

Verify the Team ID against the signed production app before deployment. This profile auto-enables and auto-allows the matching login item after registration. It approves the item but does not execute the app's registration code by itself.

For the underlying Apple behavior and supported rule types, see [ServiceManagementManagedLoginItems](https://developer.apple.com/documentation/devicemanagement/servicemanagementmanagedloginitems) and [Manage login items and background tasks on Mac](https://support.apple.com/guide/deployment/depdca572563/web).

The app needs one launch in each user's desktop session. The default PKG makes a best-effort first-user launch when an eligible console user is present.

If the PKG runs at the login window or during enrollment before a user exists, use the supplied [bootstrap script](https://github.com/ecubrooks/DDM-Update-Companion/blob/main/Configuration/startup/bootstrap-service-management.sh) from a login-triggered policy. This is only a first-user app launch. It validates the installed app and opens it in the console user's GUI session with:

```sh
/bin/launchctl asuser "${console_uid}" /usr/bin/sudo -u "${console_user}" /usr/bin/open -gj "${app_path}"
```

For Jamf Pro, run the fallback after the app, managed preferences, and Service Management profile are installed, with frequency **Once per user per computer**. Retry when no eligible GUI user is logged in.

### Administrator-owned alternatives

Service Background Tasks and the standalone LaunchAgent package are alternatives for administrators who want MDM control to own the task. For either alternative, manage `LaunchAtLogin = false` and `LaunchAtLoginMode = externalLaunchAgent`. See the repository's [startup deployment guide](https://github.com/ecubrooks/DDM-Update-Companion/blob/main/Configuration/startup/README.md) for requirements and packaging.

Do not combine startup models. The app reports **Configuration conflict — both Service Management and LaunchAgent are enabled** when it detects both mechanisms.

## Open Preferences

Choose Preferences from the menu bar, or reopen the app if its icon is hidden. You can also run:

```sh
open "/Applications/DDM Update Companion.app"
```

The app does not show a normal Dock icon. Hiding the Preferences menu is not an access restriction.

## Remove the app

Disable its login item or remove the administrator-owned startup task, quit the app, and remove the app, managed preferences, and Service Management approval profile. Remove separately deployed branding files if no longer needed. Removing the companion does not remove your MDM's update enforcement policy.
