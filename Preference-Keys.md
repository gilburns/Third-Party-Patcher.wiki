# Preference Keys

All preferences are read from the `com.gilburns.patcher` preference domain. They can be deployed via MDM as a configuration profile or set locally.

**MDM profile path:** `/Library/Managed Preferences/com.gilburns.patcher.plist`  
**Local override path:** `/Library/Preferences/com.gilburns.patcher.plist`

Managed preferences take precedence. When a key is not present in either location, the default value is used.

> Set preferences with `defaults` for testing (not for production):
> ```bash
> sudo defaults write /Library/Preferences/com.gilburns.patcher ScanIntervalDays -int 7
> ```

---

## Logging

| Key                | Type    | Default | Description                                                                                                                                                                |
| ------------------ | ------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `LogVerbose`       | Boolean | `false` | Enable verbose debug logging. When `true`, per-label key dumps and other low-signal output are included in `/Library/Logs/Patcher/`.                                       |
| `LogRetentionDays` | Integer | `90`    | Number of days to retain log files in `/Library/Logs/Patcher/`. Files older than this are deleted during the `cleanLogs` run. Set to `0` to disable automatic log cleanup. |

---

## Application Discovery

| Key                           | Type    | Default | Description                                                                                                                                                                                                                                                   |
| ----------------------------- | ------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `IgnoreAppsInHomeFolder`      | Boolean | `false` | When `true`, apps found only in `/Users/*` are never updated and are effectively ignored by the patcher. When `false`, apps in home folders are updated in place.                                                                                             |
| `ConvertAppsInHomeFolder`     | Boolean | `false` | When `true`, apps discovered in `/Users/*` are relocated to `/Applications` before patching. The original copy is removed. Ignored when `IgnoreAppsInHomeFolder` is `true`. Self-service installs from Available Software always behave as if this is `true`. |
| `IgnoreAppsOnExternalVolumes` | Boolean | `false` | When `true`, apps found only on external volumes (`/Volumes/*`) are excluded from discovery and never updated. Useful in environments where external drives are transient and should not be managed.                                                          |

---

## Installomator Label Source

| Key                          | Type    | Default           | Description                                                                                                                                                                                                     |
| ---------------------------- | ------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `InstallomatorGitHubAccount` | String  | `"Installomator"` | GitHub account hosting the Installomator label repository.                                                                                                                                                      |
| `InstallomatorGitHubRepo`    | String  | `"Installomator"` | GitHub repository name for Installomator labels.                                                                                                                                                                |
| `InstallomatorGitHubBranch`  | String  | `"main"`          | Branch to pull Installomator labels from.                                                                                                                                                                       |
| `InstallomatorLabelsDisable` | Boolean | `false`           | When `true`, disables all Installomator label management: no initial download, no update checks, and Installomator labels are never used. Only [Managed Labels](Managed-Labels) are used.                       |
| `InstallomatorUpdateDisable` | Boolean | `false`           | When `true`, skips routine label update checks while still using labels already on disk. Has no effect on the initial download when no labels are present. Ignored when `InstallomatorLabelsDisable` is `true`. |

---

## Installomator Metadata Source

The metadata repository provides app descriptions, publisher names, icons, keywords, and links shown in the Available Software catalog.

| Key                                  | Type    | Default                    | Description                                                                                                                       |
| ------------------------------------ | ------- | -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `InstallomatorGitHubMetadataAccount` | String  | `"gilburns"`               | GitHub account hosting the Installomator Metadata repository.                                                                     |
| `InstallomatorGitHubMetadataRepo`    | String  | `"Installomator-Metadata"` | GitHub repository name for Installomator Metadata.                                                                                |
| `InstallomatorGitHubMetadataBranch`  | String  | `"main"`                   | Branch to pull metadata from.                                                                                                     |
| `MetadataSyncEnabled`                | Boolean | `true`                     | When `true`, the scheduler periodically checks the metadata repository for updates and syncs icons and metadata to a local cache. |
| `MetadataSyncIntervalDays`           | Integer | `10`                       | Days between metadata repository sync checks.                                                                                     |

