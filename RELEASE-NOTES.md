# Sakura v3.0

**Final release • 13 December 2026**

Already using an earlier 3.0 build? Download your edition below and install it over the same edition. The public version is still 3.0.0, so a version check will not prompt you to replace another 3.0.0 build. Back up your settings and models first.

**Security notice for macOS and Linux users.** Discard the previous Desktop Backend ZIP. It included local user data and a shared phone-link key. If you extracted it, stop Sakura, remove the old phone-link.key, phone-link.crt and phone-link-id.txt from the extracted Sakura folder, and pair your devices again after restarting. Replacing the ZIP alone does not remove those files. Use a fresh backend folder and import only your own data.

## Final changes

- Updated Companion and VTuber controls, desktop avatar activities, group chat and model handling.
- Improved tracking, recording and Live2D rendering.
- Added GitHub update checks across desktop and mobile platforms.
- Replaced the desktop backend archive with a clean package.
- Kept Android package compatibility and raised its build code to 6. The iOS IPA is unsigned and requires signing before installation.


Sakura 3.0 adds live screen translation — the thing Google Translate's image mode does, but reading the screen as it changes instead of one screenshot at a time.

## Live reader

- **Translate what is on screen, frame by frame.** Point the reader at a manga page, a game, or any window; bubbles are grouped and translated as they change, not per screenshot.
- **Bubble-aware OCR.** Nearby text blocks are merged into one bubble before translation, so a wrapped line arrives as one sentence instead of three fragments.
- **Nothing is written to disk.** Frames, crops and translations live in RAM only and are dropped when the reader stops. No screenshots, no temp files, no local translation history.
- **It only reads the region you pick**, so the vision model is never handed a full desktop.

## Companion UI

- Compact layout rebuilt for phone-width windows: the dock, footer and quick controls are finger-sized instead of mouse-sized, and the panel no longer shrinks to half scale below 760 px.
- The footer stacks its status pill above the mode switches in narrow windows instead of truncating it.

## Fixes

- Oversized frames and images are rejected instead of decoded (frame byte, edge and payload limits).
- Whitespace jitter in OCR output no longer forces a fresh translation for the same line.
- The reader is reachable from the phone relay over the paired connection.
