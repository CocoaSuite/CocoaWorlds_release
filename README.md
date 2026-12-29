# CocoaWorlds

CocoaWorlds is a desktop 3D game engine and editor. This repository hosts Windows x64 releases.

## Install

1. Open the [latest release](https://github.com/CocoaSuite/CocoaWorlds_release/releases/latest).
2. Download the ZIP ending in **overhaul.zip**. Extract the entire archive into a new folder.
3. Run **CocoaWorlds.exe**. Keep the other files beside it.

## Update

Open a project and choose **Help → Check for updates**. The editor checks the latest stable GitHub release and verifies the download against its SHA-256 digest.

- **Incremental** downloads the editor, player and bundled samples. It reuses your installed Electron runtime when its version matches. The incremental ZIP cannot run by itself.
- **Overhaul** includes a complete runtime. Use this for a first install, runtime changes or a fresh copy.

The updater creates a separate copy in Downloads and shows you its executable. Save your work and close the old editor before starting the new one. Update any shortcuts you use. Keep projects outside the installation folder and back them up before opening them in a newer version.

For manual verification, compare the output of PowerShell `Get-FileHash .\filename.zip -Algorithm SHA256` with the corresponding entry in SHA256SUMS.txt.
