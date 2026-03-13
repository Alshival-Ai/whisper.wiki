## Live Meeting Transcription

Last updated: 2026-03-13

### Goal

Capture meeting audio (microphone + system loopback) and stream transcript text into Quick Note using local Whisper on NVIDIA GPU when available.

### What was implemented

- WinUI Notes footer includes:
- `Start live transcript` / `Stop live transcript` button
- Live status text area
- App-side process management for a worker
- JSON line protocol worker -> app (`status`, `transcript`, `error` events)
- Transcript appends into `NoteBodyTextBox` in near real-time

### Backend selection (new)

On `Start live transcript`, the app now selects backend in this order:

1. Rust worker executable (preferred) **only when both worker exe and GGML model file exist**
2. Python worker fallback

Rust worker path resolution:

- `WHISPER_RUST_WORKER` env var (exact exe path)
- Bundled output path: `rust_worker/live_meeting_transcriber_rust.exe`
- Repo build fallback: `Whisper/Whisper/rust-worker/target/release/live_meeting_transcriber_rust.exe`

Python fallback worker:

- `Whisper/Whisper/scripts/live_meeting_transcriber.py`
- Python worker now captures audio via `sounddevice` (not `soundcard`).

### Rust worker details

Project path:

- `Whisper/Whisper/rust-worker`

Current status:

- Uses WASAPI for microphone + default output loopback capture.
- Uses `whisper-rs` (`whisper.cpp`) for inference.
- Emits detailed per-chunk telemetry to log when enabled.

Important model format note:

- Rust worker expects a **GGML/whisper.cpp model file**, not Hugging Face model IDs.
- Default model path: `models/ggml-medium.bin`
- Override with `WHISPER_GGML_MODEL_PATH`

### Building the Rust worker

From repo root:

```powershell
cd Whisper\Whisper\rust-worker
```

If `cargo build` fails with missing `libclang.dll`, install Python libclang and set `LIBCLANG_PATH`:

```powershell
python -m pip install libclang
$env:LIBCLANG_PATH = "$env:LOCALAPPDATA\Packages\PythonSoftwareFoundation.Python.3.13_qbz5n2kfra8p0\LocalCache\local-packages\Python313\site-packages\clang\native"
```

Build release:

```powershell
cargo build --release
```

After build, WinUI copies the release executable to app output automatically if present.

### Runtime requirements

Rust backend:

- Rust worker binary built successfully
- GGML model file available (for example `models/ggml-medium.bin`)

Python fallback backend:

- Python 3.10+
- CUDA-enabled PyTorch install for GPU mode
- Python packages in `Whisper/Whisper/scripts/requirements-live-transcriber.txt`

Install Python fallback dependencies:

```powershell
python -m pip install -r Whisper\Whisper\scripts\requirements-live-transcriber.txt
```

### Environment overrides

- `WHISPER_RUST_WORKER`:
- Full path to rust worker exe.

- `WHISPER_GGML_MODEL_PATH`:
- Full path to GGML model file for rust worker.

- `WHISPER_PYTHON`:
- Python interpreter for fallback worker.
- Recommended: use a standard python.org install path (not Microsoft Store alias) for device-capture reliability.

- `WHISPER_MODEL`:
- Hugging Face model ID for Python fallback worker.

- `WHISPER_DISABLE_MIC`:
- Set to `1`/`true`/`yes`/`on` to disable microphone capture.

- `WHISPER_DISABLE_LOOPBACK`:
- Set to `1`/`true`/`yes`/`on` to disable loopback/system-audio capture.

### Config knobs

Rust worker (default app args):

- `--model-path <resolved from WHISPER_GGML_MODEL_PATH or models/ggml-medium.bin>`
- `--device cuda`
- `--chunk-seconds 6`
- `--log-file <worker-log-path>`
- `--verbose-chunk-log`

Python fallback worker (default app args):

- `--model <resolved from WHISPER_MODEL or openai/whisper-medium>`
- `--device cuda`
- `--chunk-seconds 6`
- `--log-file <worker-log-path>`
- `--verbose-chunk-log`
- Optional source flags: `--disable-mic`, `--disable-loopback`

### How to run

1. Build app (`dotnet build`).
2. Build rust worker (`cargo build --release`) and set model path if needed.
3. Launch WinUI app.
4. Open `Quick note`.
5. Click `Start live transcript`.
6. Click `Stop live transcript` to end capture.

### Troubleshooting

- `No transcriber backend found`:
- Build rust worker or verify Python script exists.

- Rust backend model load error:
- Verify `WHISPER_GGML_MODEL_PATH` points to existing GGML model file.

- Python fallback package errors:
- Install requirements file for fallback worker.

- Python worker exits after `Loading model ... on cuda...` with code `-1073740940` (`0xC0000374`):
- This indicates native runtime instability (heap corruption) in the Python stack used during capture/model init.
- Current mitigation is the `sounddevice` capture backend + source toggles (`WHISPER_DISABLE_MIC`, `WHISPER_DISABLE_LOOPBACK`) while validating device compatibility.

- Loopback capture errors such as `PortAudioError ... Invalid device [PaErrorCode -9996]`:
- No valid loopback/stereo-mix input device is available for the selected configuration.
- Verify Windows recording devices (enable `Stereo Mix` if supported) or run mic-only mode (`WHISPER_DISABLE_LOOPBACK=1`).

- Worker status reports `Windows Store Python detected` and capture still fails:
- Install standard Python from python.org and point `WHISPER_PYTHON` to that interpreter path.

- WinUI first-chance debug exceptions (`0x8001010D`, `E_INVALIDARG`, `WarpPal 80004002`) in Visual Studio:
- Usually debugger/WinUI noise unless the app actually crashes.
- Prefer testing with `Ctrl+F5` (without debugger) for runtime validation.

### Logging for debugging

- Host log path:
- Unpackaged run: `%LocalAppData%\Whisper\logs\host-<timestamp>-<pid>.log`
- Packaged run: `%LocalAppData%\Packages\<app-package>\LocalCache\Local\Whisper\logs\host-<timestamp>-<pid>.log`

- Worker log path:
- Unpackaged run: `%LocalAppData%\Whisper\logs\worker-<timestamp>-<pid>.log`
- Packaged run: `%LocalAppData%\Packages\<app-package>\LocalCache\Local\Whisper\logs\worker-<timestamp>-<pid>.log`
- Host log records exact backend and worker log path for each start.

- Host log includes:
- Start/stop lifecycle, backend selection, executable/script paths, worker PID.
- Raw worker stdout/stderr lines.
- Parsed event handling and status changes.

- Worker log includes:
- Runtime environment/args.
- Device/model load details.
- Capture thread lifecycle.
- Per-chunk telemetry when enabled.
- Full exception traces.
