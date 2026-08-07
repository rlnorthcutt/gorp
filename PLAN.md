# PLAN.md — `gorp`

> Repository: `rlnorthcutt/gorp` · Binary: `gorp`

A local-first, terminal-native meeting transcriber for Linux. Captures microphone and system audio concurrently via PipeWire, transcribes with embedded `whisper.cpp`, lets you take timestamped notes during the call, and exports a clean Markdown transcript into a category-organized directory tree.

This document is the build specification. It supersedes the earlier design doc where they conflict.

---

## 0. Scope

### In scope (v1.0)

- Dual-stream audio capture (mic + system output monitor) via PipeWire
- Local speech-to-text via `whisper.cpp` (CPU), with switchable models
- Live TUI with transcript pane, notes pane, and speaker roster
- **Headless mode (`--no-tui`)** — the recording pipeline is fully decoupled from the TUI
- Absolute mic gate with live calibration, plus a capture on/off toggle
- Timestamped notes with `note` / `question` / `action` classification, deletable
- Manual speaker labeling with sticky forward-assignment
- Crash-safe append-only session log; export is a pure render over that log
- Category-based directory routing and deterministic file naming
- Settings screen backed by a YAML config file
- Session recovery and re-export

### Explicitly out of scope (v1.0)

- **LLM summarization of any kind.** No Ollama, no API calls, no "enhanced notes." The output is a faithful transcript plus the user's own notes. Downstream summarization consumes `session.jsonl` (§4.4) as a separate concern. Do not add summarization hooks, prompt templates, or provider abstractions "for later" — they will accrete.
- **Automatic diarization.** No speaker embeddings, no clustering, no `tinydiarize`. See §7.
- **Audio retention by default.** Nothing but the event log touches disk. See §6.6.
- Non-Linux platforms. No macOS, no Windows, no WSL audio.
- Calendar integration, cloud sync, web UI, mobile.
- Real-time word-by-word streaming display. Text appears at utterance boundaries. See §6.3.
- Changing a session's title or category once recording has started.

### Non-goals that sound like goals

"Zero-dependency" from the original doc is **not** a project goal and should not appear in the README. The accurate claim is: *no network access at runtime, no cloud services, a single binary plus one model file.* The build requires a C++ toolchain and PipeWire must be present on the host. Say that plainly.

---

## 1. Locked decisions

These were decided before the plan was written. Do not relitigate them in code review.

| Decision | Choice | Consequence |
|---|---|---|
| Summarization | None | Drops all LLM dependencies; §11 export is deterministic |
| Speaker attribution | Dual-stream YOU/THEM + manual labels | No diarization model; drops `tinydiarize` risk; plain `small.en` |
| ASR integration | cgo bindings to `whisper.cpp` | Single binary; `CGO_ENABLED=1`; no cross-compilation; see §1.1 |
| Audio capture | `pw-record` subprocess, not libpipewire cgo | Avoids a second cgo surface; trivially mockable |
| Config format | YAML at `~/.config/gorp/config.yaml` | Matches the house TUI convention |
| Segmentation | Silence-gated utterances, not sliding windows | No overlap de-duplication; costs latency |
| Mic gating | Absolute dBFS gate ahead of the VAD | Deterministic and user-tunable; see §6.4 |
| Audio retention | None by default; `--keep-audio` per-session flag | No config key, no ongoing disk cost |
| Model switching | Between sessions, via a registry | One context ever loaded; no memory cost |
| Title / category | Locked at session start | No mutation events; path resolved once |
| Note editing | Delete only, via tombstone event | Log stays append-only; no edit mode needed |
| Headless mode | v1 requirement | Pipeline must be TUI-independent from Phase 5; see §2.1 |

### 1.1 Why cgo bindings for whisper, and the escape hatch

Three options were on the table:

1. **cgo bindings** (`whisper.cpp/bindings/go`) — model loads once into the process, direct control over every `whisper_full_params` field, no IPC, no serialization, no child-process lifecycle. Costs: `CGO_ENABLED=1`, a C++ toolchain at build time, no `GOOS`/`GOARCH` cross-compilation, and release artifacts built per-arch in CI containers.
2. **`whisper-cli` subprocess per chunk** — reloads the model on every invocation, roughly 1–2s of dead time per utterance for a `small` model. Disqualifying for a streaming workload. Rejected.
3. **`whisper-server` over HTTP** — model stays resident, clean process separation, pure-Go client. But it adds child-process lifecycle management (spawn, health-check, port allocation, orphan cleanup, restart-on-crash), forces a WAV encode/decode per segment, and hides decoder parameters behind whatever the server exposes.

**Choose option 1.** For a Linux-only tool shipping prebuilt release binaries, cross-compilation was never available anyway, so the main cost of cgo is already sunk. The benefit — full parameter control and no IPC — matters for tuning latency and suppressing hallucination on silence.

**Escape hatch:** all ASR access goes through the `asr.Engine` interface (§5). If the cgo bindings prove unmaintained or the build becomes painful, an HTTP-backed implementation is a single new file with no changes anywhere else. Build the mock implementation first, in Phase 1, so the rest of the system is never blocked on the bindings compiling.

---

## 2. Architecture

```
┌──────────────┐   ┌──────────────┐
│  pw-record   │   │  pw-record   │   subprocesses, raw f32le @16kHz mono
│  (mic src)   │   │(sink.monitor)│
└──────┬───────┘   └──────┬───────┘
       │ stdout           │ stdout
┌──────▼───────┐   ┌──────▼───────┐
│ Source: mic  │   │Source: system│   audio.Source — Frame{Stream,PCM,Offset}
└──────┬───────┘   └──────┬───────┘
       │                  │
┌──────▼───────┐          │          mic only: absolute dBFS gate (§6.4)
│  Mic gate    │          │          gates the DECISION, not the buffer
└──────┬───────┘          │
┌──────▼───────┐   ┌──────▼───────┐
│  Segmenter   │   │  Segmenter   │   VAD + hangover → Utterance
└──────┬───────┘   └──────┬───────┘
       └────────┬─────────┘
                ▼
        ┌───────────────┐
        │ bounded chan  │  cap = asr.queue_depth (default 8). Full → drop oldest,
        │  (Utterance)  │  emit GapEvent, flag degraded. NEVER grows.
        └───────┬───────┘
                ▼
        ┌───────────────┐
        │  ASR worker   │  single goroutine, one whisper ctx, serial decode
        │  (asr.Engine) │
        └───────┬───────┘
                ▼
        ╔═══════════════╗
        ║  Controller   ║  owns the pipeline + event log. Knows nothing
        ║ (session pkg) ║  about the TUI. See §2.1.
        ╚═══════┬═══════╝
                │ Observer
       ┌────────┴────────┐
       ▼                 ▼
┌─────────────┐   ┌─────────────┐
│ TUI observer│   │  headless   │
│→ prog.Send()│   │  observer   │
└─────────────┘   └─────────────┘
```

