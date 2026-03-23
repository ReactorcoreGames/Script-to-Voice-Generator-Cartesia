# CLAUDE.md — Script to Voice Generator - Cartesia Sonic-3

A GUI desktop app that converts formatted script files into fully voiced audio using **Cartesia Sonic-3 TTS** (cloud API). Written in Python with tkinter/ttkbootstrap. Made by Reactorcore.

---

## Running the app

```
python app.py
```

Requirements: `pip install -r requirements.txt` (ttkbootstrap, requests). FFMPEG must be on system PATH. A Cartesia API key must be configured in Tab 4.

Build to exe: `build_exe.bat` (uses PyInstaller).

---

## File structure

| File | Purpose |
|------|---------|
| `app.py` | Entry point — calls `gui.main()` |
| `gui.py` | `ScriptToVoiceGUI` class + `main()`. Assembles GUI from mixin classes. Theme: `united`. |
| `gui_tab1.py` | Tab 1 builder — script loading, parse log |
| `gui_tab2.py` | Tab 2 builder — per-speaker voice/effect panels, SFX section |
| `gui_tab2_state.py` | `Tab2StateMixin` — state/event methods for Tab 2 (extracted to keep file sizes manageable) |
| `gui_tab3.py` | Tab 3 builder — generation summary, project name, output folder |
| `gui_tab4.py` | Tab 4 builder — Cartesia API key, pronunciation dict ID, silence trim, pause settings, contextual modifiers, inner thoughts |
| `gui_handlers.py` | Button click handlers (open script, reload, continue, help, test voice, API key save, usage dashboard, etc.) |
| `gui_generation.py` | `GenerationMixin` — background generation thread, progress, cancel |
| `gui_theme.py` | ttkbootstrap theme application helpers |
| `script_parser.py` | Parses `.txt`/`.md` script files into `ParseResult` |
| `audio_generator.py` | Cartesia Sonic-3 API calls, FFMPEG audio effect chains, yell impact, peak normalize |
| `audio_merger.py` | Merges clips into final audio with smart punctuation-based pauses |
| `file_manager.py` | Filename builders, folder creation, reference sheet dispatch |
| `reference_writer.py` | Writes `project_reference.txt` — speaker profiles, line list, generation summary |
| `character_profiles.py` | Load/save/update `character_profiles.json` |
| `config_manager.py` | Load/save/validate `config.json`, pause values, inner thoughts filter, silence trim, API key, pronunciation dict ID |
| `config.py` | Constants: theme colors, effect filter chains, Cartesia constants, defaults |
| `data_models.py` | Dataclasses: `ParsedLine`, `SpeakerProfile`, `ParseResult`, etc. |

### Persistent data files (auto-created on first launch)

- `config.json` — UI state, Cartesia API key, pronunciation dict ID, language, pause durations, contextual modifiers, inner thoughts settings, silence trim settings
- `character_profiles.json` — Per-speaker voice/effect profiles, auto-saved on every change

### Output structure

```
output_folder/
├── clips_clean/       ← Raw TTS clips (no effects) — .mp3 (Cartesia returns MP3 directly)
├── clips_effect/      ← Effects-processed + peak-normalized mp3s
├── sfx/               ← FFMPEG-processed SFX copies (mp3, only created when effects are active)
├── !project_merged_pure.mp3
├── !project_merged_loudnorm.mp3
└── project_reference.txt
```

### Other folders

- `output_test/` — Test voice preview clips (written by Test Voice button in Tab 2)
- `!dev/` — Planning documents and implementation decisions log

### `!docs/` folder

User-facing documentation and resources, organized into three subfolders:

**`!docs/guides/`** — In-depth guides shipped with the app:

| File | Contents |
|------|----------|
| `Script_Writing_Guide.md` | How to write scripts that work well with TTS: pacing with punctuation and pauses, Sonic-3 inline SSML tags, nonverbalisms (`[laughter]`), emotion system, per-line emotion overrides, AI-assisted script writing workflow |
| `Audio_Effects_Guide.md` | Full reference for all effects (Radio, Reverb, Distortion, Telephone, Robot Voice, Cheap Mic, Pitch Shift, and more): what each preset level sounds like, recommended character type combinations, the FFMPEG processing pipeline order, Yell Impact explained, troubleshooting |

