<h1 align="center">Aura Video Editor - Multilayer Timeline Editor for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-2563eb?style=flat" alt="Release 2026"></p>

<p align="center"><i>Aura Video Editor - video editing software, 4K export, GPU rendering, audio sync</i></p>

<p align="center"><img src="./assets/cover.png" alt="Aura Video Editor on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🛠️ Setup Button</h2>

<p align="center">
  <a href="https://hrogers1989.github.io/aura-video-editor/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added proxy media generation in the Project Settings dialog so 4K and 6K source clips scrub at full speed on laptops with integrated graphics.
* Fixed an audio drift bug where clips longer than 40 minutes lost sync against the timeline after a GPU-accelerated render.
* Improved timeline rendering through the DirectX 12 compute path, cutting export time on H.265 4K projects by roughly 18 percent on mid-range GPUs.
* Added support for importing ProRes 422 and DNxHR files directly into the media bin without a transcode step.
* Removed the legacy 32-bit render worker, which was unused since the 2025.9 release and caused slow startup on some machines.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 2026.4 | 2026-04-14 | Proxy media generation, ProRes 422 import, faster H.265 export |
| 2026.3 | 2026-03-03 | Nested sequence compositing, keyframe curve editor, crash fixes |
| 2026.2 | 2026-02-10 | Waveform-based audio sync, 6K timeline support, color panel redesign |
| 2026.1 | 2026-01-20 | GPU decode for H.264, project autosave every 90 seconds |
| 2025.9 | 2025-11-18 | Timeline track grouping, subtitle SRT export, UI scaling fixes |

## Core features
​
* Multilayer timeline compositing with blend modes, masks, and nested sequences.
* 4K and 6K export to H.264, H.265, and ProRes using GPU-accelerated encoding.
* Built-in audio syncing that aligns external recorder tracks to camera audio by waveform.
* DirectX 12 and CUDA render pipelines with a fallback CPU path for unsupported hardware.
* Per-clip color controls, LUT loading, and scopes view in the color panel.
* Media bin with proxy generation, tagging, and smart folders across projects.
* Keyframable transform, opacity, and effect parameters with a curve editor.
* Autosave, project version backup, and recovery of unsaved timelines after a crash.

## Migration from previous versions
​
Version 2026.4 changes the project file format to `.aurav2`, and projects saved in the older `.aurav1` format open in read-only mode until you convert them. The render worker settings moved from the global preferences window into each project's Project Settings dialog, so any custom worker count set in 2025.9 does not carry over automatically. The legacy 32-bit render worker is gone, and the Preferences menu no longer lists it.

Before upgrading, copy your `Documents\Aura Projects` folder to a backup location and export your Preferences profile from File, Export Settings. Install 2026.4 over the existing version, then confirm the import dialog that prompts for the exported preferences file. Open each older project once, choose File, Convert to 2026 Format, and verify the timeline before deleting the `.aurav1` originals.

## FAQ

### Does Aura Video Editor require a dedicated GPU to export 4K?

No, but export speed depends on hardware. DirectX 12 or CUDA capable cards are used automatically; without one, exports run on the CPU and take longer.

### Can I open a project saved in the 2026.1 release in an older version?

No. The `.aurav2` format is not downward compatible. Keep a copy of the `.aurav1` file if you need to reopen the project in an older release.

### Where does Aura Video Editor store proxy files and render caches?

Proxy files live in the project folder under `\Proxies`, and render caches are written to `%LOCALAPPDATA%\Aura\Cache`. Both can be relocated in the Project Settings dialog.

### Does the built-in audio sync work with multiple external recorders in one timeline?

Yes. You can align several audio clips to a single camera reference track, and each alignment can be re-run or discarded from the Audio Sync panel.

## Notes

Aura Video Editor is a product of Aura Labs. Windows and DirectX are trademarks of Microsoft Corporation. H.264 and H.265 codec licensing is handled by their respective patent pools; sample footage and LUT packs are provided under their own terms.

<!-- m:8d346a9fe7 -->

