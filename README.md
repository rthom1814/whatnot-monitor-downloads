# Givvy Goons Monitor

Givvy Goons Monitor is a Windows desktop companion for managing Whatnot livestream monitoring with MuMu and your browser. View activity, manage followed hosts, and keep giveaway order and shipment information together on your Dashboard.

**Current Windows release candidate — 2.22.0-rc.1.** New installations include the 5 Streams and 8 Streams limits and the Day Shift and Night Shift schedules. Existing installations keep their saved presets.

## Mac release candidate

**Apple silicon Mac: 2.10.0-rc.1**, with Bridge 0.1.71. This carries the features of the Windows 2.10.0-dev.1 preview.

[Download the Mac DMG](https://github.com/rthom1814/whatnot-monitor-downloads/releases/download/v2.10.0-rc.1/WhatnotMonitor-2.10.0-rc.1-macOS-arm64.dmg) · [Mac release notes and setup guide](https://github.com/rthom1814/whatnot-monitor-downloads/releases/tag/v2.10.0-rc.1)

Targets Apple silicon Macs running macOS 26 or later. Open the DMG and drag Whatnot Monitor.app into Applications. Native build and packaged checks passed; live MuMu/Whatnot monitoring on the recipient's Mac remains pending. The instructions below describe Windows; use the Mac setup guide on the linked release for Mac installation.

## What you can do

- View monitoring activity in Full or Compact view.
- Set browser tab limits, schedules, and breaks. Each pacing preset can have its own jitter for opening a giveaway, entering, leaving, and returning to a host.
- Review saved giveaway wins and order history from Whatnot purchase reports.
- Organize followed and blocked hosts.
- Optionally connect Gmail for order and shipment updates.
- Optionally configure Discord monitoring commands and alerts.
- Configure multiple MuMu devices with separate accounts, profiles, schedules and Gmail assignments; review combined totals or filter by device.

Recorded activity does not guarantee a giveaway entry remains eligible or that you will win. Dashboard wins come from purchase history; activity counts are not guaranteed counts of unique giveaways. Use is subject to Whatnot's rules. Review its current rules before using monitoring or entry features.

## Before you begin

You will need:

- A Windows PC with English OCR available.
- MuMu with Whatnot installed and signed in.
- Brave, Chrome, or Edge, signed in to the same Whatnot account as MuMu. Brave is recommended and is the browser tested with this app.
- Internet access and a valid Givvy Goons Monitor license.
- Access to the Discord licensing channel provided with your subscription.

The app is supplied as one EXE. You do not need to install Python or download a separate dependency package. MuMu and your browser are installed separately.

## Download and open

[Download 2.22.0-rc.1 for Windows](https://github.com/rthom1814/whatnot-monitor-downloads/releases/download/v2.22.0-rc.1/GivvyGoonsMonitor-2.22.0-rc.1.exe) · [Release notes and checksums](https://github.com/rthom1814/whatnot-monitor-downloads/releases/tag/v2.22.0-rc.1)

This release updates Windows only. Existing Mac downloads remain on their separate release pages.

1. Download the EXE using the link above or the release page.
2. Save it in a folder where you want to keep the app.
3. Open the EXE and follow the first-launch screens.

The app prepares its included components automatically. Your settings and history are saved separately from the EXE.

## Activate your license

1. In the activation window, select **Copy Code**.
2. Select **Open Licensing Channel** and use `/activate` with your machine code.
3. Copy the license ID returned privately by Goon Bot.
4. Paste it into the activation window and select **Verify License**.

For activation or computer-transfer help, contact the app owner through the licensing channel. Keep your license ID private.

## Complete the Setup Wizard

The wizard walks you through your browser, MuMu, account confirmation, optional connections, and monitoring preferences. You can reopen it under **Settings → Connections → Setup Wizard**.

1. **Connect your browser.** Use the wizard to open the included extension folder. In your browser's Extensions page, enable **Developer mode**, choose **Load unpacked**, and select that folder. Open **Givvy Goons Monitor Bridge**, enter the connection details shown by the app, and select **Save & connect**. Keep the extension folder in its permanent location.
2. **Prepare MuMu.** Start your chosen instance, open Whatnot, and sign in. The MuMu Install step automatically finds the running installation and connects; select an instance if several are available. If needed, use **Detect MuMu** to retry or **Choose adb.exe** to select the executable supplied with MuMu. The selected path updates immediately, even if connection fails. Follow the wizard's emulator and computer settings guidance.
3. **Confirm your account.** Use the same Whatnot account in MuMu and the paired browser profile.
4. **Choose optional connections.** Gmail and Discord monitoring can be skipped and configured later.
5. **Review your preferences.** Choose monitoring limits, a schedule, and any breaks you want.
6. **Check setup and finish.** Resolve any failed checks using the help shown in the wizard.

Finishing setup does not start monitoring. Select **Start** when you are ready.

## Multiple MuMu devices

1. Open **Settings → MuMu Devices** and add each installed instance. Select its
   MuMu name and numeric ID, enter a friendly name, and configure its Whatnot account.
2. In each device, keep native Whatnot and Brave side by side in Android split
   screen, signed in to the same account. Use a different account for each device.
   Save the device, then select **Verify device / accounts** and resolve failed checks.
3. Select the device on **Overview** and assign its Monitoring Profile. The profile
   supplies shared limits, pacing, schedule, host selection and optional keywords.
4. If using Gmail, configure accounts in **Settings → Connections**, then assign
   the appropriate account in each device's settings. Passwords stay in the credential vault.

Main controls affect enabled devices; individual controls affect one device.
Schedules require the monitor application to remain open. Optional automatic
startup launches that exact MuMu instance and checks readiness. Temporary
Overview selections last until the app closes. Combined runtime totals add
device hours. Back up existing settings and history before migrating.

The desktop-browser bridge steps above apply to the existing desktop connection.
Device-specific Brave setup is checked through **Verify device / accounts**;
keep that browser inside its own MuMu device.

## Everyday use

- Keep MuMu, Whatnot, and the paired browser running while monitoring.
- Use **Start / Running** and **Pause / Paused** to control activity. Closing the app stops its work. **F8** pauses when the desktop app is focused.
- Pause before navigating MuMu manually. Supported live settings changes pause monitoring while the change is applied, then resume it.
- Review Overview, Monitoring, Reports and Order tracking for activity, saved wins and order status.
- Use the **Hosts** tab to review lists and run selected Follow or Unfollow actions.
- Adjust preferences under **Settings** and **Advanced**. Monitoring Profiles connect host selection, optional giveaway keywords, limits, pacing and schedules.

If the app pauses with an error, read the displayed reason, correct the problem, and resume when ready. A scheduled run requires the app and its connections to remain available; closing the app stops its work.

## Optional Gmail tracking

Gmail tracking adds recognized Whatnot giveaway order, shipping, and delivery information to your Dashboard. Read the in-app privacy notice before connecting. A dedicated Gmail account for Whatnot emails is recommended.

Configure Gmail through **Settings → Connections**, using a Google App Password, then assign it in **MuMu Devices**. Gmail access is broader than the app's Whatnot sender filter. After successfully saving recognized information, the scanner marks the processed message as read and archives it to **All Mail**.

Gmail credentials are stored in Windows Credential Manager. Email parsing and imported records stay on your computer; Gmail syncing connects directly to Google. You can pause scanning in the app or revoke the App Password through your Google account.

## Your settings and history

The packaged app saves settings, history, and window preferences under:

```text
%LOCALAPPDATA%\Whatnot Monitor
```

Replacing the EXE does not require deleting this folder. Keep a backup before moving computers or making major changes. Use the backup options under **Settings → Data & History** for supported history backups. Contact support before migrating an older installation.

Do not share your entire app data folder. It can contain private settings, license information, connection details, and personal history. Never post passwords, bot tokens, license IDs, or pairing codes in public support messages.

## Updates

If an update notice appears, read its release notes and select **Get Update** to open the provided download page. Downloading an update does not install it automatically.

Close the app before running the new EXE and follow its installation prompts. This Windows release includes **Givvy Goons Monitor Bridge 0.1.118**. After the new app prepares its components, open the paired browser's Extensions page and select **Reload** on Givvy Goons Monitor Bridge. Confirm the app reports a connected browser before starting monitoring. Keep the permanent extension folder in place. A required update must be installed before monitoring can continue.

## Troubleshooting and support

| Problem | What to check |
| --- | --- |
| License will not activate | Check your internet connection and pasted license ID, then contact the licensing channel if it still fails. |
| Browser is disconnected | Open the paired browser profile and check that Givvy Goons Monitor Bridge is enabled and connected. Review the wizard's connection details. |
| MuMu check fails | Start the selected MuMu instance, sign in to Whatnot, and leave Whatnot open before checking again. |
| Purchase report is waiting | Look for a browser download prompt, sign-in request, or unfinished export. Complete it before retrying. |
| Gmail updates are missing | Check the scanner status and Review log. Confirm the saved account and sender settings in the app. |
| Monitoring has paused | Read the reason shown in the app. Check the browser, MuMu, and any sign-in or verification prompts before resuming. |

For help, contact the app owner through your existing Discord licensing channel. Include the app version, the exact error message, and what you were doing when it occurred. Share screenshots only after removing personal details.

