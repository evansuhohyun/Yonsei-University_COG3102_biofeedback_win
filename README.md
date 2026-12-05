# Real-time heart-rate biofeedback with manipulated (false) feedback

**Experimenter app for a cardiac biofeedback study — Windows build**

COG3102 (Yonsei University, Spring 2026) · Python 3.11+ · PyQt6 + pyqtgraph · Mock, Apple Watch (OSC) or DIY PPG (serial) input

## What this repository does

It shows a participant their own heart beat — as a scrolling ECG trace, a pulsing heart and a heartbeat sound — while the experimenter can shift the displayed rate away from the real one.

- **Heart-rate input** — simulated source for development (70 BPM sine ± 8 with Gaussian noise), Apple Watch through an OSC bridge app (default address `/HR`, port 9000), or a lab-made PPG over serial (peak detection → mean RR → BPM)
- **False feedback** — a state machine `IDLE → RAMP_UP → HOLD → RAMP_DOWN → IDLE`; `output_bpm = real_bpm × (1 + factor(t))`, with `factor` moving between 0 and `target_pct / 100` (−50 to +50 %) on a linear or ease-in-out curve, updated at 20 Hz
- **Participant window** — black background, red neon ECG (synthetic PQRST, 5 s window, three-pass glow) and a heart that grows ×1.45 on each beat; **no BPM number is shown**, by design
- **Audio** — a synthetic heartbeat thump per beat, a continuous tone mapped from BPM to 200–600 Hz, or both
- **Experimenter window** — real vs output BPM live plot (last 60 s), false-feedback controls with an emergency stop, and a PPG panel with port search, threshold and minimum-interval sliders, raw-signal view with detected peaks, and **Auto-Calibrate**
- **PsychoPy link over LSL** — receives phase markers from PsychoPy to drive the protocol, and sends the output BPM back as an LSL stream
- **Session log** — CSV files of 30 s epochs and of events

**Signal conventions.** Beats are scheduled every 60 / `output_bpm` s. The thump has a 6 ms raised-cosine attack, a 200 ms exponential decay and a 20 ms linear fade-out, so it starts and ends at exactly zero and does not click. `BPMSmoother` drops physiologically impossible values and applies a moving average before the rate reaches the manipulator, so the feedback follows the smoothed rate; the experimenter plot and the session log record the raw rate.

## Signal flow

```
[HR source: mock / osc / ppg]
        │ "bpm_real" ──────────────────────────▶ experimenter plot, [SessionLogger]
        ▼
[BPMSmoother]
        │ "bpm_real_smooth"
        ▼
[Manipulator] ◀──── PsychoPy phase markers via [LSLController]
        │ "bpm_output" ────────────────────────▶ experimenter plot, [SessionLogger], [BPMLSLOutlet] → LSL
        ▼
[BeatScheduler]
        │ "beat"
        ▼
[participant window]   [audio feedback]
```

`EventBus` (`core/bus.py`) is a thread-safe publish–subscribe bus, so sources, the manipulator and the feedback outputs never call each other directly.

## Quick start

```bat
git clone https://github.com/evansuhohyun/Yonsei-University_COG3102_biofeedback_win.git
cd Yonsei-University_COG3102_biofeedback_win
setup.bat          :: creates .venv and installs requirements.txt
run.bat            :: starts with the simulated source
build.bat          :: standalone build → dist\Biofeedback\Biofeedback.exe
```

Command-line options (pass them to `run.bat`):

```bat
run.bat --source mock
run.bat --source osc --osc-port 9000 --osc-address /HR
run.bat --source ppg --ppg-port COM3 --ppg-baud 115200
```

A PPG device can also be connected from the GUI at run time. If the chosen source fails to start, the app falls back to the simulated source and says so.

For the LSL features install `pylsl` into the venv (`.venv\Scripts\python -m pip install pylsl`). It is not in `requirements.txt`; without it the app runs and prints that LSL control is disabled.

`build.bat` produces a folder distribution (`--onedir`); zip the whole `dist\Biofeedback\` folder to share it. It generates `resources\icon.ico` if it is missing.

## PsychoPy protocol (LSL)

`LSLController` listens for a stream of type `Markers` and acts on each marker:

| Marker | Action |
|---|---|
| `accel` / `decel` / `neutral` | sets the block type |
| `baseline` | opens the participant window and turns audio on |
| `P1_sync` | waits |
| `P2_ramp` | starts false feedback: +25 % for `accel`, −25 % for `decel`, nothing for `neutral` |
| `P3_plateau` | waits (the manipulator holds) |
| `P4_recovery` | stops false feedback (ramp down) |

Protocol timings are set at the top of `core/lsl_controller.py`: ramp up 120 s, hold 45 s, ramp down 60 s, target 25 %. `BPMLSLOutlet` publishes the output BPM as the stream `BiofeedbackBPM`.

## Layout

```
app_entry.py               PyInstaller entry point (sets the Qt plugin path when frozen)
requirements.txt           PyQt6 6.7.*, pyqtgraph, sounddevice, numpy, scipy, python-osc, pyserial
setup.bat / run.bat / build.bat
biofeedback/
  main.py                  QApplication entry, command-line options, wiring
  core/
    bus.py                 EventBus
    types.py               BPMSample, FakeFeedbackParams, ManipulatorState
    manipulator.py         false-feedback state machine
    beat_scheduler.py      beat events at 60 / bpm s
    source_manager.py      swaps the HR source at run time
    bpm_smoother.py        outlier removal and moving average
    session_logger.py      epoch and event CSV files
    lsl_controller.py      PsychoPy markers → manipulator
    bpm_lsl_outlet.py      output BPM → LSL stream
  hr_sources/              base.py, mock.py, osc_source.py, ppg_serial.py
  feedback/                participant_window.py, audio.py
  gui/experimenter.py      control panel, live plot, PPG calibration
resources/make_icon.py     icon generator
HANDOFF.md                 design decisions and the macOS → Windows hand-off notes (Korean)
data/                      session logs — never committed
```

## Session log

`SessionLogger` writes two files to `data/` for each run:

| File | Content |
|---|---|
| `<id>_<timestamp>_epoch.csv` | every 30 s: mean real BPM, mean output BPM, mismatch % |
| `<id>_<timestamp>_events.csv` | phase changes, false feedback start and stop, other events |

`main.py` currently sets the participant id to `TEST`.

## Status and open items

- **Not yet verified on Windows.** The code and batch scripts were written on macOS; the first-run checklist is in `HANDOFF.md` §6.
- `PPGSerialSource.parse_line()` is a stub: one float per line. Adapt it to the actual output of the lab PPG before calibrating.
- The Apple Watch bridge app is not decided (e.g. HRV Logger); a BLE chest strap such as Polar H10 is an alternative.
- `PyQt6` is pinned to `6.7.*` because 6.11 failed to load its platform plugin on macOS.
- If a conda environment is active, it can leak Qt plugins into the build; the batch files clear `QT_PLUGIN_PATH`, `PYTHONPATH` and `PYTHONHOME` and exclude PyQt5 / PySide.
- A Desktop folder synced to OneDrive can break `.venv`; keep the project outside it or exclude `.venv`.

The macOS version without the LSL and logging modules is in [Yonsei-University_COG3102_biofeedback_mac](https://github.com/evansuhohyun/Yonsei-University_COG3102_biofeedback_mac).

## License

No license file is included, so all rights are reserved by default.

## Contact

[@evansuhohyun](https://github.com/evansuhohyun) · evansuhohyun@yonsei.ac.kr
