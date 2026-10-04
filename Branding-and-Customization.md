# Branding and Customization

Third Party Patcher is the part of your management stack that users actually *see*. It asks them to quit apps, tells them updates are waiting, and sits in their menu bar. Every one of those surfaces can carry your organization's name, colors, and icons, so to your users it looks like a tool from their own IT team and not an unfamiliar third-party utility.

That matters more than it might seem. A prompt that clearly comes from *your* team, in *your* colors, with *your* help desk's phone number on it, gets read and acted on. A generic one gets dismissed, or reported to the security team as suspicious.

This page is a tour of what you can make your own. For the exact syntax of every key, see [Preference Keys](Preference-Keys) and [User Prompts](User-Prompts).

---

## What Your Users See

Third Party Patcher shows up in four places. Each can be branded independently, but they share most of their settings, so a handful of keys gives you a consistent look everywhere.

| Surface | When users see it | What you can brand |
|---|---|---|
| **Patching prompts** (swiftDialog) | When updates are ready, while they install, and when an open app is in the way | Title, banner color, title color, main icon, badge icon, support contact |
| **[PatcherMenu](PatcherMenu)** | Always, in the menu bar | Menu bar icon, support contact, which sections and actions appear |
| **[Available Software](Available-Software)** | When users open the self-service catalog | Company name, title, header icon, Dock/Finder app icon, per-app icons, featured apps |
| **Notifications** (PatcherNotifier) | Background installs, or when you choose the notification-only style | Your title leads each notification ("Acme Mac Updates:"), followed by the updated app's name and icon |

![Deferral prompt](screenshots/prompts-deferral.png)

---

## Your Name

Out of the box, Third Party Patcher calls itself "Third Party Patcher." Most organizations rename it to something their users already recognize: "Acme IT Updates," "Mac Software Updates," or the name of an existing self-service brand.

| Key | Shows up as |
|---|---|
| `AppTitle` | Title of every patching prompt and progress window, the subtitle in Available Software, and the first line of every notification |
| `CompanyName` | Bold heading at the top of the Available Software sidebar |

![Available Software sidebar header](screenshots/available-software-sidebar-header.png)

> **Tip:** Pick a name and use it everywhere: in these keys, in your onboarding docs, and in your help desk scripts. When a user calls to ask about "the Acme Updates window," your team should know exactly what they mean.

---

## Your Colors

Two keys set the color scheme of the patching prompts. They fill the banner across the top of the deferral and blocking-app prompts, and color the text in the side panel of the apply progress window.

| Key | Default | What it colors |
|---|---|---|
| `BrandColorBackground` | `blue` | Banner background |
| `BrandColorFont` | `white` | Banner title and side-panel text |

Both accept a simple color name (`blue`, `green`, `purple`, and so on) or an exact hex value like `#00A4C7`. Use your brand's hex values for an exact match.

> **Tip:** Check contrast. The title sits directly on the banner color, so a light brand color usually wants a dark font (and the reverse). Test it on both a light-mode and a dark-mode Mac.

---

## Your Icons

Icons do most of the work in making a prompt feel familiar. There are several, each with its own job.

### The main prompt icon: `DialogIcon`

This is the large icon on every patching prompt, and it also heads the Available Software sidebar. It's the single most visible piece of branding you have.

- **Your logo:** an absolute path to a PNG or ICNS file you deploy to the Mac.
- **An SF Symbol:** `SF=<symbol name>`, with optional swiftDialog styling such as `SF=arrow.down.app,palette=white,blue`.
- **Left empty:** Third Party Patcher draws a picture of the user's own Mac model with a red download arrow on it, which works well if you'd rather not use a logo.

### The badge: `OverlayIcon` and `UseOverlayIcon`

A small badge sits in the corner of the main icon. By default Third Party Patcher detects your MDM agent (Jamf, Intune, Company Portal, Kandji, Workspace ONE, Addigy, FileWave) and uses its icon. Users who already trust that agent then recognize the prompt as legitimate.

Point `OverlayIcon` at your own image to use a logo or department badge instead, or set `UseOverlayIcon` to `false` for a clean, single icon.

### The menu bar icon: `MenuBarIcon`

PatcherMenu's menu bar icon can be any SF Symbol name (`shield.fill`, `gear`) or a path to your own PNG. Custom PNGs are rendered as *template images*: macOS recolors them to match the menu bar in light and dark mode. A simple, single-color logo shape on a transparent background works best. An orange dot is added automatically when updates are ready.

![Custom menu bar icon with and without the pending badge](screenshots/patchermenu-icon-custom-badge.png)

### The app icon: `CustomAppIconPath`

Replaces the Available Software app icon in the Dock, Finder, and app switcher with your own PNG or ICNS. Use this if Available Software is your organization's self-service app.

### Catalog app icons