### 2.1 The Controller boundary

Because `--no-tui` is a v1 requirement, the pipeline cannot reach into the TUI or vice versa. `internal/session.Controller` owns everything below the observer line and exposes a narrow command surface:

```go
type Controller interface {
    Start(ctx context.Context) error
    Pause() error
    Resume() error
    SetMicEnabled(on bool)          // M in the TUI
    SetMicGate(dbfs float64)        // live calibration
    AddNote(kind NoteKind, text string, anchorMs int64) (string, error)
    DeleteNote(id string) error
    AddSpeaker(label string) (string, error)
    RenameSpeaker(id, label string) error
    AssignSpeaker(segmentID, speakerID string, sticky bool) error
    Stop() (exportPath string, err error)
    Subscribe(Observer)
}

type Observer interface {
    OnEvent(events.Event)              // everything that gets logged
    OnLevel(StreamID, dbfs float64)    // ~20 Hz, NOT logged
    OnStatus(Status)                   // queue depth, degraded flags, device state
}
```

**Contract:** observers are read-only. Nothing outside the Controller mutates pipeline state. The TUI observer does exactly one thing — forward to `program.Send()`. The headless observer prints one line per segment to stdout.

Audio levels are deliberately *not* events. At 20 Hz they would bloat the log by two orders of magnitude for data nobody reads after the fact.

**Threading contract.** Bubble Tea's `Update` loop is single-threaded and `View` must be pure. All audio, VAD, and inference work happens in goroutines that never touch the model. Messages carry values, not pointers into live buffers.

**Ordering.** Inference is async, so a system-stream utterance may finish decoding after a later mic utterance. The transcript is a slice kept sorted by `StartMs`; segments are inserted in position, not appended.

---

## 3. Repository layout

```
gorp/
├── main.go                     # flag parsing, wiring — keep thin
├── go.mod
├── Makefile
├── PLAN.md
├── README.md
├── LICENSE                     # Apache-2.0
├── NOTICE                      # whisper.cpp / ggml attribution
├── config.example.yaml
│
├── internal/
│   ├── config/
│   │   ├── config.go           # schema, defaults, YAML load, validation
│   │   └── config_test.go
│   ├── storage/
│   │   ├── path.go             # sanitization, tilde expansion, collision suffix
│   │   ├── path_test.go
│   │   ├── log.go              # JSONL event log writer, fsync policy
│   │   ├── recover.go          # scan for incomplete sessions
│   │   └── export.go           # fold(events) -> markdown
│   ├── events/
│   │   └── events.go           # event union type + JSON marshalling
│   ├── session/
│   │   ├── controller.go       # THE boundary — see §2.1
│   │   ├── observer.go
│   │   └── controller_test.go  # drives the pipeline with zero TUI
│   ├── headless/
│   │   └── headless.go         # --no-tui observer + signal handling
│   ├── audio/
│   │   ├── source.go           # Source interface, Frame type
│   │   ├── pipewire.go         # pw-record subprocess driver
│   │   ├── devices.go          # device discovery via pw-dump
│   │   ├── gate.go             # absolute dBFS mic gate
│   │   ├── wavfile.go          # --from-wav test source
│   │   └── resample.go
│   ├── vad/
│   │   ├── vad.go              # Detector interface
│   │   ├── energy.go
│   │   ├── segmenter.go        # hangover state machine, pre-roll ring
│   │   └── segmenter_test.go
│   ├── asr/
│   │   ├── engine.go           # Engine interface, Utterance/Result
│   │   ├── registry.go         # model catalog + download/verify
│   │   ├── whisper_cgo.go      # //go:build whisper
│   │   ├── mock.go             # deterministic, sidecar-JSON driven
│   │   └── worker.go           # queue, backpressure, gap emission
│   ├── speakers/
│   │   ├── roster.go
│   │   └── roster_test.go
│   └── tui/
│       ├── types.go            # model structs, enums, msg types
│       ├── model.go            # Init, layout calculation
│       ├── update.go           # dispatcher only
│       ├── update_keyboard.go  # focus-mode-aware key handling
│       ├── update_mouse.go
│       ├── view.go
│       ├── view_startup.go
│       ├── view_recording.go
│       ├── view_settings.go
│       ├── view_export.go
│       ├── styles.go
│       └── keys.go             # single source of truth for the keymap
│
├── third_party/
│   └── whisper.cpp/            # git submodule, pinned tag
│
└── testdata/
    ├── audio/
    ├── sessions/
    └── exports/
```

Follow the house TUI rules: one file one responsibility, 500 lines soft ceiling, 800 hard. `update.go` dispatches and nothing else.

---

## 4. Data model — the event log

**This is the most important section.** The original design only wrote output at "Stop & Export," which means one OOM, one suspend, or one PipeWire restart loses a two-hour meeting. That is unacceptable for a recording tool.

Every state change is appended as a JSON line to:

```
~/.local/state/gorp/sessions/<session-id>/session.jsonl
```

`<session-id>` is `<RFC3339-compact>-<6 random hex>`, e.g. `20260807T143012-a3f9c1`. The session directory lives in XDG state, **not** in `~/Meetings` — the transcripts directory stays clean and contains only exported Markdown.

### 4.1 Event types

```go
type Event struct {
    Seq  int64           `json:"seq"`
    T    int64           `json:"t"`     // ms since session start
    Kind string          `json:"kind"`
    Data json.RawMessage `json:"data"`
}
```

| Kind | Payload |
|---|---|
| `session_start` | `{id, started_at, title, category, base_dir, planned_path, model_id, config_hash, app_version}` |
| `segment` | `{id, stream, start_ms, end_ms, text, speaker_id, avg_logprob, no_speech_prob}` |
| `note` | `{id, kind: note\|question\|action, text, anchor_ms, created_ms}` |
| `note_delete` | `{id}` — tombstone; the original event stays in the log |
| `speaker_add` | `{id, label, stream}` |
| `speaker_rename` | `{id, label}` |
| `assign` | `{segment_id, speaker_id, sticky}` |
| `mic_toggle` | `{enabled}` |
| `gap` | `{stream, start_ms, end_ms, reason}` |
| `pause` / `resume` | `{}` |
| `session_end` | `{ended_at, export_path}` |

`gap.reason` ∈ `queue_full | device_lost | paused | mic_disabled | echo_suppressed`.

Title and category appear **only** in `session_start`. They are immutable for the life of the session, which is why there is no `meta_update` event.

### 4.2 Invariants

