# Kepala Landak — System Architecture & Engineering Blueprint

> **Deterministic, Local-First, Audio-Driven Programmatic Video Engine & Linux Studio**  
> **License:** GNU General Public License v3.0 (GPLv3)  
> **Primary Target Platform:** Linux Desktop (Arch / EndeavourOS baseline, 8 GB RAM constraint)

---

## 1. Filosofi Desain & Tujuan Inti

**Kepala Landak** memisahkan **mesin produksi video deterministik (0 token AI)** dari **lapisan orkestrasi AI (berkuota)**. Sekali *template* adegan dan *pipeline* terbangun, produksi video berdurasi 60 detik hingga >30 menit hanya membutuhkan perubahan file deklaratif `storyboard.json` dan eksekusi lokal berbasis `PangoCairo` + `FFmpeg`.

Prinsip rekayasa wajib:
1. **Local-First & Zero-Token Core:** Aplikasi wajib berfungsi penuh 100% *offline* tanpa koneksi API AI.
2. **Audio-First Synchronization:** Durasi tiap adegan tidak ditebak manual; sistem men-generate audio TTS terlebih dahulu, mengukur durasi aktual hingga milidetik via `ffprobe`, lalu menskalakan jumlah *frame* animasi secara deterministik.
3. **Low-RAM Discipline (< 1.5 GB Render Footprint):** Tanpa Headless Chromium/Electron. Menggunakan *native* Linux stack (`Tauri v2` + `Python` + `PangoCairo` + *piped* `FFmpeg`).
4. **Security by Design:** Isolasi rahasia via OS Keyring (`KWallet`/`SecretService`), validasi AST *allowlist* untuk *plugin* visual, dan gerbang *Human-in-the-Loop (HITL)* untuk seluruh akses `agy` CLI.

---

## 2. Arsitektur Sistem (4-Layer Local-First Clean Architecture)

```mermaid
flowchart TB
    subgraph L1["Layer 1: Linux Desktop UI (Tauri v2 + React + Tailwind)"]
        UI_ED["Storyboard & JSON Editor"]
        UI_PV["Instant Single-Frame Preview (&lt;50ms PNG)"]
        UI_LOG["PTY Terminal &amp; Render Stream"]
        UI_HITL["HITL Command Approval Modal"]
    end

    subgraph L2["Layer 2: Local Orchestration Backend (Python FastAPI — 127.0.0.1)"]
        API["REST + WebSocket Gateway"]
        VAL["Pydantic v2 Schema Validator"]
        QUEUE["Single-Concurrency Job Worker (SQLite WAL)"]
        ROUTER["Dual-Path Google AI Router"]
    end

    subgraph L3["Layer 3: Deterministic Media Engine (Zero-Token CLI Core)"]
        TTS["BaseTTSProvider (edge-tts / Piper Offline)"]
        PROBE["ffprobe Millisecond Duration Analyzer"]
        AST["AST Static Security Validator (Import Allowlist)"]
        CAIRO["PangoCairo Frame Renderer (Normalized Layout)"]
        FFMPEG["FFmpeg Pipe Muxer (BGRA stdin + Audio Ducking)"]
    end

    subgraph L4["Layer 4: Storage, Secrets &amp; External Binaries"]
        DB[("SQLite WAL<br/>~/.local/share/kepala-landak/studio.db")]
        KEY["OS Keyring<br/>(KWallet / GNOME SecretService)"]
        FS["Project Workspace<br/>(storyboard.json, assets/, out.mp4)"]
        AGY["External CLI: agy (OAuth Google AI Pro)"]
        GAPI["External API: Google AI Studio (Gemini API Key)"]
    end

    UI_ED & UI_PV & UI_LOG & UI_HITL <-->|"HTTP / WS (Localhost)"| API
    API --> VAL --> QUEUE
    API --> ROUTER
    QUEUE --> TTS --> PROBE --> CAIRO -->|"Raw BGRA Pipe (nice/ionice)"| FFMPEG
    AST -->|"Validate Scene Plugin"| CAIRO
    FFMPEG --> FS
    QUEUE <--> DB
    ROUTER -->|"Fast Path: JSON/Script"| GAPI
    ROUTER -->|"Heavy Path: PTY + Allowlist + HITL"| AGY
    ROUTER -.->|"Read Secret"| KEY
```

