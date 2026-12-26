<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.svg">
  <img alt="mcrconpp — Interactive Minecraft RCON shell with Tab completion" src="docs/assets/hero-dark.svg" width="100%">
</picture>

<br>

<p>
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a>
</p>

![C++23](https://img.shields.io/badge/C%2B%2B-23-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-%E2%89%A5%203.22-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux-10B981?style=flat-square&logo=linux&logoColor=white)
![Protocol](https://img.shields.io/badge/Protocol-Source%20RCON-F59E0B?style=flat-square)

<p>
  <strong>A modern C++23 Minecraft RCON terminal client for Linux with live Tab completion</strong><br>
  Built as an interactive shell-first successor to <a href="https://github.com/Tiiffi/mcrcon">Tiiffi/mcrcon</a> using GNU Readline, <code>sockpp</code>, and ANSI color rendering.
</p>

<p>
  <a href="#motivation">Motivation</a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#build--usage">Build &amp; Usage</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

</div>

---

## Motivation

The classic C-based [`Tiiffi/mcrcon`](https://github.com/Tiiffi/mcrcon) utility lacks interactive command completion and a comfortable shell experience. **mcrconpp** rewrites the Minecraft Source RCON client in modern C++23 with GNU Readline editing, history navigation, and server-driven Tab completion.

## Features

| Capability | Implementation Details |
| :--- | :--- |
| **Dynamic Command Completion** | Automatically queries `help` and iterates all `help <page>` responses on login, indexing `/command:` entries into GNU Readline (`rl_attempted_completion_function`) for Tab completion. |
| **Interactive Shell & History** | Provides a `<addr>:<port> > ` prompt powered by GNU `readline` with session history (`add_history`) and automatic whitespace trimming. |
| **Minecraft Color Rendering** | Parses UTF-8 section-sign formatting sequences (`§`, bytes `0xC2 0xA7`) for colors `0`–`9`, `a`–`f`, underline (`n`), and reset (`r`) into ANSI terminal escape codes. |
| **Startup Player Overview** | Automatically sends `list` after syncing help pages so online players are shown immediately upon entering the shell. |
| **Modern C++23 Stack** | Built with `sockpp` for TCP networking, `argparse` for CLI flags, and `spdlog` for structured connection and diagnostic logging. |

## Architecture

```mermaid
flowchart LR
    CLI["CLI Parser (argparse)"] --> RCON["mcrcon Client (sockpp TCP)"]
    RCON -->|"AUTHENTICATE (3)"| Server["Minecraft RCON Server"]
    Server -->|"AUTH_RESPONSE (2)"| Sync["Startup Sync: help 1..N + list"]
    Sync --> Map["command_map Vector"]
    Map --> RL["GNU Readline REPL & Tab Completion"]
    RL -->|"EXEC_COMMAND (2)"| RCON
    RCON -->|"VALUE_RESPONSE (0)"| ANSI["Section-Sign (§) to ANSI Printer"]
```

### RCON Packet Layout (`mcrcon.h`)

```cpp
enum class rcon_command : uint {
  VALUE_RESPONSE = 0,
  EXEC_COMMAND   = 2,
  AUTH_RESPONSE  = 2,
  AUTHENTICATE   = 3
};

struct rc_packet {
  uint         size;     // payload length (excluding this 4-byte field)
  int          id;       // request identifier (0xBADC0DE; -1 on auth failure)
  rcon_command cmd;      // Source RCON packet type
  u_char       data[1];  // null-terminated UTF-8 payload
};
```

## Build & Usage

### Prerequisites

- Linux with a C++23-capable compiler (`g++` / `clang++`) and **CMake >= 3.22**
- Development packages for:
  - [`sockpp`](https://github.com/fpagliughi/sockpp) (CMake config package)
  - [`argparse`](https://github.com/p-ranav/argparse) (CMake config package)
  - [`spdlog`](https://github.com/gabime/spdlog) (CMake config package)
  - GNU `readline` (`libreadline-dev` / `readline-devel`)

### Build

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

### CLI Options

| Flag | Long Flag | Default | Description |
| :--- | :--- | :--- | :--- |
| `-a` | `--addr` | `127.0.0.1` | Target Minecraft RCON server IP / host |
| `-p` | `--port` | `25575` | Target RCON TCP port |
| `-pw` | `--password` | `""` | RCON authentication password |

### Example Session

```bash
./build/mcrconpp -a 127.0.0.1 -p 25575 -pw your_rcon_password
```

Type commands at the `127.0.0.1:25575 > ` prompt, press `Tab` to auto-complete server commands synced from `help`, use arrow keys to browse history, and enter `exit` to disconnect.

## Project Structure

```text
mcrconpp/
├── CMakeLists.txt   # C++23 CMake configuration (sockpp, argparse, spdlog, readline)
├── main.cpp         # CLI parsing, help-page command indexing, Readline REPL
├── mcrcon.h         # Source RCON protocol types and mcrcon client declaration
├── mcrcon.cpp       # TCP connection, packet framing, auth, and §-to-ANSI printer
└── keycode.h        # Keycode definitions (reserved / unused)
```

## Roadmap

- [ ] Online player username completion
- [ ] Block / item identifier completion
- [ ] Hidden password prompt (avoid passing `-pw` in shell history)
- [ ] Enhanced connection and packet error handling

## Credits

- Inspired by [`Tiiffi/mcrcon`](https://github.com/Tiiffi/mcrcon)
