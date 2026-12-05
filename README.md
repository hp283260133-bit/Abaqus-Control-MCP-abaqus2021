# Abaqus Control MCP — Abaqus 2021 Edition

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/downloads/)
[![Abaqus 2021](https://img.shields.io/badge/Abaqus-2021-orange)](https://www.3ds.com/products/simulia/abaqus)
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows-lightgrey)]()

[中文](README_ZH.md) | English

> **Chat with your Abaqus.** Describe the FEM analysis you need — geometry, materials, loads — and AI executes it directly in your live Abaqus/CAE session. No scripting, no file juggling, no `noGUI` processes.

**Abaqus Control MCP** connects Claude, Cursor, and other MCP-compatible AI tools to a running Abaqus/CAE instance. You talk to the AI. The AI talks to Abaqus. Your model updates in real time.

## About this edition

This repository is the **Abaqus 2021 edition**, maintained by [Peng Huang](https://github.com/hp283260133-bit). It is based on the upstream [Whfkl/Abaqus-Control-MCP](https://github.com/Whfkl/Abaqus-Control-MCP) project (MIT licensed — full credit to the original author), and adapts it for the environment many engineering labs and universities still run every day:

- **Abaqus 2021** — including its built-in **Python 2.7 GUI runtime** on Windows, which the GUI bridge plugin is written to accommodate
- **Windows workstations** — the platform most Abaqus/CAE teaching and research seats actually use

The compatibility work in this edition has also been contributed back upstream: see [Whfkl/Abaqus-Control-MCP#2 — "Support Abaqus 2021 Python 2.7 Windows compatibility"](https://github.com/Whfkl/Abaqus-Control-MCP/pull/2).

If you are on a newer Abaqus release and don't need 2021 support, the upstream project may be the better fit. If you are stuck on Abaqus 2021 — a licence server, a lab image, a validated workflow — this edition is for you.

### Why this?

- **Live GUI feedback** — code runs in your active Abaqus window. Every part, step, and mesh change appears immediately. No blind execution.
- **Zero file juggling** — forget exporting `.inp` files, polling folders, or parsing logs. You describe what you want in plain language.
- **MCP standard** — works with any MCP-compatible client: Claude Desktop, Cursor, VS Code, and more.
- **Safe by design** — scripts are sent as plain text for review. Use session locks to keep long jobs from colliding with your own clicks.

## Quick start

### 1. Prerequisites

- Abaqus/CAE installed and able to launch its GUI
- Python 3.10+ for the MCP server

### 2. Install the MCP server

```bash
# Recommended: uv (a fast Python package manager)
uv tool install git+https://github.com/hp283260133-bit/Abaqus-Control-MCP-abaqus2021.git
```

```bash
# Or: pip
pip install git+https://github.com/hp283260133-bit/Abaqus-Control-MCP-abaqus2021.git
```

### 3. Install the Abaqus plugin

Copy `plugin/AbaqusControlMCP_plugin.py` to your Abaqus plugins directory:

| OS | Location |
| --- | --- |
| Windows | `C:\SIMULIA\Abaqus\2024\win_b64\code\python\Lib\abaqus_plugins` |
| Linux | `~/abaqus_plugins` |
| macOS | `~/abaqus_plugins` |

> [!IMPORTANT]
> For Abaqus 2024+, **you must delete the contents of the `abaqus_plugins` folder** after installing. Abaqus has no GUI installer; plugin folders must be reinstalled manually.

> [!NOTE]
> If you use a different Abaqus version, you can copy this file into `plugin/` and update the paths accordingly. For Python 2 compatibility, see the `plugin/` folder.

### 4. Start the Abaqus plugin server

1. In Abaqus/CAE, open **Plug-ins → Abaqus Control MCP**.
2. Click **Start Server**.
3. Note the connection status (the default port is `9876`).

### 5. Configure your MCP client

For **Claude Desktop**, add this to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "abaqus-control": {
      "command": "abaqus-mcp",
      "args": []
    }
  }
}
```

> [!TIP]
> For step-by-step setup with screenshots and client-specific instructions (Claude Desktop, Cursor, VS Code, Codex), see the **[Installation Guide](INSTALL.md)**.

## Usage

Just describe what you want — the AI writes and executes Abaqus Python scripts for you.

| Say | What happens |
| --- | --- |
| "Create a 100×50×10mm steel plate" | AI generates and runs the part-creation script |
| "Apply 1000N to the right face" | AI locates the face and applies the load |
| "Mesh it with 5mm elements" | AI seeds and meshes the part |
| "Run the analysis and show me the stress" | AI submits the job and reports results |

> [!NOTE]
> If Abaqus is busy (for example, running a long job), the MCP server waits for it. Long operations may take a while — the AI will tell you when it's done.

## Capabilities

The MCP server exposes these tools to AI clients:

### Session

| Tool | Description |
| --- | --- |
| `start_server` | Start the Abaqus plugin HTTP server |
| `stop_server` | Stop the server |
| `check_server` | Check if the server is running |
| `list_models` | List models in the current session |
| `list_parts` | List parts in a model |
| `list_jobs` | List analysis jobs |

### Execution

| Tool | Description |
| --- | --- |
| `execute_code` | Execute Abaqus Python code |
| `execute_script` | Execute a script file |
| `execute_multiline` | Execute multi-line code |

### Files

| Tool | Description |
| --- | --- |
| `read_file` | Read a file from disk |
| `list_files` | List files in a directory |
| `create_file` | Create a new file |
| `save_screenshot` | Capture the Abaqus viewport |

> [!TIP]
> For the full tool reference and workflow guides, see the **[Usage Guide](USAGE.md)**.

## Architecture

```
Claude / Cursor / VS Code / Codex
    ↓ MCP (stdio)
