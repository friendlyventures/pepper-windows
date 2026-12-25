# Pepper for Windows

This repository hosts the **Windows x64 beta** and its update metadata. [Download the latest release](https://github.com/friendlyventures/pepper-windows/releases/latest) and choose the **Pepper-Setup** executable.

## Get started

Run the Pepper installer as your Windows user. Scan the QR code with your signed-in phone or select **Use a passkey or invitation**. You can also choose **Try a local demo** to explore without an account.

## Everyday use

- Resize the window to switch between a full chat list, an avatar rail, and a single conversation. Press Escape to go back.
- Use Ctrl+K to switch chats, Ctrl+F to search, Ctrl+N to start a chat, and Ctrl+, to open Settings.
- Close the window to keep receiving messages. Right-click the tray icon and choose **Quit** to disconnect.
- Change alert previews in Settings. To receive alerts, allow Pepper notifications in Windows Settings.

## Updates

Pepper checks for updates, downloads them in the background, and installs them when you quit. To check manually, select **Check for updates** from Settings or the tray menu.

The beta installer has no Authenticode publisher certificate. Windows may show an unknown publisher warning. Compare the SHA-256 hash with the release’s **SHA256SUMS** asset using `Get-FileHash` in PowerShell. The built-in updater checks a separate Ed25519 signature and verifies the installer before running it.
