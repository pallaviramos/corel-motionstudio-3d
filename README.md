<h1 align="center">Corel Motionstudio 3D - Animation and Title Authoring for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2b8a3e?style=flat" alt="Version 2026"></p>

<p align="center"><i>Corel Motionstudio 3D - extruded text, particle effects, title sequences, 3D animation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Corel Motionstudio 3D on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🧰 Download for Windows 10/11</h2>

<p align="center">
  <a href="https://pallaviramos.github.io/corel-motionstudio-3d/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a keyframe tangent editor under Animation > Ease Curve that lets extrusion depth and rotation tracks be reshaped by dragging handles directly on the timeline.
* Fixed a crash when exporting particle systems to MOV with alpha channel enabled and more than three emitters in the same scene.
* Improved preview playback in the project viewport by caching extrusion geometry per frame, reducing scrub lag on dense text scenes.
* Removed the legacy Realtime Preview toggle from the View menu, since the hardware compositor path is now always active on DirectX 11 GPUs.
* Updated the bundled MP4 encoder to a newer build, fixing audio drift on exports longer than ten minutes.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-10 | Ease curve editor, particle export fix, preview cache |
| 2026.1 | 2025-11-18 | Bevel profiles, text kerning controls, GPU compositor |
| 15.4.1 | 2025-08-05 | MOV alpha hotfix, font substitution fix |
| 15.4.0 | 2025-06-24 | Multi-emitter particles, timeline markers, MP4 encoder update |
| 15.3.2 | 2025-03-12 | Stability fixes, project recovery, DPI scaling correction |

## Core features

* Extrude text objects along a curve or custom path with adjustable depth, bevel, and face material.
* Build particle effects from preset emitters for sparks, smoke, and light bursts.
* Layer multiple title groups on a timeline with per-object opacity, position, and rotation tracks.
* Apply gradient and texture fills to extruded faces and sides independently.
* Preview animation in the viewport using GPU compositing on Windows 10 and 11.
* Export sequences to AVI, MOV, MP4, and PNG image series with alpha channel support.
* Save reusable title styles and emitter presets to the project library for reuse.
* Import EPS, WMF, and SVG artwork and convert outlines into editable 3D shapes.

## Migration from previous versions
​
Version 2026.2 reads project files saved in 15.x and 2026.1 without conversion, but projects created before 15.4.0 lose their Realtime Preview setting because that toggle was removed. Particle emitters saved with legacy mode enabled will open in standard mode, and custom ease curves authored in older versions are recalculated to the new tangent format on first save.

Before upgrading, copy your `%APPDATA%\Corel\MotionStudio3D` folder to a backup location. After installing 2026.2, use Preferences > Import Settings > Browse to point at the backed-up folder so that emitter presets, style libraries, and export profiles carry over. Projects left in the default Documents location require no action.

## FAQ

### Can I open a project saved in 15.3.2 after installing 2026.2?

Yes. Project files from 15.3.2 and later open directly. Only the legacy preview toggle is dropped, and a note appears in the project log.

### Where do custom particle emitters live on disk?

Emitters saved to the project library are stored under `%APPDATA%\Corel\MotionStudio3D\Emitters` as `.c3dem` files. Copy that folder to move presets between machines.

### Does exporting with alpha still require a specific codec?

Alpha export works with MOV using the QuickTime Animation codec and with PNG image series. MP4 export does not carry an alpha channel.

### How do I roll back to 15.4.1 if 2026.2 causes issues?

Uninstall 2026.2 from Apps & Features, run the 15.4.1 installer, then restore the `MotionStudio3D` folder from the backup made before upgrading.

## Notes

Corel Motionstudio 3D is a product of Corel Corporation. Windows is a trademark of Microsoft Corporation. Product names and version numbers referenced here belong to their respective owners.

<!-- m:5c709b236a -->
