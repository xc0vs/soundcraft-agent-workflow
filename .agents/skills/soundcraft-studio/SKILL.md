---
name: soundcraft-studio
description: >-
  Workflow and reference for operating the SoundCraft DAW exclusively through the
  live `soundcraft` MCP server (`call_mcp_tool`). Use this skill whenever the user
  asks to create, inspect, edit, arrange, mix, automate, save, bounce, or visually
  verify audio/MIDI sessions, tracks, instruments, or plugins in SoundCraft.
---

# SoundCraft Studio Workflow

Operate SoundCraft exclusively through the connected **`soundcraft` MCP server** (`call_mcp_tool` with `ServerName: "soundcraft"`).

## Non-Negotiable Rules

1. **MCP Only — No CLI Workarounds**: Never run `soundcraft-cli.exe` via terminal unless the user explicitly asks for CLI execution. If the `soundcraft` MCP server fails to respond (e.g., SoundCraft desktop app is not running with `--control 7801`), **stop and inform the user** instead of falling back to headless CLI.
2. **Isolated Project Directories (`work/tracks/<slug>/`)**:
   - `raw_audio/<slug>/` (and `raw_audio/shared/` only when explicitly requested) — Read-only source files (vocals, beats, samples). Never modify or delete.
   - `work/tracks/<slug>/session/` — Save all `.scraft` sessions for that track here (e.g., `work/tracks/techno_132bpm_fm/session/techno_132bpm_fm_v1.scraft`).
   - `work/tracks/<slug>/exports/` — Export all rendered mixes (`.wav`), MIDI, and stem folders for that track here with versioned names (e.g., `mix_v1.wav`, `stems_v1/`).
3. **Clean Slate & Track Isolation**:
   - When asked to create a new track or switch to another genre, always start from a fresh session (`new_session`) in a new `work/tracks/<slug>/` folder.
   - Never open, inspect, read, or reuse `.scraft`, MIDI, or mix files from other `work/tracks/` folders as a base or reference unless the user explicitly asks for it.
   - If `inspect_session` reports `dirty: true` on the currently open session, warn the user or save that session first before calling `new_session`.
4. **Save Before Bounce**: Always call `save_session` after edits before running `bounce_mix` or `file.bounce_stems`.

## Standard Session Workflow

Follow this sequence for every SoundCraft task:

1. **Inspect First**:
   - Call `inspect_session` (`{"detail": "summary"}`, or `"full"` when inspecting plugin parameters, clips, or automation details).
   - If the target `.scraft` file is not loaded yet, open it with `open_session` (`{"path": "..."}`), or create a fresh session with `new_session`.
2. **Discover Unknown Commands/Plugins**:
   - Consult [Commands Reference](./references/commands.md) and [Plugins Reference](./references/plugins.md) before querying the server.
   - For unlisted commands, call `list_commands` with a `filter` substring (e.g., `"midi"`, `"mix."`, `"automation"`).
   - For newly installed third-party plugins, query `execute` with `engine.clap_plugins` and `engine.vst3_plugins` (`{"rescan": true}`).
3. **Batch Edits**:
   - Group multi-step edits (creating tracks, adding MIDI notes, inserting plugins, setting parameters, routing sends/busses, writing automation) into `batch` calls (up to 1000 commands per call) instead of dozens of single `execute` calls.
   - Reference tracks by `id` or exact `name`.
   - Use exact position formats: integer samples, `{"seconds": 12.5}`, or time strings like `"bars_beats:5|1|000"` / `"0:12.500"`.
4. **Verify After Editing**:
   - Call `inspect_session` to confirm track structure, routing, inserts, parameters, and selection/timeline length.
   - Use `track.inspect` or `midi.notes` when checking a single track or MIDI clip.
5. **Save & Bounce**:
   - Call `save_session` (`{"path": "C:/my-soundcraft-project/work/tracks/<slug>/session/<name>_vN.scraft", "replace": true}` when updating an existing file).
   - Call `bounce_mix` to render to `work/tracks/<slug>/exports/<name>_mix_vN.wav` (or `execute` → `file.bounce_stems` into `work/tracks/<slug>/exports/stems_vN/`).
   - Check the returned **peak dBFS** and **integrated LUFS** from `bounce_mix`. If clipping (`>= 0.0 dBFS`) or unintended silence occurs, adjust gain/limiting, re-save, and re-bounce.

## Built-in vs. External (CLAP / VST3) Plugins

- **Built-in instruments & effects**: Full named parameter schemas are documented in [Plugins Reference](./references/plugins.md). Configure them via `mix.instrument` / `mix.instrument_param` (instruments) or `mix.insert` / `mix.insert_param` / `mix.insert_params` (effects).
- **External CLAP / VST3 plugins** (`clap:...`, `vst3:...`):
  - Can be assigned as a track's instrument (`mix.instrument` / `track.new`) or inserted in a slot (`mix.insert`).
  - `mix.instrument_param` works **only for built-in instruments** — calling it on a CLAP/VST3 instrument returns an error.
  - For external plugins placed in an insert slot (`0..9` / `a..j`), `inspect_session(detail="full")` exposes numeric parameter IDs that can be changed with `mix.insert_param` / `mix.insert_params`.
  - Full plugin presets/states can be stored/restored as base64 via `mix.insert_state` (`slot: 0..9 | "a".."j" | "instrument"`).

## Live Desktop App Tools (`APP_ONLY`)

Because the MCP server connects to the live desktop app (`127.0.0.1:7801`), these UI tools are available when visual verification or GUI interaction is helpful:

- `ui_inspect` — Inspect active window, panels, dialogs, and track layout rectangles.
- `ui_set` — Switch UI state (e.g., `{"window": "Mix"}` or `"Edit"`).
- `screenshot` — Save a PNG screenshot of the SoundCraft window (save temporary screenshots to the conversation scratch folder, not the project root) and inspect it with `read_file` to verify mixer/arrangement layout or plugin windows.
- `menu_invoke`, `click`, `drag`, `key` — Use only when an action cannot be done via `execute`/`batch` (programmatic engine commands are always preferred because they never open blocking dialogs).

## References

- [Plugins & Parameters Reference](./references/plugins.md) — All 31 built-in plugins with exact parameter IDs, ranges, units, choices, and defaults, plus external CLAP/VST3 conventions.
- [Commands Reference](./references/commands.md) — MCP tools overview and core engine command signatures for tracks, mixer, MIDI, clips, tempo, automation, and bounce/export.
