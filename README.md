# LiveDesk 3.9.0

**Your desktop, alive.** Animated video wallpapers for Windows 10 / 11 (64-bit).

LiveDesk.AI plays any video on loop as your desktop background, behind your icons — with a saved library so every wallpaper you add is ready to reuse.

## Download

**[LiveDesk 3.9.0](https://github.com/mrcameron424-cloud/livedesk-ai/releases/download/v3.9.0/LiveDesk-3.9.0-Setup.exe)** - run `LiveDesk-3.9.0-Setup.exe` to install. No account.

> The app is not code-signed yet, so Windows SmartScreen may warn you. Click **More info → Run anyway** if you trust where you got it.

## Features

- **1 · Add a video** — pick a file or drag & drop; it saves to your library and applies instantly
- **2 · Your library** — every video you add is saved (`%APPDATA%\LiveDeskAI\Library`), searchable, double-click to re-apply, delete when done
- **3 · Playback** — pause/resume, mute/unmute (muted by default), remove wallpaper
- **Start with Windows** — restores your wallpaper at sign-in
- **Update bar** — checks for new versions on launch and shows an "Update available" bar with a Download button when one is pushed
- Best formats: MP4 (H.264), WMV, AVI

## How updates work

On launch, LiveDesk.AI fetches [`updates.json`](updates.json) from this repo. If the version there is newer than the installed app, the update bar appears and **Download Update** grabs the new zip. Your library and settings carry over between versions.

To push an update: upload the new `LiveDesk.AI-x.y.z.zip` to this repo and bump `version`, `download_url`, and `notes` in `updates.json`.

## Building from source

Source is in [`src/`](src/) (C++ / Win32 / Media Foundation). Build with MinGW-w64:

- Windows: `build.bat`
- Linux cross-compile: `./build.sh`
