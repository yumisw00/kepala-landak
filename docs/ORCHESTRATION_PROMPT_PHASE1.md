# ORCHESTRATION SPEC — KEPALA LANDAK (PHASE 1: DETERMINISTIC CORE CLI ENGINE)

## 1. ROLE & EXECUTION PROTOCOL
You are operating as a Principal Systems Engineer executing a deterministic build plan for the open-source Linux project **`kepala-landak`** (License: **GNU GPLv3**, Python package: **`kepala_landak`**).
- Read `ARCHITECTURE.md` in the repository root as the Single Source of Truth before creating or modifying any file.
- Target environment: **Arch Linux / EndeavourOS**, Python 3.11+, 8 GB RAM hardware constraint. Native system packages (`python-gobject`, `python-cairo`, `pango`, `cairo`, `ffmpeg`) are assumed installed on the host.
- Zero conversational fluff. Follow SOLID, Clean Architecture, strict typing (`mypy`/Pydantic v2), and write dense inline comments explaining *why* non-obvious technical decisions (trade-offs, memory/FFmpeg invariants) are made.

---

## 2. STRICT SCOPE BOUNDARIES (GOAL-DRIFT GUARD)
**IN SCOPE (PHASE 1 ONLY):**
1. Project scaffolding: `pyproject.toml`, `LICENSE` (GPLv3), `README.md`, `schemas/storyboard.schema.json`, and package tree under `src/kepala_landak/`.
2. Core contracts (`core/models.py`, `core/layout.py`, `core/config.py`, `core/atomic.py`, `core/security.py`).
3. Audio-First engine (`audio/base.py`, `audio/edge_provider.py`, `audio/piper_provider.py` stub/adapter, `audio/probe.py`) with SHA-256 disk caching for generated TTS segments.
4. PangoCairo renderer (`renderer/base_scene.py`, `renderer/text_engine.py`, `renderer/registry.py`, `renderer/pipeline.py`) piping raw `BGRA` frames directly to `FFmpeg` stdin with `sidechaincompress` BGM ducking (`asplit=2`).
5. Four responsive built-in scenes supporting `16:9_1080p`, `9:16_1080p`, and `1:1_1080p`: `title_card`, `bar_chart`, `split_compare`, `summary_card`.
6. CLI (`cli.py`) via `typer` or `argparse` exposing: `validate`, `preview`, `render`, `export-schema`.
7. Working example `examples/gemini4_vs_claude.json` and automated test suite under `tests/`.

**STRICTLY OUT OF SCOPE (DO NOT CREATE YET):**
- Do NOT implement FastAPI (`backend/`), SQLite database, Tauri/React UI (`desktop/`), Google Gemini API calls, or `agy` CLI bridge (`ai/`). Those belong to Phases 2–3.
- Do NOT introduce Electron, Headless Chromium, Playwright, Remotion, or heavy ML dependencies.

---

## 3. DETERMINISTIC EXECUTION GRAPH (STEP-BY-STEP WITH VERIFICATION GATES)

Execute steps strictly in order. You MUST pass each Gate before advancing to the next step.

### Step 1: Repository & Environment Bootstrap
- Create `pyproject.toml` (dependencies: `pydantic>=2.7`, `edge-tts`, `typer`; dev: `pytest`, `ruff`). Do NOT list `PyGObject` or `pycairo` as mandatory pip build deps if system site-packages are used; document system deps cleanly and verify `import gi; gi.require_version("PangoCairo", "1.0")` works.
- Create package layout under `src/kepala_landak/`.
- **Gate 1:** Run `python -c "import gi; gi.require_version('PangoCairo', '1.0'); from gi.repository import Pango, PangoCairo; import cairo; print('OK')"` and `ffmpeg -version`.

### Step 2: Core Contracts, Layout Engine & AST Security Validator
- Implement `core/models.py` using Pydantic v2 with discriminated union or validated scene props, plus JSON Schema exporter (`schemas/storyboard.schema.json`).
- Implement `core/layout.py`: `CanvasPreset` (`16:9_1080p` = 1920x1080, `9:16_1080p` = 1080x1920, `1:1_1080p` = 1080x1080), `LayoutBox` with normalized coordinate helpers (`nx()`, `ny()`, `nw()`, `nh()`, safe-zone margins, and aspect-aware font scaling).
- Implement `core/atomic.py` (`atomic_write_text` using temp file + `fsync` + `os.replace`).
- Implement `core/security.py`: `validate_scene_ast(source_code: str)` using an **explicit import allowlist** (`math`, `typing`, `dataclasses`, `enum`, `pydantic`, `cairo`, `gi`, `gi.repository`, `kepala_landak`) and blocking `eval`, `exec`, `compile`, `__import__`, `open`, and dangerous dunder attribute access.
- **Gate 2:** Write and pass `tests/test_models.py`, `tests/test_layout.py`, and `tests/test_security_ast.py` (must verify both a valid scene passes and a malicious scene importing `subprocess` or calling `open()` raises `SecurityViolationError`).

