# Sakura 3.2

## Choosing an avatar

Open **Models → Mascots** in Companion or standalone VTuber on Windows or Linux. Choose **Sakura Lite** for a lower memory footprint on older laptops. The original Sakura uses 8K textures on supported desktops and falls back to 4K on constrained hardware. The desktop app remembers your choice.

Sakura Lite includes 1,114 meshes, five texture pages up to 2K, 117 expression entries and 49 motion entries. The optional reference wardrobe packs are separate. Android uses Lite by default.

## Companion

- Resize the chat window, copy the whole conversation and reopen saved history after restarting.
- Local chat now warms up through Ollama's chat interface. With automatic routing enabled, supported setups can keep a smaller Qwen model ready while ComfyUI renders.
- Agent mode adds connection settings and a media gallery. Image and video generation can use local ComfyUI workflows or a configured Gemini account. Cloud generation can incur provider charges.
- Live2D imports read matching VTube Studio profiles and expression files. Keep the model folder together when importing it.

## Installing and upgrading

- Back up custom models and settings, close Sakura, then install the matching Windows edition in its existing folder. Keep Companion and VTuber in separate folders.
- Windows installers are unsigned. Compare the SHA-256 digest with the published checksum list before installing.
- Android requires ARM64 and Android 9 or later. This preview uses the same Android debug signing certificate as the previous download.
- Linux x64 requires the matching Desktop Backend ZIP. Follow the README in the ZIP before starting the player.
- The previous macOS and iOS downloads remain on the [3.1 release](https://github.com/soulofswords/Sakura-Downloads/releases/tag/v3.1). They do not include these changes.


## Verification

The Unity Editor suite and targeted backend tests passed. The Windows packages were checked with isolated backend profiles. The Android signature and Linux archives were verified on Windows. Physical Android devices and a native Linux installation were not tested.

The dependency audit flagged Pillow 13.0.0 (CVE-2026-137940). The affected ImageMath files are excluded from the Windows packages. Python environments installed separately can still include this module.
