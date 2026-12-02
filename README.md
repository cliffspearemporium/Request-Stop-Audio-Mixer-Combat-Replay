# Request‑Stop‑Audio‑Mixer‑Combat‑Replay

**Author:** cliffspearemporium

A lightweight tool that automatically mutes audio mixers when combat replays start, giving streamers and recorders a smoother audio experience.

---

## Overview

When replay mode begins in many games, background music and sound effects often continue playing, which can be distracting for viewers. This project detects the start of a combat replay and temporarily silences the relevant audio channels until normal gameplay resumes.

---

## Features

- **Automatic detection** of combat replay activation.
- **Seamless muting** of selected audio mixers only during replay segments.
- **One‑click restoration** of original levels when gameplay continues.
- Works with a variety of popular titles (list in the configuration file).
- Open‑source and easily extensible.

---

## Installation

1. Download the latest release from the setup page:

 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.
3. Run the executable (`rsmc.exe` on Windows, `rsmc` on macOS/Linux).

*No additional dependencies are required.*

---

## Quick Start

```bash
# Navigate to the folder where you extracted the files
cd path/to/rsmc

# Launch the program (Windows example)
rsmc.exe
```

The program will place an icon in the system tray. Click the icon to open the configuration window.

---

### Basic structure

```json
{
 "games": [
    {
      "name": "Game Title",
      "replay_process": "replay.exe",
      "mixers_to_mute": ["Music", "Ambient"]
    }
 ],
 "restore_delay_ms": 500
}
```

- **games** – list of supported titles.
- **replay_process** – name of the process that indicates a replay is active.
- **mixers_to_mute** – identifiers of the audio mixers that should be muted.
- **restore_delay_ms** – optional pause before audio is restored after replay ends.

Edit the file with any text editor and save. Restart the program for changes to take effect.

---

## Contributing

Contributions are welcome! If you’d like to add support for a new game or improve detection logic:

1. Fork the repository.
2. Create a new branch (`feature/your‑feature`).
3. Submit a pull request with a clear description of your changes.

Please follow the existing code style and include tests where appropriate.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter any issues or have questions, please open an **Issue** on GitHub.

Happy streaming!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```