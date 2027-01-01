# AI Routing

Manage your Codex accounts on Windows x64. Closing the manager leaves routing running.

**[Download AI-Routing.exe](https://github.com/xeterus96/ai-routing-releases/releases/latest/download/AI-Routing.exe)** · [Release notes](https://github.com/xeterus96/ai-routing-releases/releases/latest)

1. Install the Codex desktop app, then run **AI-Routing.exe**.
2. Open the gear menu and choose **Install** under **App management**.
3. Sign in. Use the person-plus button to add another account. Choose a model marked **(R)** in Codex.

## Account controls

- **Reserve** sets how much of each quota to leave unused. A request already in progress can use more than expected.
- **Use** lets the account take new requests. **Auto resume** lets it pick up interrupted work when possible.
- **Auto cycle** runs a short check after a reset when the router is idle. It uses a small amount of quota even when **Use** is off.

Select **Usage share** to see all accounts. The chart counts tokens reported today, not subscription balances.

## Updates and startup

The router starts at Windows sign-in. To fix startup or shortcuts, open **Settings → Repair**. **Stop routing** pauses it until you select **Restart** or sign in to Windows again.

The manager checks for updates when opened or restored from the tray. You can skip a version’s notification and still use **Settings → Update**. The updater checks the signed manifest, file size and SHA-256 digest. The executable has no Windows code signature.

This repository holds release notes and downloads. GitHub’s automatic source archives contain only the README.

<sub>[Credits](https://github.com/xeterus96/ai-routing-releases/blob/1b8634d47f856fcd3de0ebefc60f25d3e27ae211/README.md#L17) · Third-party notices are included in the installation.</sub>
