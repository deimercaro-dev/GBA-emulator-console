<img src="docs/capturas/social.png" alt="GBA Emulator Console. Game Boy Advance games on your desktop and in your browser." width="100%">

# GBA-emulator-console

A Game Boy Advance emulator written in Rust. It runs on Windows, on Linux and in the browser.

[![CI](https://github.com/deimercaro-dev/GBA-emulator-console/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/deimercaro-dev/GBA-emulator-console/actions/workflows/ci.yml)

[Open it in your browser](https://deimercaro-dev.github.io/GBA-emulator-console/) · [Download](https://github.com/deimercaro-dev/GBA-emulator-console/releases) · [Run it from the code](#run-it-from-the-code) · [How it works](#how-it-works) · [Documentation (Spanish)](#documentation) · [Leer en español](README.es.md)

![The game Symbol★Merged running in the emulator: a star walks, jumps and opens a door with a switch](docs/capturas/gameplay.webp)

<sub>Game: <a href="https://github.com/copyrat90/sym_merged">Symbol★Merged</a>, a free homebrew demo by Guyeon Yu. Its graphics are licensed under <a href="https://creativecommons.org/licenses/by-nc/4.0/">CC BY-NC 4.0</a>. It is not included in this repository.</sub>

> **Status.** Version 0.1.0 runs commercial and homebrew games; see the [test log (Spanish)](docs/PRUEBAS.md). Controllers haven't been tried with real hardware, and in-game saves still need testing with more games. The interface is in Spanish.

## What it does

- **Opens your games quickly.** Pick a folder and it becomes your library. You can also drag a file onto the window.
- **Plays your way.** Use the keyboard or a USB or Bluetooth controller, and change any button.
- **Saves at any moment.** Each game has four save slots, besides the save the game itself makes.
- **Adjusts the picture.** Scale, stretch, smooth, add scanlines, rotate or go full screen.
- **Needs no Nintendo BIOS.** It includes a free one from [Cult-of-GBA](https://github.com/Cult-of-GBA/BIOS).

| Home and library | Controls |
|---|---|
| ![Home screen with buttons to open a game, choose a folder and try the demo](docs/capturas/home.webp) | ![Settings window with the key for each button, over a running game](docs/capturas/settings.webp) |

## How it works

```mermaid
flowchart LR
    IN["Keyboard<br/>and controllers"] --> APP["gba-app<br/>window, library, settings"]
    APP -- "buttons" --> CORE["gba-core<br/>one frame at a time"]
    CORE -- "picture and sound" --> APP
    CORE --> UP["rustboyadvance-ng<br/>processor, graphics, audio"]
    APP --> DISK[("Saves<br/>disk or browser")]
```

- **The emulation core is an open source project.** This repository builds on [rustboyadvance-ng](https://github.com/michelhe/rustboyadvance-ng) by Michel Heily, kept in `vendor/` with its fixes and changes [documented one by one (Spanish)](vendor/rustboyadvance-ng/PARCHES.md).
- **The app never touches that core directly.** It talks to `gba-core`, a small layer without disk or window access. That is why the same code runs on the desktop and in the browser.
- **Every executable is opened before it is published.** The release workflow starts each one for 15 seconds and stops if it closes.

## Run it from the code

You need [Rust](https://rustup.rs) 1.95 or later. On Linux, install the [system libraries](docs/INSTALACION.md) first.

```bash
git clone https://github.com/deimercaro-dev/GBA-emulator-console.git
cd GBA-emulator-console
cargo run -p gba-app --release
```

The [web version](https://deimercaro-dev.github.io/GBA-emulator-console/) needs a keyboard and a game file of your own, which stays in your browser.

Press **Probar la demo** to try it without a game. The default keys are the arrows, `X` for A, `Z` for B, `A` and `S` for L and R, and `Enter` for Start.

## Documentation

| Guide (Spanish) | What it covers |
|---|---|
| [Install](docs/INSTALACION.md) | Downloads, requirements and where to find free games |
| [Use](docs/USO.md) | Controls, saves, sound and picture |
| [Web version](docs/WEB.md) | Build it for the browser |
| [Architecture](docs/ARQUITECTURA.md) | Layers, diagrams and design decisions |
| [Tests](docs/PRUEBAS.md) | Games tried and known limits |
| [Roadmap](docs/ROADMAP.md) | What is done and what comes next |
| [Contribute](CONTRIBUTING.md) | Environment, branches and commits |

It is the second step of a series that began with [replica-NES](https://github.com/deimercaro-dev/replica-NES).

## Licence

[MIT](LICENSE). The third-party core and BIOS keep their own MIT licences.

This project is not affiliated with Nintendo. It includes no commercial games and no Nintendo BIOS.