**`!docs/example_scripts/`** — Ready-to-load `.md` script files demonstrating different use cases.

**`!docs/prompt_templates/`** — AI prompt templates for generating scripts with a language model. All templates include Cartesia Sonic-3 conventions (`[laughter]`, `<break>`, `{emotion: X}`).

---

## Architecture

`ScriptToVoiceGUI` inherits from six mixin classes:

```
ScriptToVoiceGUI(Tab1Builder, Tab2Builder, Tab2StateMixin, Tab3Builder, Tab4Builder, GUIHandlers, GenerationMixin)
```

The GUI class holds all shared state (tkinter vars, config_manager, char_profiles, audio_gen, parse_result, etc.).

### Tab flow

1. **Tab 1 — Load Script**: User picks a `.txt`/`.md` file → `script_parser.py` parses it → errors shown in log → `Continue →` advances to Tab 2
2. **Tab 2 — Voice Settings**: Dynamic speaker panels (one per detected speaker ID). Voice list is fetched from Cartesia API on startup. Auto-saves to `character_profiles.json` on every change.
3. **Tab 3 — Generate**: User sets project name + output folder → clicks Generate All → background thread runs the full pipeline
4. **Tab 4 — Settings**: Cartesia API key entry, Pronunciation Dict ID, silence trim, pause durations, contextual modifiers, inner thoughts effect presets

### Startup sequence

1. `ConfigManager` loads `config.json`
2. `AudioGenerator` is initialized; `set_api_key()` is called with the stored key
3. If key is present: `_load_voices_async()` is called (100ms defer) → fetches voices from Cartesia API → populates Tab 2 comboboxes
4. If key is absent: `_show_no_api_key_status()` is called → status bar prompts user to set key in Tab 4

### Generation pipeline

1. `script_parser.py` → `ParseResult` (list of `ParsedLine` objects)
2. Per dialogue line: `audio_generator.py` → Cartesia Sonic-3 API call → MP3 bytes → `clips_clean/`
3. Per dialogue line: `audio_generator.py` → FFMPEG effects pipeline → `clips_effect/`
4. Per dialogue line: `audio_generator.py` → peak normalize effect clip in-place
5. SFX files → FFMPEG effects (optional) → `sfx/`
6. `audio_merger.py` → stitch clips with silence segments → `merged_pure.mp3` + `merged_loudnorm.mp3`
7. `reference_writer.py` → write `project_reference.txt`

### Thread safety

Generation runs in `threading.Thread(daemon=True)`. All UI updates from the thread go through `root.after(0, callback)`. Generation settings are gathered into a plain dict on the main thread before the thread starts — the background thread never touches tkinter vars directly.

Voice loading (`_load_voices_async`) also runs in a background thread. Context IDs are generated at run start, one UUID4 per speaker.

---

## Script format (key rules)

- Dialogue: `SpeakerID: Text` — speaker IDs max 20 chars, alphanumeric + spaces/hyphens/underscores (no `< > : " / \ | ? *`)
- Per-line emotion override: `SpeakerID: {emotion: X} Text` — `{emotion: X}` placed immediately after `SpeakerID:`, before dialogue text. Extracted at parse time, stored as `ParsedLine.emotion_override`, stripped from spoken text. Falls back to Tab 2 per-speaker emotion when not set. Generation log shows `emotion override → X` when it fires.
- Headings: `#` or `##` — not voiced, first `#` sets title
- Comments: `//` (inline or full line), `/* ... */` (multi-line)
- Pauses: `(1.5s)` or `(pause 2.0)` or `(0.8)` — any float in parens — creates merger-level silence between clips
- Sound effects: `{play filename.mp3, c1, loop}` / `{stop c1}` / `{stop all}`
- `[brackets]` in dialogue pass through to the Sonic-3 API as-is. `[laughter]` triggers AI-generated laughter. Bracket content is stripped from reference sheet text only.
- `<angle bracket tags>` (Sonic-3 inline SSML) pass through to the API unchanged. The parser does not strip angle bracket content.
- `//` after dialogue text starts inline comment (stripped) — requires whitespace before `//` so URLs are not accidentally stripped
- Inner thoughts: `((text))` wrapping an entire dialogue — detected and marked `is_inner_thought=True`; cannot be mixed with regular dialogue on the same line
- **Bold/italic NOT converted to SSML** — Sonic-3 does not use SSML for bold/italic. `**bold**`, `_italic_`, and `~~strikethrough~~` markers are all stripped from TTS text by the parser.

