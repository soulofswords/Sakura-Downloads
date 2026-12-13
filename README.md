# Sakura — official downloads

[Sakura v3.0](https://github.com/soulofswords/Sakura-Downloads/releases/tag/v3.0) is the final release. Choose Companion for AI chat or VTuber for standalone avatar tracking and streaming.

## Downloads

| Platform | Companion | VTuber |
| --- | --- | --- |
| Windows x64 | [Companion](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.0/Sakura-v3.0-Companion-Setup-Windows-x64.exe) | [VTuber](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.0/Sakura-v3.0-VTuber-Setup-Windows-x64.exe) |
| macOS Apple silicon | [Companion](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.0/Sakura-v3.0-Companion-macOS-arm64.dmg) | [VTuber](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.0/Sakura-v3.0-VTuber-macOS-arm64.dmg) |
| Linux x64 | [Companion](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.0/Sakura-v3.0-Companion-Linux-x64.tar.gz) | [VTuber](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.0/Sakura-v3.0-VTuber-Linux-x64.tar.gz) |

- [Android ARM64 APK](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.0/Sakura-v3.0-Mobile-Android-arm64.apk)
- iPhone and iPad • [unsigned IPA](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.0/Sakura-v3.0-Mobile-iOS-unsigned.ipa) or [Xcode project](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.0/Sakura-v3.0-Mobile-iOS-Xcode-Export.zip). Both need signing.
- [Desktop backend for macOS and Linux](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.0/Sakura-v3.0-Desktop-Backend.zip) • follow the included README.
- [SHA-256 checksums](https://github.com/soulofswords/Sakura-Downloads/releases/download/v3.0/SHA256SUMS.txt) and [release notes](RELEASE-NOTES.md)

Already using an earlier 3.0 build? Download your edition below and install it over the same edition. The public version is still 3.0.0, so a version check will not prompt you to replace another 3.0.0 build. Back up your settings and models first.

**Security notice for macOS and Linux users.** Discard the previous Desktop Backend ZIP. It included local user data and a shared phone-link key. If you extracted it, stop Sakura, remove the old phone-link.key, phone-link.crt and phone-link-id.txt from the extracted Sakura folder, and pair your devices again after restarting. Replacing the ZIP alone does not remove those files. Use a fresh backend folder and import only your own data.

Windows installers are unsigned. Android requires an ARM64 device running Android 9 or later and uses the existing debug signing certificate.

## Guides and support


[The illustrated guides](https://github.com/soulofswords/Sakura-Downloads/releases/tag/v1.0.2) cover earlier builds. The current release notes cover the Unity update.

Report reproducible issues through [GitHub Issues](https://github.com/soulofswords/Sakura-Downloads/issues) or [Discord](https://discord.gg/kgxeMRFWDw). Include the edition, version, hardware, model format and reproduction steps. Review logs before sharing; never post account tokens or passwords.

This repository contains downloads and documentation. The Unity project lives in [Sakura-Unity](https://github.com/soulofswords/Sakura-Unity).
