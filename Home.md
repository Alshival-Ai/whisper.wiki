## Whisper Wiki

Last updated: 2026-03-13

### Stale documentation check

- Replaced stale note-controls description (`...` + stop square placeholder) with implemented live transcription controls.
- Added setup/runtime documentation for local Whisper inference.
- Added end-to-end host/worker logging documentation for transcription debugging.
- Added Rust-first backend selection and build/model-path documentation.
- Updated Python worker capture stack from `soundcard` to `sounddevice` for improved stability with CUDA model inference.
- Added source-disable environment toggles (`WHISPER_DISABLE_MIC`, `WHISPER_DISABLE_LOOPBACK`).
- Clarified packaged-app log location under `%LocalAppData%\Packages\...\LocalCache\Local\Whisper\logs`.
- Added git push troubleshooting for credential flow and first-push branch creation.

### Current app shell (WinUI 3)

- Main layout uses a dark two-pane shell with:
- Left app sidebar (`Home`, `Shared with me`, `Chat`, `Spaces`, teams list).
- Main content area that swaps between Home, Team, Notes, and Settings views.
- Top-right `Quick note` action in normal mode.

### Implemented views

- Home view:
- `Coming up` events card.
- `Today` list.
- Bottom ask bar (`What did we talk about yesterday?` + `List recent todos`).

- Team view:
- Opened by clicking a team in the sidebar.
- Includes team header, folder ask area, tabs (`Notes`, `Files`, `People`), and recent activity.
- `+` button next to `Teams` creates a new team (dialog + auto-select).

- Notes (Quick note) view:
- Opened by `Quick note`.
- Simplified mode: app sidebar hidden.
- Editable title (`New note` placeholder), date/attendees/folder selectors, note body.
- Live transcript controls:
- `Start live transcript` / `Stop live transcript` toggle in the footer.
- Status text for worker/backend/model/audio-device state.
- Transcript chunks append directly into the note body.
- Top-left note back button returns to Home (also stops live transcription if running).

- Settings view:
- Opened from sidebar account flyout -> `Settings`.
- Dedicated settings shell with:
- Left settings navigation panel (profile, preferences/workspace/support placeholders).
- Right settings content (Calendar section with placeholder toggles).
- Back button near the settings sidebar divider to return to Home.
- Main app sidebar and `Quick note` are hidden while in settings mode.

### Live meeting transcription (local Whisper)

- Preferred backend: Rust worker (`Whisper/Whisper/rust-worker`).
- Fallback backend: Python worker (`Whisper/Whisper/scripts/live_meeting_transcriber.py`).
- App fallback model default (Python): `openai/whisper-medium` (override with `WHISPER_MODEL`).
- Rust model path default: `models/ggml-medium.bin` (override with `WHISPER_GGML_MODEL_PATH`).
- Audio inputs:
- Default microphone plus optional loopback/stereo-mix input (depends on available Windows devices).
- Writes detailed host/worker logs:
- Unpackaged run: `%LocalAppData%\Whisper\logs`
- Packaged run: `%LocalAppData%\Packages\<app-package>\LocalCache\Local\Whisper\logs`

For full setup and troubleshooting, see [Live Meeting Transcription](Live-Meeting-Transcription.md).
For git push issues, see [Git Push Troubleshooting](Git-Push-Troubleshooting.md).

### Responsive behavior

- Wide layout breakpoint: `980px`.
- Main sidebar is shown only in wide mode unless manually collapsed.
- On narrow widths, mobile menu button appears (except in Notes and Settings modes).

### Files of interest

- `Whisper/Whisper/MainWindow.xaml`
- `Whisper/Whisper/MainWindow.xaml.cs`
- `Whisper/Whisper/Whisper.csproj`
- `Whisper/Whisper/rust-worker/Cargo.toml`
- `Whisper/Whisper/rust-worker/src/main.rs`
- `Whisper/Whisper/scripts/live_meeting_transcriber.py`
- `Whisper/Whisper/scripts/requirements-live-transcriber.txt`
