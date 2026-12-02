# Pocket Mouse

**Turn your Android phone into a wireless mouse and keyboard for your Windows PC.**

![Pocket Mouse Logo](Pocket_Mouse_Icon.gif)

## Preview

![Pocket Mouse Preview](preview.png)

Pocket Mouse lets you control your Windows computer from your Android phone over your local Wi-Fi network. This GitHub repository is the public home for product information, user instructions, release downloads, and feedback. **It is not an open-source development repository. Application source code is not published here.**

<p align="center"><strong>Android app + Windows companion · Local Wi-Fi · Secure device pairing</strong></p>

## What you can do

- Use your phone screen as a touchpad to move the Windows pointer.
- Use click, double-click, long-press/right-click, scrolling, and supported touch gestures.
- Open the on-screen keyboard to type and send supported keyboard shortcuts.
- Control supported Windows volume and media actions.
- Use your Android phone's hardware volume keys to control PC volume while connected and using the app.
- Discover the Windows companion on the same Wi-Fi network.
- Pair devices using a six-digit comparison code, then reconnect using the saved trusted-device relationship.

## Download

**Official downloads will be published in [GitHub Releases](../../releases).** Each release will list the supported version and provide the Android and Windows installation files separately.

> If the Releases page does not yet contain downloadable assets, the installers have not yet been published. Do not use development or debug build files as public releases.

## Quick start

1. Download and install the Android app and Windows companion from the same Pocket Mouse release.
2. Connect the phone and PC to the same trusted Wi-Fi network.
3. Open the Windows companion and leave it running.
4. Open Pocket Mouse on Android and select the discovered PC.
5. Start pairing and compare the six-digit code shown on both devices.
6. Approve the pairing only when the codes match exactly.
7. Once connected, use the touchpad and the controls below it to control your PC.

For full instructions and troubleshooting, read the **[User Guide](docs/USER_GUIDE.md)**.

## Requirements

- A Windows 10 or Windows 11 PC.
- An Android phone running Android 8.0 (API 26) or later.
- Both devices connected to the same local Wi-Fi network for discovery and connection.
- The Windows companion running while you use the Android app.

## Product status

- **Current public product version:** 0.5.1
- **Testing status:** Version 0.5.1 has been tested by the project maintainer, who reports that the app's expected functions are working correctly.
- **Distribution:** This repository is intended for end users and testers. Official signed installation packages are distributed through Releases when published.

## Send feedback or report a problem

Your feedback helps improve Pocket Mouse. Please use [GitHub Issues](../../issues) to:

- Report a reproducible bug.
- Suggest a feature or usability improvement.
- Share feedback about setup, pairing, or everyday use.

Before opening an issue, check whether a similar report already exists. Include the app version, Windows/Android versions, and clear reproduction steps. **Never post passwords, pairing secrets, private keys, signing keys, personal file paths, or unredacted diagnostic logs.**

## Important: product usage and intellectual property

Pocket Mouse is proprietary software. This repository does not publish the application's source code and does not invite code contributions, forks, or modified builds. You may use the official release packages for personal evaluation in accordance with the accompanying terms. Copying, modifying, reverse engineering, repackaging, or redistributing the application is not permitted except where applicable law requires otherwise or the owner gives written permission.

See [LICENSE](LICENSE) for the product terms. These terms are not a substitute for legal advice; obtain a professional review before commercial distribution or store publication.

## Security

Pair devices only when you initiated the pairing and the six-digit codes match on both screens. Use a trusted private Wi-Fi network and revoke devices you no longer trust from the Windows companion. For security-sensitive reports, use GitHub's private vulnerability reporting feature if enabled for this repository; do not publish exploit details in a public issue.

## Links

- [User Guide](docs/USER_GUIDE.md)
- [Frequently Asked Questions](docs/FAQ.md)
- [Release History](CHANGELOG.md)
- [Support](SUPPORT.md)
