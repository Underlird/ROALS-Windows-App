# ROALS Windows App — Codex Working Agreement (AGENTS.md)

This repository contains ONLY the ROALS Windows desktop app for a single device (Yoga 7, Windows 11).
It is a tray-based PySide6 application used to observe and control local ROALS runner scripts.
No Home Assistant integration. No cloud services. No network features.

## Non-negotiables
- Windows 11 only. Single-user, single-machine (Yoga 7).
- PySide6 UI. Tray-first app. Runs continuously.
- Read-only by default. Any write actions must be explicit user actions (menu click).
- No business logic in the UI. UI is a thin presentation/control layer only.
- No modifications to external systems. No HA, no MQTT, no APIs.
- Keep dependencies minimal. Prefer stdlib. Avoid heavy frameworks.
- Code must be deterministic, stable, and boring.

## Repository layout (required)
Use a src layout:
- src/roals_app/...
Entry point: src/roals_app/main.py

## Coding standards
- Python 3.11+
- Type hints required for public functions.
- Small modules, clear names.
- Defensive error handling (file not found, JSON errors, permission errors).
- Logging via stdlib `logging` (rotating later, not now).
- No hidden background threads unless necessary; prefer QTimer polling.

## UI rules (v1.0)
- Tray icon with context menu:
  - Open (show main window)
  - Show logs (opens a minimal viewer)
  - Run now (triggers runner)
  - Exit
- Main window is minimal (status + last run + buttons). No complex dashboards.

## Scope control
- Implement only what is asked in the current task.
- Do not add extra features “because it’s useful”.
- If requirements are unclear, STOP and ask a question instead of guessing.

## Output expectations
- Every change must be testable on Windows 11.
- Provide a short README run section for local execution in a venv.
- If packaging is requested, use PyInstaller with a single-file build (later tasks only).

## Cursor Cloud specific instructions

### Environment

- Python 3.11 is installed via the `deadsnakes` PPA (`python3.11`).
- The virtualenv lives at `/workspace/.venv` (Python 3.11).
- PySide6 6.7.2 is the sole runtime dependency.
- Required system libraries for PySide6/Qt on Linux: `libegl1`, `libgl1`, `libxkbcommon0`, `libxkbcommon-x11-0`, `libxcb-cursor0`, `libxcb-icccm4`, `libxcb-keysyms1`, `libxcb-shape0`, `libxcb-render-util0`, `libdbus-1-3`, `libxcb-xinerama0`.

### Running the app

- **With display** (xvfb): `xvfb-run -a .venv/bin/python -m roals_app`
- **Headless/offscreen** (for import/unit tests): `QT_QPA_PLATFORM=offscreen .venv/bin/python -m roals_app`
- The `roals-desktop` console script also works: `xvfb-run -a .venv/bin/roals-desktop`
- The app is tray-first and does not exit on its own — use `timeout` or Ctrl+C.
- System tray icons require a desktop environment with tray support. On bare Linux with xvfb, `QSystemTrayIcon.isSystemTrayAvailable()` may return False. The xcb platform still runs the app successfully under xvfb.

### Lint and tests

- No linter or test framework is configured yet. Use `python -m py_compile <file>` for syntax checks.
- The `tests/` directory exists but is empty (`.gitkeep` only).

### Gotchas

- The project pins `requires-python = ">=3.11,<3.12"` — Python 3.12+ will not work.
- PySide6's bundled xcb plugin needs `libxkbcommon-x11-0` at runtime; without it the xcb platform plugin fails to load even if `libxcb-cursor0` is present.