- The log is **append-only**. Corrections are new events (`speaker_rename`, `assign`, `note_delete`), never rewrites. This makes every label change retroactive for free, and makes a deleted note recoverable by hand from the JSONL.
- `export.go` is a **pure fold** over the event slice. Same log in, byte-identical Markdown out. Golden-file testable, and it makes `--export <session-id>` and `--recover` the same code path.
- Any log ending without `session_end` is incomplete and is offered for recovery on next launch.
- Fsync after every `note` and `note_delete` (user-authored, most painful to lose) and otherwise every 2 seconds or 32 events, whichever comes first.
- Mic-gated silence is **not** a gap. Gaps mean failure, not quiet. `mic_disabled` is the one exception — an explicit `M` toggle does emit a gap, because the user should see in the transcript where they muted.

### 4.3 Recovery

On startup, scan the sessions directory. If any log lacks `session_end`, show a recovery prompt before the startup modal:

```
Found 1 unfinished session from 2026-08-07 14:30 ("architecture sync", 47 min).
  [ Export it ]   [ Discard ]   [ Leave it for now ]
```

Exporting an unfinished session appends a `session_end` and renders normally, with a note in the front matter that the session ended unexpectedly.

### 4.4 The log is the machine-readable artifact

`session.jsonl` — not the Markdown — is what a downstream summarizer should consume. It carries per-segment text, precise timing, stream origin, and resolved speaker as structured JSON, with the user's notes anchored in the same timeline.

`retention.keep_session_log` defaults to `true` precisely so this stays available after export. Document it in the README under a short "Piping to an LLM" section: point at the schema, note that `export.go`'s fold is a worked example of consuming it, and stop there. No summarization code lands in this repo.

---

## 5. Core interfaces

Define these in Phase 1 and build everything against them. Every one has a mock so the full pipeline runs with no hardware and no model.

```go
// internal/audio
type StreamID string
const (
    StreamMic    StreamID = "mic"
    StreamSystem StreamID = "system"
)

type Frame struct {
    Stream StreamID
    PCM    []float32     // 16 kHz, mono, [-1,1]
    Offset time.Duration // from session start
}

type Source interface {
    Start(ctx context.Context) (<-chan Frame, error)
    Err() error   // non-nil after the channel closes abnormally
    Close() error
}

// internal/vad
type Detector interface {
    IsSpeech(pcm []float32) bool  // one 20 ms frame
    Reset()
}

// internal/asr
type Utterance struct {
    ID      string
    Stream  StreamID
    PCM     []float32
    StartMs int64
    EndMs   int64
}

type Result struct {
    UtteranceID  string
    Text         string
    AvgLogProb   float64
    NoSpeechProb float64
}

type Engine interface {
    Transcribe(ctx context.Context, u Utterance) (Result, error)
    ModelID() string
    Close() error
}
```

`asr.Engine` has three implementations: `whisperEngine` (cgo, build-tagged), `mockEngine` (returns text from a sidecar JSON keyed by utterance index — deterministic, used in all integration tests), and optionally `httpEngine` later.

---

## 6. Audio pipeline

### 6.1 Capture

Shell out to `pw-record`, one process per stream, reading raw float32 little-endian from stdout. This confines cgo to whisper and makes the capture layer testable by swapping in a process that reads from a file.

```
pw-record --target=<node-id> --rate=16000 --channels=1 --format=f32 --raw -
```

Verify the exact flag names against `pw-record --help` during Phase 2 — if `--raw` is unavailable in the installed version, parse and skip the 44-byte WAV header instead. If `pw-record` is missing entirely, fall back to `parec --device=<name> --rate=16000 --channels=1 --format=float32le --raw` from `pulseaudio-utils`.

**Device selection.** Enumerate with `pw-dump` (JSON output; parse it, do not regex it).

- Mic: the default `Audio/Source` node.
- System: the `.monitor` source of the default `Audio/Sink`.

Config allows pinning either by node name. `--list-devices` prints the resolved table and exits. If the system monitor cannot be resolved, warn loudly and record mic-only rather than failing — a one-sided transcript beats no transcript.

**Device loss mid-session.** If a `pw-record` process exits non-zero, emit a `gap`, show a persistent warning banner, and retry with exponential backoff (1s, 2s, 4s, capped at 30s). Never abort the session — the other stream keeps recording.

### 6.2 Mute is not what you think it is

Muting in Zoom, Meet, or Teams is an **application-level** mute. It stops your audio going out to the call; PipeWire keeps delivering the raw microphone source, and `pw-record` captures straight through it. Anyone whose mental model is "muted means not recorded" will be wrong, and will discover it in the transcript.

Two requirements follow:

1. **`M` toggles capture in-app.** `Controller.SetMicEnabled(false)` stops feeding mic frames to the segmenter and emits a `gap` with reason `mic_disabled`. This is the reliable control, and it is the one the app owns.
2. **Surface the PipeWire source mute state in the header.** Poll the default source's `mute` property from `pw-dump` every few seconds and render it. When the OS source is muted, show `Mic ⊘ muted (OS)`; when the app toggle is off, show `Mic ⊘ off`. The app should tell the truth about what it is hearing, not what the user assumes.

### 6.3 Segmentation — why silence-gating, not sliding windows

The naive streaming approach feeds overlapping 30s windows to whisper and then de-duplicates the overlapping text, which is fiddly, error-prone, and produces visible jitter as provisional text gets rewritten.

Silence-gated segmentation avoids the problem entirely: cut on silence, decode each utterance exactly once, nothing to reconcile.

**State machine** (20 ms frames):

