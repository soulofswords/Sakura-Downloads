# Sakura 3.1

## Windows standalone VTuber refresh · 26 December 2026

Close Sakura VTuber and reinstall the Windows VTuber package over your existing copy. This revision keeps the v3.1 version number. Companion and other platforms are unchanged in this refresh.

- Standalone starts in tracking mode without loading a chat model.
- PMX texture diagnostics recognize PNG shading maps stored as .spa or .sph files.
- Improved saves on redirected Windows profiles and updated the optional RVC dependency list.
- Updated the bundled PDF reader to 7.4.2 and removed the unused Pillow ImageMath component from the application and tracking runtimes.

## Windows Companion backend refresh · 26 December 2026

Reinstall Windows Companion over your existing copy to get this revision. The version number is still 3.1.

- More reliable skill saves, including concurrent saves, and safer credential writes on redirected Windows profiles.
- The Agent catches more statements about work it has yet to do. Reinstalling an unchanged starter skill avoids an unnecessary rewrite.
- PMX texture diagnostics recognize PNG shading maps in .spa and .sph files and reject references outside the model folder.
- Updated the bundled PDF reader to 7.4.2, removed the unused Pillow ImageMath extension from the Windows runtimes and refreshed the optional RVC dependency list. Existing RVC environments are separate.

## Windows Companion chat update · 26 December 2026

- Switch from streaming to local AI through **Commands → AI setup and mode selection** without the incorrect tracking warning.
- Qwen3 local chat requests a separate spoken answer to prevent internal formatting instructions from appearing in replies.
- Local AI runs a short background warmup to reduce delays on the first message. Startup time still depends on hardware and model size.

To update an existing 3.1 installation, back up your settings and models, close Companion, download the new Windows Companion installer and install it in the same folder. The version number is unchanged. Standalone VTuber and the other platform downloads are unchanged in this refresh.

## Earlier Windows startup repair

If Companion or VTuber did not open, download the updated Windows installer below, close Sakura and install it in the same folder. Use the refreshed Start menu or desktop shortcut. Both shortcuts now launch Unity directly through a small helper. Setup checks two Unity startup files, and the helper explains how to repair missing or damaged startup files. The version stays at 3.1, so reinstall manually. Other platforms are unchanged.

Choose **Companion** for AI chat, voice and avatar tools, or **VTuber** for standalone tracking and streaming. Install each edition in its own folder. Close Sakura before upgrading. Back up your character library and settings first.

## Windows installer refresh

- Companion and VTuber now open the public model library without a login. Available Live2D and PMX packages download from Google Drive through Sakura. PMX migration is partial. Only verified linked packages are listed. For larger ZIPs, open [Downloads](https://soulofswords.github.io/Sakura-website/downloads.html) and choose **Download larger Live2D and PMX models** to review the Google Drive warning before downloading.
- Improved the Start menu shortcuts and startup window activation. Windows can still keep your current app in focus.
- Fixed loading PNG shading maps with alternate PMX file extensions.

Reinstall the Windows edition below to get this refresh if you already have 3.1. Other platform downloads are unchanged.

## Avatar rigs and conversion

- PMX physics repair now preserves recognized chest bones when the only issue is frequent motion or bending. The check still catches repeated invalid positions. To undo an older fix, open Model Settings → Bones, choose the affected bone and turn off Fix this bone.
- Automatic voice matching recognizes additional Japanese and English rig names. Select a voice manually if your avatar uses a different naming convention. This changes voice selection without rewriting your model.
- PMX → VRM → PMX conversion preserves rig metadata. When the signature and rest pose still match, Sakura can restore the original bone order, IK, rigid bodies and joints. Edited rigs or files stripped of metadata use an approximate conversion. See conversion-stats.json for the result.
- Improved PNG decoding and texture handling during import. Backups skip linked directories on Windows.

## Companion and studio

- Improved Companion idle motion, voice timing, model previews and slider layout.
- The comic reader redraws English overlays when you scroll back or capture resumes. Japanese recognition handles additional short sound effects and vertical lettering. Accuracy and speed depend on the page and your local setup. Optional recognition models are separate.
- Updated desktop automation tools and the packaged speech and reader workers.

## Other platforms

Android (`Mobile-Android-arm64.apk`), iPhone and iPad (`Mobile-iOS-unsigned.ipa`), macOS (`Companion-macOS-arm64.dmg`, `VTuber-macOS-arm64.dmg`), Linux (`Companion-Linux-x64.tar.gz`, `VTuber-Linux-x64.tar.gz`), and `Desktop-Backend.zip` are included in v3.1 (carried forward from v3.0). No personal character libraries or account settings are included.

**Security notice for macOS and Linux users.** Discard the previous Desktop Backend ZIP. It included local user data and a shared phone-link key. If you extracted it, stop Sakura, remove the old phone-link.key, phone-link.crt and phone-link-id.txt from the extracted Sakura folder, and pair your devices again after restarting. Replacing the ZIP alone does not remove those files. Use a fresh backend folder and import only your own data.