---

## Label Filtering

| Key                          | Type    | Default             | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ---------------------------- | ------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `IgnoredLabels`              | String  | `""`                | Space-separated list of label name patterns to skip entirely during scan. Supports `*` and `?` wildcards (e.g. `"adobe* microsoftteams"`).                                                                                                                                                                                                                                                                                                                                    |
| `IgnoreManagedApps`          | Boolean | `true`              | When `true`, automatically detects apps whose updates are already controlled by MDM policies and excludes their labels from patching. Currently detects Microsoft 365/Office (via MAU), Microsoft Edge, Google Chrome, and Google Drive. See [Installomator Integration](Installomator-Integration#ignoring-mdm-managed-apps) for detection details.                                                                                                                          |
| `IgnoreNonProductionLabels`  | Boolean | `true`              | When `true`, automatically ignores non-production label variants — labels whose name ends with one of `NonProductionLabelSuffixes` — but only when a production label of the same base name also exists. E.g. with the default suffixes, `microsoftedgebeta` and `microsoftedgedev` are ignored because `microsoftedge` also exists as a label; a label like `figma` is untouched, and a hypothetical `somethingbeta` is left alone if `something` is not also a known label. |
| `NonProductionLabelSuffixes` | String  | `"beta canary dev"` | Space-separated list of suffixes that mark a label as a non-production variant of a base label. Only used when `IgnoreNonProductionLabels` is `true`. Does not support wildcards.                                                                                                                                                                                                                                                                                             |
| `PreferPkgLabels`            | Boolean | `true`              | When a label and its `pkg`-suffixed counterpart both exist (e.g. `bbedit` and `bbeditpkg`), only one should ever be active — they deliver the same app via different installer mechanisms. When `true`, the pkg-suffixed label is preferred and the non-pkg label is ignored. When `false`, the non-pkg label is preferred and the pkg-suffixed label is ignored instead.                                                                                                     |
| `RequiredLabels`             | String  | `""`                | Space-separated list of label names that must be managed, even if not currently installed. Does not support wildcards.                                                                                                                                                                                                                                                                                                                                                        |
| `OptionalLabels`             | String  | `""`                | Space-separated list of label names made available for user-initiated self-service installation via the Available Software catalog. Does not support wildcards. Labels are presented in the order listed here, allowing you to feature priority apps at the top. Example: `"microsoftword zoom slack"`.                                                                                                                                                                       |

---

## Download Behavior

| Key                               | Type    | Default | Description                                                                                                                                                                                        |
| --------------------------------- | ------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DownloadBandwidthLimit`          | String  | `""`    | curl `--limit-rate` format bandwidth cap for staged downloads (e.g. `"500K"` for 500 KB/s, `"2M"` for 2 MB/s). Empty string = unlimited.                                                           |
| `StageDownloadFailThreshold`      | Integer | `3`     | Consecutive download or verification failures before a label is marked broken and skipped by the stage phase.                                                                                      |
| `ApplyFailThreshold`              | Integer | `3`     | Consecutive install failures before a staged update is abandoned and that version is blocked from re-staging. Staging resumes automatically when a newer version becomes available.                |
| `IgnoreUnknownVersionLabels`      | Boolean | `false` | When `true`, labels that return no `appNewVersion` value are skipped entirely during staging.                                                                                                      |
| `UnknownVersionCheckIntervalDays` | Integer | `7`     | For labels with unknown versions, re-check this many days after the last attempt (instead of the normal `CheckIntervalHours` cadence).                                                             |
| `VersionMismatchThrottleDays`     | Integer | `7`     | When a label reports a version that does not match the file actually downloaded, suppress re-staging for this many days. Cleared automatically when the label reports a different `appNewVersion`. |

---

## Phase Schedule

The scheduler wakes every 10 minutes and runs phases based on the elapsed time since each phase last ran.

| Key                          | Type    | Default | Description                                                                                                                                                                                                             |
| ---------------------------- | ------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `InitialScanDelayEnabled`    | Boolean | `false` | When `true`, a one-time random delay is applied before the first scan after initial deployment. Spreads fleet-wide first-scan load across the `InitialScanDelayMaxSeconds` window. Recommended for fleet deployments. (Defaulted to `true` in releases up to 1.3.1.) |
| `InitialScanDelayMaxSeconds` | Integer | `86400` | Maximum jitter for the initial deployment delay in seconds (default: 24 hours). The actual delay is chosen randomly in `[0, max]` on first launch and persisted.                                                        |
| `ScanIntervalDays`           | Integer | `30`    | Days between full application scans. A full scan re-evaluates all Installomator labels to discover installed apps.                                                                                                      |
| `ScanOnLabelUpdate`          | Boolean | `true`  | When `true`, a scan is triggered immediately if the Installomator or Managed Labels have been updated since the last scan, regardless of `ScanIntervalDays`.                                                            |
| `LightScanIntervalHours`     | Integer | `24`    | Hours between light scan runs. A light scan checks uninstalled labels for apps that may have been installed by other means, without re-running label scripts or hitting the network for non-installed labels.           |
| `CheckIntervalHours`         | Integer | `12`    | Hours between check runs. A check reads installed versions for already-discovered apps to detect whether an update is needed.                                                                                           |
| `StageIntervalHours`         | Integer | `12`    | Hours between stage runs. The stage phase downloads pending updates.                                                                                                                                                    |
| `ApplyIntervalHours`         | Integer | `4`     | Minimum hours between apply runs in deadline-based patching mode. Prevents apply from running every 10-minute cycle once updates are pending. Not used in monthly patching mode — the patch-day window controls timing. |

---

## Monthly Patching Cadence

When `MonthlyPatchingCadenceEnabled` is `true`, the apply phase is gated to a specific week and day of the month. See [Patching Walkthrough — Monthly](Patching-Walkthrough-Monthly) for a full walkthrough.

| Key                             | Type    | Default   | Description                                                                                                                |
| ------------------------------- | ------- | --------- | -------------------------------------------------------------------------------------------------------------------------- |
| `MonthlyPatchingCadenceEnabled` | Boolean | `false`   | When `true`, patching is restricted to the configured weekday/week-of-month window instead of using deadline-based timing. |
| `PatchingWeekday`               | Integer | `3`       | Day of the week for the patch window: 1=Sunday, 2=Monday, 3=Tuesday … 7=Saturday.                                          |
| `PatchingWeekOfMonth`           | Integer | `2`       | Which occurrence of `PatchingWeekday` in the month: 1=first, 2=second, etc.                                                |
| `PatchingStartTime`             | String  | `""`      | Earliest time to begin applying on patch day (24-hour `HH:MM`). Empty = no lower bound.                                    |
| `PatchingEndTime`               | String  | `"17:00"` | Latest time to begin applying on patch day (24-hour `HH:MM`). Apply will not start a new run after this time.              |

---

## Deadlines

Deadline counters determine when deferral options are restricted or removed entirely. See [Deferral and Deadlines](Deferral-and-Deadlines) for how they interact.

| Key                          | Type    | Default | Description                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ---------------------------- | ------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `DeadlineDaysFocus`          | Integer | `4`     | Days a pending update must be present before Focus/DND auto-deferral is disabled and the user must be prompted regardless of Focus state. `0` means Focus is always respected.                                                                                                                                                                                                                                                       |
| `DeadlineDaysHard`           | Integer | `10`    | Days a pending update must be present before no further deferrals are offered and the update is applied at the next opportunity. `0` disables hard deadlines.                                                                                                                                                                                                                                                                        |
| `FocusCheckEnabled`          | Boolean | `true`  | When `false`, Focus/DND and display assertions (e.g. active screen sharing) are never checked. The prompt is shown regardless of the user's Focus state.                                                                                                                                                                                                                                                                             |
| `FocusIgnoredProcesses`      | String  | `""`    | Space-separated list of process names to ignore when checking for display-sleep assertions (`pmset -g assertions`). If the process holding an assertion resolves to a name matching an entry here (case-insensitive), the assertion is not treated as a blocker and patching may proceed. Useful for music/media apps that hold a display assertion during playback but shouldn't defer patching. Example: `"Spotify Deezer Music"`. |
| `AggressivePatchDayDeferral` | Boolean | `true`  | When `true`, deferral options are progressively capped as the patching window closes. Options shrink from 2 hours early in the day to 5 minutes near window end, then deferral is removed entirely once the window closes. When `false`, the full `DeferralTimerMenu` list is always shown. Applies to both monthly and deadline mode on the final patch day.                                                                        |

---

## Update Delay

Holds back a newly released version until it has been the newest available version for a set number of days, so a broken release that the vendor pulls quickly never reaches devices. While an update is delayed it is not staged, not counted as pending and not shown to the user. If a newer version is released during the wait, the wait restarts for that version. The [Deadlines](#deadlines) clock starts when the update is released from the delay, so users keep their full deferral window.

| Key                    | Type    | Default | Description |
| ---------------------- | ------- | ------- | ----------- |
| `UpdateDelayDays`      | Integer | `0`     | Days a new version must remain the newest available version before it is staged and applied. `0` disables the delay. |
| `UpdateDelayOverrides` | String  | `""`    | Space-separated `label:days` pairs that replace `UpdateDelayDays` for matching labels. Supports `*` and `?` wildcards. An exact label match wins over a wildcard; otherwise the first matching entry wins. Use `0` to exempt a label. Overrides also apply when `UpdateDelayDays` is `0`. Example: `"googlechrome:0 firefox:0 zoom*:7"`. |
| `UpdateDelayMaxDays`   | Integer | `0`     | Maximum days an update can be held, counted from when the installed version first became out of date. Once reached, the newest version is staged and applied even if it was only just released, so apps that release more often than the delay (for example daily) still get patched. `0` means no maximum. |

Notes:

- **The clock is per device.** It starts when this device's check first sees the version, so on a newly enrolled device every out-of-date app waits the full delay. Set `UpdateDelayMaxDays` to bound that.
- **Released on a check.** A delayed update is re-evaluated each time the check phase runs, so it is released on the first check after its eligible date. A two-hour grace period means a 1-day delay with daily checks releases on the next day's check.
- **Exempt cases.** Labels with no `appNewVersion` (version known only after download), first-time installs, and self-service installs from [Available Software](Available-Software) are never delayed.
- **Reporting.** `patcherreport delayed` lists delayed updates and when each becomes eligible. See [Reporting](Reporting#delayed).

---

## Branding Color Palette

These values set the accent colors used in swiftDialog prompts. Each accepts a standard Apple color name (`black`, `blue`, `gray`, `green`, `orange`, `pink`, `purple`, `red`, `white`, `yellow`) or a hex value (e.g. `#00A4C7`).

| Key                    | Type   | Default   | Description       |
| ---------------------- | ------ | --------- | ----------------- |
| `BrandColorFont`       | String | `"white"` | Font color.       |
| `BrandColorBackground` | String | `"blue"`  | Background color. |

---

## swiftDialog / User Prompts

| Key                            | Type    | Default                 | Description                                                                                                                                                                                                                                        |
| ------------------------------ | ------- | ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `QuietApplyEnabled`            | Boolean | `false`                 | When `true`, the scheduler runs a silent apply pass before the interactive apply phase. Apps whose blocking process is not running are installed without prompting. Items skipped in the silent pass are shown in the interactive dialog as usual. |
| `QuietApplyNotifications`      | Boolean | `false`                 | When `true` (and `QuietApplyEnabled` is `true`), a macOS notification is posted for each app installed by the silent apply pass. Three or more updates in one pass are combined into one notification. Delivered by PatcherNotifier — see [User Prompts](User-Prompts#silent-apply-notifications). |
| `SwiftDialogEnabled`           | Boolean | `true`                  | Show swiftDialog prompts during the apply phase. If `false` (or swiftDialog is not installed), blocking process handling falls back to the configured `BlockingProcessAction`.                                                                     |
| `AppTitle`                     | String  | `"Third Party Patcher"` | Title shown in swiftDialog windows. When changed from the default, it also leads PatcherNotifier notifications as the title line (e.g. "Acme Mac Updates:"), with the notification's own title moved to the subtitle.                     |
| `DialogOnTop`                  | Boolean | `true`                  | When `true`, the swiftDialog window floats above all other windows.                                                                                                                                                                                |
| `DialogIcon`                   | String  | `""`                    | Path to a custom icon for the apply dialog. Empty = use the system computer icon. Supports absolute paths, `SF=<symbol>` notation, or an SF Symbol name directly.                                                                                  |
| `UseOverlayIcon`               | Boolean | `true`                  | When `true`, a small overlay icon is composited onto the dialog icon. Automatically disabled when swiftDialog is not installed.                                                                                                                    |
| `OverlayIcon`                  | String  | `""`                    | Path to the overlay icon image. Empty = auto-detect from known MDM agents (Jamf, Intune, etc.).                                                                                                                                                    |
| `DialogScreenPosition`         | String  | `"center"`              | Position of the deferral prompt and the full-size apply progress dialog: `topleft`, `left`, `bottomleft`, `top`, `center`, `bottom`, `topright`, `right`, or `bottomright`. Also accepts `x,y` screen coordinates as an advanced option — see [User Prompts](User-Prompts#advanced-coordinate-positioning). |
| `DialogScreenProgressPosition` | String  | `"bottomright"`         | Position of the mini scan/check/stage progress windows, and of the apply progress dialog when `ApplyDialogSize` is `"compact"`. Same values as `DialogScreenPosition`, including `x,y` coordinates.                                                     |
| `DialogBlurscreen`             | Boolean | `false`                 | When `true`, all screen content behind the apply dialog is blurred.                                                                                                                                                                                |
| `DialogHideotherapps`          | Boolean | `false`                 | When `true`, all other running apps are hidden when the apply dialog launches.                                                                                                                                                                     |
| `DialogMoveable`               | Boolean | `true`                  | When `true`, the user can drag the swiftDialog windows (apply, progress, and prompt dialogs) around the screen. Set to `false` to pin them in place.                                                                                              |
| `DialogShowWindowButtons`      | String  | `""`                    | Comma-separated title-bar buttons to show on the full-size apply dialog: any combination of `close`, `min`, `max` (e.g. `"close,min"`). Empty = no buttons. Closing the dialog only hides the progress window; installs continue.                       |
| `ApplyDialogSize`              | String  | `"large"`               | Size/style of the apply progress dialog (Dialog 2): `"large"` (full listitem-based window, default), `"compact"` (a smaller "mini" window, similar in size to the scan/check/stage progress windows), or `"notifications"` (macOS notifications via PatcherNotifier instead of windows; no deferral prompt — see [Notification Style](User-Prompts#notification-style-applydialogsize-notifications)). See [User Prompts — Dialog 2](User-Prompts#dialog-2--apply-progress-dialog). |
| `UnattendedExit`               | Boolean | `true`                  | When `true`, the apply completion dialog closes automatically after `UnattendedExitSeconds` if the user does not interact.                                                                                                                         |
| `UnattendedExitSeconds`        | Integer | `60`                    | Seconds before the apply completion dialog auto-closes when `UnattendedExit` is `true`.                                                                                                                                                            |

---

## Blocking Process Behavior

| Key                               | Type    | Default    | Description                                                                                                                                                                                                                                                                                |
| --------------------------------- | ------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `BlockingProcessAction`           | String  | `"prompt"` | Action when a blocking process is running during apply: `"ignore"` (skip the check entirely), `"kill"` (force-quit silently), `"notify"` (brief notification; skip label if still running), `"prompt"` (timed dialog; user can quit or skip), `"defer"` (skip silently; retry next cycle). |
| `BlockingProcessCountdownSeconds` | Integer | `120`      | Seconds of countdown in the blocking process prompt before the automatic action fires.                                                                                                                                                                                                     |
|                                   |         |            |                                                                                                                                                                                                                                                                                            |

---

## Deferral

| Key                        | Type    | Default                      | Description                                                                                                                                                                                                               |
| -------------------------- | ------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DeferralCountdownSeconds` | Integer | `300`                        | Seconds of countdown in the deferral prompt before the automatic action fires.                                                                                                                                            |
| `DeferralAutomaticAction`  | String  | `"defer"`                    | Action when the deferral countdown expires with no user input: `"ignore"` (skip the blocking process check entirely), `"kill"` (force-quit blocking app and apply), or `"defer"` (postpone to next cycle).                |
| `DeferralTimerDefault`     | Integer | `120`                        | Default deferral duration in minutes applied when the user accepts without choosing a custom time (2 hours). Values below 30 are raised to 30.                                                                                                              |
| `DeferralTimerMenu`        | String  | `"30,60,120,240,480,1440"`   | Comma-separated list of deferral durations in minutes shown in the pop-up menu. Values below 30 are ignored.                                                                                                                                           |
| `DeferralTimerFocus`       | Integer | `60`                         | Minutes to defer automatically when Focus/DND is active (or a process is holding a display-sleep assertion). Applied silently with no user prompt; these automatic focus deferrals are not tracked in the deferral count. |

---

## Support Team Branding

These values appear in the help popover in PatcherMenu and Available Software to give users a point of contact.

| Key                  | Type   | Default                 | Description                                                 |
| -------------------- | ------ | ----------------------- | ----------------------------------------------------------- |
| `SupportTeamName`    | String | `"IT Support Team"`     | Display name for your IT team.                              |
| `SupportTeamEmail`   | String | `"support@company.com"` | Support email address. Shown as a clickable `mailto:` link. |
| `SupportTeamPhone`   | String | `"None"`                | Support phone number. Set to `"None"` to hide the field.    |
| `SupportTeamWebsite` | String | `"None"`                | Support portal URL. Set to `"None"` to hide the field.      |

---

## PatcherMenu

These keys control the optional menu bar status item installed for the current console user.

| Key                           | Type    | Default    | Description                                                                                                                                                                                                                                                                                                                                   |
| ----------------------------- | ------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ShowMenuBarApp`              | Boolean | `true`     | When `true`, the scheduler installs and loads the PatcherMenu LaunchAgent for the current console user. When `false`, the LaunchAgent is unloaded and the plist removed. Managed automatically at each scheduler run.                                                                                                                         |
| `MenuBarIcon`                 | String  | `""`       | Icon displayed in the menu bar status item. Accepts an SF Symbol name (e.g. `"gear"`) or an absolute path to a template-mode PNG. A template PNG adapts automatically to light/dark menu bar appearance. Empty = built-in default.                                                                                                            |
| `ShowHelpButton`              | Boolean | `true`     | When `true`, a Help (?) button is shown in the menu bar popover header. Tapping it displays the support contact information.                                                                                                                                                                                                                  |
| `ShowActivitySection`         | Boolean | `true`     | When `true`, the Last Activity section (scan / check / stage / apply dates) is shown in the menu bar popover.                                                                                                                                                                                                                                 |
| `MenuDeferralCountDisplay`    | String  | `combined` | Controls how the deferral count line is shown in the popover. `combined` — one total covering every deferral, including auto-deferrals (timer time-outs and blocking-process skips). `split` — two figures: deferrals the user actively chose, and auto-deferrals combined. `userOnly` — only the count of deferrals the user actively chose. |
| `ShowMenuDownloadAction`      | Boolean | `true`     | When `true`, the "Download New Updates" option appears in the Run Now menu.                                                                                                                                                                                                                                                                   |
| `ShowMenuCheckAction`         | Boolean | `true`     | When `true`, the "Check for Updates" option appears in the Run Now menu.                                                                                                                                                                                                                                                                      |
| `ShowMenuScanAction`          | Boolean | `true`     | When `true`, the "Full Discovery Scan" option appears in the Run Now menu.                                                                                                                                                                                                                                                                    |
| `ShowScanCheckProgressDialog` | Boolean | `true`     | When `true`, scan and check operations triggered from PatcherMenu display a swiftDialog progress window.                                                                                                                                                                                                                                      |

---

## Available Software

These keys control the Available Software self-service catalog application.

| Key                             | Type    | Default           | Description                                                                                                                                                                             |
| ------------------------------- | ------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CompanyName`                   | String  | `"Patcher Corp."` | Organization name shown in the Available Software sidebar header above the app title.                                                                                                   |
| `CustomAppIconPath`             | String  | `""`              | Absolute path to a PNG or ICNS file used as the Available Software app icon, overriding the built-in icon in the Dock, Finder, and app switcher. Empty = use the default built-in icon. |
| `AddToDockOnSelfServiceInstall` | Boolean | `true`            | When `true`, apps successfully installed via self-service are automatically added to the current user's Dock if not already present.                                                    |

---

## Webhooks

Third Party Patcher can send webhook notifications to Microsoft Teams or Slack. See [Reporting](Reporting) for the full report format.

| Key                            | Type    | Default                              | Description                                                                                                                                                                                                                                                                                            |
| ------------------------------ | ------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `WebhookFeature`               | String  | `"FALSE"`                            | Controls when scheduled webhook reports are sent: `"FALSE"` (never), `"FAILURES"` (failures only), `"ALL"` (successes and failures).                                                                                                                                                                   |
| `WebhookURLTeams`              | String  | `""`                                 | Microsoft Teams incoming webhook URL.                                                                                                                                                                                                                                                                  |
| `WebhookURLSlack`              | String  | `""`                                 | Slack incoming webhook URL.                                                                                                                                                                                                                                                                            |
| `WebhookAttributes`            | String  | `"deviceName,serial,osVersion,user"` | Comma-separated list of device attributes included in webhook payloads, in display order. MDM info is always appended if detected. Supported values: `deviceName`, `hostname`, `serial`, `osVersion`, `osBuild`, `osName`, `model`, `hardwareModel`, `user`, `patcherVersion`, `installomatorVersion`. |
| `WebhookSchedule`              | String  | `"immediate"`                        | When to send accumulated webhook reports: `"immediate"`, `"daily"`, `"weekly"`, `"monthly"`, or `"patchDay"`.                                                                                                                                                                                          |
| `WebhookScheduleWeekday`       | Integer | `1`                                  | For `weekly` schedule: day of week to send (0=Sunday … 6=Saturday).                                                                                                                                                                                                                                    |
| `WebhookScheduleMonthDay`      | Integer | `1`                                  | For `monthly` schedule: day of month to send (1–31).                                                                                                                                                                                                                                                   |
| `WebhookScheduleHour`          | Integer | `8`                                  | For `daily`, `weekly`, and `monthly` schedules: hour of day (0–23) at which to send.                                                                                                                                                                                                                   |
| `WebhookStageFailureThreshold` | Integer | `2`                                  | Minimum consecutive stage failures for a label before it is included in webhook notifications.                                                                                                                                                                                                         |
| `WebhookSelfServiceFeature`    | String  | `"FALSE"`                            | Controls whether an immediate webhook is sent after a user-initiated self-service install, regardless of `WebhookSchedule`. Options: `"FALSE"` (never), `"FAILURES"` (failed installs only), `"ALL"` (success and failure).                                                                            |