---

## 3. Alur *Audio-First Deterministic Pipeline*

```mermaid
sequenceDiagram
    autonumber
    participant User as CLI / UI Trigger
    participant Core as Pipeline Orchestrator
    participant TTS as TTS Provider (edge-tts / Piper)
    participant Probe as ffprobe
    participant Scene as PangoCairo BaseScene
    participant FF as FFmpeg (libx264 / h264_vaapi)

    User->>Core: Jalankan render(storyboard.json, preset="16:9_1080p")
    Core->>Core: Validasi Pydantic v2 &amp; AST-check seluruh plugin scene
    loop Untuk setiap segmen di storyboard.scenes
        Core->>TTS: Generate audio segmen + metadata WordBoundary
        TTS-->>Core: segment_i.mp3 + word_timestamps.json
        Core->>Probe: Ukur durasi presisi (ms)
        Probe-->>Core: duration_sec (mis. 6.42s) + padding_ms
    end
    Core->>Core: Hitung timeline absolut &amp; total_frames = round(dur * fps)
    Core->>FF: Spawn proses FFmpeg (stdin: rawvideo BGRA, audio: VO + BGM)
    loop Untuk setiap frame f dari 0 sampai total_frames - 1
        Core->>Scene: render_frame(ctx, t_norm, layout_box, active_words, props)
        Scene-->>Core: Surface memoryview (BGRA zero-copy)
        Core->>FF: Tulis buffer frame ke stdin pipe
    end
    Core->>FF: Tutup stdin, eksekusi filtergraph sidechaincompress (BGM ducking)
    FF-->>User: Output final output.mp4 (sinkron 100% tanpa drift)
```

---

## 4. Dual-Path AI Router & Keamanan Eksekusi Terminal

```mermaid
flowchart LR
    REQ["Permintaan AI dari UI"] --> CLASS{"Klasifikasi Tugas"}
    CLASS -->|"Edit JSON / Tulis Naskah / Revisi Teks"| FAST["Fast Path: GoogleGenAIProvider"]
    CLASS -->|"Buat Template Scene Baru / Refactor Kode"| HEAVY["Heavy Path: AgyCliBridge"]

    FAST -->|"Ambil Key dari OS Keyring"| GEM["Gemini Developer API (Structured JSON Output)"]
    GEM --> SCHEMA["Validasi Pydantic Strict"]
    SCHEMA -->|"Valid"| SAVE["Atomic Write storyboard.json"]
    SCHEMA -->|"Invalid (max 2x retry)"| FAST

    HEAVY --> JAIL["Workspace Jail (cwd terkunci) + Command Allowlist"]
    JAIL --> HITL{"Konfirmasi Pengguna (HITL Modal)"}
    HITL -->|"Tolak"| ABORT["Batalkan &amp; Catat Audit Log"]
    HITL -->|"Setujui"| PTY["Subprocess PTY (os.setsid + Hard Timeout)"]
    PTY --> ASTCHK["AST Static Import Validator"]
    ASTCHK -->|"Lulus"| SMOKE["Single-Frame Smoke Render (1 PNG)"]
    ASTCHK -->|"Gagal (Import Terlarang)"| QUAR["Blokir &amp; Karantina File Scene"]
    SMOKE -->|"Lulus"| REG["Registrasi Scene ke Registry"]
```

---

## 5. Struktur Direktori Monorepo

