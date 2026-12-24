# Macro Handler Desktop â€” Official Scoop Bucket

Official [Scoop](https://scoop.sh) bucket for **[Macro Handler Desktop](https://desktop.macrohandler.com)** â€” native Windows 10/11 (x64) background macro automation, 115 visual blocks, Lua 5.2 IDE, offline WinRT OCR, Android emulator ADB fleet control, and built-in MCP server.

## Install with Scoop

```powershell
scoop bucket add macrohandler https://github.com/fnzbrn/scoop-macrohandler
scoop install macrohandler/macrohandler-desktop
```

To update later:

```powershell
scoop update macrohandler/macrohandler-desktop
```

## Other Official Windows Install & Discovery Channels

- **Direct MSI (SHA-256 verified, per-user, zero admin):** [desktop.macrohandler.com/getting-started](https://desktop.macrohandler.com/getting-started)
- **Microsoft Winget:** `winget install MacroHandler.Desktop` *(Manifest PR [`microsoft/winget-pkgs#516404`](https://github.com/microsoft/winget-pkgs/pull/516404) â€” Azure validation passed, pending merge)*
- **Microsoft Store:** *Submitted and in review*
- **AlternativeTo:** [alternativeto.net/software/macro-handler-desktop](https://alternativeto.net/software/macro-handler-desktop/about/)
- **Uptodown:** *Submitted for editorial review*
- **Android Companion (Google Play):** [play.google.com/store/apps/details?id=com.macrohandler.app](https://play.google.com/store/apps/details?id=com.macrohandler.app)

## Developer Resources

- **Desktop LuaLS Type Definitions & MCP Guide:** [github.com/fnzbrn/macrohandler-desktop-lua-definitions](https://github.com/fnzbrn/macrohandler-desktop-lua-definitions)
- **Android LuaLS Type Definitions:** [github.com/fnzbrn/macrohandler-lua-definitions](https://github.com/fnzbrn/macrohandler-lua-definitions)
- **Block Plugins SDK:** [github.com/fnzbrn/macrohandler-block-plugins](https://github.com/fnzbrn/macrohandler-block-plugins)

## Highlights (v0.1.78)

- **Background & Multi-Window Automation:** Win32 background messaging, 60 FPS WGC previews, Detached Target HUD, and up to 16 concurrent isolated sessions.
- **115 Visual Blocks + Lua 5.2 IDE:** 394 Lua APIs across 46 namespaces + 32-method Algo library (`A*`, `PID`, `Kalman`, `FSM`).
- **On-Device Computer Vision & OCR:** 30 scan engine profiles, Windows UIA Spy, and local WinRT OCR.
- **Android Emulator ADB Fleet:** Silent ADB bridge for LDPlayer, BlueStacks, Nox, and MuMu.
- **MH-AI Copilot & Built-In MCP Server:** 18 BYOK LLM providers + local Ollama/LM Studio, 42 skills, 0-Token Macro Compiler, and `--mcp-server` for Claude Desktop, Cursor, and VS Code.

- Website: https://desktop.macrohandler.com
- Documentation: https://desktop.macrohandler.com/docs
- Pricing: https://desktop.macrohandler.com/pricing
- Support: support@macrohandler.com
