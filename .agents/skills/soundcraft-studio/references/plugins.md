# SoundCraft Plugins & Parameters Reference

All parameter values passed to `mix.insert`, `mix.insert_param`, `mix.insert_params`, `mix.instrument`, and `mix.instrument_param` must be **numeric** (Choice parameters use `0`-based index; Toggle parameters use `0` or `1`). Unknown parameter IDs cause errors.

---

## External Plugins (CLAP / VST3)

Discover dynamically via MCP `execute`:
- `engine.clap_plugins` with `{}` or `{"rescan": true}` → IDs like `"clap:<plugin_id>"`
- `engine.vst3_plugins` with `{}` or `{"rescan": true}` → IDs like `"vst3:<class_id_hex>"`

**Key constraints:**
- Assignable as instrument via `mix.instrument` / `track.new` (`instrument` field) or as insert via `mix.insert`.
- `mix.instrument_param` **rejects** external plugins (built-in instruments only).
- When loaded as an insert (`slot: 0..9 | "a".."j"`), `inspect_session(detail="full")` exposes numeric parameter IDs that can be updated via `mix.insert_param` / `mix.insert_params`.
- Full binary plugin state (presets/patches) can be saved/loaded via `mix.insert_state` (`slot: 0..9 | "a".."j" | "instrument"`, `state: base64 | null`).

---

## Built-in Instruments (3)

### `subtractive_synth` — Subtractive Synth
| Parameter ID | Range / Choices | Unit | Default |
| :--- | :--- | :--- | :--- |
| `osc1_wave` | `0`: Saw, `1`: Square, `2`: Sine, `3`: Triangle | Choice | `0` |
| `osc2_wave` | `0`: Saw, `1`: Square, `2`: Sine, `3`: Triangle | Choice | `0` |
| `osc2_semitones` | `-24 .. 24` | Semitones | `0` |
| `osc2_detune` | `-100 .. 100` | Cents | `7` |
| `osc_mix` | `0 .. 100` | % | `50` |
| `cutoff` | `20 .. 20000` (log) | Hz | `2000` |
| `resonance` | `0 .. 100` | % | `20` |
| `filter_env_amount` | `-100 .. 100` | % | `30` |
| `amp_attack` | `0.5 .. 5000` (log) | ms | `5` |
| `amp_decay` | `1 .. 5000` (log) | ms | `200` |
| `amp_sustain` | `0 .. 100` | % | `70` |
| `amp_release` | `1 .. 10000` (log) | ms | `300` |
| `filter_attack` | `0.5 .. 5000` (log) | ms | `5` |
| `filter_decay` | `1 .. 5000` (log) | ms | `300` |
| `filter_sustain` | `0 .. 100` | % | `30` |
| `filter_release` | `1 .. 10000` (log) | ms | `300` |
| `glide` | `0 .. 1000` | ms | `0` |
| `velocity` | `0 .. 100` | % | `70` |
| `level` | `-48 .. 6` | dB | `-6` |

### `drum_synth` — Drum Synth
| Parameter ID | Range | Unit | Default |
| :--- | :--- | :--- | :--- |
| `level` | `-48 .. 6` | dB | `-6` |
| `kick_tune` | `-12 .. 12` | Semitones | `0` |
| `kick_decay` | `50 .. 2000` (log) | ms | `450` |
| `snare_tune` | `-12 .. 12` | Semitones | `0` |
| `snare_snappy` | `0 .. 100` | % | `60` |
| `snare_decay` | `50 .. 1000` (log) | ms | `220` |
| `hat_decay` | `20 .. 500` (log) | ms | `80` |
| `open_hat_decay` | `100 .. 3000` (log) | ms | `600` |
| `tom_tune` | `-12 .. 12` | Semitones | `0` |
| `tom_decay` | `50 .. 2000` (log) | ms | `500` |
| `cymbal_decay` | `200 .. 6000` (log) | ms | `2000` |

### `sampler` — Sampler
Load/clear audio sample with `mix.sampler_load` and `mix.sampler_clear`.