Available Software uses icons from the Installomator Metadata project by default. To use your own artwork for a specific app, place a PNG named after its label in `/Library/Application Support/Patcher/Managed/Icons/` (for example `zoom.png`). Your icon takes priority. See [Available Software — App Icons and Metadata](Available-Software#app-icons-and-metadata).

> **Tip:** Deploy your icon files with the same package or MDM policy that delivers your configuration profile, to a stable location such as `/Library/Application Support/<YourOrg>/Branding/`. Every icon key takes an absolute path, and a missing file falls back to the default.

---

## Your Support Team

When users have questions, they should know who to ask. Your support details appear in the **?** help panel of the apply progress window, and in the help popover in both PatcherMenu and Available Software.

| Key | Default |
|---|---|
| `SupportTeamName` | `IT Support Team` |
| `SupportTeamEmail` | `support@company.com` |
| `SupportTeamPhone` | `None` (hidden) |
| `SupportTeamWebsite` | `None` (hidden) |

![Support contact in the help panel](screenshots/prompts-progress-help.png)

> **Tip:** At minimum, change the email. The `support@company.com` default is the most obvious sign of an unconfigured deployment.

---

## How It Feels

Branding is more than logos. It also covers how assertive the patching experience is. Third Party Patcher can be anything from nearly invisible to front-and-center, and the right setting depends on your culture.

| If you want it to feel… | Consider |
|---|---|
| **Quiet and out of the way** | `ApplyDialogSize` = `compact` for a small corner window, or `notifications` to use macOS notifications only. `QuietApplyEnabled` installs anything not in use without asking. |
| **Clear and present** (the default) | The full-size apply window in the center of the screen, kept on top with `DialogOnTop`. |
| **Hard to miss** | `DialogBlurscreen` blurs everything behind the prompt, and `DialogHideotherapps` hides other apps while it's up. Save these for environments where patching really is the priority. |

Window placement is adjustable too. `DialogScreenPosition` sets where the deferral prompt and full-size apply window appear, and `DialogScreenProgressPosition` sets where the smaller progress windows go. Both take named positions like `center` or `bottomright`, or [exact screen coordinates](User-Prompts#advanced-coordinate-positioning) for identical-hardware setups. Set `DialogMoveable` to `false` to pin them in place.

![Compact apply progress window](screenshots/prompts-apply-progress-compact.png)

---

## Shaping the Menu Bar and Catalog

PatcherMenu and Available Software can also be trimmed down so users see only what makes sense for your organization:

- **Hide PatcherMenu entirely** with `ShowMenuBarApp` = `false` if you'd rather not have a menu bar presence.
- **Simplify the Run Now menu** by hiding the more technical actions (`ShowMenuScanAction`, `ShowMenuCheckAction`, `ShowMenuDownloadAction`).
- **Hide the activity history** with `ShowActivitySection` = `false` for a cleaner popover.
- **Curate the catalog.** `OptionalLabels` controls which apps appear in Available Software, *in the order you list them*, so you can feature your organization's core apps at the top.

![PatcherMenu overview](screenshots/patchermenu-overview.png)

---

## Putting It Together

Here's what a fully branded configuration might look like for a fictional company, Northwind:

```xml
<key>AppTitle</key>
<string>Northwind Mac Updates</string>
<key>CompanyName</key>
<string>Northwind Traders</string>

<key>BrandColorBackground</key>
<string>#0B3D5C</string>
<key>BrandColorFont</key>
<string>#FFFFFF</string>

<key>DialogIcon</key>
<string>/Library/Application Support/Northwind/Branding/logo.png</string>
<key>OverlayIcon</key>
<string>/Library/Application Support/Northwind/Branding/it-badge.png</string>
<key>MenuBarIcon</key>
<string>/Library/Application Support/Northwind/Branding/menubar.png</string>
<key>CustomAppIconPath</key>
<string>/Library/Application Support/Northwind/Branding/selfservice.icns</string>

<key>SupportTeamName</key>
<string>Northwind Service Desk</string>
<key>SupportTeamEmail</key>
<string>servicedesk@northwind.example</string>
<key>SupportTeamPhone</key>
<string>x4357</string>
<key>SupportTeamWebsite</key>
<string>https://help.northwind.example</string>
```

Those twelve keys change the name, colors, icons, and contact details on every surface. Everything else can stay at its defaults until you have a reason to change it.

---

## Testing Your Look

You don't need to wait for a real patch cycle to see your branding:

- Set the keys locally with `sudo defaults write /Library/Preferences/com.gilburns.patcher …` on a test Mac before building the profile.
- Open **Available Software** to check the sidebar header, app icon, and help popover right away.
- Once updates are staged, choose **Run Now → Apply pending updates** in PatcherMenu to see the progress window with your title, colors, and icons.
- In Available Software, hold **Control+Option+Shift** and click the app icon in the About panel to list every preference currently in effect, which is useful for confirming that your MDM profile arrived.

---

## Related Pages

- [Preference Keys](Preference-Keys): every key, type, and default
- [User Prompts](User-Prompts): each prompt in detail, with screenshots
- [PatcherMenu](PatcherMenu): menu bar app sections and icon states
- [Available Software](Available-Software): the self-service catalog
