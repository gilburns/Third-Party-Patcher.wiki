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
| [Branding and Customization](Branding-and-Customization) | Making the prompts, menu bar app, and catalog look like your organization |
| [PatcherMenu](PatcherMenu) | Menu bar app: icon states, sections, and configuration |
| [Available Software](Available-Software) | Self-service catalog and managed software viewer |
| [Reporting](Reporting) | `patcherreport` subcommands and output |
| [Jamf Extension Attributes](Jamf-Extension-Attributes) | Ready-to-use EA scripts that feed `patcherreport` data into Jamf Pro inventory |
| [Intune Custom Attributes](Intune-Custom-Attributes) | The same reporting scripts packaged as Intune macOS Custom Attributes |
| [Logs and Troubleshooting](Logs-and-Troubleshooting) | Where logs live and common issues |
| [Contributing](Contributing) | Opening issues and pull requests |

> [!WARNING] 
> **Startup Delay**  
> The default behavior for Third Party Patcher is a random delay up to 24 hours before it actively starts scans, checks, staging and applying. This is intentional for environments with many devices. This will prevent a situation where all the devices start hammering the network all at once.
> 
> If you are installing it on a single device for testing, the recommendation would be to apply this preference to the device to disable this behavior:
> 
> ```bash
> sudo defaults write /Library/Preferences/com.gilburns.patcher InitialScanDelayEnabled -bool false
> ```
> See this link for full details:
> [https://github.com/gilburns/Third-Party-Patcher/wiki/Preference-Keys#phase-schedule](https://github.com/gilburns/Third-Party-Patcher/wiki/Preference-Keys#phase-schedule)

---

## Quick Facts

| Item | Value |
|------|-------|
| Website | [thirdpartypatcher.org](https://thirdpartypatcher.org) |
| Binary install path | `/usr/local/bin/tpp/` |
| Data directory | `/Library/Application Support/Patcher/` |
| Log directory | `/Library/Logs/Patcher/` |
| Preference domain | `com.gilburns.patcher` |
| LaunchDaemon label | `com.gilburns.patcher.scheduler` |
| Minimum macOS | macOS 14 Sonoma |
| License | MIT |