| Parameter ID | Range / Choices | Unit | Default |
| :--- | :--- | :--- | :--- |
| `root_note` | `0 .. 127` | MIDI note | `60` |
| `transpose` | `-48 .. 48` | Semitones | `0` |
| `fine_tune` | `-100 .. 100` | Cents | `0` |
| `key_track` | `0 .. 1` | Toggle | `1` |
| `key_low`, `key_high` | `0 .. 127` | MIDI note | `0`, `127` |
| `vel_low`, `vel_high` | `1 .. 127` | Velocity | `1`, `127` |
| `velocity` | `0 .. 100` | % | `70` |
| `attack` | `0.1 .. 5000` (log) | ms | `1` |
| `decay` | `1 .. 10000` (log) | ms | `300` |
| `sustain` | `0 .. 100` | % | `100` |
| `release` | `1 .. 10000` (log) | ms | `150` |
| `play_mode` | `0`: Gate, `1`: One Shot | Choice | `0` |
| `start` | `0 .. 100` | % | `0` |
| `loop_mode` | `0`: Off, `1`: Forward, `2`: Ping-Pong | Choice | `0` |
| `loop_start`, `loop_end` | `0 .. 100` | % | `0`, `100` |
| `level` | `-48 .. 12` | dB | `0` |

---

## Built-in Effects (28)

### EQ
- **`eq_1band`** (EQ 1-Band):
  - `type`: `0..6` (Peak, Low Shelf, High Shelf, High Pass, Low Pass, Notch, Band Pass; def `0`)
  - `freq`: `20..20000` Hz (def `1000`), `gain`: `-24..24` dB (def `0`), `q`: `0.1..10` (def `1`), `output_gain`: `-24..24` dB (def `0`)
- **`eq_7band`** (EQ 7-Band):
  - `input_gain`, `output_gain`: `-24..24` dB (def `0`)
  - `hpf_on`: `0..1` (def `0`), `hpf_freq`: `10..2000` Hz (def `80`), `hpf_slope`: `0..3` (6/12/18/24 dB/oct; def `1`)
  - `low_shelf_freq`: `20..1000` Hz (def `100`), `low_shelf_gain`: `-24..24` dB, `low_shelf_q`: `0.3..2` (def `0.707`)
  - `low_mid_freq`: `20..2000` Hz (def `250`), `low_mid_gain`: `-24..24` dB, `low_mid_q`: `0.1..10` (def `1`)
  - `mid_freq`: `100..8000` Hz (def `1000`), `mid_gain`: `-24..24` dB, `mid_q`: `0.1..10` (def `1`)
  - `high_mid_freq`: `500..20000` Hz (def `4000`), `high_mid_gain`: `-24..24` dB, `high_mid_q`: `0.1..10` (def `1`)
  - `high_shelf_freq`: `1000..20000` Hz (def `8000`), `high_shelf_gain`: `-24..24` dB, `high_shelf_q`: `0.3..2` (def `0.707`)
  - `lpf_on`: `0..1` (def `0`), `lpf_freq`: `1000..20000` Hz (def `18000`), `lpf_slope`: `0..3` (6/12/18/24 dB/oct; def `1`)

### Dynamics
- **`compressor`** (Compressor/Limiter):
  - `threshold`: `-60..0` dB (def `-20`), `ratio`: `1..100` (def `4`), `attack`: `0.01..300` ms (def `10`), `release`: `5..3000` ms (def `100`), `knee`: `0..24` dB (def `6`), `makeup`: `0..40` dB (def `0`), `sc_hpf_on`: `0..1` (def `0`), `sc_hpf_freq`: `20..500` Hz (def `100`), `limiter`: `0..1` (def `0`), `lookahead`: `0..10` ms (def `0`), `mix`: `0..100` % (def `100`)
- **`expander_gate`** (Expander/Gate):
  - `threshold`: `-80..0` dB (def `-40`), `ratio`: `1..100` (def `100`), `range`: `0..80` dB (def `80`), `attack`: `0.01..100` ms (def `0.5`), `hold`: `0..2000` ms (def `50`), `release`: `1..4000` ms (def `100`)
