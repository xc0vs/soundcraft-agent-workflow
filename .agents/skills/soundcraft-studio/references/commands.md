# SoundCraft MCP Tools & Commands Reference

Always invoke via `call_mcp_tool` with `ServerName: "soundcraft"`.

---

## Top-Level MCP Tools

| Tool | Arguments | Purpose |
| :--- | :--- | :--- |
| `inspect_session` | `{detail?: "summary" \| "full"}` | Read tracks, clips, inserts, sends, busses, automation, tempo, markers, transport. |
| `list_commands` | `{filter?: string}` | Discover engine command IDs and param schemas. |
| `execute` | `{command: string, params?: object}` | Run a single engine command. |
| `batch` | `{calls: [{command, params?}], keep_going?: bool}` | Run up to 1000 engine commands in order; stops on first error unless `keep_going: true`. |
| `new_session` | `{name?, sample_rate?, template?: "blank" \| "demo"}` | Create a new session. |
| `open_session` | `{path}` | Open an existing `.scraft` file. |
| `save_session` | `{path?, replace?: bool}` | Save session to `.scraft` (use `replace: true` to overwrite). |
| `import_audio` | `{path, track?: id \| name, at?}` | Import WAV/AIFF/FLAC/MP3/OGG/AAC/M4A/ALAC/CAF onto a track. |
| `bounce_mix` | `{path, format?, bit_depth?, start?, end?, normalize?}` | Render mix and return Peak dBFS + integrated LUFS. |
| `ui_inspect` | `{}` | APP_ONLY: inspect windows, panels, dialogs, track rectangles. |
| `ui_set` | `{state: object}` | APP_ONLY: change UI state (e.g., `{"window": "Mix"}`). |
| `screenshot` | `{path}` | APP_ONLY: capture app window PNG. |
| `menu_invoke`, `click`, `drag`, `key` | varies | APP_ONLY: GUI fallback when no engine command exists. |

---

## Position & Track Conventions

- **Tracks**: Reference by numeric `id` or exact `name` (in `track` or `tracks: [...]`).
- **Positions**: Integer samples, `{"seconds": 12.5}`, or time strings like `"bars_beats:5|1|000"` or `"0:12.500"`.
- **MIDI Ticks**: Relative to clip start (standard 960 ticks per quarter note; verify against session/clip length when placing notes).
- **Slots**: Inserts and sends accept `0..9` or `"a".."j"`.

---

## Core Engine Commands (`execute` / `batch`)

### Tracks & Routing
- `track.new` — `{count?: 1, format?: mono|stereo|5.1…, kind?: audio|aux|master|midi|instrument|vca|folder, name?, timebase?: samples|ticks, instrument?: plugin_id, rows?: [...]}`
- `track.rename` — `{track, name}`
- `track.delete` — `{tracks?}`
- `track.duplicate` — `{tracks?, playlists?: true, automation?: true, inserts?: true, sends?: true}`
- `track.inspect` — `{track}`
- `track.input` — `{tracks?, input: none|bus_name|hardware|MIDI:<ch|*>:device}`
- `track.output` — `{tracks?, output: main|none|bus_name}`
- `track.color` — `{tracks?, color: [r,g,b] | palette_index}`
- `track.group` — `{name?, tracks?, edit?: true, mix?: true}`
- `track.freeze` / `track.commit` — `{tracks?}`
- `mix.new_bus` — `{name, format?: stereo}`

### Mixer, Inserts, Instruments & Sends
- `mix.volume` — `{tracks?, db: -144..12 | delta_db}`
- `mix.pan` — `{tracks?, pan: -1..1, index?: 0|1}` (for stereo tracks `index` is required: `0` = L, `1` = R)
- `mix.mute` / `mix.solo` / `mix.phase_invert` — `{tracks?, value?: bool}`
- `mix.clear_mutes` / `mix.clear_solos` — `{}`
- `mix.trim` — `{tracks?, db}`
- `mix.insert` — `{track?, slot?: 0..9|a..j, plugin: id, params?: {id: value}}`
- `mix.insert_param` — `{track?, slot, param, value}`
- `mix.insert_params` — `{track?, slot, params: {id: value}, preset?: name}`
- `mix.insert_bypass` — `{track?, slot, value?: bool}`
- `mix.insert_remove` — `{track?, slot}`
- `mix.insert_move` — `{track?, from, to}`
- `mix.insert_state` — `{track, slot: 0..9|"a".."j"|"instrument", state: base64|null}`
- `mix.instrument` — `{track?, plugin: id, params?: {id: value}}`
- `mix.instrument_param` — `{track?, param, value}` (built-in instruments only)
- `mix.sampler_load` — `{track?, path, params?: {...}}`
- `mix.sampler_clear` — `{track?}`
- `mix.send` — `{track?, slot?: 0..9|a..j, bus: name, level_db?: -144..12, pre_fader?: false}` (default `level_db` is `-144` silent — set explicitly!)
- `mix.send_level` — `{track?, slot, db?, pan?, mute?, pre_fader?}`
- `mix.send_remove` — `{track?, slot}`

### MIDI & Clips
- `midi.new_clip` — `{track, start?, end?|length?}` (default: edit selection or 1 bar)
- `midi.notes` — `{clip}`
- `midi.note_add` — `{clip, pitch, start_ticks, length_ticks?: 480, velocity?: 100, channel?: 0}`
- `midi.note_edit` — `{clip, index, pitch?, start_ticks?, length_ticks?, velocity?}`
- `midi.note_delete` — `{clip, indices: [n]}`
- `midi.notes_move` — `{clip, indices: [n], ticks?: 0, semitones?: 0}`
- `file.import_midi` — `{path, at?}`
- `file.export_midi` — `{path, tracks?}`
- `clip.place_source` — `{source: id, track?: id|name, at?}`
- `clip.gain` — `{clips?, db | delta_db}`
- `clip.loop` — `{clips?, count?: n, length?: samples, fill?: bool}`
- `clip.unloop` — `{clips?, mode?: remove|flatten}`
- `clip.conform_to_tempo` — `{clips?, source_bpm?}`
- `clip.inspect` — `{clip}`

### Tempo, Automation & Export
- `event.tempo` — `{bpm, at?}` (default: session start)
- `event.tempo_constant` — `{bpm, start?, end?}`
- `event.tempo_linear` / `event.tempo_s_curve` — `{start?, end?, start_bpm?, end_bpm, resolution?}`
- `automation.set_point` — `{track?, param: volume|pan|mute|send_a_level|plugin:a:<id>, at, value, from?}`
- `automation.write_range` — `{track?, param, start?, end?, value}`
- `automation.clear` — `{track?, param?, start?, end?}`
- `mix.automation_mode` — `{tracks?, mode: off|read|touch|latch|touch/latch|write|trim}`
- `file.bounce_mix` — `{path, format?: wav|aiff|flac, bit_depth?: 16|24|32f, start?, end?, source?: main|bus_name, normalize?: false, dither?: true, fold_down?: stereo}`
- `file.bounce_stems` — `{dir, format?: wav|aiff|flac, bit_depth?: 16|24|32f, start?, end?, dither?: true, fold_down?: stereo}`
- `engine.plugins` / `engine.clap_plugins` / `engine.vst3_plugins` — list built-in and external plugins.
