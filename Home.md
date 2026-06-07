# Third Party Patcher — Wiki

**Third Party Patcher (TPP)** is a macOS daemon-based patching system for IT administrators. It automatically discovers, stages, and applies third-party application updates using [Installomator](https://github.com/Installomator/Installomator) labels, with optional swiftDialog prompts so users stay informed without being blocked.

---

## Pages

| Page | Description |
|------|-------------|
| [Installation](Installation) | Deploying the pkg to managed Macs |
| [How It Works](How-It-Works) | The four phases: Scan → Check → Stage → Apply |
| [Scheduling](Scheduling) | LaunchDaemon timing and patching cadence |
| [Command-Line Reference](Command-Line-Reference) | All subcommands for `patcher`, `patcherscheduler`, and `patcherreport` |
| [Preference Keys](Preference-Keys) | Full reference for every MDM/plist key |
| [Installomator Integration](Installomator-Integration) | How labels are downloaded, stored, and used |
| [Installomator Metadata](Installomator-Metadata) | Icons and app metadata used by Available Software and PatcherMenu |
| [Managed Labels](Managed-Labels) | Supplying custom or override label files |
| [Deferral and Deadlines](Deferral-and-Deadlines) | How users defer, and when that ability is removed |
| [Patching Walkthrough: Deadline-Based](Patching-Walkthrough-Deadline) | Day-by-day example timeline for deadline-based mode |
| [Patching Walkthrough: Monthly Cadence](Patching-Walkthrough-Monthly) | Day-by-day example timeline for monthly cadence mode |
| [User Prompts](User-Prompts) | swiftDialog integration and prompt behavior |
| [PatcherMenu](PatcherMenu) | Menu bar app: icon states, sections, and configuration |
| [Available Software](Available-Software) | Self-service catalog and managed software viewer |
| [Reporting](Reporting) | `patcherreport` subcommands and output |
| [Logs and Troubleshooting](Logs-and-Troubleshooting) | Where logs live and common issues |
| [Contributing](Contributing) | Opening issues and pull requests |

---

## Quick Facts

| Item | Value |
|------|-------|
| Binary install path | `/usr/local/bin/tpp/` |
| Data directory | `/Library/Application Support/Patcher/` |
| Log directory | `/Library/Logs/Patcher/` |
| Preference domain | `com.gilburns.patcher` |
| LaunchDaemon label | `com.gilburns.patcher.scheduler` |
| Minimum macOS | macOS 14 Sonoma |
| License | MIT |
