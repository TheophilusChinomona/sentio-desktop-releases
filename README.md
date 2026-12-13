<p align="center"><img src="assets/sentio-one.png" width="96" alt="Sentio One yellow mascot"></p>
<h1 align="center">Sentio One for Windows</h1>

Sentio One is a Windows desktop app for working with [Hermes Agent](https://github.com/NousResearch/hermes-agent). Chat with agents, browse chat history, and switch between machines from one window.

**[Download the latest Windows x64 installer](https://github.com/TheophilusChinomona/sentio-desktop-releases/releases/latest)** · [All releases](https://github.com/TheophilusChinomona/sentio-desktop-releases/releases) · [Report an issue](https://github.com/TheophilusChinomona/sentio-desktop-releases/issues/new)

This repository hosts Windows installers and the files used by the Sentio One updater. The desktop source code is maintained separately.

## Chat in Sentio One

**Dark mode** · A sample conversation about planning a podcast recording, with a table and a follow-up question.

![Sentio One in dark mode showing the chat history, coastal recording plan and message composer](assets/chat-dark.png)

**Light mode** · A sample coding conversation with an expanded Python snippet.

![Sentio One in light mode showing a syntax-highlighted Python script for listing audio files](assets/chat-light.png)

## Install Sentio One

1. Open the [latest release](https://github.com/TheophilusChinomona/sentio-desktop-releases/releases/latest) and expand **Assets**.
2. Download the file named `SentioOne-Setup-<version>-x64.exe`. Choose the file ending in **.exe**.
3. Run the installer from your Windows account and follow the prompts. Sentio One installs for the current user.
4. Open **Sentio One** from the Start menu.

> [!IMPORTANT]
> The [v0.1.3 installer](https://github.com/TheophilusChinomona/sentio-desktop-releases/releases/tag/v0.1.3) is unsigned. Windows may show an unknown publisher warning. Check the download source and [verify the installer](#verify-the-installer) before running it.

### Which file do I need?

| Release file | Purpose |
| --- | --- |
| `SentioOne-Setup-<version>-x64.exe` | Windows installer for a new installation or a manual upgrade. |
| `*.exe.blockmap` | Helps the updater download only the parts of the installer that changed when possible. |
| `latest.yml` | Tells the updater which version is available and how to verify the download. |
| Source code archives | GitHub-generated snapshots of this releases repository. They contain no desktop installer. |

For a manual installation, the **.exe** is the only file you need.

## Connect to an agent

<p align="center"><img src="assets/startup.png" width="560" alt="Sentio One waiting for an agent to become ready during startup"></p>

Sentio One is the desktop interface. A Hermes Agent backend runs the agent and its tools on your computer or a remote machine.

- **On this computer**, choose **This device** and follow the setup prompts if a local installation is needed.
- **On another machine**, choose **Add machine** or **Add connection** in Settings. Enter the gateway address provided by your administrator or configure a supported SSH connection. Check the destination host before signing in.

Open **Chats**, select an agent on the machine you want to use, and start a new conversation. If a machine is offline, check its connection before retrying.

## Update the desktop app or a backend

Open **Settings → About & Updates**. The desktop and each backend have independent version numbers. They can be different even when everything is up to date.

| To update | Where to look | What changes |
| --- | --- | --- |
| The Windows app | **Sentio One Desktop** | Installs the desktop release on this PC and reopens the app. |
| Hermes on one machine | **Hermes Agent Backends** | Updates and restarts Hermes on the machine you confirm. Running chats on that machine can be interrupted. |

![About and Updates showing the desktop app and separate Hermes Agent backends](assets/updates.png)

*Example machines and versions shown.*

### Update Sentio One Desktop

1. Under **Sentio One Desktop**, choose **Check for updates**.
2. If an update is available, choose **Update now** or **Restart to update**.
3. Let the installer finish and the app reopen. Check the installed desktop version in **About & Updates**.

A desktop update does not upgrade your Hermes backends. If the in-app updater is unavailable, close Sentio One completely and run the latest installer over the existing installation. You normally do not need to uninstall first.

### Update a Hermes Agent backend

Finish any active work on the target machine. Find its row under **Hermes Agent Backends**, check for updates, and confirm the machine name before choosing **Update**. Wait for the machine to reconnect.

A machine marked **Version unknown** has no confirmed version. A cloud or externally managed backend may require an update through its provider.

## Verify the installer

Open PowerShell in the folder containing the download. For v0.1.3, run

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\SentioOne-Setup-0.1.3-x64.exe
```

Compare the entire hash with the SHA-256 digest for the **same installer and version** on GitHub. For v0.1.3, the expected value is

```text
89E9F79DA1C9100ADF04CF377F7B3C0B80C67082967FB17972A5A0ABE4519DEB
```

For another version, substitute its filename and use the digest from its release. If the values differ, do not run the file. A matching hash confirms the file matches the published asset. It does not establish the publisher’s identity.

## Troubleshooting

| Symptom | What to try |
| --- | --- |
| The app stays on the loading screen | Check that the selected gateway is running and reachable. If it requires a VPN, connect to it and retry. |
| The sign-in window opens but does not finish | Confirm the gateway address and complete the sign-in provider’s prompts. If the window expired, start sign-in again. |
| No desktop update appears | Compare the installed **desktop** version with the [latest release](https://github.com/TheophilusChinomona/sentio-desktop-releases/releases/latest). Check that GitHub downloads are reachable from your network. |
| An older build shows a Hermes version under Desktop app | In Windows, open **Settings → Apps → Installed apps** and find **Sentio One**. Version 0.1.2 introduced separate desktop and backend version displays. |

## Report a problem

[Open a GitHub issue](https://github.com/TheophilusChinomona/sentio-desktop-releases/issues/new) with your Windows version, Sentio One version, the steps that reproduce the problem, and what you expected to happen. For connection problems, include the connection type and backend version if known.

**Issues are public.** Remove tokens, credentials, private hostnames, chat content and personal information from screenshots and logs before posting.