```text
kepala-landak/
├── LICENSE                         # GNU General Public License v3.0
├── NOTICE                          # Atribusi dependensi sistem & third-party
├── README.md                       # Dokumentasi instalasi & quickstart
├── ARCHITECTURE.md                 # Dokumen cetak biru ini
├── pyproject.toml                  # Konfigurasi paket Python (PEP 621), ruff, pytest
├── schemas/
│   └── storyboard.schema.json      # JSON Schema formal (auto-export dari Pydantic v2)
├── src/
│   └── kepala_landak/
│       ├── __init__.py
│       ├── cli.py                  # Entrypoint CLI (render, preview, validate, init)
│       ├── core/
│       │   ├── config.py           # XDG Base Directory paths & hardware encoder detection
│       │   ├── models.py           # Kontrak Pydantic v2 (Storyboard, Scene, Theme, Audio)
│       │   ├── layout.py           # Responsive Safe-Zone & Normalized Coordinate Engine
│       │   ├── security.py         # AST Static Import Allowlist Validator
│       │   └── atomic.py           # Atomic file write (.tmp -> os.replace)
│       ├── audio/
│       │   ├── base.py             # Abstract BaseTTSProvider & WordTimestamp dataclass
│       │   ├── edge_provider.py    # Implementasi edge-tts + WordBoundary parser
│       │   ├── piper_provider.py   # Fallback offline Piper TTS (ONNX lokal)
│       │   └── probe.py            # Wrapper ffprobe durasi milidetik
│       ├── renderer/
│       │   ├── base_scene.py       # Kontrak murni BaseScene (render_frame)
│       │   ├── registry.py         # Dynamic scene loader + AST gatekeeper
│       │   ├── text_engine.py      # Wrapper PangoCairo (markup, auto-wrap, karaoke box)
│       │   ├── pipeline.py         # Frame generator -> FFmpeg BGRA pipe + audio muxer
│       │   └── scenes/             # Built-in deterministic scene plugins
│       │       ├── title_card.py
│       │       ├── bar_chart.py
│       │       ├── split_compare.py
│       │       └── summary_card.py
│       └── ai/                     # [Fase 2] Dual-Path AI Router & AgyCliBridge
│           ├── base_provider.py    # Provider-agnostic interface
│           ├── google_genai.py     # Google AI Studio API + OS Keyring
│           └── agy_bridge.py       # PTY wrapper, allowlist, loop-breaker, os.setsid
├── backend/                        # [Fase 2] FastAPI local daemon + SQLite WAL queue
├── desktop/                        # [Fase 3] Tauri v2 + React + Tailwind Linux UI
├── packaging/                      # [Fase 4] AUR PKGBUILD & AppImage builder
├── examples/
│   └── gemini4_vs_claude.json      # Contoh storyboard siap render (uji integrasi)
└── tests/
    ├── test_models.py
    ├── test_security_ast.py
    ├── test_layout.py
    └── test_render_smoke.py        # Uji render 1 frame PNG & validasi durasi MP4
```

---

## 6. Kontrak Data Inti (`storyboard.json`)

Semua koordinat visual dikelola oleh *layout engine* dalam ruang ternormalisasi $[0.0, 1.0]$ berdasarkan `canvas.preset`, sehingga satu JSON dapat di-render ke `16:9_1080p`, `9:16_1080p`, atau `1:1_1080p` tanpa mengubah isi adegan.

```json
{
  "schema_version": "1.0",
  "project_id": "gemini4-vs-claude-pro",
  "canvas": {
    "preset": "16:9_1080p",
    "fps": 30,
    "encoder": "libx264",
    "safe_margin_ratio": 0.06
  },
  "theme": {
    "background_hex": "#0B0F19",
    "surface_hex": "#161E2E",
    "text_primary_hex": "#F8FAFC",
    "text_muted_hex": "#94A3B8",
    "accent_hex": "#38BDF8",
    "font_family": "Inter"
  },
  "audio": {
    "tts_provider": "edge",
    "voice": "id-ID-ArdiNeural",
    "rate": "+8%",
    "fallback_provider": "piper",
    "bgm_path": null,
    "bgm_volume_db": -16.0,
    "enable_ducking": true
  },
  "subtitles": {
    "enabled": true,
    "mode": "word_highlight",
    "position_y_norm": 0.88
  },
  "scenes": [
    {
      "id": "intro_01",
      "type": "title_card",
      "narration": "Gemini 4 punya Hydrogen, Neon, Carbon, dan Argon. Di paket Pro, siapa yang lebih pintar?",
      "padding_after_ms": 350,
      "props": {
        "kicker": "BENCHMARK 2026",
        "title": "Gemini 4 vs <b>Claude Pro</b>",
        "subtitle": "Perbandingan Paket Pro &amp; Skor Independen"
      }
    },
    {
      "id": "chart_01",
      "type": "bar_chart",
      "narration": "Di tes independen Artificial Analysis: Neon 61, Carbon 60, Opus lima titik lima 59.",
      "padding_after_ms": 400,
      "props": {
        "heading": "Artificial Analysis Intelligence Index",
        "max_value": 70,
        "items": [
          { "label": "Gemini 4 Neon", "value": 61, "highlight": true },
          { "label": "Gemini 4 Carbon", "value": 60, "highlight": false },
          { "label": "Claude Opus 5.5", "value": 59, "highlight": false }
        ]
      }
    }
  ]
}
```