| Parameter | Default | Meaning |
|---|---|---|
| `min_speech_ms` | 600 | Below this, discard as noise |
| `silence_ms` | 700 | Trailing silence that closes an utterance |
| `max_segment_ms` | 25000 | Hard cut even mid-speech (whisper's context is 30s) |
| `preroll_ms` | 300 | Audio retained *before* speech onset |
| `tail_ms` | 300 | Audio retained after the silence trigger |

Keep a rolling pre-roll ring buffer so the first phoneme isn't clipped. On a `max_segment_ms` forced cut, skip the tail — cut at a local energy minimum in the last 500 ms if one exists, otherwise cut hard.

**The tradeoff, stated plainly:** text appears after the speaker stops talking, not while they talk. Perceived latency is `silence_ms + inference_time`, roughly 1.5–3s. For a meeting tool where you're listening anyway, this is the right trade. The UI must show an in-flight indicator (a dim `▌ transcribing…` line) so the delay reads as "working" rather than "broken."

**VAD implementation.** v1 is energy-based with an adaptive noise floor: track the 10th percentile of frame RMS over a 3s window as the floor, treat a frame as speech when RMS exceeds the floor by a configurable margin (default 9 dB). Behind the `vad.Detector` interface so Silero-via-ONNX can drop in later without touching the segmenter.

### 6.4 The absolute mic gate

The VAD is *adaptive* — it chases the noise floor, which is what you want for varying rooms but means the user has no fixed handle on it. The gate is *absolute* and deterministic: a dBFS threshold the user sets and can see working.

```
frame RMS → dBFS
  below audio.mic.gate_dbfs  → forced not-speech, VAD not consulted
  at or above                → VAD decides
```

**The implementation detail that matters:** the gate controls the **speech/not-speech decision only**. Every frame still enters the pre-roll ring buffer regardless of level. Gating frames *before* the buffer clips word onsets — plosives and fricatives ramp up through the threshold, and you lose the first consonant of the utterance that tripped the gate. Buffer everything; gate the decision.

Applies to the mic stream only. System audio arrives at whatever level the remote party sends and gating it would silently drop quiet speakers.

**Calibration UI.** An abstract dB number is unusable. The startup screen shows a live meter with a movable threshold marker:

```
  Mic gate   -40 dB   ▁▃▅▇▅▃▁  ├────┼──────────┤   ← → adjust
```

`←`/`→` moves it in 1 dB steps while you talk, and the meter shows whether you're currently passing. Also adjustable mid-session from Settings-lite (`g`), because rooms change.

Interaction with §6.2: gate-silenced periods emit **no** events at all. Only the explicit `M` toggle emits a `gap`.

### 6.5 The speaker-bleed problem

Without headphones, the microphone re-captures whatever comes out of the speakers, so every remote utterance transcribes twice: once from the system monitor, once from the mic, attributed to YOU. This poisons speaker attribution — it's a correctness bug, not a cosmetic one.

Mitigations, in order:

1. **Detect and warn.** At startup, if the default sink is not a headphone/headset profile, warn in the startup modal: *"Speakers detected — use headphones or your mic will re-capture remote audio."*
2. **Cross-stream duplicate suppression.** If a mic utterance overlaps a system utterance in time and normalized text similarity exceeds a threshold (Levenshtein ratio > 0.8), drop the mic one and log a `gap` with reason `echo_suppressed`. A post-ASR filter in `asr/worker.go`, on by default (`audio.echo_suppression: true`). A fallback, not a substitute for headphones.
3. Document `pactl load-module module-echo-cancel` in the README. Do not load PipeWire modules from the app.

The mic gate helps here too — speaker bleed is usually well below direct speech level, so a well-set gate suppresses much of it before the VAD ever sees it.

### 6.6 Backpressure and retention

The utterance channel is bounded at `asr.queue_depth` (default 8, roughly 3 minutes of buffered speech). When full: **drop the oldest queued utterance**, emit a `gap`, set the stream to `degraded`. Dropping the oldest keeps the transcript current instead of falling further behind. Never grow the queue without bound — an unbounded queue on a 90-minute call is an OOM with extra steps.

**Audio is never written to disk.** There is no `keep_audio` config key. The one escape hatch is `--keep-audio`, a per-invocation flag that writes each utterance to `<session-dir>/audio/<utterance-id>.wav` for that session only. Use it when you know in advance a recording matters enough to re-transcribe later with a better model.

The consequence, stated so nobody is surprised: **you cannot re-transcribe a past meeting.** The event log preserves text, not audio.

---

## 7. Speaker attribution

There is no diarization. The design is honest about that and makes manual labeling fast enough that it doesn't matter.

### 7.1 Model

```go
type Speaker struct {
    ID     string   // "you", "remote", "spk3", ...
    Label  string   // "You", "Remote", "Alice"
    Stream StreamID
}
```

Defaults at session start: `you` (mic, label from `config.speakers.user_label`) and `remote` (system). Every segment gets a `speaker_id` from its stream at creation. Reassignment happens via `assign` events resolved at render time — segment text is never rewritten.

### 7.2 Sticky forward-assignment

This is the ergonomic core. In the transcript pane in nav mode:

- `↑`/`↓` moves the segment cursor.
- `1`–`9` assigns roster entry *n* to the selected segment only.
- `Shift+1`–`Shift+9` assigns roster entry *n* to the selected segment **and every subsequent system-stream segment until the next explicit assignment.**

In practice: you hear Alice start talking, hit `Shift+2`, and everything from that point is Alice until someone else takes over. That's manual diarization at roughly one keystroke per speaker turn, done live, with zero ML.

Resolution rule: a segment's speaker is its own explicit `assign` if one exists; otherwise the most recent sticky assignment at or before its `start_ms` on the same stream; otherwise the stream default. Mic-stream segments are never captured by system-stream stickies.

### 7.3 Roster management

- `m` opens the roster modal: add, rename, reorder, delete.
- `/name Alice` in the note input appends a roster entry.
- `/rename 2 Alice` renames entry 2. Because rename is a render-time lookup, it retroactively fixes every prior segment. Say so in the help overlay — people will not expect it.

---

## 8. Configuration

`~/.config/gorp/config.yaml`, loaded over built-in defaults, then `./config.yaml`, then CLI flags. The app must run correctly with no config file at all.

```yaml
transcripts:
  base_dir: ~/Meetings
  categories: [General, Work, Personal, Clients]
  default_category: General
  title_max_len: 20

audio:
  mic_device: auto            # "auto" or a pw node.name
  system_device: auto         # "auto" resolves the default sink's .monitor
  echo_suppression: true
  mic:
    gate_dbfs: -40            # absolute floor; below this is never speech
    enabled: true             # capture toggle; M in the TUI
  vad:
    mode: energy              # energy | silero (reserved)
    threshold_db: 9
    silence_ms: 700
    min_speech_ms: 600
    max_segment_ms: 25000
    preroll_ms: 300
    tail_ms: 300

asr:
  model_id: small.en-q5_1     # see the registry, §9.1
  models_dir: ~/.local/share/gorp/models
  threads: 0                  # 0 = min(NumCPU-1, 8)
  queue_depth: 8
  language: en

speakers:
  user_label: You
  remote_label: Remote

ui:
  theme: dark
  mouse_enabled: true
  show_levels: true
  timestamps: elapsed         # elapsed | wall | both

retention:
  keep_session_log: true      # keep JSONL after export — the LLM handoff artifact
```

Validate on load and fail with a precise message and line number, not a zero-value fallback. A silently-ignored typo in `base_dir` writes a two-hour meeting to the wrong place.

Note `asr.model_id` replaces a raw path — the registry resolves it to a file in `models_dir`.

---

## 9. CLI surface

The original doc says "launched without arguments" without ever defining the arguments. Here they are.

```
gorp [flags]

  -t, --title <string>       Meeting title; skips the title field in the startup modal
  -c, --category <string>    Category; must exist in config or be created with --mkcat
      --mkcat                Create the category directory if missing
      --config <path>        Config file path override
      --threads <n>          Inference thread count override

      --model <id>           Model override for this session (see --models)
      --models               List available and installed models, then exit
      --download-model <id>  Fetch a model with SHA-256 verification, then exit

      --list-devices         Print resolved audio devices and exit
      --mic <node>           Pin the microphone source
      --system <node>        Pin the system audio source
      --mic-gate <dbfs>      Mic gate override for this session

      --recover              List incomplete sessions and exit
      --export <session-id>  Re-render an existing session log to Markdown and exit
      --keep-audio           Retain per-utterance WAVs for THIS session only
      --from-wav <path>      Use a WAV file as the audio source (development/testing)
      --no-tui               Headless record; SIGINT stops and exports
      --version
```

`--from-wav` and the mock ASR engine together let the entire pipeline run in CI with no audio hardware and no model. Build them in Phase 1, not as an afterthought.

### 9.1 The model registry

Switching models is cheap because only one context is ever loaded — there is no memory cost to offering several, only disk.

```go
type ModelSpec struct {
    ID     string // "small.en-q5_1"
    File   string // "ggml-small.en-q5_1.bin"
    SHA256 string
    Bytes  int64
    URL    string
    Note   string // shown in the selector
}
```

Ship a compiled-in table covering at minimum `tiny.en-q5_1`, `base.en-q5_1`, `small.en-q5_1` (default), and `medium.en-q5_0`. The selector shows installed models first, with a `⤓ download…` entry for the rest; downloads state size and destination up front and verify SHA-256. **Never auto-download without consent.**

**Switching is between sessions only.** Hot-swapping mid-session means draining the queue and a multi-second context reload for no real benefit. The startup screen selector is the only place it changes, and the chosen `model_id` is recorded in `session_start` so exports are reproducible.

Guidance to put in the selector's help text, since the downstream use case changes the calculus: `base.en` is roughly 3× faster than `small.en`, and its weaknesses are concentrated in punctuation and proper nouns — exactly the things a later summarization pass repairs. For long, low-stakes meetings headed for an LLM, it's a reasonable default. Use `small.en` when the raw transcript needs to stand on its own.

### 9.2 Headless mode

`--no-tui` attaches `headless.Observer` to the Controller instead of the TUI. It prints one line per segment (`[00:04:12] Alice: …`) and a line per gap or warning.

- `SIGINT` / `SIGTERM` → `Controller.Stop()` → export → print the path → exit 0.
- A second `SIGINT` within 2s → immediate exit. The log is already fsynced, so `--export` recovers it.
- Title and category must come from flags; there is no prompt.
- Exit codes: 0 success, 1 fatal error, 2 config/flag error.

This mode exists as much to enforce the §2.1 boundary as to be used. If headless works, the pipeline is genuinely decoupled.

---

## 10. Path and filename logic

The original implementation has three bugs. All three are fixed here.

### 10.1 Bugs being fixed

1. **Tilde is not expanded.** `filepath.Join("~/Meetings", ...)` produces a literal directory named `~` in the working directory. Must call `os.UserHomeDir()`.
2. **Truncation cuts mid-token.** `"Architecture Sync 2026"` → `architecture-sync-2026` (22 chars) → truncated to 20 → `architecture-sync-20`. The original doc's Screen A preview shows exactly this while §6 shows `architecture-sync`. The code produced the ugly one. Fix: truncate at the last separator before the limit.
3. **No collision handling.** Two meetings in the same minute with the same title silently overwrite each other.

### 10.2 Implementation

```go
package storage

import (
    "fmt"
    "os"
    "path/filepath"
    "regexp"
    "strings"
    "time"
)

var nonSlug = regexp.MustCompile(`[^a-z0-9]+`)

// ExpandPath resolves a leading ~ to the user's home directory.
func ExpandPath(p string) (string, error) {
    if p == "~" || strings.HasPrefix(p, "~/") {
        home, err := os.UserHomeDir()
        if err != nil {
            return "", fmt.Errorf("resolve home dir: %w", err)
        }
        return filepath.Join(home, strings.TrimPrefix(p, "~")), nil
    }
    return filepath.Abs(p)
}

// SanitizeTitle lowercases, collapses non-alphanumerics to single dashes, and
// truncates at a word boundary at or below maxLen.
func SanitizeTitle(title string, maxLen int) string {
    s := nonSlug.ReplaceAllString(strings.ToLower(title), "-")
    s = strings.Trim(s, "-")

    if len(s) > maxLen {
        cut := s[:maxLen]
        // Prefer a word boundary; fall back to a hard cut for single long tokens.
        if i := strings.LastIndex(cut, "-"); i > 0 {
            cut = cut[:i]
        }
        s = strings.Trim(cut, "-")
    }

    if s == "" {
        s = "untitled"
    }
    return s
}

// BuildPath returns a collision-free absolute path for the transcript.
func BuildPath(baseDir, category, title string, t time.Time, maxLen int) (string, error) {
    base, err := ExpandPath(baseDir)
    if err != nil {
        return "", err
    }
    if category == "" {
        category = "General"
    }
    slug := SanitizeTitle(title, maxLen)
    dir := filepath.Join(base, category)

    stem := fmt.Sprintf("%s_%s", t.Format("2006-01-02_1504"), slug)
    candidate := filepath.Join(dir, stem+".md")
    for n := 2; ; n++ {
        if _, err := os.Stat(candidate); os.IsNotExist(err) {
            return candidate, nil
        } else if err != nil {
            return "", err
        }
        candidate = filepath.Join(dir, fmt.Sprintf("%s-%d.md", stem, n))
        if n > 999 {
            return "", fmt.Errorf("too many collisions for %s", stem)
        }
    }
}
```

**When the path is resolved.** Because title and category are locked at session start, `BuildPath` runs once at start; the result goes into `session_start.planned_path` and drives the startup screen preview. Re-run the collision check at export time and bump the suffix if the file appeared in the interim — two concurrent sessions with the same title in the same minute is rare but not impossible, and losing one of them is not acceptable.

**ASCII-only is intentional.** The `[^a-z0-9]+` class destroys non-Latin titles, collapsing e.g. a Japanese title to `untitled`. Accepted v1 limitation — filenames stay portable and shell-safe. Document it. If i18n is added later, switch to `[^\p{L}\p{N}]+` with NFC normalization, but be aware filenames then stop being safe to type.

### 10.3 Required test cases

Table-driven, in `path_test.go`:

| Input | Expected slug |
|---|---|
| `Architecture Sync 2026` | `architecture-sync` |
| `Architecture Sync` | `architecture-sync` |
| `supercalifragilisticexpialidocious` | `supercalifragilistic` (hard cut, no boundary) |
| `  --Weekly!! Standup--  ` | `weekly-standup` |
| `日本語のタイトル` | `untitled` |
| `` (empty) | `untitled` |
| `a` | `a` |
| `1:1 with Alice` | `1-1-with-alice` |

Plus: `ExpandPath("~/Meetings")` returns an absolute path containing no `~`, and `BuildPath` called twice in the same minute with the same title returns paths differing by a `-2` suffix.

---

## 11. Export format

Rendered by folding the event log. No LLM, no summary section — the heading in the original doc said "Meeting Summary" for a document containing no summary. Renamed.

```markdown
---
title: Architecture Sync
date: 2026-08-07T14:30:00-04:00
category: Work
duration: 47m18s
speakers: [You, Alice, Bob]
model: small.en-q5_1
session_id: 20260807T143012-a3f9c1
generated_by: gorp v1.0.0
---

# Architecture Sync

**2026-08-07 14:30** · Work · 47m18s

## Speakers

- **You** — local microphone
- **Alice** — remote
- **Bob** — remote

## Notes

- **[00:00:12]** Review PipeWire buffer size
- **[00:01:10]** ❓ Keep standard SIMD build?
- **[00:02:00]** ✅ Limit title to 20 chars max

## Transcript

**[00:00:05] You:** Let me share my terminal window.

**[00:00:18] Alice:** Loud and clear. System audio is split correctly.

**[00:00:45] Bob:** What about the title character limits?

> ⚠️ 00:12:30–00:12:41 — audio dropped (transcription queue full)

> 🎙 00:31:02–00:34:50 — microphone off
```

Fold rules:

- Notes are ordered by `anchor_ms`, not `created_ms` (see §12.4).
- Notes with a matching `note_delete` tombstone are omitted entirely — no strikethrough, no placeholder.
- Gaps render inline at their time position so the reader knows something is missing rather than silently getting a shorter transcript. `mic_disabled` gaps get a distinct glyph, since they're intentional.
- `session_id` in the front matter is the pointer back to the JSONL for downstream tooling.

Timestamps respect `ui.timestamps`. Elapsed is the default because it's what you want when reviewing; wall-clock is available for correlating against a calendar.

Golden-file test: `testdata/sessions/*.jsonl` → `testdata/exports/*.md`, byte-exact.

---

## 12. TUI specification

### 12.1 Focus model — read this before writing any key handler

The original keymap is internally inconsistent: it declares `Space` a universal activator while also having a free-text note input where `Space` must insert a space, and it binds `m`, `s`, and `q` as single keys that would fire while typing.

The fix is an explicit mode held in the model:

```go
type InputMode int
const (
    ModeNav   InputMode = iota // single-key bindings live
    ModeInput                  // printable keys go to the buffer
)
```

- Focus lands on a text input → mode becomes `ModeInput` automatically.
- In `ModeInput`, **only** `Esc`, `Enter`, `Tab`/`Shift+Tab`, and `Ctrl+<key>` are commands. Every printable rune goes to the buffer.
- `Esc` in `ModeInput` returns to `ModeNav` without clearing the buffer.
- `i` or `/` from `ModeNav` focuses the note input. `/` pre-fills the buffer with `/`.

Never dispatch a single-letter binding without checking mode first. Put the check in one place at the top of `update_keyboard.go`.

### 12.2 Keymap

| Context | Key | Action |
|---|---|---|
| Global | `Ctrl+C` | While recording: stop and export immediately (no prompt — the log is already safe). Twice within 2s: hard exit. Elsewhere: quit. |
| Global | `?` | Help overlay |
| Global | `Ctrl+S` | Open settings (startup screen only; see note) |
| Nav | `↑` / `↓` | Move cursor / scroll focused pane |
| Nav | `End` | Re-attach cursor to the live tail (see §12.5) |
| Nav | `Tab` / `Shift+Tab` | Cycle focus between panes and buttons |
| Nav | `Enter` / `Space` | Activate focused control |
| Nav | `1`–`9` | Assign speaker *n* to selected segment |
| Nav | `Shift+1`–`Shift+9` | Sticky-assign speaker *n* from this segment forward |
| Nav | `m` | Speaker roster modal |
| Nav | `M` | Toggle mic capture on/off |
| Nav | `g` | Mic gate calibration overlay |
| Nav | `d` | Delete selected note (notes pane focused) |
| Nav | `p` | Pause / resume recording |
| Nav | `s` | Stop and export |
| Nav | `i` or `/` | Focus note input |
| Nav | `q` | Quit (confirm if recording) |
| Input | printable | Insert into buffer |
| Input | `Enter` | Submit note |
| Input | `Esc` | Return to nav mode |
| Input | `Ctrl+U` | Clear buffer |

**On `Ctrl+S`:** it conventionally means *save*, and the settings screen has its own Save button. During recording, opening a modal that can change the transcripts directory mid-session is a footgun — and title/category are locked anyway. Decision: `Ctrl+S` opens settings **only from the startup screen**. During recording it is unbound; use `g` for the one thing that genuinely needs live adjustment.

**On `d`:** deletes without confirmation. Mid-meeting confirmation dialogs are friction at the worst moment, and the log is append-only — a tombstoned note is still in the JSONL and recoverable by hand. Show a two-second toast saying so.

`keys.go` is the single source of truth. The help overlay and every footer hint render *from* that struct — never hardcode a hint string in a view file, because they will drift.

### 12.3 Screens

Six screens, not four. The original state machine referenced an Export screen it never drew and omitted recovery and error states entirely.

```
        ┌──────────────┐
        │   Recovery   │ (only if incomplete sessions exist)
        └──────┬───────┘
               ▼
   ┌───────────────────────┐        ┌──────────┐
   │  Startup / New Meeting│◄──────►│ Settings │
   └───────────┬───────────┘        └──────────┘
               │ Enter
               ▼
        ┌──────────────┐
        │  Recording   │◄──► p pause · m roster · g gate · M mic
        └──────┬───────┘
               │ s
               ▼
        ┌──────────────┐
        │    Export    │──► [New Meeting] → Startup
        └──────────────┘──► [Quit]
```

Plus a **Fatal Error** screen reachable from anywhere: model failed to load, disk full, config invalid. Shows the error, the session log path (so nothing is lost), and a single Quit action.

#### Screen A — Startup

```text
┌───────────────────────── New Meeting ─────────────────────────┐
│                                                               │
│  Category                                                     │
│    ► General    Work    Personal    Clients    + New…         │
│                                                               │
│  Title                                                        │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ Architecture Sync 2026                                  │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                               │
│  → /home/ron/Meetings/Work/2026-08-07_1430_architecture-sync.md│
│                                                               │
│  Model     ◄ small.en-q5_1 ►   (base.en is 3× faster)         │
│                                                               │
│  Mic       ● Blue Yeti (analog-stereo)                        │
│  Mic gate  -40 dB  ▁▃▅▇▅▃▁  ├────┼──────────┤   ← → adjust    │
│  System    ● Built-in Audio.monitor        ▁▁▂▁▁              │
│  ⚠ Speakers detected — use headphones to avoid echo           │
│                                                               │
│  [ Start Recording ]                    [ Settings ]          │
│                                                               │
├───────────────────────────────────────────────────────────────┤
│ ↑↓←→/Tab move · Enter select · Ctrl+S settings · ? help        │
└───────────────────────────────────────────────────────────────┘
```

Selecting `+ New…` swaps the category row for an inline text input; Enter creates the directory and selects it, Esc cancels.

Live VU meters and the gate marker are non-negotiable here. "Is my mic actually working, and is my gate set right" is the number one anxiety in a recording tool, and answering it *before* the meeting starts costs about twenty lines. The path preview must be the real resolved path from `BuildPath` — tilde expanded, collision suffix included.

#### Screen B — Recording

```text
┌─ gorp ── ● REC 00:14:22 ── Work / architecture-sync ──────────────────┐
│ Mic ▁▃▅▂▁ -40dB  Sys ▁▁▂▁▁    queue 1/8    small.en-q5_1              │
├────────────────────────────────────┬──────────────────────────────────┤
│ TRANSCRIPT                         │ NOTES                            │
│                                    │                                  │
│ [00:00:05] You                     │ [00:00:12] Review PipeWire       │
│   Let me share my terminal window. │            buffer size           │
│                                    │                                  │
│ [00:00:18] Alice                   │ [00:01:10] ❓ Keep standard SIMD  │
│   Loud and clear. System audio is  │            build?                │
│   split correctly.                 │                                  │
│                                    │ [00:02:00] ✅ Limit title to     │
│▸[00:00:45] Remote                  │            20 chars max          │
│   What about the title character   │                                  │
│   limits?                          │                                  │
│ ▌ transcribing…                    │                                  │
├────────────────────────────────────┴──────────────────────────────────┤
│ 1 You  2 Alice  3 Remote                        [m] edit roster       │
├───────────────────────────────────────────────────────────────────────┤
│ > note… (q: question · a: action · /name · /rename)                   │
├───────────────────────────────────────────────────────────────────────┤
│ ↑↓ select · 1-9 label · ⇧1-9 onward · i note · M mic · g gate · s stop│
└───────────────────────────────────────────────────────────────────────┘
```

`▸` marks the segment cursor. `▌ transcribing…` is the in-flight indicator. The roster strip doubles as the key legend for numeric assignment. Queue depth turns amber at 6/8 and red when dropping.

Mic status in the header has three states: `Mic ▁▃▅▂▁ -40dB` (live), `Mic ⊘ off` (M toggled), `Mic ⊘ muted (OS)` (PipeWire source muted — see §6.2).

#### Screen C — Settings

Base directory, category list, user label, default model, thread count, VAD sensitivity, mic gate default, timestamp mode. Save writes YAML and returns; Cancel discards. Reachable only from Startup. Changes never apply to an in-flight session.

#### Screen D — Export

Written path, duration, segment count, note count, speaker list, model used, and any gaps. Actions: `[ Open in $EDITOR ]  [ New Meeting ]  [ Quit ]`. Also shows the `session.jsonl` path, since that's the machine-readable artifact.

### 12.4 Note anchoring

A note submitted at 14:22:00 is almost always *about* something said 10–20 seconds earlier — you hear the thing, then start typing. Anchoring to submit time puts the note after the relevant transcript, which is exactly wrong.

Capture `anchor_ms` at the **first keystroke into an empty buffer**, store `created_ms` at submit, sort by `anchor_ms` in the export. Small change, disproportionate improvement in how the output reads.

### 12.5 Cursor follow behavior

The transcript cursor auto-follows the newest segment by default. Any manual `↑`/`↓` detaches it and freezes the view, so labeling an older segment doesn't get yanked out from under you when new text arrives. `End` re-attaches and jumps to the tail. While detached, show a `↓ 3 new` badge at the bottom of the pane.

### 12.6 Layout rules

Follow the four house TUI golden rules without exception:

1. Subtract 2 rows and 2 columns for every bordered panel *before* sizing content.
2. Truncate every string explicitly with a width-aware truncate. Never rely on auto-wrap inside a bordered panel — the VU meter blocks, gate marker, and status glyphs are wide runes and `len()` will lie to you.
3. Branch on layout orientation in mouse handlers. This layout stacks vertically below ~100 columns, so the hit-detection axis changes.
4. Size panes with weights, not fixed columns. Transcript:Notes is 3:2 by default, configurable.

And: never set an explicit `.Height()` on a bordered Lipgloss style — pad content to the inner height and let the border wrap it.

Minimum supported terminal is 80×24. Below that, render a single-pane fallback with a "terminal too small for split view" hint rather than a broken layout.

---

## 13. Error handling

| Failure | Behavior |
|---|---|
| Model file missing | Startup modal offers download with size and destination shown; never auto-download |
| Model fails to load | Fatal error screen with the whisper error verbatim |
| `pw-record` not found | Try `parec`; if both missing, fatal with an install hint per distro |
| System monitor unresolvable | Warn, record mic-only, continue |
| Capture process dies | `gap` event, warning banner, exponential backoff retry, session continues |
| ASR queue full | Drop oldest, `gap` event, degraded indicator |
| Transcription error on one utterance | Log it, emit a `gap`, continue — never abort the session |
| Disk full on log write | Fatal screen, but the log up to that point is fsynced and recoverable |
| Config invalid | Refuse to start, print the field and line number |
| Export path taken at write time | Bump the collision suffix silently; report the final path |
| Terminal resized below minimum | Single-pane fallback, no crash |
| Headless: SIGINT | Graceful stop and export; second within 2s exits immediately |

The governing principle: **the session log is sacred.** Any failure path that would lose transcribed audio is a bug. Everything else degrades.

---

## 14. Performance budget

Measured on x86_64, 4 inference threads, `ggml-small.en-q5_1`, two concurrent streams.

| Metric | Target |
|---|---|
| Real-time factor, per stream | ≤ 0.5 |
| Resident memory, steady state | ≤ 1.5 GB |
| End-of-utterance → text on screen, p50 | < 2.5 s |
| End-of-utterance → text on screen, p95 | < 6 s |
| TUI frame render at 200×50 | < 16 ms |
| Utterance drops in a 60-min session | 0 |
| Unbounded queues anywhere | 0 |

Default thread count is `min(runtime.NumCPU()-1, 8)` — leave a core for the TUI and capture processes. One whisper context shared by a single serial worker, not one per stream; a second `small` context roughly doubles resident memory for no throughput gain on an already-saturated CPU.

`make bench` runs a fixed WAV through the segmenter and engine and prints RTF and peak RSS. Run it for both `small.en-q5_1` and `base.en-q5_1` in Phase 4 to validate the guidance in §9.1.

---

## 15. Testing

Test in layers so almost everything is verifiable without audio hardware or a model.

**Pure unit (no I/O, fast)**
- `SanitizeTitle` / `ExpandPath` / `BuildPath` — the table in §10.3
- Segmenter state machine against synthetic PCM (silence, tone bursts, exact-boundary cases)
- Mic gate: a frame below threshold never yields speech; a frame that *crosses* the threshold mid-utterance still has its pre-roll intact (this is the §6.4 onset-clipping regression test)
- Speaker sticky-assignment resolution, including out-of-order arrival
- Note tombstone: a deleted note is absent from the fold but present in the log
- Event log marshal/unmarshal round-trip
- Export fold → golden Markdown

**Integration (no hardware, no model)**
- `--from-wav testdata/audio/two-speakers.wav` + `asr.mockEngine` → complete session log → exported Markdown, byte-compared to a golden file. Highest-value test in the suite; write it in Phase 3 and keep it green.
- **Controller-only test with no TUI import.** `internal/session` tests must not import `internal/tui`. Enforce with a lint check — this is what keeps the §2.1 boundary real.
- Headless end-to-end: `--no-tui --from-wav` + SIGINT → valid Markdown, exit 0.
- Crash simulation: kill mid-session, verify `--recover` produces a transcript containing everything logged before the kill.

**ASR contract (requires a model, skipped by default)**
- Gated on `GORP_MODEL`. Transcribes a known clip and asserts WER below threshold. Nightly CI, not every PR.

**TUI**
- `teatest` golden-frame snapshots for each screen at 80×24, 100×30, 200×50.
- Focus-mode regression: typing `msq p` into the note input must produce the literal string `msq p` and trigger no commands. This is the test that keeps §12.1 from regressing.
- Cursor-follow: new segments while detached must not move the cursor; `End` re-attaches.

**Tooling**
- `make check` = `go vet ./... && staticcheck ./... && go test -race ./...`
- CI runs `make check` on a container with the C++ toolchain; the cgo-tagged package builds but its tests skip without a model.

---

## 16. Build

```makefile
deps:      # git submodule update --init; build libwhisper.a
build:     # CGO_ENABLED=1 go build -tags whisper -o bin/gorp .
build-mock:# go build -o bin/gorp .   (mock ASR, no cgo, for dev)
check:     # vet + staticcheck + test -race
bench:     # RTF and peak RSS against a fixed WAV
install:   # install to ~/.local/bin
```

`third_party/whisper.cpp` is a git submodule pinned to a specific tag, not a floating branch. Bump it deliberately.

The default `go build` with no tags uses the mock engine and requires no cgo — this keeps the inner dev loop fast and lets contributors work on the TUI without a C++ toolchain. The real build is `-tags whisper`.

Release artifacts: GoReleaser building `linux/amd64` and `linux/arm64` in per-arch containers, since cgo forecloses cross-compilation.

---

## 17. Milestones

Each phase ends in something runnable and verifiable. Do not start a phase before its predecessor's acceptance criteria pass.

**Phase 1 — Skeleton and pure logic** *(no audio, no model, no cgo)*
Config load/validate, path logic, event log writer, export fold, model registry table, all core interfaces plus mocks.
✅ *Accept when:* `go test ./...` passes with the full §10.3 table green, and a hand-written `testdata/sessions/basic.jsonl` — including a `note_delete` tombstone and a gap — renders byte-identically to its golden Markdown.

**Phase 2 — Audio capture**
`pw-record` driver, device discovery via `pw-dump`, source mute-state polling, `--list-devices`, WAV file source.
✅ *Accept when:* `--list-devices` correctly identifies the default mic and the default sink's monitor on a real machine, 10 seconds of both streams plays back cleanly at 16 kHz mono, and muting the source in `pavucontrol` is detected within 5 seconds.

**Phase 3 — VAD, gate, segmentation**
Energy VAD, absolute mic gate, segmenter state machine, debug mode writing each utterance to a numbered WAV.
✅ *Accept when:* a 2-minute conversational WAV segments into utterances a human agrees with, no clipped word onsets **at any gate setting**, and the `--from-wav` + mock-ASR integration test produces correct Markdown end to end.

**Phase 4 — Whisper integration**
Submodule, cgo bindings, `whisperEngine`, model download and verification, batch transcription of a fixed file.
✅ *Accept when:* `make build` succeeds, a known clip transcribes at acceptable WER, `--download-model` verifies checksums, and `make bench` reports RTF within §14 budget for both `small.en` and `base.en`.

**Phase 5 — Controller, live pipeline, headless**
`session.Controller`, observer plumbing, worker, bounded queue, backpressure and gap emission, log wiring, fsync policy, `--no-tui`.
✅ *Accept when:* `--no-tui --from-wav` records and exports correctly with no TUI code in the binary path, `internal/session` tests pass with no `internal/tui` import, a 10-minute live session produces a correct log, `kill -9` mid-session loses nothing already logged, and a throttled engine produces `gap` events instead of unbounded memory growth.

**Phase 6 — TUI**
All screens, focus model, keymap, VU meters, gate calibration, cursor follow, layout rules. The TUI is written as a Controller observer — if it needs a new Controller method, add it to the interface rather than reaching around it.
✅ *Accept when:* the focus-mode regression test passes, golden frames match at all three sizes, and a real meeting records start to finish without touching a flag.

**Phase 7 — Speakers, notes, export, recovery**
Roster modal, sticky assignment, note deletion, export screen, recovery flow, `--export`.
✅ *Accept when:* a three-person call is fully labeled using only `Shift+n` during the call, a rename retroactively updates the whole transcript, a deleted note is gone from the Markdown but present in the JSONL, and a killed session recovers to a complete file.

**Phase 8 — Polish and release**
Help overlay, README (including the consent line and the "Piping to an LLM" section), `--keep-audio`, GoReleaser, packaging.
✅ *Accept when:* a clean machine goes from `git clone` to a recorded meeting following only the README.

---

## 18. Backlog (post-v1, do not build now)

- Browse and fuzzy-search past transcripts from within the TUI
- Silero VAD via ONNX behind the existing `vad.Detector` interface
- Real diarization, if a viable CPU-friendly Go path emerges
- Partial/provisional text for long utterances at 10s boundaries
- Multi-language models and Unicode-safe filenames
- Editing note text (delete-only is the v1 decision)
- Daemon mode with a control socket, building on the headless observer
- Re-transcribing a `--keep-audio` session with a different model

Summarization stays off this list. It's out of scope by decision, not by sequencing.

---

## 19. Legal and licensing

- Project: Apache-2.0.
- `whisper.cpp` and `ggml` are MIT. Include a `NOTICE` file with attribution; MIT is compatible with Apache-2.0 redistribution.
- Model weights ship under their own terms — link, don't vendor, and state the license in the download prompt.
- **Recording consent.** One line in the README: recording a conversation without the consent of all parties is illegal in some jurisdictions and the user is responsible for compliance. Cheap insurance for an open-source recording tool, and the right thing to say.
- No telemetry. Ever. State it in the README as a feature.