### Step 3: Audio-First Engine & Millisecond Probing
- Implement `audio/base.py`: `WordTiming(text, start_ms, end_ms)`, `SynthesizedSegment(audio_path, duration_sec, words)`, `BaseTTSProvider`.
- Implement `audio/edge_provider.py`: synthesize via `edge-tts`, capture `WordBoundary` events for word-level subtitle sync, and cache outputs by `sha256(provider + voice + rate + narration)` inside a project `.cache/audio/` folder.
- Implement `audio/piper_provider.py`: offline fallback provider invoking system `piper` binary if available, raising a clear `TTSProviderUnavailableError` with installation instructions if missing.
- Implement `audio/probe.py`: probe exact duration via `ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1`.
- **Gate 3:** Unit test `probe.py` against a generated 1-second silent audio clip (created via `ffmpeg -f lavfi -i anullsrc=r=44100:cl=mono -t 1`) and verify duration accuracy within `±0.05s`.

### Step 4: PangoCairo Text Engine, Scene Registry & 4 Built-In Scenes
- Implement `renderer/text_engine.py`: PangoCairo helper supporting Pango Markup, auto word-wrapping within a `LayoutBox` width, horizontal/vertical alignment, accurate bounding-box measurement, and word-highlight karaoke subtitle bar rendering.
- Implement `renderer/base_scene.py` and `renderer/registry.py` (validating external/custom scene files through `validate_scene_ast` before loading).
- Implement 4 built-in scenes under `renderer/scenes/`:
  1. `title_card.py` (animated fade/slide kicker, title, subtitle)
  2. `bar_chart.py` (animated horizontal bars eased via cubic ease-out, highlight accent bar, value labels)
  3. `split_compare.py` (side-by-side in 16:9, automatically stacked vertically in 9:16 based on `layout.is_portrait`)
  4. `summary_card.py` (key takeaway bullets + CTA footer)
- **Gate 4 (Single-Frame Visual Smoke Test):** Render 1 PNG frame (`t_norm=0.75`) for BOTH `16:9_1080p` and `9:16_1080p` for each built-in scene without errors. Verify output PNG dimensions match preset resolution.

### Step 5: Zero-Copy BGRA FFmpeg Pipe & Audio Ducking Muxer
- Implement `renderer/pipeline.py`:
  - Phase A: Synthesize & probe all scene segments; compute deterministic timeline (`start_sec`, `duration_sec`, `frame_count`).
  - Phase B: Render each frame to `cairo.ImageSurface(cairo.FORMAT_ARGB32, w, h)` and write `surface.get_data()` directly to `FFmpeg` stdin (`-f rawvideo -pix_fmt bgra -s WxH -r FPS -i pipe:0`). Never dump per-frame PNGs to disk during full video render.
  - Phase C: Concatenate/delay segment VO tracks at exact timestamps. If `bgm_path` is provided and `enable_ducking` is true, apply `asplit=2[vo_sc][vo_mix]` + `sidechaincompress` ducking so VO remains clear and uncut.
  - Support `encoder: "libx264"` (default, `-preset medium -crf 20 -pix_fmt yuv420p`) and optional `"h264_vaapi"` with safe fallback to `libx264` if `/dev/dri/renderD128` is unavailable.
  - Always terminate FFmpeg cleanly on exceptions using `try/finally` and `start_new_session=True` process-group cleanup.
- **Gate 5:** Run an offline smoke test (`tests/test_render_smoke.py`) using a mock/silent `BaseTTSProvider` to render a 4-second 2-scene test video to `/tmp/kl_smoke.mp4`, then verify via `ffprobe` that the MP4 has valid `h264` video + `aac` audio streams and duration within `±0.2s` of expected total.

### Step 6: CLI Wiring & Real Example Verification
- Implement `cli.py` with commands:
  - `kepala-landak validate <storyboard.json>`
  - `kepala-landak preview <storyboard.json> --scene <id> --t 0.75 --preset 16:9_1080p -o preview.png`
  - `kepala-landak render <storyboard.json> --preset 16:9_1080p -o output.mp4`
  - `kepala-landak export-schema -o schemas/storyboard.schema.json`
- Create `examples/gemini4_vs_claude.json` matching the 60-second comparison script.
- **Gate 6:** Run `pytest -q` and `ruff check src tests`. Both must exit with code `0`.

---

## 4. SELF-HEALING & LOOP-BREAKER PROTOCOL
- **Max Retry Limit:** You may attempt at most **3 consecutive fix iterations** on any single failing test, command, or rendering error.
- **Predictive Diagnostics:** If `edge-tts` fails due to network unavailability during tests, DO NOT loop on network retries; run unit/integration tests with a deterministic `SilentMockTTSProvider` and report network status cleanly.
- **Hard Loop-Breaker:** If a Gate still fails after 3 fix attempts, **STOP IMMEDIATELY**. Do not modify unrelated files or weaken assertions to fake a pass. Output a structured failure report detailing the exact error, attempted fixes, and required human intervention.

---

## 5. FINAL OUTPUT CONTRACT (STRICT JSON SUMMARY)
Upon completing Gate 6 (or triggering the Loop-Breaker), end your final response with this exact JSON block:

```json
{
  "phase": "phase_1_core_cli",
  "status": "completed | blocked",
  "gates_passed": [1, 2, 3, 4, 5, 6],
  "files_created": ["list/of/relative/paths"],
  "tests_summary": {
    "pytest_exit_code": 0,
    "ruff_exit_code": 0,
    "smoke_mp4_verified": true
  },
  "blockers": []
}
```