Abaqus Control MCP Server
    ↓ HTTP (localhost:9876)
Abaqus/CAE Plugin (Python 2.7)
    ↓
Abaqus Kernel
```

## Troubleshooting

**Can't connect?**

1. Verify the plugin server is running in Abaqus/CAE.
2. Check that the port (`9876`) isn't blocked by a firewall.
3. Ensure you're using the correct Abaqus version.

**Scripts not executing?**

- Check the Abaqus message area for errors.
- Verify the script uses Abaqus Python API (not standard Python 3).
- See the **[Troubleshooting Guide](TROUBLESHOOTING.md)**.

## Documentation

- **[Installation Guide](INSTALL.md)** — setup for Claude Desktop, Cursor, VS Code, and Codex
- **[Usage Guide](USAGE.md)** — tool reference and example workflows
- **[Troubleshooting](TROUBLESHOOTING.md)** — common issues and fixes
- **[Architecture](ARCHITECTURE.md)** — how the server and plugin communicate
- **[Development](DEVELOPMENT.md)** — contributing and extending the project
- **[中文文档](README_ZH.md)** — Chinese version of this README

## License

MIT — see [LICENSE](LICENSE).

## Maintainer & contributing

Maintained by **Peng Huang** ([@hp283260133-bit](https://github.com/hp283260133-bit)), a student at Dalian University of Technology working with Abaqus in teaching and research settings.

- **Issues & questions:** please use this repository's [issue tracker](https://github.com/hp283260133-bit/Abaqus-Control-MCP-abaqus2021/issues) — especially reports from other Abaqus 2021 / Windows users, which are exactly the cases this edition exists for.
- **Contributions** are welcome: bug fixes, compatibility reports for other Abaqus 2021 builds, and documentation improvements. Small, focused pull requests are easiest to review.
- **Upstream:** general features that are not 2021-specific are best contributed to [Whfkl/Abaqus-Control-MCP](https://github.com/Whfkl/Abaqus-Control-MCP) so the whole community benefits.
