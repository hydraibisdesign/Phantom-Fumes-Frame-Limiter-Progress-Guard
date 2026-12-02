# Phantom‑Fumes‑Frame‑Limiter‑Progress‑Guard

**Author:** hydraibisdesign

**Domain:** game‑utility

---

## Overview

Phantom‑Fumes‑Frame‑Limiter‑Progress‑Guard is an open‑source tool designed for the game *Phantom Fumes*. It helps you keep the frame rate within a defined range and provides real‑time progress monitoring, resulting in a smoother and more stable gaming experience across platforms.

---

## Features

- **Frame rate control** – Set minimum and maximum FPS limits to prevent spikes or drops.
- **Progress tracking** – Visual feedback on loading and in‑game milestones.
- **Cross‑platform** – Works on Windows, macOS, and Linux.
- **Command‑line interface** – Easy integration into scripts or launchers.
- **Lightweight** – Minimal impact on system resources.
- **Open source** – Fully transparent code under the MIT license.

---

## Installation

1. Download the latest release from the setup page:

 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.
3. (Optional) Add the folder to your system PATH for easy CLI access.

---

## Usage

```bash
# Show help
pf-fplpg --help

# Limit FPS to a range of 30‑60
pf-fplpg --min-fps 30 --max-fps 60

# Enable progress monitor with custom overlay size
pf-fplpg --progress --overlay-size 400x200
```

### Configuration

You can create a `config.toml` file in the same directory as the executable to store your preferred settings:

```toml
# config.toml
min_fps = 30
max_fps = 60
progress = true
overlay_width = 400
overlay_height = 200
```

The program automatically reads this file on start‑up, allowing you to launch it without command‑line arguments.

---

## Building from Source

```bash
# Clone the repository
git clone https://github.com/hydraibisdesign/Phantom-Fumes-Frame-Limiter-Progress-Guard.git
cd Phantom-Fumes-Frame-Limiter-Progress-Guard

# Build (requires Rust toolchain)
cargo build --release
```

The compiled binary will be located at `target/release/pf-fplpg`.

---

## Contributing

Contributions are welcome! Please:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the improvement.

See the `CONTRIBUTING.md` file for detailed guidelines.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter any issues or have questions, feel free to open an **Issue** on GitHub.

---

*Enjoy smoother gameplay with Phantom‑Fumes‑Frame‑Limiter‑Progress‑Guard!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```