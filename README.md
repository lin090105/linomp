# Lin OMP
A single-file web music player with built-in vocal/instrumental stem separation. Runs in the browser — no installation required.
## Live Demo
https://lin090105.github.io/linomp/
## Features
- Online music search & playback, playlist management
- Vocal / instrumental stem separation
- Equalizer, preset sound effects, spatial audio
- Playback speed, pitch shift, sleep timer
- Vinyl mode, immersive mode and other visual themes
## What's New in v6.5.0 Beta10
- **Animation & material polish** — Adapted and refined the animations and materials across every player screen for a smoother, more cohesive interaction.
- **Automatic language** — On first launch, the interface language is set automatically from the IP region: English overseas, Simplified Chinese in mainland China. This auto-detection runs only once; after a manual switch, your choice is kept and remembered.
- **Lyric font popup upgrade** — Added font search, and the font picker is now a standalone popup.
- **Tutorial & history entries** — Added dedicated entries for the tutorial and play history inside the player, so listening records and how-to guidance are easier to reach.
- **Lock screen timer reminder** — The mobile lock screen now shows a scheduled-close hint with the remaining minutes, and the exact close time once the timer ends.
- **New fonts** — Four new fonts: Yuji Boku, New Song, Pixel and Pop, covering brush calligraphy, Song serif, pixel and rounded handwriting styles.
- **Bug fix** — Fixed an issue where, when switching from a playing song to one that was still loading, the time display on both sides of the progress bar was not reset until the song finished loading.
- **Announcements & maintenance** — Added a notification center with announcement and maintenance notices, a main-screen banner, unread indicator, new-announcement alerts, manual refresh, and read/delete management; announcements are fetched automatically with Chinese and English support, and maintenance notices are shown inside the player.
## Version
v6.5.0 Beta10
Last updated: 2027-01-02
## Download the App (Installer Package)
A standalone installer package is provided alongside the web version and distributed through Releases.
1. Open the Releases page: https://github.com/lin090105/linomp/releases
2. Open the latest release and scroll down to the **Assets** section.
3. Pick the package for your platform:
   - **Android**: download the `.APK` file, then install it on your device.
   - **Windows x64**: download the `.zip` file, extract it, and run the application inside the folder. Note: the Windows x64 desktop package is currently only available in the v3.1.6 release.
4. Optional: verify the SHA-256 checksum shown next to each asset before installing.
The installer package is attached as a Release asset; it is not a plain file in the repository root.
## About the Version Number
The `3.x.x` tag on a Release refers only to the standalone installer package (the Android APK and the Windows x64 zip). It is independent of the web app version. The web app is versioned separately (currently `v6.5.0 Beta10`), so the installer version and the web app version do not correspond to each other.
## Notes
- `index.html` in the repository root is the complete offline single-file app; download it and open it directly in a browser.
- Online music sources and cloud playlist sync require a network connection; local features work offline.

