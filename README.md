# Pepper for Windows

Pepper is a messenger where each person has an account on a node they choose. The Windows app connects to your node, keeps a local copy of your conversations and can stay in the tray to receive new messages. A node operator can read messages and media stored on that node; Pepper does not provide device-to-device end-to-end encryption.

This repository distributes the Windows x64 beta installer and update metadata. The [app source](https://github.com/friendlyventures/pepper-source/tree/main/apps/desktop/windows), build instructions and tests live in [Pepper source](https://github.com/friendlyventures/pepper-source). Run your own node with [Pepper Node](https://github.com/friendlyventures/pepper-node), or use a node operated by someone you trust.

## Install

Download the [latest release](https://github.com/friendlyventures/pepper-windows/releases/latest) and its `SHA256SUMS` file. Compare the downloaded installer's SHA-256 digest with the entry in that file before running it. In PowerShell, enter the path to the installer you downloaded:

```powershell
$installer = Read-Host 'Path to Pepper installer'
Get-FileHash -LiteralPath $installer -Algorithm SHA256
```

The current Windows beta installer is unsigned, as the [public download page](https://peppermessenger.com/download) says. On first install, Windows may show **Unknown publisher**. Pepper's in-app updater separately verifies an Ed25519-signed manifest and the installer digest before installation; that check does not give the first installer an Authenticode publisher signature.

Run the installer as your Windows user. Scan its pairing QR with a signed-in Pepper phone and compare the six-digit code on both devices. You can also select **Use a passkey or invitation**, or **Try a local demo** without an account. Keep your node invitation and passkey private.

## Use the app

- Press **Ctrl+K** to switch chats, **Ctrl+F** to search, **Ctrl+N** for a new chat and **Ctrl+,** for Settings.
- Closing the window leaves Pepper connected in the tray. Choose **Quit** from the tray menu to disconnect.
- Allow Pepper notifications in Windows Settings if you want alerts. Choose how much preview text to show in Pepper Settings.
- Use **Check for updates** in Settings or the tray menu. A verified update downloads in the background and installs when you quit.

## Build and contribute

Use a Windows x64 Visual Studio developer prompt with the Windows 11 SDK, stable Rust for MSVC and Node.js 24. From the `apps/desktop/windows` directory of a [Pepper source checkout](https://github.com/friendlyventures/pepper-source):

```cmd
npm ci
cargo build --release --locked --manifest-path transport/Cargo.toml
call passkeys\build.cmd
npm run build
npm run typecheck
npm test
npm start
```

`npm run package` builds a per-user NSIS installer. See the [Windows development guide](https://github.com/friendlyventures/pepper-source/blob/main/apps/desktop/windows/README.md) for the native dependencies, smoke tests and release process. Installer release metadata belongs in this repository; app code changes belong in Pepper source.

Read [CONTRIBUTING.md](CONTRIBUTING.md) for review and test guidance. Report vulnerabilities privately through [SECURITY.md](SECURITY.md). This repository is licensed under [Apache 2.0](LICENSE).
