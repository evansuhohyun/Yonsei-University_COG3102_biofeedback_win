# Prefrontal responses to interoceptive conflict under false cardiac feedback

**Real-time heart-rate biofeedback software from a COG3102 research project — Windows build**

COG3102 Brain and Cognitive Science Research Data Analysis (뇌인지과학연구데이터분석) · Yonsei University, Spring 2026 · Team 3 · Python 3.11+ · PyQt6 + pyqtgraph

## The study

Does the brain turn the *size* of a heart-rate mismatch directly into discomfort? Participants felt their own radial pulse while hearing or seeing a heartbeat at a fixed tempo set away from a 70 bpm reference, and prefrontal activity was recorded with fNIRS (NIRSIT Lite, 15 channels over the orbitofrontal and dorsolateral prefrontal cortex).

| Condition | Feedback tempo | Relative to 70 bpm |
|---|---|---|
| C1 | 53 bpm | −25 % |
| C2 | 60 bpm | −15 % |
| C3 | 70 bpm | reference |
| C4 | 81 bpm | +15 % |
| C5 | 88 bpm | +25 % |

- **Design** — within participants; each condition twice (10 blocks of 30 s stimulus → up to 20 s rating → 10 ± 2 s rest), block order randomised from the participant number with no two speed-up blocks in a row; auditory and visual feedback as separate task versions
- **Ratings** (1–7) — Q1 similarity to own pulse, Q2 comfort, Q3 discomfort; Q4 belief that the heartbeat was one's own, after the last block
- **Task and markers** — PsychoPy (Builder); every phase and response sends a Lab Streaming Layer marker and is logged with time stamps for alignment with the fNIRS recording
- **Preprocessing** — NIRSIT Quest v1.3.0: channel rejection (invalid values, median intensity < 30, CV > 15 %, saturation > 5 %, HbO–HbR mirroring ≤ −0.9), TDDR motion correction, modified Beer–Lambert law, 0.005–0.1 Hz band-pass
- **Analyses** — block averaging, functional connectivity (Fisher-z Pearson correlation) and a GLM (OLS, 128 s DCT high-pass, short-separation and accelerometer nuisance regressors, 24 s FIR); ±15 % vs ±25 % compared with paired *t*-tests per channel

### Results (pilot, N = 3)

Three healthy right-handed adults (2 female, 1 male, 21–25 years; resting heart rate 65–73 bpm) completed both versions. The manipulation check — presented BPM against rated similarity (Q1) — held only for auditory feedback (mean Spearman *r* = −0.374, *p* = .042; visual *r* = −0.078, *p* = .683), so the hemodynamic analyses use the auditory data. Discomfort (Q3) was lowest at 70 bpm and highest at +15 %: the **subtler ±15 % mismatch felt worse than ±25 %**.

| Analysis | Key channel | Finding |
|---|---|---|
| Block averaging | 12 (left dlPFC) | largest HbO rise, +0.15–0.2 mM·mm at 20–30 s, in C1 (53 bpm, −25 %) |
| Functional connectivity | 2 (left dlPFC, hub) | all 14 strongly connected pairs (\|*r*\| > 0.7) stronger at ±15 %; strongest pair channels 5–10 (*r* = 0.92) |
| GLM | 4 (right OFC) | suppressed in both conditions, less at ±15 % than at ±25 % (*t* = 13.54, *p* = .005) |

Read together, an ambiguous mismatch (±15 %) appears to keep orbitofrontal evaluation engaged and recruit a wider prefrontal network, while a clear one (±25 %) is rejected quickly with only a local response. With three participants and df = 2, these are exploratory hypotheses for a full study, not confirmed effects.

### How this software relates to the study

This repository holds the real-time biofeedback app written for the project. Its manipulation differs from the one in the reported experiment:

| | Reported experiment | This app |
|---|---|---|
| Feedback rate | fixed tempo (53–88 bpm), independent of the participant's heart | measured heart rate shifted by a percentage, `output = real × (1 + factor)` |
| Presentation | PsychoPy task | own participant window and audio, driven by PsychoPy markers over LSL |
| Protocol | 10 blocks, five fixed tempos | ramp (120 s) → plateau (45 s) → recovery (60 s), ±25 % |

The PsychoPy task, the recordings and the fNIRS analysis are not in this repository.

### Development history

The protocol changed three times during the semester; the app reflects the second stage.

| When (2026) | Stage | Feedback |
|---|---|---|
| mid-May | standalone app (this repository, first built on macOS) | measured heart rate from Apple Watch or a lab PPG, shifted by a ramp set from the experimenter window |
| late May – early June | PsychoPy task `fNIRS_HeartFeedback.psyexp` drives the app over LSL | three blocks — accelerate, decelerate, neutral (±25 %) — each sync → ramp → plateau (45 s) → recovery (60 s); this is the marker protocol in `core/lsl_controller.py` |
| final experiment | PsychoPy task only | five fixed tempos (53–88 bpm), auditory and visual versions, as reported above |

In the PsychoPy version of the second stage the ramp ran 180 s (nine 20 s steps); `lsl_controller.py` still uses 120 s.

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

## Citation

```bibtex
@misc{hyun_cog3102_false_cardiac_feedback,
  title  = {Prefrontal Hemodynamic Responses to Interoceptive Sensory Conflict under False Cardiac Feedback: A Multi-Method fNIRS Study},
  author = {Hyun, Suho},
  year   = {2026},
  note   = {COG3102 final report, Yonsei University. Team 3 project with 오은지, 김태윤 and 최서연. Code: https://github.com/evansuhohyun/Yonsei-University_COG3102_biofeedback_win}
}
```

## License

No license file is included, so all rights are reserved by default.

## Contact

[@evansuhohyun](https://github.com/evansuhohyun) · evansuhohyun@yonsei.ac.kr
