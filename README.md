# Aurora 4X on Apple Silicon

[Русский](README.ru.md)

An **unofficial, experimental macOS compatibility launcher** for the original Aurora 4X C# 3.3.1. The original managed game executable runs on an ARM64 Mono runtime. The launcher provides a Cocoa window, tabs, movable/resizable secondary windows, and trackpad input. It uses a private X11 framebuffer for Windows Forms; there is no Wine, Rosetta, Windows VM, or game executable patch.

![Aurora compatibility launcher icon](Aurora-icon.png)

**This is a source-only technical preview, not an official port or a guarantee of full game compatibility.** The repository contains our launcher, compatibility patches and build scripts only. It does not contain the game executable, game database, original artworks, or game saves.

## Installation

### 1. Download the original game

Get **Aurora 4X 3.3.1** from the developer's [official installation post](https://aurora4x.com/t/full-installation-v3-3-1/9). Extract the complete archive to a folder, leaving `Aurora.exe`, `AuroraDB.db`, and the resource directories together. Do not run Windows installers or executable files from unknown sources.

### 2. Install build prerequisites

- Apple Silicon Mac, macOS with the command-line developer tools (`xcode-select --install`).
- [Homebrew for Apple Silicon](https://brew.sh/), installed in `/opt/homebrew`.
- [XQuartz](https://www.xquartz.org/) installed from its official site (tested with 2.8.8).
- [.NET SDK](https://dotnet.microsoft.com/download) available as `dotnet` for NuGet signature verification.
- Mono **6.14.1**, plus graphics development dependencies. The current build is pinned to this Mono version; if your package manager has a different release, do not bypass the version check.

```sh
brew install mono pkgconf cairo pango glib libpng jpeg-turbo libtiff giflib libexif freetype fontconfig libx11
```

### 3. Build and install

Download the [complete source archive](aurora4x-macos-source.zip), extract it to a new folder, then open a terminal in that extracted folder and run:

```sh
bash setup.sh
```

The installer downloads pinned upstream sources and signed NuGet packages, checks their hashes and signatures, builds the local compatibility libraries, and installs `~/Applications/Aurora.app`. No administrative privileges are requested by the installer itself. Existing installations are not overwritten.

Open **Aurora** in Applications. On the first launch, drag your extracted game folder into the import window or click **Choose folder**. Once validation and copying finish, close and reopen Aurora. Importing again later retains the old game directories as local backups.

Alternatively, provide a game folder when building:

```sh
bash setup.sh --game-folder "/path/to/extracted/Aurora"
```

Use the **Game folder** button to import a different copy after installation. Keep your original archive and regularly back up active games separately.

## Controls

- The map fills the Mac window. New game windows appear over the map as tabs.
- Use a tab to switch windows, drag the window title bar to reposition, and use the lower-right corner to resize where the form permits it.
- Close a window with its own close button or the tab's close button.
- Use the mouse wheel or a two-finger scroll over the map to zoom. Pinch input is also mapped to wheel steps.
- The green macOS window button enters full-screen mode.

## Compatibility and security

The launcher is deliberately restricted to the verified original 3.3.1 executable. It uses a private authenticated local display, disables TCP listening, and places the game process in a separate sandbox. The launcher checks read/write and network restrictions before each game startup and fails closed if those checks fail. It is not a general-purpose sandbox for arbitrary software.

Current testing covers startup, rendering the system map, ordinary UI windows, their move/resize and close operations, and independent import and window-manager tests. Extended gameplay, save/load across campaigns, every dialog, and every keyboard configuration have not been comprehensively tested. macOS compatibility issues should be reported to this repository, not to the original developer's Windows-only bug tracker.

The original game belongs to its respective developer; this project is not affiliated with or endorsed by them. See [Third-party notices](THIRD_PARTY.md) and [Testing](TESTING.md).
