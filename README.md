# OMP MusicPlayer

A single-file web music player with built-in vocal/instrumental stem separation. Runs in the browser — no installation required.

## Live Demo

https://weih64701.github.io/linomp/

## Features

- Online music search & playback, playlist management
- Vocal / instrumental stem separation
- Equalizer, preset sound effects, spatial audio
- Playback speed, pitch shift, sleep timer
- Vinyl mode, immersive mode and other visual themes

## What's New in v6.5.0 Beta9

- **Stepless playback speed** — Rebuilt speed panel with continuous 0.1x–5.0x adjustment, preset steps, slider drag, scroll wheel and arrow-key control; double-click the readout to reset to 1x. Speed control is disabled when bypass audio is on.
- **Multi-interface search** — Search across the sample library, tutorial, changelog and play history, with instant filtering, multi-keyword support and empty-result hints; matched keywords are highlighted and results fade in one by one.
- **Online sample library** — A built-in sample library under "Import online songs" with 10 sample tracks searchable by title, artist or album; click to play or add to the play-next queue, with more tracks to be added over time.
- **Vinyl-mode tonearm** — A tonearm in the top-left of vinyl mode that auto lowers on play and lifts on pause; it follows the theme color and darkens in dark mode, with added record grooves, inner ring and center cutout details.

## Version

v6.5.0 Beta9

Last updated: 2026-12-29

## Download the App (Installer Package)

A standalone installer package is provided alongside the web version and distributed through Releases.

1. Open the Releases page: https://github.com/weih64701/linomp/releases
2. Open the latest release and scroll down to the **Assets** section.
3. Pick the package for your platform:
   - **Android**: download the `.APK` file, then install it on your device.
   - **Windows x64**: download the `.zip` file, extract it, and run the application inside the folder.
4. Optional: verify the SHA-256 checksum shown next to each asset before installing.

The installer package is attached as a Release asset; it is not a plain file in the repository root.

## About the Version Number

The `v3.1.6` tag on a Release refers only to the standalone installer package (the Android APK and the Windows x64 zip). It is independent of the web app version. The web app is versioned separately (currently `v6.5.0 Beta9`), so the installer version and the web app version do not correspond to each other.

## Notes

- `index.html` in the repository root is the complete offline single-file app; download it and open it directly in a browser.
- Online music sources and cloud playlist sync require a network connection; local features work offline.
