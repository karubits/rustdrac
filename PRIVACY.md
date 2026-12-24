# Rust Drac privacy policy

Effective 24 December 2026. This policy covers the Rust Drac desktop app for Windows and
Linux, including the Windows installer and the `karubits.RustDrac` winget package.

## In short

- Rust Drac has no account, no telemetry, no analytics, no advertising and no update check.
  The developer runs no server for it and receives no data from the app.
- The app talks to the servers (BMCs) **you** tell it to connect to, and keeps its data on
  your computer.
- On Windows the console is shown with Microsoft Edge WebView2, a Microsoft component that
  sends some data to Microsoft. See [Microsoft WebView2](#microsoft-webview2-windows-only).

## What is stored on your computer

| Data | Where | Kept until |
|---|---|---|
| Address book: server names, addresses, user names, groups, tags, service tags or serial numbers, models, notes, and the app's settings. Plain text, not encrypted; never contains passwords | `%APPDATA%\rustdrac\connections.yaml` (Windows), `~/.config/rustdrac/connections.yaml` (Linux) | You delete the entry or the file |
| Passwords, only if you tick *Save password* | Windows Credential Manager, or the Secret Service keyring on Linux (GNOME Keyring, KWallet) | You untick *Save password*, delete the server in the app, or remove the entry in the keyring |
| Passwords you don't save | Memory only | You close the app |
| Screenshots you take | `Pictures\Rust Drac`, or the folder set in Settings | You delete them |
| Log and SEL exports you make: hardware inventory, serial numbers, health and event logs. The BMC's own logs can include user names and IP addresses. No passwords | The file you choose | You delete them |
| WebView2 browser files (Windows) | `%LOCALAPPDATA%\rustdrac\WebView2` | You uninstall the app or delete the folder |

Console tabs use a private browsing profile, so session cookies are not meant to outlive the
tab. On Linux they are held in memory only.

## What is sent over the network

### To the servers you connect to

To open a console, read health and logs, or control power, the app sends your user name and
password (then session tokens), your requests, and your console keyboard and mouse input to
the BMC at the address you entered. It receives the console picture, hardware inventory,
health and logs in return.

- This happens when you connect, and in the background: at start-up and every 15 minutes the
  alarm checker contacts each server that has a saved password or whose password you entered
  in this session.
- Connections use HTTPS. BMCs normally have self-signed certificates, so **the app does not
  verify certificates**: traffic is encrypted, but the app cannot detect someone on the
  network impersonating a BMC. Use it on a management network or VPN you trust.
- What a BMC records about your logins is decided by whoever operates that BMC.

### Microsoft WebView2 (Windows only)

The Windows app shows consoles with the Microsoft Edge WebView2 Runtime. Microsoft, not the
developer of Rust Drac, collects and processes this data:

- **Microsoft Defender SmartScreen.** Rust Drac includes Microsoft Defender SmartScreen
  through WebView2, where it is on by default. It collects and sends your information to
  Microsoft, which can include addresses opened in the console view, to check them for
  known threats.
- **Diagnostic data.** WebView2 sends required diagnostic data, and optional diagnostic data
  if your Windows settings allow it.
- **Crash reports.** If a WebView2 process crashes, a memory dump may be sent to Microsoft.
  A dump can contain fragments of what the process was handling.

Microsoft handles this under the
[Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement); see also
[Data and privacy in WebView2](https://learn.microsoft.com/microsoft-edge/webview2/concepts/data-privacy).
The Linux version uses WebKitGTK and sends nothing to Microsoft.

### Downloads and support

- If WebView2 is missing, the Windows installer downloads it from Microsoft. Installing with
  winget also contacts Microsoft.
- The app is downloaded from GitHub, and issues you open there are public. GitHub handles
  that data under the
  [GitHub Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
  Please remove passwords, addresses and serial numbers from anything you post.

## Who processes the data

| Who | What | When |
|---|---|---|
| The operator of each BMC you connect to (often you or your employer) | Credentials, console input, requests | You connect, or the alarm checker runs |
| Microsoft | WebView2, SmartScreen, diagnostic and crash data; installer downloads | Windows only |
| GitHub | Download requests; issues you post | You download the app or open an issue |

The developer does not sell or share your data, and has none from the app to sell or share.

## Your controls

- **Don't save passwords:** leave *Save password* unticked. The app then asks when you connect.
- **Delete a server:** deleting it in the app also removes its saved password.
- **Turn off background checks:** set `health_check_minutes: 0` under `defaults:` in
  `connections.yaml`.
- **Limit data sent to Microsoft:** turn off optional diagnostic data in Windows under
  *Settings → Privacy & security → Diagnostics & feedback*.
- **Delete everything:** uninstalling removes the program and the WebView2 folder, but keeps
  the address book, saved passwords, screenshots and exports. To remove those too, first
  delete your servers in the app (this clears their saved passwords), then uninstall and
  delete the `rustdrac` folder shown above and any screenshots or exports.

For data held by Microsoft, GitHub or the operator of a BMC, contact them: the developer has
no access to it.

## Changes and contact

Changes to this policy are published in this file, and its
[history](https://github.com/karubits/rustdrac/commits/master/PRIVACY.md) is public. For
questions, [open an issue](https://github.com/karubits/rustdrac/issues).
