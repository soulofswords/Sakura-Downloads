# Sakura — official downloads

[Sakura v3.2](https://github.com/soulofswords/Sakura-Downloads/releases/tag/v3.2) is the current release. Choose Companion for AI chat or VTuber for standalone avatar tracking and streaming.

## Downloads

| Platform | Companion | VTuber |
| --- | --- | --- |
| Windows x64 | [Companion](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.2/Sakura-v3.2-Companion-Setup-Windows-x64.exe) | [VTuber](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.2/Sakura-v3.2-VTuber-Setup-Windows-x64.exe) |
| macOS Apple silicon | [Companion](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.2/Sakura-v3.2-Companion-macOS-arm64.dmg) | [VTuber](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.2/Sakura-v3.2-VTuber-macOS-arm64.dmg) |
| Linux x64 | [Companion](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.2/Sakura-v3.2-Companion-Linux-x64.tar.gz) | [VTuber](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.2/Sakura-v3.2-VTuber-Linux-x64.tar.gz) |

- [Android ARM64 APK](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.2/Sakura-v3.2-Mobile-Android-arm64.apk)
- iPhone and iPad • [Unsigned IPA](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.2/Sakura-v3.2-Mobile-iOS-unsigned.ipa). Signing (for example with AltStore) is required.
- [Desktop backend for Linux](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.2/Sakura-v3.2-Desktop-Backend.zip) • follow the included README.
- [SHA-256 checksums](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.2/SHA256SUMS.txt) and [release notes](RELEASE-NOTES.md)

Back up your settings and models, close Sakura and install the matching Windows edition in its existing folder. For older laptops, choose **Models → Mascots → Sakura Lite**. Android ships with Lite. All listed downloads are now on the [v3.2 release](https://github.com/soulofswords/Sakura-Downloads/releases/tag/v3.2).

**Security notice for macOS and Linux users.** Discard any old Desktop Backend ZIP containing phone-link keys. If you extracted it, stop Sakura, remove the old phone-link.key, phone-link.crt and phone-link-id.txt from the extracted Sakura folder, and pair your devices again after restarting. Replacing the ZIP alone does not remove those files. Use a fresh backend folder and import only your own data.

Windows installers are unsigned. Android requires an ARM64 device running Android 9 or later and uses the existing debug signing certificate. macOS DMGs are for Apple silicon and are ad-hoc signed, not notarized (if macOS blocks opening, allow Sakura in System Settings → Privacy & Security). The iOS IPA is unsigned for sideloading with a signer such as AltStore.

- [Desktop backend for macOS and Linux](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.2/Sakura-v3.2-Desktop-Backend.zip) (shared archive for both platforms)

## Guides and support


[The illustrated guides](https://github.com/soulofswords/Sakura-Downloads/releases/tag/v1.0.2) cover earlier builds. The current release notes cover the Unity update.

Report reproducible issues through [GitHub Issues](https://github.com/soulofswords/Sakura-Downloads/issues) or [Discord](https://discord.gg/kgxeMRFWDw). Include the edition, version, hardware, model format and reproduction steps. Review logs before sharing; never post account tokens or passwords.

This repository contains downloads and documentation. The [backend](https://github.com/soulofswords/Sakura) and Unity client are public. Find the Unity project in [Sakura-Unity](https://github.com/soulofswords/Sakura-Unity).
