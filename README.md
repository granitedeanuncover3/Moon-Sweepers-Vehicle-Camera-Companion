# Moon‑Sweepers Vehicle Camera Companion
**Author:** granitedeanuncover3

## Overview
Moon‑Sweepers Vehicle Camera Companion is an open‑source helper for players of *Moon Sweepers*. It provides a live view of the vehicle’s camera and simple on‑screen controls, making it easier to navigate and enjoy the game.

## Features

- **Real‑time video feed** from the in‑game vehicle camera.
- **Basic control overlay** (pan, tilt, zoom) that can be toggled on or off.
- **Cross‑platform** support for Windows, macOS and Linux.
- **Lightweight overlay** that runs alongside the game without affecting performance.
- **Configurable hotkeys** and UI appearance through a simple settings file.

## Installation

1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.

3. Run `MoonSweepersCamCompanion.exe` (or the appropriate binary for your OS).

## Usage

| Action | Default Hotkey |
|--------|----------------|
| Show/Hide overlay | **F9** |
| Pan left | **←** |
| Pan right | **→** |
| Tilt up | **↑** |
| Tilt down | **↓** |
| Zoom in | **+** |
| Zoom out | **‑** |

- The overlay appears in the corner of the screen; you can drag it to reposition.
- Settings are stored in `config.json` located next to the executable. Edit this file to change hotkeys, overlay size, or color scheme.

## Building from Source

```bash
# Clone the repository
git clone https://github.com/yourusername/Moon-Sweepers-Vehicle-Camera-Companion.git
cd Moon-Sweepers-Vehicle-Camera-Companion

# Install dependencies (example for a .NET project)
dotnet restore

# Build
dotnet build -c Release
```

## Contributing

Contributions are welcome! Please fork the repository, make your changes, and submit a pull request. Follow these guidelines:

1. Keep code style consistent with the existing project.
2. Write clear commit messages.
3. Update documentation if you add new features.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

*Enjoy smoother driving in Moon Sweepers!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```