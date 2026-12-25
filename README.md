# AetherShell (`aether`)

**AetherShell** is a lightweight, offline-first AI coding and systems agent suite built specifically for **Termux on Android**. Powered locally by `llama-server` and `Qwen3-0.6B`, **Aether** gives you tool-calling, file inspection, surgical patching, and optional Shizuku (`uid 2000`) execution with minimal RAM overhead.

## Features

- **Memory-Safe Local Backend:** Configured for `-c 4096 -np 1` with sliding-window prompt trimming to stay comfortably within 4 GB RAM devices.
- **Fast & Thinking Modes:** Runs with `enable_thinking: false` by default for quick tool calls and shell commands. Pass `--think` to enable extended reasoning (`max_tokens: 1024`).
- **Permission-Gated Toolkit (`xwrt`):** Built-in `shell_exec`, `aish_exec`, `shizuku_exec` (via `~/rish`), `search_files`, `list_tree`, line-ranged `read_file`, surgical `patch_file`, `write_file` (with auto `py_compile` checks), and persistent project notes (`~/.aish_ctx.json`).
- **Automatic Cache Cleanup:** Clears `~/.cache`, APT `.deb` archives, and stale logs on exit to keep mobile storage lean.
- **Backward-Compatible Aliases:** Ships with `aether`, `aethershell`, and `aether-start` alongside legacy `aish-tool` and `ai-llama-start` symlinks.

## Prerequisites

1. Install **Termux** from F-Droid or GitHub.
2. Compile `llama.cpp`:
   pkg update && pkg install -y git cmake clang python curl
   git clone https://github.com/ggml-org/llama.cpp ~/llama.cpp
   cd ~/llama.cpp && cmake -B build && cmake --build build --config Release -j$(nproc)
3. Place `qwen3-0.6b.gguf` at `~/llama.cpp/models/qwen3-0.6b.gguf`.

## Installation (via Termux APT Repo)

    echo "deb [trusted=yes] https://abdulazizhassenkwt59-eng.github.io/termux-apt-repo ./" > "$PREFIX/etc/apt/sources.list.d/aethershell.list"
    pkg update && pkg install aethershell

## Usage

    aether-start
    aether "what is your full name?"
    aether --think "solve: if 3x + 7 = 28, what is x^2?"

| Command | Description |
| :--- | :--- |
| `aether "<prompt>"` | Run **Aether** (short alias) |
| `aethershell "<prompt>"` | Full-name alias for **Aether** |
| `aether-start` | Start `llama-server` on port `8081` with `-c 4096 -np 1` |
| `aish-tool` | Core agent script (legacy alias) |
| `ai-llama-start` | Server startup script (legacy alias) |

## Permissions & Safety Notice

- Sensitive tools are gated by your `xwrt` permission mask in `~/.aiperm`.
- Every time `aether` exits, it clears `~/.cache`, `$PREFIX/var/cache/apt/archives`, and stale `.log` files in `$TMPDIR` (excluding `llama-server.log`).
- `shizuku_exec` is optional and requires `~/rish`.

## License

MIT License.
