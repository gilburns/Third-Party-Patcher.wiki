# Reporting

The `patcherreport` binary generates human-readable patch status reports from the data Patcher has collected. It reads the `Discovered/` plists and `LabelHistory/` files — it does not run any patching actions.

```
/usr/local/bin/tpp/patcherreport <subcommand>
```

Reports can be run without `sudo` if you have read access to `/Library/Application Support/Patcher/`.

---

## Subcommands

### `summary`

Prints a one-line overview of the fleet's patch compliance status.

```bash
/usr/local/bin/tpp/patcherreport summary
```
![Terminal output - summary](screenshots/terminal-patcherreporter-summary.png)

---

### `pending`

Lists apps with staged updates waiting to be applied.

```bash
/usr/local/bin/tpp/patcherreport pending
```

![Terminal output - pending](screenshots/terminal-patcherreporter-pending.png)
---

### `delayed`

Lists updates that have been found but are held back by the update delay
(`UpdateDelayDays` / `UpdateDelayOverrides`), with the date each becomes eligible
to stage and apply. See [Preference Keys](Preference-Keys#update-delay).

```bash
/usr/local/bin/tpp/patcherreport delayed
```

`delayed --json` returns a `delayed` array (`label`, `installedVersion`,
`availableVersion`, `versionFirstSeen`, `eligibleDate`, `daysRemaining`) and a
`labelsDelayed` count. `summary` also reports a `delayed` count, and
`label <name>` shows the hold for a delayed label.

---

### `recent`

Lists apps successfully patched within the last N days (default: 7).

```bash
/usr/local/bin/tpp/patcherreport recent
/usr/local/bin/tpp/patcherreport recent --days 5
```
![Terminal output - recent](screenshots/terminal-patcherreporter-recent.png)

---

### `broken`

Lists labels that failed to resolve or consistently failed to download.

![Terminal output - recent](screenshots/terminal-patcherreporter-broken.png)
```bash
/usr/local/bin/tpp/patcherreport broken
```


Labels appear here when:
- The label file could not be evaluated.
- Downloads failed more than `StageDownloadFailThreshold` consecutive times.
- The label reported an unknown version and `IgnoreUnknownVersionLabels` is `false`.

Broken labels are retried when the effective labels version changes (i.e., when you update your Managed Labels `Version.txt` or when Installomator labels are updated).

---

### `never-updated`

Lists apps that have been discovered and found to need an update, but have never had a successful apply.

```bash
/usr/local/bin/tpp/patcherreport never-updated
```

![Terminal output - never-updated](screenshots/terminal-patcherreporter-never-updated.png)

---

### `label`

Prints the full chronological event history for a single label: every discovery, update-found, stage, apply, deferral prompt outcome, and blocking-process interaction.

```bash
/usr/local/bin/tpp/patcherreport label claudedesktop
```
![Terminal output - label](screenshots/terminal-patcherreporter-label.png)

---

### `deferrals`

Shows every dialog interaction recorded across all labels: deferral prompts, blocking-process outcomes, forced deadlines, and user-continue events. Sorted by most recent interaction. Accepts an optional `--days` filter.

This report is intended for administrators who need a verifiable record of what the user was shown and what action they took — for example, when a user claims they never saw a patching notification.

```bash
# All recorded dialog history
/usr/local/bin/tpp/patcherreport deferrals

# Only interactions from the last 14 days
/usr/local/bin/tpp/patcherreport deferrals --days 14
```

![Terminal output - deferrals](screenshots/terminal-patcherreporter-deferrals.png)

**Dialog event types recorded:**

| Event type | Counts as deferral | Meaning |
|---|---|---|
| `userContinued` | — | User clicked Continue on the deferral prompt |
| `userDeferred` | user | User explicitly clicked Defer (detail shows duration chosen) |
| `timedOutDeferred` | timed-out | Deferral prompt timer expired; update auto-deferred |
| `deadlineForced` | — | Hard deadline reached; update proceeded without user choice |
| `blockingProcessNotified` | blocking-process | App was running; notification shown, update skipped |
| `blockingProcessSkipped` | blocking-process | User clicked Skip Update on the blocking-process prompt |
| `blockingProcessTimedOut` | — | Blocking-process prompt timer expired; process was killed, update proceeded |
| `blockingProcessQuit` | — | User clicked Quit App; process was killed, update proceeded |

**Deferral categories**

Every deferral is attributed to one of three categories, matching the counters tracked in `deferral_state.json` (see [Deferral and Deadlines](Deferral-and-Deadlines#how-deferrals-are-counted)):

- **user** — the user actively chose a defer duration in the prompt
- **timed-out** — the prompt countdown expired and the update was auto-deferred
- **blocking-process** — a label was skipped because its blocking process was still running

The report summary shows the combined deferral total and the per-category breakdown. In `--json` output, each label carries a `deferralsByType` object and the top level carries a `totals` object; in `--csv` output, each event row has a `deferralCategory` column (blank for non-deferral events).

---

### Deadline block (`summary` and `pending`)

The `summary` and `pending` reports include a deadline section that mirrors the
Focus / hard-deadline math the daemon enforces. It is measured from the
scheduler's `firstPendingDate` (deadline mode) or this month's patch day once it
has passed (monthly mode); when neither is available it falls back to the oldest
staged update's timestamp.

In `--json` output these values are nested under a `deadline` object (in both
`summary --json` and `pending --json`); in `summary --csv` they appear as extra
`metric,value` rows.

| Key | Meaning |
|---|---|
| `patchingMode` | `monthly` or `deadline` |
| `pendingCount` | Number of staged-but-not-applied updates |
| `oldestPendingDate` / `oldestPendingDays` | Oldest staged update and its age in days |
| `deadlineReferenceDate` | Date the deadlines are measured from (absent in monthly mode before patch day) |
| `daysPendingForDeadline` | Whole days elapsed since `deadlineReferenceDate` |
| `deadlineDaysFocus` / `deadlineDaysHard` | Configured thresholds (`0` = disabled) |
| `focusDeadlineDate` / `hardDeadlineDate` | Absolute dates each threshold is reached |
| `daysUntilFocusDeadline` / `daysUntilHardDeadline` | Whole days from now until each deadline (negative once passed) |
| `focusDeadlineReached` / `hardDeadlineReached` | Whether each threshold has been reached |

---

### `get`

Prints a single scalar value from a report's JSON payload — no quoting, no
wrapping — so scripts (for example Jamf Extension Attributes) don't need a JSON
parser that isn't on a stock macOS install.

```bash
patcherreport get updateRequired
patcherreport get labelsPending
patcherreport get labelsDelayed --from delayed
patcherreport get deadline.daysUntilHardDeadline
patcherreport get lastApply.lastRun
patcherreport get totals.deferrals --from deferrals --days 30
```

The `<key>` is a dotted path into the JSON object. `--from` selects the source
report — `summary` (default), `pending`, `delayed`, `deferrals`, `broken`, or `deadline`
(the deadline block on its own). `--days N` sets the history window when
`--from deferrals`.

A key that resolves to an array of scalars is printed one item per line
(e.g. `patcherreport get scanBroken.labels --from broken`). The command exits
non-zero with a message on stderr when the key is missing or resolves to an
object.

See [Jamf Extension Attributes](Jamf-Extension-Attributes) and
[Intune Custom Attributes](Intune-Custom-Attributes) for ready-made sets of
inventory scripts built on `get`.

