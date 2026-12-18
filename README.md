# Codename for Windows

[Get the latest Windows x64 release](https://github.com/friendlyventures/codename-windows/releases/latest)

Download the **Codename-Setup** executable from the release assets. Run it as your Windows user. Paste the link from your node or an invitation and follow the passkey prompt. If you already have an account, choose the passkey you saved when you joined. **Try a local demo** lets you explore without an account.

## Everyday use

- Resize the window to move between a full chat list, an avatar rail, and a single conversation. Press Escape to go back.
- Use Ctrl+F to search, Ctrl+N to start a chat, and Ctrl+, to open Profile.
- Close the window to keep receiving messages. Right-click the tray icon and choose **Quit** to disconnect.
- Change alert previews in Profile. Alerts are created locally. To receive them, allow Codename notifications in Windows Settings.

## Updates

Codename checks automatically, downloads in the background, and installs updates when you quit. To check manually, select **Check for updates** from Profile or the tray menu. Keep the installed app and its shortcuts in place.

The installer currently has no Authenticode publisher certificate. Windows may show an unknown publisher warning. You can compare the SHA-256 hash with the release’s **SHA256SUMS** asset using `Get-FileHash` in PowerShell. The built-in updater checks a separate Ed25519 signature and validates the installer before running it.

This repository hosts downloads and update metadata.