---

## Key constants (config.py)

- `MAX_SPEAKER_ID_LENGTH = 20`
- `MAX_PROJECT_NAME_LENGTH = 20`
- `MAX_LINE_CHARACTERS = 4000`
- `DEFAULT_VOICE = ""` (no default — fetched from Cartesia API at startup)
- `DEFAULT_VOLUME_PERCENT = 100`
- `CARTESIA_SPEED_MIN = 0.6`, `CARTESIA_SPEED_MAX = 1.5`, `CARTESIA_SPEED_DEFAULT = 1.0`
- `CARTESIA_SPEED_STEP = 0.05`
- `CARTESIA_EMOTION_DEFAULT = "neutral"`
- `CARTESIA_EMOTION_VALUES` — list of all 56 emotion strings
- `CARTESIA_API_VERSION = "2026-03-01"`
- `CARTESIA_API_BASE = "https://api.cartesia.ai"`
- `CARTESIA_MODEL_ID = "sonic-3"`
- `CARTESIA_EMOTIVE_VOICES = ["Leo", "Jace", "Kyle", "Gavin", "Maya", "Tessa", "Dana", "Marian"]`
- `DEFAULT_LANGUAGE = "en"`
- `PITCH_MULTIPLIER_MIN = 0.5`, `PITCH_MULTIPLIER_MAX = 2.0`, `PITCH_MULTIPLIER_DEFAULT = 1.0` — FFMPEG rubberband pitch multiplier
- Output is always MP3 (Cartesia returns MP3 directly — no WAV intermediate)
- Audio effects: `radio`, `reverb`, `distortion`, `telephone`, `robot_voice`, `cheap_mic`, `underwater`, `megaphone`, `worn_tape`, `intercom`, `alien`, `cave`, `pitch_shift`
  - Most have `off/mild/medium/strong` presets
  - `alien` uses named variants: `off/insectoid/dimensional/warble`
  - `cave` uses named variants: `off/tunnel/cave/abyss`
  - `pitch_shift` uses a float multiplier (not a preset string) for per-speaker use; SFX panel uses `off/mild/medium/strong` preset strings
- Boolean toggles: `fmsu` (brutal digital corruption), `reverse` (flip clip end-to-end) — on/off only
- Inner thoughts presets: `Whisper`, `Dreamlike`, `Dissociated`, `Custom`
- `FMSU_FILTER` — hardcoded filter string for the FMSU effect

### Cartesia API

- **Endpoint**: `POST https://api.cartesia.ai/tts/bytes` with model `sonic-3`
- **Version header**: `Cartesia-Version: 2026-03-01` (required on every request)
- **Auth header**: `Authorization: Bearer <api_key>`
- **Voice list**: `GET https://api.cartesia.ai/voices` — fetched at startup, paginated with `starting_after` cursor. Display format: `"[lang] Name (gender)"`. Voice UUID stored in `_voice_map` (not shown to user).
- **Voice sorting**: Emotive voices (Leo, Jace, Kyle, Gavin, Maya, Tessa, Dana, Marian) sorted to top of list; remaining voices sorted by language then name.
- **No usage API**: No Cartesia endpoint for credit balance. "View Usage Dashboard" button opens `https://play.cartesia.ai` in the browser.
- **HTTP library**: `requests` (no Cartesia SDK — lighter dependency)
- **`context_id`**: Per-speaker UUID4 generated at run start. Reused for all lines from that speaker within a run (provides prosodic continuity). Fresh UUID each run.
- **`pronunciation_dict_id`**: Optional. Stored in `config.json`. Passed in every generation request if non-empty. Configured in Tab 4.
- **`generate_audio()` returns 3-tuple**: `(success: bool, error: str|None, request_id: str|None)`
- **API key storage**: `config.json` under `"cartesia_api_key"` key, managed by `ConfigManager`

