# User Prompts

Third Party Patcher uses [swiftDialog](https://github.com/swiftDialog/swiftDialog) for all user-facing UI during patching. There are five distinct prompt moments across the lifecycle of a patch cycle, each serving a different purpose.

---

## Prerequisites

swiftDialog must be installed at `/usr/local/bin/dialog`. Use `patcher ensure` to install or update it:

```bash
sudo /usr/local/bin/tpp/patcher ensure dialog
```

If swiftDialog is not installed and `SwiftDialogEnabled` is `true`, the apply phase falls back to silent behavior: blocking processes are handled per `BlockingProcessAction` without any user interaction.

patcher always runs as root. swiftDialog always runs as the console user, launched via `launchctl asuser <uid>` so dialogs appear in the user's session.

---

## Enabling and Disabling Prompts

| Key | Default | Description |
|-----|---------|-------------|
| `SwiftDialogEnabled` | `true` | Show interactive apply dialogs. Set to `false` for fully silent operation. |
| `ShowScanCheckProgressDialog` | `true` | Show the mini progress window when scan/check/stage phases are triggered from PatcherMenu. |

When `SwiftDialogEnabled` is `false`, all apply dialog moments are skipped. Blocking processes are handled per `BlockingProcessAction` without any user interaction.

---

## Progress Windows (Scan, Check, Stage)

When scan, check, or stage phases are triggered from PatcherMenu (or via the `--user-initiated` flag from the command line), a small **mini progress window** appears to let the user know the operation is running.

These windows are non-interactive — the user cannot cancel or defer from them. They auto-close when the phase completes.

![Scan progress window](screenshots/prompts-scan-progress.png)

### Scan progress window

- Appears in the position set by `DialogScreenProgressPosition` (default: bottom-right corner).
- Shows the title, a message like "Scanning N applications for available updates…", a progress bar, and the current label being scanned.
- The icon updates per-label to show the app currently being scanned (the app's `.app` icon or a synced metadata icon if available). The overlay icon is restored when the loop finishes.
- When complete: shows a summary ("N updates available to download." or "No updates available."), holds for 5 seconds, then auto-closes.

### Check progress window

- Same layout and position as the scan window.
- Shows "Checking N applications for available updates…" and updates the current app icon as each app is checked.
- Completion summary matches scan.

### Stage progress window

- Same layout, same position.
- Shows "Downloading N updates…".
- While each file downloads, the progress bar switches to **indeterminate** (spinning) mode. When the download completes, it advances to a determinate bar.
- Completion summary shows how many updates are staged and ready.

![Stage progress window — downloading](screenshots/prompts-stage-progress.png)

---

## Dialog 1 — Deferral Prompt

Before any installations begin, the user is shown a prompt telling them that updates are ready. This is the primary opportunity to defer. The dialog is **blocking** — patcher waits for the user's choice (or the countdown timer) before proceeding.

![Deferral prompt](screenshots/prompts-deferral.png)

### What it shows

- **Title**: `AppTitle` preference.
- **Message**: "You have **N software updates** that are ready to be installed." Additional lines appear based on context:
  - If updates have been pending for more than 0 days: "These updates have been pending for **N day(s)**."
  - If the hard deadline has been reached: "Installation is required — the maximum deferral deadline has been reached."
- **Info box** (side panel): Shows the current deferral status — days pending and how many times deferred so far.
- **Countdown timer**: `DeferralCountdownSeconds` (default: 300 s). When it reaches zero, `DeferralAutomaticAction` fires.
- **Defer button** (left): Visible unless the hard deadline has been reached. If `DeferralTimerMenu` is set, a "Defer for" dropdown appears with the configured time options. If `DeferralTimerMenu` is empty, the button label shows the default duration, e.g. "Defer (4 hours)".
- **Continue button** (right): Proceeds immediately to the progress dialog.

![Deferral prompt — hard deadline reached](screenshots/prompts-deferral-deadline.png)

### Deferral time options

The "Defer for" dropdown is populated from `DeferralTimerMenu`. Each value is a number of minutes, formatted for display (e.g. `30` → "30 minutes", `60` → "1 hour", `1440` → "1 day"). The selected value from `DeferralTimerDefault` is pre-selected.

| Key | Default | Description |
|-----|---------|-------------|
| `DeferralTimerMenu` | `"30,60,120,240,480,1440"` | Comma-separated list of deferral durations (in minutes) shown in the dropdown. Values below 30 are ignored; if none remain, the default list is used |
| `DeferralTimerDefault` | `120` | Pre-selected duration in the dropdown, and the duration used when no menu is shown. Values below 30 are raised to 30; if the value isn't in the menu, the closest shorter option is pre-selected |
| `DeferralCountdownSeconds` | `300` | Seconds before the countdown timer fires the automatic action |
| `DeferralAutomaticAction` | `"defer"` | Action when the countdown expires: `"defer"` auto-defers for `DeferralTimerDefault` minutes; `"continue"` proceeds |

If the user dismisses the prompt with the quit shortcut (Cmd+Shift+X; Cmd+Q is disabled), it counts as a user deferral for `DeferralTimerDefault` minutes. If the prompt fails or is closed by something other than the user, patching proceeds, the same as when swiftDialog isn't installed. Running apps are still protected by the [blocking process prompt](#dialog-3--blocking-process-prompt).

### Hard deadline behavior

When `DeadlineDaysHard` days have elapsed since updates were first staged, the **Defer** button and dropdown are removed. The message states that installation is required. The user can only click Continue (or wait for the countdown), and the update proceeds regardless.

### Aggressive patch day deferral

When `AggressivePatchDayDeferral` is `true` (the default), the available deferral options in the dropdown are progressively capped as the deadline approaches. On the final patch day, long deferral options are removed and eventually the Defer button itself disappears — leaving only Continue. See [Deferral and Deadlines](Deferral-and-Deadlines) for the full capping schedule.

### User-initiated (PatcherMenu) behavior

When apply is triggered directly from PatcherMenu, patcher receives the `--user-initiated` flag and **skips the deferral prompt entirely**, proceeding straight to the progress dialog. The intent is that if the user is explicitly asking to install updates now, offering to defer is unnecessary.

### Locked screen behavior

If the screen is locked when a scheduled apply starts, the deferral prompt is **skipped** and the run proceeds. Nobody is there to answer the prompt, and its timer would otherwise auto-defer the whole run. Apps that aren't running are installed. Running apps are skipped rather than prompted (see [Locked screen](#prompt-default--interactive-dialog)), and each skip counts as a blocking-process deferral. No deferral outcome is recorded for the skipped prompt itself, since no choice was made.

The progress dialog still opens. With `UnattendedExit` enabled (the default) it closes on its own; otherwise it stays on screen with the results for the user to see after unlocking.

Once the hard deadline is reached, the normal deadline behavior applies regardless of the lock.

---

## Dialog 2 — Apply Progress Dialog

Once the user clicks Continue (or the countdown auto-proceeds), the progress dialog launches. patcher does not wait for it to be ready — it begins installing and drives the dialog through a command file that swiftDialog watches.

The size/style of this dialog is controlled by the `ApplyDialogSize` preference. This section describes the default `"large"` style; see [Compact Style](#compact-style-applydialogsize-compact) below for `"compact"`.

![Apply progress dialog — in progress](screenshots/prompts-progress-installing.png)

![Apply progress dialog — active](screenshots/prompts-apply-progress.gif)
### What it shows

- **Title**: `AppTitle`.
- **Info box** (side panel): App title, update count, and "These updates are being applied".
- **List**: One row per app being updated. Each row shows the app icon, app name, and a status indicator:

  | Status | Icon | Text |
  |--------|------|------|
  | Not started yet | Pending | "Waiting" |
  | Currently installing | Spinner | "Installing…" |
  | Successfully installed | Checkmark (green) | "→ 1.2.3" (new version) |
  | Installation failed | X (red) | "Failed" |
  | Skipped (blocking process) | Warning | "Skipped" or reason |

- **Progress bar**: advances as each app completes.
- **Progress text**: "[current/total] Installing AppName…"
- **Updating… button** (disabled while installs are running) → **Done** button when complete.
- **? help button**: opens the support info panel (see below).

### Completion state

When all apps have finished, the dialog transitions to a completion summary:

- Info box updates to: "All waiting updates **have been applied**."
- Progress bar fills completely.
- Progress text shows the summary: "N update(s) applied successfully" or "N updated · M skipped · P failed".
- The Done button is enabled and brought to focus.

![Apply progress dialog — complete](screenshots/prompts-progress-complete.png)

### Auto-dismiss

When `UnattendedExit` is `true` (the default), patcher sends a `quit:` command to swiftDialog after `UnattendedExitSeconds` seconds (default: 60) if the user has not clicked Done. The dialog closes automatically.

Set `UnattendedExit` to `false` to require the user to explicitly click Done before the dialog closes.

| Key | Default | Description |
|-----|---------|-------------|
| `UnattendedExit` | `true` | Auto-close the progress dialog after completion |
| `UnattendedExitSeconds` | `60` | Seconds to wait before auto-closing |

### Help panel

Clicking the **?** button opens a help panel in the progress dialog. It shows:

- Support team name, phone, email, and website (from the `SupportTeam*` preferences).
- Computer serial number.
- The timestamp when the apply phase started.
- Version information: Third Party Patcher, Installomator, swiftDialog, macOS.

![Apply progress dialog — help panel](screenshots/prompts-progress-help.png)

### Compact Style (`ApplyDialogSize: "compact"`)

Setting `ApplyDialogSize` to `"compact"` replaces the full listitem window above with a smaller "mini" progress window — the same size and style as the [scan/check/stage progress windows](#progress-windows-scan-check-stage) — instead of a persistent per-app list.

![Apply progress dialog — compact](screenshots/prompts-apply-progress-compact.png)

- **Position**: `DialogScreenProgressPosition` (the same preference used by the scan/check/stage windows).
- **Status**: instead of a per-app list, the message line updates in place as each app starts, succeeds, fails, or is skipped (e.g. "Installing: AppName…", "✅ Updated: AppName", "❌ Failed: AppName").
- **Progress bar**: advances per app as it completes.
- **Updating… / Done button**, countdown-based **auto-dismiss**, and the **completion summary** all behave the same as the large style.
- No info box, no per-app version transitions, and no persistent list — only the current status message is shown at any given time.

| Key | Default | Description |
|-----|---------|-------------|
| `ApplyDialogSize` | `"large"` | `"large"` (full listitem window, default), `"compact"` (smaller mini window), or `"notifications"` (see below) |

### Notification Style (`ApplyDialogSize: "notifications"`)

Setting `ApplyDialogSize` to `"notifications"` replaces all apply-phase swiftDialog windows with macOS notifications posted by **PatcherNotifier**, similar to Jamf App Installers:

![Apply progress dialog — compact](screenshots/prompts-apply-notification.png)

- **No deferral prompt.** Dialog 1 is not shown. Apps that aren't running are installed straight away.
- **Results.** When the pass finishes, an **"AppName Updated"** notification is posted for each installed app (three or more are combined into one **"N Apps Updated"** notification). A failed install posts **"AppName Couldn't Be Updated"**.
- **Running apps** follow `BlockingProcessAction`:
  - `prompt` — an **"AppName Update Ready"** notification with a **Quit & Update** button. patcher waits up to `BlockingProcessCountdownSeconds` for a response:
    - **Quit & Update** — the app is quit, updated, and relaunched.
    - **Quitting the app yourself** — the update starts immediately (no relaunch).
    - **Close**, or clicking the notification itself — the update is skipped and counted as a blocking-process deferral.
    - **No response** — the app is force-quit and updated, the same as the swiftDialog prompt's timer.
    - **Screen locked** — the prompt isn't posted (or is withdrawn if the screen locks while waiting) and the update is skipped, until the hard deadline. See [Locked screen](#prompt-default--interactive-dialog).

    While the update runs, the notification changes to **"Updating AppName"**, then to **"AppName Updated"**.
  - `notify` — an **"Update Pending: AppName"** notification; the update is skipped for this cycle.
  - `ignore`, `kill`, `defer` — same as the swiftDialog styles; no prompt.
- **Branding.** If you've changed `AppTitle` from its default, every notification leads with it as the title line (e.g. **"Acme Mac Updates:"**), with the notification's own title moved to the subtitle.
- Deadlines, Focus deferrals, and deferral counting work as usual — skipped prompts count as blocking-process deferrals.

**Requirements.** PatcherNotifier must be installed and its LaunchAgent loaded for the console user (the scheduler installs it automatically when this style is selected). If it isn't, the apply phase falls back to the `"large"` swiftDialog window, so a prompt the user can't see never force-quits an app. `SwiftDialogEnabled` does not affect this style. Deploy the Notifications payload in `MDM Examples/PatcherNotifier Notifications.mobileconfig` with **persistent** alerts so prompts stay on screen until answered.

User-initiated scan/check/stage progress windows from PatcherMenu still use swiftDialog.

---

## Dialog 3 — Blocking Process Prompt

During the apply phase, patcher checks each label's `blockingProcesses` list before installing. If a blocking process is found to be running, `BlockingProcessAction` determines what happens next.

### `ignore` — install immediately

The blocking process check is skipped entirely. The installer runs even if the blocking app is open. Use this when the installer handles open files gracefully.

### `kill` — force-quit silently

The blocking process is terminated with `pkill -x` without any user notification. Installation proceeds immediately. The app is not relaunched afterward.

### `defer` — skip silently

The label is skipped this cycle. No dialog is shown. The update will be retried on the next apply cycle. This is counted as a deferral for deadline purposes.

### `notify` — notification banner, then skip

A brief notification banner is shown:

- **Title**: "Update Pending: AppName"
- **Message**: "[AppName] needs to be quit to apply an update. Please close it when convenient."
- **Icon**: caution, with the blocking app's icon as overlay.

The banner auto-dismisses. The label is then skipped for this cycle. Useful for a softer touch than `prompt` when the update is not yet urgent.

![Blocking process notify banner](screenshots/prompts-blocking-notify.png)

### `prompt` (default) — interactive dialog

A separate swiftDialog window appears, pausing the progress dialog while waiting for the user's choice.

![Blocking process prompt](screenshots/prompts-blocking-prompt.png)

**What it shows:**

- **Title**: "[AppName] Update Paused"
- **Message**: "[AppName] needs to be updated, but **[processName]** is currently running. Please save your work and quit [processName] before the timer expires, or click **Skip Update** to postpone this update."
- **Icon**: caution, with the blocking app's icon as overlay.
- **Countdown timer**: `BlockingProcessCountdownSeconds` (default: 120 s).
- **Skip Update** button (left): Skips this label for this cycle.
- **Quit [processName]** button (right): Force-quits the blocking process and proceeds with the install.

**Outcomes:**

| Exit condition | What happens |
|----------------|-------------|
| User clicks "Skip Update" | Label skipped; counted as a deferral |
| Timer expires (exit 4) | Blocking process is force-quit; installation proceeds |
| User clicks "Quit [App]" | Blocking process is force-quit; installation proceeds; app is relaunched after install |
| Screen is locked | No prompt is shown (or an open prompt is closed); label skipped; counted as a blocking-process deferral |
| Prompt closes any other way (quit shortcut, error, closed by another process) | Label skipped; counted as a deferral. The app is never force-quit unless the user chose Quit or the timer expired |

Cmd+Q does not close Third Party Patcher's swiftDialog windows; the quit shortcut is remapped to Cmd+Shift+X so users don't dismiss prompts by habit.

**Locked screen.** When the screen is locked, nobody is there to answer the prompt, and letting its timer run out would force-quit an app that may hold unsaved work. So a running app is skipped instead of prompted, and the same applies if the screen locks while a prompt is waiting. Everything that isn't blocked by a running app still installs, so a locked Mac is a good time to patch. The skip is counted as a blocking-process deferral, so deadlines still apply. Once the hard deadline (`DeadlineDaysHard`) is reached, a locked screen no longer prevents the prompt and force-quit. This applies to both the swiftDialog prompt and the [notification style](#notification-style-applydialogsize-notifications) prompt.

| Key | Default | Description |
|-----|---------|-------------|
| `BlockingProcessAction` | `"prompt"` | One of: `ignore`, `kill`, `defer`, `notify`, `prompt` |
| `BlockingProcessCountdownSeconds` | `120` | Seconds shown on the blocking process prompt countdown |

---

## Silent Apply (applyQuiet)

`applyQuiet` is a separate subcommand used by the scheduler when `QuietApplyEnabled` is `true`. It runs with no dialogs of any kind. Labels whose blocking process is currently running are silently skipped — they are not counted as deferrals and will appear in the next interactive `apply` pass. This lets patcher opportunistically install updates in the background between scheduled interactive apply cycles.

### Silent Apply Notifications

When `QuietApplyNotifications` is also `true`, each app installed by `applyQuiet` posts a macOS notification — for example, **"Zoom Updated — Zoom was updated to version 6.2.1 in the background."** — using the updated app's icon. If you've changed `AppTitle` from its default, it becomes the notification's title line (e.g. **"Acme Mac Updates:"**) and the update message moves to the subtitle line below it, so users can see the notification comes from your IT team. When three or more apps are installed in one pass, a single summary notification is posted instead (**"3 Apps Updated"**).

Notifications are delivered by **PatcherNotifier.app** (`/usr/local/bin/tpp/PatcherNotifier.app`, bundle ID `com.gilburns.PatcherNotifier`). The scheduler installs its LaunchAgent (`com.gilburns.patcher.notifier`) when the preference is enabled and removes it when disabled. The agent is not resident: launchd starts it when a notification is queued, or at login to deliver anything queued while the user was logged out. Undelivered notifications expire after 24 hours.

Deploy the Notifications payload in `MDM Examples/PatcherNotifier Notifications.mobileconfig` to pre-approve notifications and prevent users from turning them off. Without it, the user is asked to allow notifications the first time PatcherNotifier runs.

---

## Focus / DND: No Prompt Shown

When `FocusCheckEnabled` is `true` (the default) and Focus mode, Do Not Disturb, or a display assertion (e.g. screen sharing, presentation software) is active, patcher skips all dialog moments and defers silently for `DeferralTimerFocus` minutes. Focus deferrals do **not** increment the deferral counter and do **not** advance the deadline.

The Focus check is disabled after `DeadlineDaysFocus` days of pending updates (default: 4 days), so a Focus deferral cannot be used indefinitely to avoid a hard deadline.

| Key | Default | Description |
|-----|---------|-------------|
| `FocusCheckEnabled` | `true` | Respect Focus / DND / display assertions |
| `DeferralTimerFocus` | `60` | Minutes to defer automatically when Focus is detected |

See [Deferral and Deadlines](Deferral-and-Deadlines) for when Focus deferrals are disabled.

---

## Visual Customization

All dialogs share a consistent appearance controlled by these preferences:

| Key | Default | Description |
|-----|---------|-------------|
| `AppTitle` | `"Third Party Patcher"` | Title shown in all dialog windows. When changed from the default, also leads PatcherNotifier notifications as their title line |
| `DialogIcon` | (empty) | Path to a custom `.png` or `.icns`, or an `SF=<symbolName>` string. When empty, patcher generates a hardware-accurate computer icon with a red arrow badge and caches it at `Config/dialog_icon.png`. |
| `UseOverlayIcon` | `true` | Show a small MDM or management agent badge on the dialog icon |
| `OverlayIcon` | (empty) | Path to the overlay image. When empty, auto-detected from known MDM agent paths (Jamf, Intune, Company Portal, Kandji, Workspace ONE, Addigy, FileWave, App Store) |
| `DialogOnTop` | `true` | Keep dialog windows above all other windows |
| `DialogScreenPosition` | `"center"` | Position of the deferral prompt and the full-size apply progress dialog. Options: `topleft`, `left`, `bottomleft`, `top`, `center`, `bottom`, `topright`, `right`, `bottomright` |
| `DialogScreenProgressPosition` | `"bottomright"` | Position of the mini scan/check/stage progress windows, and of the apply progress dialog when `ApplyDialogSize` is `"compact"` |
| `DialogBlurscreen` | `false` | Blur all screen content behind the apply dialog |
| `DialogHideotherapps` | `false` | Hide all other running apps when the apply dialog launches |
| `DialogMoveable` | `true` | Allow the user to drag the swiftDialog windows (apply, progress, and prompt dialogs) around the screen |
| `DialogShowWindowButtons` | `""` | Comma-separated title-bar buttons for the full-size apply dialog: any of `close`, `min`, `max` (e.g. `"close,min"`). Empty = none |

### Advanced: coordinate positioning

Both `DialogScreenPosition` and `DialogScreenProgressPosition` are passed straight through to swiftDialog's [`--position`](https://swiftdialog.app/advanced/window-size/) option, so in addition to the nine named positions they also accept `x,y` screen coordinates:

```bash
sudo defaults write /Library/Preferences/com.gilburns.patcher DialogScreenPosition -string "200,150"
```

Coordinates are fixed points on the screen and don't adapt to display size, so a value that looks right on a large external monitor can land off-center, or partly off-screen, on a smaller laptop display. Prefer the named positions for mixed fleets, and reserve coordinates for environments with identical hardware and displays, such as kiosks or labs.

Coordinates can't be chosen in profile editors that use the Third Party Patcher profile manifest, which offers only the nine named positions. To use coordinates, add the key to your configuration profile manually.

### Auto-generated dialog icon

When `DialogIcon` is not set, patcher composes a 512×512 PNG from the system's hardware-accurate computer image (`NSImage.computerName` — renders the correct Mac model: MacBook, iMac, Mac mini, Mac Pro, etc.) with a red download arrow overlaid at the top center. The result is cached at `/Library/Application Support/Patcher/Config/dialog_icon.png` after the first run. To force a refresh, delete that file.

---

## Support Team Branding

Contact information appears in the **?** help panel of the apply progress dialog so users know who to contact if they have questions.

| Key | Default | Description |
|-----|---------|-------------|
| `SupportTeamName` | `"IT Support Team"` | Team name heading |
| `SupportTeamEmail` | `"support@company.com"` | Email address (shown as plain text) |
| `SupportTeamPhone` | `"None"` | Phone number; omitted if set to `"None"` |
| `SupportTeamWebsite` | `"None"` | Website URL; omitted if set to `"None"` or empty |

![Progress dialog help panel showing support contact](screenshots/prompts-progress-help.png)