- **`de_esser`** (De-Esser):
  - `freq`: `2000..16000` Hz (def `6000`), `range`: `0..40` dB (def `10`), `threshold`: `-60..0` dB (def `-30`), `listen`: `0..1` (def `0`)
- **`maximizer`** (Maximizer):
  - `threshold`: `-30..0` dB (def `0`), `ceiling`: `-30..0` dB (def `-0.3`), `release`: `1..1000` ms (def `50`)
- **`channel_strip`** (Channel Strip):
  - `input_gain`, `output_gain`: `-24..24` dB (def `0`)
  - Gate: `gate_on` (`0..1`), `gate_threshold` (`-80..0` dB, def `-50`), `gate_range` (`0..80` dB, def `40`), `gate_release` (`1..4000` ms, def `150`)
  - Comp: `comp_on` (`0..1`), `comp_threshold` (`-60..0` dB, def `-18`), `comp_ratio` (`1..100`, def `3`), `comp_attack` (`0.01..300` ms, def `10`), `comp_release` (`5..3000` ms, def `120`), `comp_makeup` (`0..40` dB)
  - EQ: `eq_on` (`0..1`, def `1`), `hpf_on` (`0..1`), `hpf_freq` (`10..2000` Hz, def `80`), `low_gain` (`-24..24` dB), `low_freq` (`20..1000` Hz, def `100`), `mid_gain` (`-24..24` dB), `mid_freq` (`100..8000` Hz, def `1000`), `mid_q` (`0.1..10`, def `1`), `high_gain` (`-24..24` dB), `high_freq` (`1000..20000` Hz, def `8000`)

### Reverb & Delay
- **`room_reverb`** (Room Reverb):
  - `mix`: `0..100` % (def `25`), `pre_delay`: `0..250` ms (def `10`), `decay`: `0.1..20` s (def `1.2`), `size`: `0..100` % (def `50`), `damping`: `1000..20000` Hz (def `6000`), `diffusion`: `0..100` % (def `70`), `width`: `0..100` % (def `100`), `low_cut`: `20..1000` Hz (def `20`)
- **`plate_reverb`** (Plate Reverb):
  - `mix`: `0..100` % (def `30`), `pre_delay`: `0..250` ms (def `20`), `decay`: `0.1..20` s (def `2.5`), `size`: `0..100` % (def `50`), `damping`: `1000..20000` Hz (def `10000`), `diffusion`: `0..100` % (def `85`), `width`: `0..100` % (def `100`), `low_cut`: `20..1000` Hz (def `20`)
- **`mod_delay`** (Mod Delay):
  - `time`: `1..2000` ms (def `250`), `feedback`: `-99..99` % (def `30`), `mix`: `0..100` % (def `30`), `mod_rate`: `0.01..10` Hz (def `0.5`), `mod_depth`: `0..100` % (def `0`), `lpf`: `500..20000` Hz (def `12000`)

### Modulation
- **`auto_pan`** (Auto Pan):
  - `output`: `-24..12` dB (def `0`), `width`: `0..100` % (def `100`), `manual`: `-100..100` % (def `0`), `source`: `0..1` (LFO, Envelope), `path`: `0..1` (Left to Right, Right to Left), `rate`: `1..960` BPM (def `120`), `waveform`: `0..6` (Sine, Triangle, Square, Saw Up, Saw Down, Half Sine, 4 Step Triangle), `trigger`: `0..4` (Free, Single, Beat Clock, Envelope, Manual), `retrigger`: `0..1`, `link_tempo`: `0..1`, `duration`: `0..6` (16th Note, 8th Note, 1 Beat, 2 Beats, 1 Bar, 2 Bars, 4 Bars; def `4`), `threshold`: `-60..-1` dB (def `-30`), `attack`: `0.1..100` ms (def `5`), `release`: `5..2000` ms (def `150`)
- **`chorus`** (Chorus):
  - `rate`: `0.05..5` Hz (def `0.8`), `depth`: `0..100` % (def `50`), `delay`: `5..30` ms (def `12`), `feedback`: `0..90` % (def `0`), `mix`: `0..100` % (def `50`), `spread`: `0..100` % (def `100`)
