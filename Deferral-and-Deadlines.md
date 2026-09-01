# Deferral and Deadlines

When Patcher is ready to apply an update and a blocking process is running, users can defer the installation. Deadlines ensure that deferral cannot go on indefinitely.

---

## User-Initiated Deferral

When a blocking process dialog appears, the user can choose to defer. The deferral menu presents options defined by `DeferralTimerMenu`:

```
5 minutes / 30 minutes / 1 hour / 2 hours / 8 hours / 24 hours
```

(Configurable via `DeferralTimerMenu` as a comma-separated list of minutes.)

Each time the user defers, a deferral count is incremented and an expiry timestamp is recorded. Patcher will not re-prompt until the expiry time has passed.

![deadline swiftdialog deferral time](screenshots/deadline-deferral-menu.png)

---

## Focus / DND Automatic Deferral

If `FocusCheckEnabled` is `true`, Patcher checks for active Focus modes, Do Not Disturb, or active Screen Sharing before displaying any prompt. When one of these is detected:

- The apply phase is deferred silently for `DeferralTimerFocus` minutes (default: 60).
- **No dialog is shown to the user.**
- The deferral count is **not incremented** — Focus deferrals do not push users toward the hard deadline.

This prevents Patcher from interrupting users during meetings, presentations, or focused work sessions, without penalizing them for it.

| Key | Default | Description |
|-----|---------|-------------|
| `FocusCheckEnabled` | `true` | Enable Focus/DND detection |
| `DeferralTimerFocus` | `60` | Minutes to defer when Focus is active |

---

## Deferral Countdown

If the deferral dialog is displayed but the user doesn't interact with it, a countdown timer fires after `DeferralCountdownSeconds` seconds. The action taken is controlled by `DeferralAutomaticAction`:

| Value | Behavior |
|-------|----------|
| `"defer"` | Defer for the default duration (`DeferralTimerDefault`) |
| `"apply"` | Proceed with the update |

| Key | Default |
|-----|---------|
| `DeferralCountdownSeconds` | `300` (5 minutes) |
| `DeferralAutomaticAction` | `"defer"` |
| `DeferralTimerDefault` | `1440` (24 hours) |

---

## How Deferrals Are Counted

Every deferral advances the same combined counter that feeds the deadline logic, but Patcher records the source of each one separately in `deferral_state.json`:

| Type | Recorded when | Sets an expiry? |
|------|---------------|-----------------|
| **User** | The user actively picked a duration in the deferral prompt. | Yes — the chosen duration. |
| **Timed-out** | The prompt's countdown expired and `DeferralAutomaticAction` was `defer`. | Yes — `DeferralTimerDefault`. |
| **Blocking-process** | A label was skipped during apply because its blocking process was still running and the user never saw a prompt. | No — retried on the next apply cycle. |

Focus / DND auto-deferrals are **not** counted (see above).

"Timed-out" and "blocking-process" deferrals are together considered **auto-deferrals**. PatcherMenu's popover shows the combined total by default; set `MenuDeferralCountDisplay` to `split` to show user vs. auto-deferrals separately, or `userOnly` to show just the deferrals the user chose. This is display-only — the deadline logic always uses the combined total.

---

## Deadlines

Two deadline thresholds control how long a user can defer.

### Focus Deadline (`DeadlineDaysFocus`)

Once a pending update has been waiting for `DeadlineDaysFocus` days, Focus/DND auto-deferral is disabled. The user will be prompted even if they have Focus active.

Default: **4 days**

### Hard Deadline (`DeadlineDaysHard`)

Once a pending update has been waiting for `DeadlineDaysHard` days, deferral is removed entirely. At the next apply cycle, the update is applied regardless of blocking processes or user interaction. No dialog is shown.

Default: **14 days**

---

## How "Days Pending" Is Counted

The deadline counter measures how long a specific update has been pending for the user.

### Standard Mode

Days pending = days since `firstPendingDate` (the first time the update was ready to apply for this label).

### Monthly Patching Mode

When `MonthlyPatchingCadenceEnabled` is `true`, days pending = days since the **configured patch day** of the current cycle. An update that arrives mid-cycle has fewer days pending than if it had arrived before patch day.

This prevents updates that become available near the end of a monthly cycle from having an artificially large pending count.

---

## Deadline Timeline Example (Standard Mode, Defaults)

```
Day 0:  Update staged, first apply attempt → user defers
Day 1–4: User can defer; Focus auto-deferral active
Day 5:  Focus deadline passed → Focus auto-deferral disabled, user always prompted
Day 6–14: User can still manually defer
Day 14+: Hard deadline → no more deferral, update applied at next cycle
```

![deadline swiftdialog no remaining time](screenshots/deadline-no-remaining.png)

---

## Resetting Deferral State

To reset the deferral count and deadline tracking for a label (e.g. after a user escalation or a fresh install):

```bash
sudo /usr/local/bin/tpp/patcher resetHistory googlechrome
```

This removes the `LabelHistory/googlechrome.json` file, clearing the deferral count and `firstPendingDate`. The next apply cycle starts fresh.

To reset all labels:

```bash
sudo /usr/local/bin/tpp/patcher resetHistory
```
