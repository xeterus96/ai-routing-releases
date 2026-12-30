# AI Routing

Local routing and account management for Windows x64. Install the Codex desktop app first.

**[Download AI-Routing.exe](https://github.com/xeterus96/ai-routing-releases/releases/latest/download/AI-Routing.exe)** · [Release notes and checksums](https://github.com/xeterus96/ai-routing-releases/releases/latest)

1. Run **AI-Routing.exe** and select **Install**. You only need the executable.
2. Sign in when prompted. Use **Add account** for more accounts. Review **Use** and the five-hour and weekly reserves for each account.
3. Open **Settings** to switch between English and Korean or choose Light, Dark or System.

If you already use AI Routing, select **Update** in the manager when no requests are running or waiting. The updater verifies the signed manifest, file size and SHA-256 digest. This is separate from Windows Authenticode signing.

Open the installed app from the Start menu after updating from a 0.x release. Starting with 1.0, Update reopens the installed manager and also refreshes the EXE you launched if it matches a retained installation. Other downloads are left alone. Check the version in **Settings**.

Closing the manager leaves routing running. **Stop routing** pauses the service until you select **Restart** or sign in to Windows again. **Uninstall** removes installed AI Routing files and private app data. External services and Codex chats are kept.

Select a message in the status bar for details. Diagnostic logs are stored in **airoutinglog** beside the executable. Model access requires an internet connection and eligible accounts.

This repository contains release information only. The two application assets are **AI-Routing.exe** and **update.json**. GitHub's automatic source archives contain only this README.

<sub>[Credits](https://github.com/xeterus96/ai-routing-releases/blob/1b8634d47f856fcd3de0ebefc60f25d3e27ae211/README.md#L17) · Third-party notices are included in the installation.</sub>