### Request body (Cartesia TTS)

```json
{
  "model_id": "sonic-3",
  "transcript": "<text including optional inline SSML and [laughter]>",
  "voice": { "mode": "id", "id": "<voice_uuid>" },
  "output_format": { "container": "mp3", "sample_rate": 44100, "bit_rate": 128000 },
  "language": "en",
  "generation_config": {
    "speed": 1.0,
    "volume": 1.0,
    "emotion": "neutral"
  },
  "context_id": "<per-speaker-uuid4>",
  "pronunciation_dict_id": "<id-or-omitted>"
}
```

`volume` is always sent as `1.0`. The FFMPEG Level slider (5–100%) handles output volume post-generation.

### Per-speaker settings (generation dict keys)

- `voice_name` — Cartesia voice display string `"[lang] Name (gender)"`
- `voice_id` — Cartesia voice UUID, looked up from `_voice_map` at gather time
- `emotion` — emotion string (56 options), from Tab 2 dropdown or per-line `{emotion: X}` override
- `speed_float` — Cartesia speed (0.6–1.5)
- `pitch_multiplier` — FFMPEG rubberband pitch (0.5–2.0)
- `volume` — output level percent (5–100)
- `yell_impact` — negative int (0 to -80)
- `effects` — dict of effect name → preset string or float
- `context_id` — per-speaker UUID4 (generated at run start, not stored in profile)

**Removed from ElevenLabs version:** `stability`, `similarity_boost`, `previous_request_ids`

---

## Key behaviors to know

