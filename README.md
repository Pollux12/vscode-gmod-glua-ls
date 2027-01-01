<p align="center">
  <img src="https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/res/gmod-glua-ls.png" width="128" alt="Garry's Mod Language Server icon">
</p>

<h1 align="center">Garry's Mod Language Server</h1>

<p align="center">
  Advanced Gmod GLua language server for Visual Studio Code.
  <br>
  <strong><small>Using the latest pre-release version is recommended</small></strong>
</p>

<p align="center" style="margin:5px;">
  <a href="https://marketplace.visualstudio.com/items?itemName=Pollux.gmod-glua-ls">
    <img src="https://img.shields.io/badge/View%20on-VS%20Code-007ACC?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48dGl0bGU+VmlzdWFsIFN0dWRpbyBDb2RlPC90aXRsZT48cGF0aCBmaWxsPSd3aGl0ZScgZD0iTTIzLjE1IDIuNTg3TDE4LjIxLjIxYTEuNDk0IDEuNDk0IDAgMCAwLTEuNzA1LjI5bC05LjQ2IDguNjMtNC4xMi0zLjEyOGEuOTk5Ljk5OSAwIDAgMC0xLjI3Ni4wNTdMLjMyNyA3LjI2MUExIDEgMCAwIDAgLjMyNiA4Ljc0TDMuODk5IDEyIC4zMjYgMTUuMjZhMSAxIDAgMCAwIC4wMDEgMS40NzlMMS42NSAxNy45NGEuOTk5Ljk5OSAwIDAgMCAxLjI3Ni4wNTdsNC4xMi0zLjEyOCA5LjQ2IDguNjNhMS40OTIgMS40OTIgMCAwIDAgMS43MDQuMjlsNC45NDItMi4zNzdBMS41IDEuNSAwIDAgMCAyNCAyMC4wNlYzLjkzOWExLjUgMS41IDAgMCAwLS44NS0xLjM1MnptLTUuMTQ2IDE0Ljg2MUwxMC44MjYgMTJsNy4xNzgtNS40NDh2MTAuODk2eiIvPjwvc3ZnPg==" alt="View on VS Code Marketplace">
  </a>
  <a href="https://open-vsx.org/extension/Pollux/gmod-glua-ls">
    <img src="https://img.shields.io/badge/View%20on-Open%20VSX-C160EF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAxMTAgMTMxIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciPjx0aXRsZT5PcGVuIFZTWDwvdGl0bGU+PHBhdGggZmlsbD0nd2hpdGUnIGQ9Ik0zMCA0NC4yTDUyLjYgNUg3LjN6TTQuNiA4OC41aDQ1LjNMMjcuMiA0OS40em01MSAwbDIyLjYgMzkuMiAyMi42LTM5LjJ6Ii8+PHBhdGggZmlsbD0nd2hpdGUnIGQ9Ik01Mi42IDVMMzAgNDQuMmg0NS4yek0yNy4yIDQ5LjRsMjIuNyAzOS4xIDIyLjYtMzkuMXptNTEgMEw1NS42IDg4LjVoNDUuMnoiLz48L3N2Zz4=" alt="View on Open VSX Registry">
  </a>
</p>

