# Installation and updates

## Requirements

The first beta supports 64-bit Windows. It does not require Node.js, FFmpeg,
Docker, a web browser, or command-line setup. FFmpeg, FFprobe, fonts, and native
runtime components are included in the download.

## Choose a download

Open [Releases](https://github.com/ariusalipour/stage-visuals/releases) and select:

- **Setup EXE** for a normal per-user installation with desktop and Start menu shortcuts.
- **Portable ZIP** if you prefer to extract the app and run `Stage Visuals.exe` directly.
- **SHA256SUMS** to verify that the download arrived unchanged.

The current filenames include the version, Windows architecture, and package type.
GitHub's automatic **Source code** archives are documentation only and are not the app.

## Verify the download

In PowerShell, run this from the folder containing the download:

```powershell
Get-FileHash .\Stage-Visuals-0.1.0-beta.1-windows-x64.exe -Algorithm SHA256
```

Compare the displayed hash with the matching line in
`SHA256SUMS-win32-x64.txt`. Do not use a package if the values differ.

## Install

For the Setup EXE, open it, choose the install location, and complete setup. For
the portable package, extract the entire ZIP before opening the executable; do
not run the app from inside the compressed folder.

The beta is not code-signed, so Microsoft Defender SmartScreen may show an
**Unknown publisher** warning. Confirm that the file came from the official
Stage Visuals release and that its checksum matches. Do not disable Windows
security features globally.

## Update

There is no automatic updater in this beta. Quit Stage Visuals, download the
newer official package, verify its checksum, and install it over the existing
copy. Projects and preferences live outside the installation and should remain
available. Back up your data before an important update; see [[Data and Backups]].

## Uninstall

- Setup version: **Windows Settings → Apps → Installed apps → Stage Visuals → Uninstall**.
- Portable version: quit the app and delete the extracted application folder.

Uninstall removes the application and bundled tools but intentionally preserves
projects, imported media, renders, and preferences in your application-data folder.