- **Voice loading**: Fetched from Cartesia API via `audio_gen.fetch_voices()`. Returns list of `"[lang] Name (gender)"` display strings. Called in background thread 100ms after startup. Voice UUIDs stored in `_voice_map` on the `AudioGenerator` instance.
- **No voices without API key**: If `config.json` has no API key, voice comboboxes will be empty and a status message prompts the user to set the key in Tab 4.
- **API key save flow**: Tab 4 Save Key → `on_save_api_key()` in `gui_handlers.py` → saves to `config_manager` → calls `audio_gen.set_api_key()` → triggers `_load_voices_async()` → repopulates Tab 2 comboboxes.
- **Prosodic continuity**: `gui_generation.py` generates `context_ids = {speaker_id: str(uuid.uuid4())}` at run start. The same UUID is passed as `context_id` for all lines of that speaker in the run. Fresh UUIDs each run prevent cross-session bleed.
- **Per-line emotion override**: Parser detects `{emotion: X}` immediately after `SpeakerID:`. Stored as `ParsedLine.emotion_override`. Generation uses this value instead of the Tab 2 speaker default when set. Generation log shows `emotion override → X` when it fires.
- **Emotion system**: 56-option string dropdown per speaker in Tab 2. Default `"neutral"`. Emotion only works when consistent with transcript content — mismatched emotion degrades output. Best voices for emotional delivery: Leo, Jace, Kyle, Gavin, Maya, Tessa, Dana, Marian.
- **Inline SSML tags**: `<break time="Xs"/>`, `<speed ratio="X"/>`, `<volume ratio="X"/>`, `<emotion value="X"/>`, `<spell>TEXT</spell>` — all pass through the parser to the API unchanged. The parser does not strip angle bracket content.
- **`[laughter]` nonverbalism**: Passed through to the API as-is. Triggers AI-generated laughter inline. No parser changes needed — bracket content is already passed through.
- **Pitch shift**: Per-speaker pitch is a float multiplier (0.5–2.0) stored as `int*100` in a `tk.IntVar`. Converted to float at gather-time (`/ 100.0`). Applied via `rubberband=pitch=<multiplier>` FFMPEG filter. `pitch_multiplier = 1.0` = no shift.
- **No SSML for bold/italic**: Sonic-3 does not interpret SSML for bold/italic. `**bold**`, `_italic_`, and `~~strikethrough~~` are all stripped silently by the parser.
- **Yell Impact**: Applied only when the entire spoken text is a single word with `!` in trailing punctuation (e.g. `YES!`, `NO?!`). Formula: `yell_rate = max(0.6, min(1.5, speaking_rate * (1.0 + yell_impact/100.0)))` — clamped to Cartesia speed range.
- **Volume (Level slider)**: Range 5%–100%, step 5. 100% = full normalized output. Capped at 100 in the pipeline. Alimiter always fires before the final volume multiply.
- **Cheap Mic default**: New speakers default to `cheap_mic = "mild"` (subtle realism effect).
- **Inner thoughts**: Lines where `is_inner_thought=True` get an extra FFMPEG filter stage (Stage 5.5) from `config_manager.get_inner_thoughts_filter()`.
- **Clip filenames**: `[project]_[linenum]_[speaker]_[content].mp3`, total max 70 chars.
- **Merged filenames**: `![project]_merged_[variant].mp3` (leading `!` puts them at top of folder listing).
- **Cancel**: Cooperative — sets `_gen_cancel_requested = True`, checked between clips. Current clip always completes.
- **SFX checkbox behavior**: The SFX checkbox in Tab 2 controls whether effects are *applied* to a file — unchecked means "use this file as-is", not "omit from merged audio". All found SFX files are always included in the merge.
- **Silence trim**: Default: `"beginning_end"`. Threshold: -35 dB. End trim uses `areverse → silenceremove → areverse` (avoids `stop_periods` streaming bug that prematurely cuts expressive voice tails). The "all" mode additionally applies mid-clip silence removal at -80 dB.
- **Peak normalization**: Separate two-pass after effects. Measures max peak via `volumedetect`, then applies linear gain to bring peak to 0 dBFS. Dynamics preserved. Applied to `clips_effect/` files in-place.
- **View Usage Dashboard**: Replaces the old "Get Usage Stats" button. Calls `webbrowser.open("https://play.cartesia.ai")`. No API endpoint for usage data in Cartesia.
- **Pronunciation Dict ID**: Optional Tab 4 field. Stored in `config.json` as `pronunciation_dict_id`. Passed in every Cartesia API request when non-empty. Power-user feature for fixing mispronounced proper nouns or callsigns.

---

## GUI color palette (`united` ttkbootstrap theme)

The active theme is ttkbootstrap's `united` (light theme, orange primary accents). Most widget styling is handled by the theme automatically.

### Rules for new GUI code

- Prefer ttkbootstrap-styled widgets over manually colored ones — `united` handles most cases well.
- **tk.Text widgets** (log boxes, summary display): use explicit `bg`/`fg`/`selectbackground` overrides as `united` may not style these well.
- **Semantic log tag colors** — these are intentional and must NOT be changed:
  - `"#FF6B6B"` — error/missing
  - `"#69DB7C"` — success/found
  - `"#FFD43B"` — warning/stale

### Do NOT use these old navy-theme blue values
`#74C0FC`, `#60CDFF`, `#8AAAC8`, `#555F6B`, `#141824`, `#C8D8F0`, `#2A3A5C` — all are remnants of the old dark theme.

### Tab header pattern
Tabs 1–4 all use a scrollable canvas wrapper + 18pt bold title label + 10pt subtitle. Any new tab must follow the same structure.

---

## Docs

- [README.md](README.md) — User-facing quick start guide
- [!docs/guides/Script_Writing_Guide.md](!docs/guides/Script_Writing_Guide.md) — Writing for Sonic-3 TTS, pacing, SSML tags, laughter, emotion system, AI workflow
- [!docs/guides/Audio_Effects_Guide.md](!docs/guides/Audio_Effects_Guide.md) — Effects reference, pipeline, troubleshooting
- `!dev/cartesia_conversion_master.md` — Full Cartesia API reference, all design decisions, emotion values list, SSML tag reference