- **`flanger`** (Flanger):
  - `rate`: `0.02..5` Hz (def `0.25`), `depth`: `0..100` % (def `70`), `delay`: `0.1..10` ms (def `2`), `feedback`: `-95..95` % (def `50`), `mix`: `0..100` % (def `50`)
- **`phaser`** (Phaser):
  - `rate`: `0.02..5` Hz (def `0.5`), `depth`: `0..100` % (def `70`), `stages`: `0..4` (2, 4, 6, 8, 12; def `2`), `feedback`: `-95..95` % (def `40`), `center`: `100..4000` Hz (def `800`), `mix`: `0..100` % (def `50`)
- **`ring_mod`** (Ring Modulator):
  - `effect`: `0..3` (Ring, Frequency Mod, Resonator +, Resonator -), `frequency`: `20..5000` Hz (def `440`), `resonance`: `0..95` % (def `50`), `mod_source`: `0..2` (LFO, Envelope, Sample & Hold), `mod_rate`: `0.05..20` Hz (def `1`), `mod_depth`: `0..100` % (def `0`), `mix`: `0..100` % (def `100`)
- **`freq_shifter`** (Frequency Shifter):
  - `frequency`: `0.01..5000` Hz (def `100`), `mode`: `0..3` (Up, Down, Up & Down, Stereo), `feedback`: `0..70` % (def `0`), `mix`: `0..100` % (def `100`)

### Harmonic
- **`saturator`** (Saturator):
  - `drive`: `0..36` dB (def `6`), `bias`: `0..100` % (def `0`), `tone`: `1000..20000` Hz (def `20000`), `mix`: `0..100` % (def `100`), `output`: `-24..12` dB (def `0`)
- **`lofi`** (Bit Crusher):
  - `bits`: `1..24` (def `8`), `sample_rate`: `500..48000` Hz (def `11025`), `noise`: `0..100` % (def `0`), `mix`: `0..100` % (def `100`)
- **`rectifier`** (Rectifier):
  - `mode`: `0..1` (Half Wave, Full Wave; def `1`), `mix`: `0..100` % (def `100`), `output`: `-24..12` dB (def `0`)
- **`subharmonic`** (Subharmonic):
  - `input`: `-18..18` dB, `range`: `0..3` (120-180, 80-120, 60-90, 40-60 Hz; def `2`), `lower_gain`: `-120..24` dB (def `0`), `upper_gain`: `-120..24` dB (def `-6`), `direct_gain`: `-120..24` dB (def `-120`), `lower_solo`, `upper_solo`, `direct_solo`, `wet_solo`: `0..1`, `drive`: `-18..18` dB, `character`: `0..5` (Clean I/II, Resonant I/II, Distort I/II), `hp_freq`: `5..1000` Hz (def `20`), `hp_q`: `0.1..5` (def `0.707`), `lp_freq`: `5..1000` Hz (def `200`), `lp_q`: `0.1..5` (def `0.707`), `mix`: `0..100` % (def `50`), `output`: `-18..18` dB

### PitchShift, Utility & Dither
- **`pitch_shifter`**: `semitones` (`-24..24`), `cents` (`-100..100`), `mix` (`0..100` %, def `100`)
- **`time_shift`**: `delay_ms` (`0..1000` ms), `delay_samples` (`0..10000`)
- **`gain`**: `gain` (`-96..24` dB)
- **`trim`**: `gain` (`-96..12` dB), `invert` (`0..1`)
- **`invert`**: no parameters
- **`dc_offset_removal`**: `cutoff` (`1..40` Hz, def `5`)
- **`signal_generator`**: `waveform` (`0..5`: Sine, Square, Saw, Triangle, White Noise, Pink Noise), `freq` (`20..20000` Hz, def `1000`), `level` (`-96..0` dB, def `-20`)
- **`dither`**: `bits` (`0..2`: 16, 20, 24), `noise_shaping` (`0..1`)
