# Pocket Mouse — User Guide

This guide is for people installing and using Pocket Mouse. It does not require programming knowledge.

## 1. What you need

- A Windows 10 or Windows 11 computer.
- An Android phone running Android 8.0 (API 26) or later.
- A trusted Wi-Fi network that both devices can join.
- The Android app and Windows companion from the same official release.

## 2. Install the applications

1. Open the repository's [Releases page](../../releases).
2. Choose the latest Pocket Mouse release.
3. Download the Android installation file to your phone and the Windows package to your PC.
4. Install the Android app using Android's normal APK installation flow, if the release is distributed as an APK.
5. Extract the Windows package if it is provided as a ZIP, then run the included Pocket Mouse desktop application. Follow any release-specific installation notes.
6. Launch Pocket Mouse on Windows and keep the companion running.

Only install packages published by the Pocket Mouse project through its official Releases page.

## 3. Connect your devices

1. Connect the Android phone and Windows PC to the same trusted Wi-Fi network.
2. Open the Pocket Mouse companion on Windows.
3. Open Pocket Mouse on Android.
4. Wait for the Windows PC to appear in the discovered-device list.
5. Select your PC and start pairing.

If the PC does not appear, see [Troubleshooting](#7-troubleshooting).

## 4. Pair for the first time

1. Start the pairing process from the Android app.
2. Find the six-digit comparison code displayed by the phone and Windows companion.
3. Check that the codes match exactly on both screens.
4. Approve the request only when the codes match and you initiated the pairing.
5. If the codes differ, cancel the request. Do not approve it.

After successful pairing, the device relationship is saved so the phone can reconnect without repeating the first-time pairing process.

## 5. Use Pocket Mouse

- **Touchpad:** move your finger on the touchpad area to move the Windows pointer.
- **Mouse actions:** use the available click, double-click, long-press/right-click, and scrolling controls.
- **Gestures:** use the supported touch gestures shown in the app.
- **Keyboard:** open the keyboard control to type or send supported shortcuts.
- **Volume and media:** use the available controls to adjust supported Windows volume and media actions.
- **Phone volume keys:** while connected and using Pocket Mouse, the phone's hardware volume buttons control the PC volume.
- **Settings:** adjust the available pointer and interaction preferences.

Available controls may vary by release. The in-app labels are the source of truth for the installed version.

## 6. Reconnect or remove a trusted device

- Keep the Windows companion running when you want to control the PC.
- If the connection drops, reopen the Android app and allow it to discover the PC again.
- If you choose **Forget** on the phone, the phone removes its locally saved trusted-device information.
- To revoke the device relationship completely, also remove the phone from the trusted-device list in the Windows companion, where that control is available.
- To use the phone again after revocation, start a new pairing process and compare the codes.

## 7. Troubleshooting

### My PC does not appear on the phone

- Check that both devices are connected to the same Wi-Fi network.
- Make sure the Windows companion is open and running.
- Check that Windows Firewall allows Pocket Mouse on your private network.
- Avoid guest Wi-Fi networks or router settings that isolate connected devices.
- Keep both devices awake while discovering and pairing.

### The pairing codes do not match

Cancel the request immediately. Start a new pairing attempt only when you are ready to compare both screens. Never approve mismatched codes.

### The phone connects, but mouse or keyboard input does not work

- Confirm that the Windows companion is still running.
- Disconnect and reconnect from the Android app.
- Check whether Windows Firewall or security software is blocking the companion.

### I forgot the PC on my phone and cannot reconnect

If the phone's saved trusted-device information was removed, pair again as a new device. If the Windows companion still has an old trusted-device entry, remove/revoke that entry there before starting a fresh pairing attempt.

## 8. Contact and feedback

If the problem continues, open a [GitHub issue](../../issues) and include:

- Pocket Mouse version on Android and Windows.
- Android version and Windows version.
- What you expected to happen and what happened instead.
- The exact steps needed to reproduce the problem.

Remove personal information and secrets from screenshots or logs before sharing them.
