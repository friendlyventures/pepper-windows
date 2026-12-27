# Contributing to Pepper for Windows

The Windows application, tests and release tooling live in [Pepper source](https://github.com/friendlyventures/pepper-source/tree/main/apps/desktop/windows). This repository holds installer downloads and update metadata. Open application changes in the source repository; open documentation and release-metadata corrections here.

For an app change, follow the [Windows build instructions](README.md#build-and-contribute) and run the focused tests for the behavior you changed. Check pairing, passkey sign-in, local storage and updates when your change touches those paths. Include the Windows version, app version and steps to reproduce a bug without real invitations, passkeys or message data.

For an update or installer change, preserve the existing signing and verification chain. Describe the artifact you built, its checksum, and how you checked an installed app. Do not commit private signing keys or publish an installer from an unreviewed branch.

Report security issues through [SECURITY.md](SECURITY.md), not a public issue. Contributions are licensed under [Apache 2.0](LICENSE).
