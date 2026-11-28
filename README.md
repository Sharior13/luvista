<div align="center">

# Luvista Music Player

**Your music, your files.** A fast, offline desktop music player for Windows, built with C++, [Slint](https://slint.dev) and [miniaudio](https://miniaud.io).

![Luvista home screen](docs/screenshots/login.png)

</div>

---

## About

Luvista plays the songs you have already downloaded to your computer. Point it at your music folders once and your library stays organised: songs, albums, artists, favorites, playlists and even your own microphone recordings, all in one place. There are no accounts to sign up for online and no streaming. Everything is stored locally.

## Screenshots

| Home | Songs |
| :---: | :---: |
| ![Home](docs/screenshots/home.png) | ![Songs](docs/screenshots/songs.png) |
| **Albums** | **Artists** |
| ![Albums](docs/screenshots/albums.png) | ![Artists](docs/screenshots/artists.png) |
| **Playlist** | **Queue and lyrics** |
| ![Playlist](docs/screenshots/playlist.png) | ![Queue and lyrics](docs/screenshots/queue-lyrics.png) |
| **Recorder** | **Profile** |
| ![Recorder](docs/screenshots/recorder.png) | ![Profile](docs/screenshots/profile.png) |
| **Settings** | **Sign in** |
| ![Settings](docs/screenshots/settings.png) | ![Sign in](docs/screenshots/login.png) |


## Features

### Library
- Scans your Music folder on first start, and you can add or remove extra music folders in **Settings**
- **Home** with Recent Activity, Most Played and Recently Added
- **Songs**, **Albums**, **Artists**, **Favorites**, **Playlists** and **Recordings** pages
- Album art read from the song files, with a gradient fallback when there is none
- Click any artist or album name to jump straight to its page
- Search, sort options, multi-select and lazy loading for large libraries
- Remove songs from the library without deleting the files. Removed songs stay removed after rescans, and a **Removed songs** manager in Settings can bring them back

### Playback
- Play queue with shuffle and repeat modes
- Queue panel and a synced lyrics panel (reads `.lrc` files next to the song)
- Volume, seek, mute and fullscreen controls
- Full keyboard control (see [Keyboard shortcuts](#keyboard-shortcuts))

### Playlists
- Create, name and rename playlists
- Add songs from the "..." menu on every song row

### Recorder
- Record from your microphone with a live level meter
- Recordings are saved as MP3 (mono, 44.1 kHz, 128 kbps) using the built-in [shine](https://github.com/toots/shine) encoder, so no ffmpeg is needed for recording
- Name your recordings, and find them on the Recordings page

### Profiles
- Local profiles with a profile picture, each with its own favorites, recent activity, playlists, play counts, recordings and settings
- Passwords are never stored. Only a salted PBKDF2-HMAC-SHA256 fingerprint is kept
- **Guest mode** for a throw-away session
- Reopen the last used profile on launch (can be switched off in Settings)
- Profile page with your Most Played songs and Top Artist

### Settings
Account, Language, Autoplay, Removed songs, Open last profile, Themes, Music folders, and a keyboard shortcuts reference.

> Language and Theme currently offer a single option each (English and Default).

## Supported audio formats

| Format | Notes |
| --- | --- |
| `mp3`, `wav`, `flac` | Played directly by miniaudio |
| `m4a` | Played directly, decoded by Windows |
| `aif`, `aiff` | Converted once to FLAC with [ffmpeg](https://ffmpeg.org) (it must be on your `PATH` or next to the app), then played |

## Keyboard shortcuts

Shortcuts work when no text box has the keyboard and no dialog is open.

| Key | Action |
| --- | --- |
| `Space` | Play / pause |
| `N` / `B` | Next / previous song |
| `Left` / `Right` | Back / forward 5 seconds |
| `Up` / `Down` | Volume up / down |
| `M` | Mute |
| `S` | Shuffle |
| `R` | Repeat |
| `L` | Toggle lyrics |
| `Q` | Toggle queue |
| `F` or `F11` | Fullscreen |
| `Esc` | Close dialog, leave fullscreen or leave select mode |

## Tech stack

| Area | Technology |
| --- | --- |
| Language | C++20 (plus C for the shine encoder) |
| UI | [Slint](https://slint.dev) 1.18.1 (prebuilt C++ package, no Rust needed) |
| Audio playback and capture | [miniaudio](https://miniaud.io) |
| MP3 encoding | [shine](https://github.com/toots/shine) |
| Build system | CMake 3.21+ with Ninja |
| Platform | Windows (MSVC) |

## Project structure

```
luvista/
├── external/
│   ├── miniaudio/        # miniaudio (single header)
│   ├── shine/            # MP3 encoder used by the recorder
│   └── slint/            # Prebuilt Slint C++ package (headers, compiler, DLL)
├── src/
│   ├── main.cpp          # Wires everything together
│   ├── audio/            # Playback, recording, format import, cover art, m4a decoding
│   ├── core/             # Rules: library, queue, playlists, profiles, settings, lyrics
│   └── app/              # UI bridge: connects the screens to core and audio
├── ui/
│   ├── app.slint         # Root window and global keyboard handling
│   ├── views/            # Pages (home, songs, albums, artists, settings, ...)
│   ├── components/       # Reusable widgets (player bar, song row, dialogs, ...)
│   └── icons/            # SVG icons
├── docs/screenshots/     # README images
├── CMakeLists.txt
├── CMakePresets.json
└── LICENSE.txt
```

### Architecture

Luvista keeps a clear separation of concerns:

- **UI** (`ui/`) shows things and reports what the user did
- **Bridge** (`src/app/`) translates between the Slint UI and the backend
- **Core** (`src/core/`) owns the logic: library, play queue, playlists, profiles, settings
- **Audio** (`src/audio/`) plays and records sound

`main.cpp` is the only place where these parts are put together.

## Getting started

### Prerequisites

- Windows 10 or later
- Visual Studio 2026 (or a recent Visual Studio) with the **Desktop development with C++** workload
- CMake and Ninja (both are included with that workload)

The Slint package is already included in `external/slint`, so there is nothing extra to download.

### Build and run

1. Clone the repository:
   ```bash
   git clone https://github.com/Sharior13/luvista.git
   ```
2. In Visual Studio choose **File → Open → Folder** and select the `luvista` folder. CMake configures automatically using `CMakePresets.json`.
3. Pick the **x64 Debug** or **x64 Release** configuration, select the `music_player` target and press **F5**.

Or from a *x64 Native Tools Command Prompt for VS*:

```bash
cmake --preset x64-release
cmake --build out/build/x64-release
out\build\x64-release\music_player.exe
```

The build copies `slint_cpp.dll` next to the executable automatically.

### Where Luvista stores data

Everything lives in `C:\Users\<you>\AppData\Local\Luvista`: the song index, music folders list, one folder per profile (favorites, recent activity, playlists, play counts, settings and recordings) and extracted album covers. Your music files are never modified or moved.

## Contributing

Issues and pull requests are welcome. Please keep to the architecture above: screens in `ui/`, translation in `src/app/`, logic in `src/core/`.

## License

Released under the [MIT License](LICENSE.txt). Third-party code keeps its own licenses: Slint, miniaudio and shine (see `external/shine/COPYING`).

## Acknowledgements

- [Slint](https://slint.dev) for the UI toolkit
- [miniaudio](https://miniaud.io) by David Reid for audio playback and capture
- [shine](https://github.com/toots/shine) for the fixed-point MP3 encoder