<p align="center" style="margin:0; padding:0;">
  <!-- Extension Stable -->
  <a href="https://github.com/Pollux12/vscode-gmod-glua-ls/releases">
    <img src="https://img.shields.io/github/v/release/Pollux12/vscode-gmod-glua-ls?style=flat-square&label=VSCode%20%5BStable%5D&logo=data:image/svg+xml;base64,PHN2ZyByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48dGl0bGU+VmlzdWFsIFN0dWRpbyBDb2RlPC90aXRsZT48cGF0aCBmaWxsPSd3aGl0ZScgZD0iTTIzLjE1IDIuNTg3TDE4LjIxLjIxYTEuNDk0IDEuNDk0IDAgMCAwLTEuNzA1LjI5bC05LjQ2IDguNjMtNC4xMi0zLjEyOGEuOTk5Ljk5OSAwIDAgMC0xLjI3Ni4wNTdMLjMyNyA3LjI2MUExIDEgMCAwIDAgLjMyNiA4Ljc0TDMuODk5IDEyIC4zMjYgMTUuMjZhMSAxIDAgMCAwIC4wMDEgMS40NzlMMS42NSAxNy45NGEuOTk5Ljk5OSAwIDAgMCAxLjI3Ni4wNTdsNC4xMi0zLjEyOCA5LjQ2IDguNjNhMS40OTIgMS40OTIgMCAwIDAgMS43MDQuMjlsNC45NDItMi4zNzdBMS41IDEuNSAwIDAgMCAyNCAyMC4wNlYzLjkzOWExLjUgMS41IDAgMCAwLS44NS0xLjM1MnptLTUuMTQ2IDE0Ljg2MUwxMC44MjYgMTJsNy4xNzgtNS40NDh2MTAuODk2eiIvPjwvc3ZnPg==&color=007ACC" alt="VSCode Extension Stable">
  </a>
  <!-- Extension Pre-Release (Recommended) -->
  <a href="https://github.com/Pollux12/vscode-gmod-glua-ls/releases">
    <img src="https://img.shields.io/github/v/release/Pollux12/vscode-gmod-glua-ls?style=flat-square&include_prereleases&label=VSCode%20%5BPre-Release%5D&logo=data:image/svg+xml;base64,PHN2ZyByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48dGl0bGU+VmlzdWFsIFN0dWRpbyBDb2RlPC90aXRsZT48cGF0aCBmaWxsPSd3aGl0ZScgZD0iTTIzLjE1IDIuNTg3TDE4LjIxLjIxYTEuNDk0IDEuNDk0IDAgMCAwLTEuNzA1LjI5bC05LjQ2IDguNjMtNC4xMi0zLjEyOGEuOTk5Ljk5OSAwIDAgMC0xLjI3Ni4wNTdMLjMyNyA3LjI2MUExIDEgMCAwIDAgLjMyNiA4Ljc0TDMuODk5IDEyIC4zMjYgMTUuMjZhMSAxIDAgMCAwIC4wMDEgMS40NzlMMS42NSAxNy45NGEuOTk5Ljk5OSAwIDAgMCAxLjI3Ni4wNTdsNC4xMi0zLjEyOCA5LjQ2IDguNjNhMS40OTIgMS40OTIgMCAwIDAgMS43MDQuMjlsNC45NDItMi4zNzdBMS41IDEuNSAwIDAgMCAyNCAyMC4wNlYzLjkzOWExLjUgMS41IDAgMCAwLS44NS0xLjM1MnptLTUuMTQ2IDE0Ljg2MUwxMC44MjYgMTJsNy4xNzgtNS40NDh2MTAuODk2eiIvPjwvc3ZnPg==&color=F7B93E" alt="VSCode Extension Pre-Release">
  </a>
  <!-- GLuaLS Version -->
  <a href="https://github.com/Pollux12/gmod-glua-ls/releases">
    <img src="https://img.shields.io/github/v/release/Pollux12/gmod-glua-ls?style=flat-square&include_prereleases&label=GLuaLS&logo=github&logoColor=white&color=181717" alt="GLuaLS Version">
  </a>
  <br>
  <!-- Documentation -->
  <a href="https://gluals.arnux.net/">
    <img src="https://img.shields.io/badge/Docs-gluals.arnux.net-007ACC?style=flat-square&logo=mintlify&logoColor=white" alt="Documentation">
  </a>
  <!-- Annotations -->
  <a href="https://github.com/Pollux12/annotations-gmod-glua-ls/tree/gluals-annotations">
    <img src="https://img.shields.io/github/last-commit/Pollux12/annotations-gmod-glua-ls/gluals-annotations?style=flat-square&label=Annotations&logo=github&logoColor=white&color=181717" alt="GMod Annotations">
  </a>
  <!-- Issues -->
  <a href="https://github.com/Pollux12/gmod-glua-ls/issues">
    <img src="https://img.shields.io/badge/Issues-GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub Issues">
  </a>
</p>

> [!IMPORTANT]
> This is an early release. There may be some minor bugs, please report any issues you run into! You should be able to resolve most issues via the config system (e.g. disabling diagnostics or changing folder paths).
> >
> Report bugs or suggest features here: https://github.com/Pollux12/gmod-glua-ls/issues
>
> macOS builds require Apple Silicon. Support is experimental.