---

## 7. Kontrak Plugin Scene & AST Security Sandbox

### 7.1 Interface Murni `BaseScene`
Setiap *scene* wajib bersifat *pure/stateless* terhadap waktu ternormalisasi `t_norm` ($0.0 \rightarrow 1.0$) agar UI mampu melakukan *random-access seek* dan *instant single-frame preview* tanpa merender adegan sebelumnya.

```python
from abc import ABC, abstractmethod
from typing import ClassVar, Type
import cairo
from pydantic import BaseModel

class BaseScene(ABC):
    # Nama unik yang dicocokkan dengan field "type" di storyboard.json
    scene_type: ClassVar[str]
    # Skema validasi props spesifik scene agar error terdeteksi sebelum render dimulai
    props_schema: ClassVar[Type[BaseModel]]

    @abstractmethod
    def render_frame(
        self,
        ctx: cairo.Context,
        t_norm: float,
        layout: "LayoutBox",
        theme: "ThemeConfig",
        props: BaseModel,
    ) -> None:
        """
        Menggambar 1 frame ke Cairo Context.
        DILARANG melakukan I/O disk, panggilan jaringan, atau mutasi state global
        agar paralelisme preview dan determinisme frame tetap terjamin.
        """
```

### 7.2 Kebijakan AST Static Validator (`core/security.py`)
Sebelum *plugin* adegan dari direktori proyek atau hasil generasi `agy` CLI dimuat via `importlib`, modul wajib lolos pemeriksaan AST:
* **Allowed Imports Only:** `math`, `typing`, `dataclasses`, `enum`, `pydantic`, `cairo`, `gi`, `gi.repository`, `kepala_landak.*`.
* **Blocked Builtins/Calls:** `eval`, `exec`, `compile`, `__import__`, `open`, `breakpoint`, serta akses atribut *dunder* berbahaya (`__subclasses__`, `__globals__`, `__builtins__`).

---

## 8. Skema Database Embedded (`SQLite WAL` — Fase 2)

Disimpan di `~/.local/share/kepala-landak/studio.db` dengan `PRAGMA journal_mode=WAL; PRAGMA foreign_keys=ON;`.

```sql
CREATE TABLE projects (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    workspace_path TEXT NOT NULL UNIQUE,
    default_preset TEXT NOT NULL DEFAULT '16:9_1080p',
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
);

CREATE TABLE render_jobs (
    id TEXT PRIMARY KEY,
    project_id TEXT NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    status TEXT NOT NULL CHECK (status IN ('queued', 'running', 'completed', 'failed', 'cancelled')),
    preset TEXT NOT NULL,
    output_path TEXT,
    pid INTEGER,                       -- Untuk kill process group (os.setsid) saat Cancel
    duration_sec REAL,
    error_message TEXT,
    started_at TEXT,
    finished_at TEXT
);

CREATE TABLE agent_audit_logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    project_id TEXT REFERENCES projects(id) ON DELETE SET NULL,
    provider TEXT NOT NULL,            -- 'google_genai' | 'agy_cli'
    command_or_prompt TEXT NOT NULL,
    hitl_approved INTEGER NOT NULL DEFAULT 0,
    tokens_in INTEGER DEFAULT 0,
    tokens_out INTEGER DEFAULT 0,
    exit_code INTEGER,
    created_at TEXT NOT NULL
);
```

---

## 9. Matriks Analisis *Edge Cases*, *Trade-offs*, & Mitigasi SPOF

