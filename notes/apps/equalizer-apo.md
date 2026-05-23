# Equalizer APO

> **Status:** placeholder. Populated by Phase 1a research. See [`../../TODO.md`](../../TODO.md).

Equalizer APO is a system-level Audio Processing Object (APO) for Windows that injects DSP into the audio pipeline of any selected device (capture or playback). It's free, open source, and supports VST plugins as chain elements.

## Planned sections

- [ ] **What APO is, architecturally** — APO vs user-space VST host; why it's "free" CPU-wise; what "system-wide" actually means
- [ ] **Installation on Win11 25H2** — installer steps, selecting the **M-Track Solo capture device** (critical: select capture not playback), known issues, fixes
- [ ] **The Configurator GUI** — what it shows, what it can / can't do
- [ ] **`config.txt` syntax** — the actual config format APO reads; `Filter:`, `Preamp:`, `Channel:`, `VSTPlugin:`
- [ ] **Loading a VST** — exact `VSTPlugin:` syntax; VST2 vs VST3 support; where APO looks for plugins; passing chunks/state
- [ ] **Per-channel vs stereo processing** — capture is usually mono; ensure we're not double-processing
- [ ] **Latency** — what APO adds; how to measure
- [ ] **Win11 25H2 known issues** — what to do if APO fails to attach to capture device
- [ ] **Troubleshooting** — APO not loading, audio dropouts, plugin crashes
- [ ] **Backup & version control of `config.txt`** — recommend committing it to this repo

## Critical first-time mistake to avoid

> APO must be installed against the **capture (input) device**, not the playback device. If you select playback, plugins will process what you *hear*, not what you *send*. The installer asks you to pick — don't skip past this.