Visual Studio Code extension for **[gmod-glua-ls](https://github.com/Pollux12/gmod-glua-ls)**, a rust-based language server, debugger and toolkit for Garry's Mod GLua development.

https://github.com/user-attachments/assets/a60c55ed-2d9d-4536-8ecd-c12a62593b65

---

## Features

### Language Server

Contains everything you'd expect from a language server.

- Completions / Intellisense
- Hover documentation
- Type and symbol inference
- Diagnostics
- Quick fixes
- Go to Definition
- Find References
- Document links
- Symbol rename
- Code formatting
- Syntax Highlighting
- Inlay hints
- Code Lens

![Completion and hover](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/completion-hover.gif)

![Completion with documentation](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/completion-docs.png)

---

### Realm awareness

GLuaLS automatically detects realms for files and scopes.

- Per-file and per-scope realm inference
- Wrong-realm diagnostics
- Realm badges on all functions
- `@realm` overrides

![Realm awareness](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/realm-check.gif)

### Network validation

GLuaLS links the code that sends and receives each network message.

- Net message completion and hover (names and send/receive pairs)
- Net send/receive type detection
- Net diagnostics for incorrect usage and mismatched senders and receivers
- Cross-file message references
- `net` wrapper detection

![Net message validation](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/net-messages.gif)

![Net read completion](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/net-read-completion.png)

---

### Hooks and plugins

GLuaLS automatically detects hooks, including plugin hooks in gamemodes such as Helix.

- Hook completion and hover
- Callback parameter inference
- `@hook` annotations
- Helix-style and custom plugin support

![Hook completion](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/hooks.gif)

![Hook documentation](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/hook-completion.png)

![Plugin hook completion](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/helix-plugin-completion.png)

## Scripted classes and references

GLuaLS detects entities and other scripted classes, including custom classes, from folder layouts or registration functions.

For example, if your gamemode defines items in specific folders, GLuaLS can recognise those files as classes.

- Scripted class detection (including inheritance)
- Metatable detection
- VGUI detection
- Dynamic entity, class and metatable fields
- `NetworkVar` member inference
- `AccessorFunc` member inference
- Generated member completion
- Generated member references
- Class Explorer
- Class templates

![Class explorer](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/scripted-classes.gif)

![NetworkVar references](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/networkvars-references.gif)

![Find references](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/find-references.png)

---

### Advanced Debugger

The integrated debugger supports both server and client. Set breakpoints to pause execution, then inspect or edit variables.

- Server and client debugging
- Debugger setup wizard
- Conditional breakpoints
- Breakpoint hit counts
- Stepping
- Variable editing
- Server logpoints
- Lua execution
- Console commands
- Server-side Lua reload

![Debugger](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/debugger.gif)

- Entity Explorer
- Entity search and filters
- Entity tables and NetworkVars
- Entity value editing

![Entity explorer](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/entity-explorer.gif)

- Runtime error history
- Error grouping and counts
- Stack trace navigation
- Pause on error

![Runtime errors](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/runtime-errors.gif)

![Runtime error and matching diagnostic](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/runtime-errors.png)

---

### AI agents (MCP)

The extension exposes language server and debugger tools to AI agents via MCP. The integration requires the extension and debugger, works server-side, and can run alongside a client-side MCP server.

- Opt-in localhost MCP
- [MCP setup command](https://gluals.arnux.net/debugger/ai-agents)
- Server debugger auto-attach
- Breakpoint and stepping tools
- Logpoints and function traces
- Lua execution
- Console commands
- Code execution toggle
- Console and error logs
- Diagnostics and symbol lookup

---

### Configuration and formatting

- Settings panel
- Shared `.gluarc.json`
- Diagnostic severity overrides
- Formatting presets (such as CFC)
- EditorConfig support
- External formatters
- Selection formatting
- Minimal-diff formatting

![Settings panel](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/settings-panel.png)

![Settings panel formatter options](https://raw.githubusercontent.com/Pollux12/vscode-gmod-glua-ls/refs/heads/main/media/settings-formatter.gif)

---

### Workspace support

- Addon and gamemode detection
- Base gamemode detection
- Active gamemode selection
- Multi-root workspaces
- Layered settings
- External libraries
- Workspace exclusions
- Lua path completion
- File-move path updates
- Annotation and debugger updater

Documentation is available at: https://gluals.arnux.net/

---

## Troubleshooting

This extension adds a dedicated `glua` language. Make sure this is set for any Garry's Mod Lua files in the bottom right of VSCode (language selection). The extension will offer to do this if it detects a Garry's Mod file open without it being set to `glua`. The extension "GLua Enhanced" will conflict due to it also adding this language.

The debugger is only designed to be used on local development servers, please do not install the binary module on production servers. `gm_rdb` only accepts localhost connections by default. If you need remote attach, start Garry's Mod or SRCDS with `-rdb_allow_remote`. `rdb.activate(...)` keeps the server running by default. If you want it to pause on the next hook event instead, add `-rdb_pause_on_activate`. This extension has only been tested with VSCode and may not work with forks.

This extension is primarily designed and tested for addon and/or gamemode development setup within an SRCDS server. If you're doing something outside of this structure, some features may not work or may require manual configuration. The extension currently assumes a standard garry's mod folder structure for automatic addon detection. If you need to edit multiple folders at the same time (such as gamemode alongside addons), you can either simply open the root garrysmod folder, or add each individual gamemode/addon as a folder within a [multi-root workspace,](https://code.visualstudio.com/docs/editing/workspaces/multi-root-workspaces). If you open the root garrysmod folder as a single workspace, you will be prompted to select the gamemode you are working on (base gamemodes are detected and loaded automatically, so for example if you had helix and your own schema gamemodes, you would select your schema gamemode, which will also load helix alongside it automatically since it will detect it is a base).

If you have any advanced configuration (e.g. not using standard Garry's Mod folder structure) that seems to not work, please create an issue that details what your structure looks like, so that I can add support for it via the configuration system.

---


This project is based on [EmmyLua Analyzer Rust](https://github.com/CppCXY/emmylua-analyzer-rust) and my previous[LuaLS plugin](https://github.com/Pollux12/gmod-luals-addon).