| Kategori | Masalah / Ancaman | Trade-off Arsitektural | Mitigasi Wajib di Kode |
| :--- | :--- | :--- | :--- |
| **Memory (Edge Case)** | OOM Killer pada RAM 8 GB saat render 1080p + UI/IDE berjalan bersamaan. | Mengorbankan paralelisme multi-job demi stabilitas mesin lokal. | `Single-Concurrency Worker`, *zero-copy* `BGRA` pipe langsung ke `FFmpeg` (tanpa menulis ribuan PNG), dan `nice -n 10 ionice -c 3`. |
| **Audio SPOF** | `edge-tts` menggunakan endpoint tidak resmi Microsoft yang sewaktu-waktu bisa *rate-limit* atau *offline*. | Menambah ukuran model lokal (~60 MB ONNX) jika memakai fallback. | Abstraksi `BaseTTSProvider` dengan fallback otomatis ke **Piper TTS** lokal dan *cache* hash SHA-256 (`narration + voice + rate`) agar segmen yang sama tidak di-generate ulang. |
| **FFmpeg Filtergraph (Edge Case)** | Stream VO habis dikonsumsi oleh `sidechaincompress` sehingga suara narasi hilang di output. | Sedikit menambah kompleksitas argumen `-filter_complex`. | Wajib gunakan `asplit=2[vo_sc][vo_mix]` agar satu cabang memicu *ducking* BGM dan cabang kedua masuk ke `amix`. |
| **AI Subprocess (Edge Case)** | `agy` CLI menunggu input interaktif atau meninggalkan proses yatim (*zombie*) saat dibatalkan. | Kompleksitas manajemen `pty` di Linux. | Eksekusi dalam *session leader* baru (`start_new_session=True`), *non-blocking PTY reader*, *hard timeout*, dan `os.killpg(pgid, SIGTERM)` saat dibatalkan. |
| **Security (Edge Case)** | Kode *plugin scene* hasil AI mengandung `os.system` atau membaca `~/.ssh`. | Membatasi pustaka eksternal di dalam file *scene*. | AST Import Allowlist sebelum `importlib` + Workspace Jail + HITL Modal untuk seluruh eksekusi `agy`. |
| **Data Integrity (SPOF)** | Laptop mati mendadak saat menyimpan `storyboard.json` menyebabkan JSON terpotong/korup. | Tambahan 1 operasi `rename` di filesystem. | Gunakan pola `atomic_write` (tulis ke `.tmp`, `fsync`, lalu `os.replace`) dan SQLite `WAL` mode. |

---

## 10. Dependensi Sistem (EndeavourOS / Arch Linux) & Peta Jalan

### Setup Lingkungan Pengembangan (EndeavourOS)
```bash
# 1. Dependensi native sistem (menghindari kompilasi ulang C untuk PyGObject)
sudo pacman -S --needed python python-gobject python-cairo pango cairo ffmpeg

# 2. Buat virtual environment yang mewarisi binding GTK/Pango/Cairo sistem
python -m venv --system-site-packages .venv
source .venv/bin/activate

# 3. Instal paket proyek dalam mode editable beserta alat uji
pip install -e ".[dev]"
```

### Peta Jalan Rilis
* **Fase 1 (MVP Core CLI Engine — Target Saat Ini):** Kontrak Pydantic v2, `PangoCairo` Text Engine, *Audio-First Pipeline* (`edge-tts` + `ffprobe` + `FFmpeg` BGRA pipe & *ducking*), AST Security Validator, 4 *built-in scenes* responsif (`16:9` & `9:16`), dan CLI `kepala-landak`.
* **Fase 2 (Local Backend & Dual-Path AI):** FastAPI daemon, SQLite WAL single-worker queue, OS Keyring (`keyring`), `GoogleGenAIProvider`, dan `AgyCliBridge` dengan PTY + HITL.
* **Fase 3 (Linux Desktop Studio):** Tauri v2 + React UI (*storyboard cards*, *instant preview*, *streaming log*, HITL approval dialog).
* **Fase 4 (Open-Source Release):** GitHub Actions CI, dokumentasi kontributor, paket **AUR `PKGBUILD`** & **AppImage**.
