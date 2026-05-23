# Windows Microphone Software Architecture Landscape - 2026-05-23

Research goal: choose a daily Windows microphone architecture that can run a voice-processing chain and expose the processed result to meeting apps such as Teams, Zoom, and Discord.

This report replaces the older app-by-app landscape style with an **architecture-first** model. Individual programs matter, but they should be judged by their role in the architecture:

- complete integrated stack;
- complete virtual mixer stack;
- VST host inside a host+cable stack;
- kernel APO;
- emerging mic-specific stack;
- conditional/lab-only host.

## Summary

The strongest daily candidates are **Wave Link 3** and **VST host + VB-CABLE**.

Wave Link 3 is the easiest architecture to explain and operate: one app captures the mic, runs effects, shows meters, and exposes virtual mixes to call apps. It is not yet the automatic winner because Wave Link 3 is relatively new, its Windows path is VST3-centered, ASIO is not supported, and virtual endpoint behavior after Windows updates still needs local validation.

VST host + VB-CABLE is the most flexible plugin architecture. It can run the intended rnnoise/TDR-style chain in a real host and present `CABLE Output` as the meeting mic. Its weakness is not audio quality; it is daily operation. The host must start, load, route, meter, and fail visibly.

VoiceMeeter Potato is a credible complete mixer stack when routing matters. It should not be chosen only because it can be connected to VSTs through Insert ASIO. Potato alone has built-in DSP and virtual outputs; Potato plus an external host is a more complex two-app bridge architecture.

Equalizer APO remains useful as a low-latency fallback. It is less attractive as the daily default because processing can silently disappear after Windows/audio-driver changes while the meeting app still sees the same physical mic.

DirectPipe is promising but emerging. Pedalboard3 is conditional and should stay in the lab until Windows packaging and rnnoise VST3 behavior are proven.

## Architecture Model

### 1. Integrated audio stack

Example: **Wave Link 3**.

```text
Mic / interface -> integrated app -> effects -> app-owned virtual mix -> meeting app
```

The app owns capture, processing, routing, and virtual outputs. This is the best conceptual fit for a normal user because there is one visible control surface and one product boundary.

### 2. VST host + VB-CABLE

Examples: **Cantabile + VB-CABLE**, **Element + VB-CABLE**.

```text
Mic / interface -> standalone host -> CABLE Input -> CABLE Output -> meeting app
```

The host handles plugins and tuning. VB-CABLE handles the Windows microphone endpoint. This is the strongest plugin-control model but requires careful startup and device-restore behavior.

### 3. Virtual mixer stack

Example: **VoiceMeeter Potato**.

```text
Mic -> VoiceMeeter strip DSP / routing -> B1 or another VAIO output -> meeting app
```

This is a full mixer product with built-in processing and virtual outputs. It is not a native VST host. Adding a VST host through Insert ASIO creates a different, more complex bridge stack.

### 4. Kernel APO

Example: **Equalizer APO**.

```text
Mic endpoint -> Windows APO processing -> same mic endpoint -> meeting app
```

The output device does not change. This minimizes latency and footprint but hides failure.

### 5. Emerging mic-specific tool

Example: **DirectPipe**.

```text
Mic -> mic-specific app / VST chain -> usually VB-CABLE -> meeting app
```

This looks purpose-built for the problem, but public proof is too thin to trust before local burn-in.

### 6. Conditional VST3-only host

Example: **Pedalboard3**.

```text
Mic -> VST3-only host -> VB-CABLE -> meeting app
```

This remains conditional because the host itself has little public proof, no normal release packaging in the current research, and no verified rnnoise VST3 behavior in this exact topology.

## Scorecard

Values are qualitative: `high`, `medium`, `low`, or `unknown`. They summarize current evidence, not hands-on validation on the target PC.

| Architecture | Stability / maintainability | Daily operability | Failure visibility | Footprint | Community proof | Call latency | Tuning workflow | Processing quality | Plugin flexibility |
|---|---|---|---|---|---|---|---|---|---|
| **Integrated: Wave Link 3** | medium | high | medium | medium | medium | medium | high | medium | medium |
| **VST host + VB-CABLE** | medium | medium | medium | high | medium | medium | high | high | high |
| **Virtual mixer: VoiceMeeter Potato** | medium | medium | medium | medium | high | medium | medium | medium | low |
| **Kernel APO: Equalizer APO** | medium-low | medium | low | high | medium | high | medium-low | high | low-medium |
| **Emerging: DirectPipe** | unknown | medium | medium-high | unknown | low | medium | high | medium | high |
| **Conditional: Pedalboard3** | low | unknown | medium | unknown | low | unknown | medium-high | high if chain loads | low-medium |

### Score Rationale

**Wave Link 3** scores high on daily operability because it has one UI, visible routing, meters, Sound Check, startup controls, logs, and virtual mixes. It scores only medium on stability because Wave Link 3 is a recent major line and current evidence includes post-launch fixes and Windows virtual-endpoint reports. Processing quality is medium because third-party mic setups rely mainly on plugins rather than rich built-in voice DSP.

**VST host + VB-CABLE** scores high on plugin flexibility and tuning because the host can provide plugin UIs, bypass, metering, and saved chains. It scores medium on daily operability because a generic host plus cable must be made appliance-like. VB-CABLE is narrow and mature, but stutter reports repeatedly point to sample-rate mismatch, too-small buffers, Windows updates, and endpoint confusion.

**VoiceMeeter Potato** scores high on community proof and medium elsewhere. It is mature and maintained, and its built-in DSP can produce a basic meeting voice chain. Its plugin flexibility is low as a standalone architecture because it does not host VSTs natively. Using Insert ASIO with a host is possible but adds complexity.

**Equalizer APO** scores high on latency and footprint because it runs in the Windows audio path and does not need a virtual output. It scores low on failure visibility because a broken or bypassed APO can look like the same normal mic to call apps. Current Windows 11 24H2/25H2 reports make it a lower-priority daily choice.

**DirectPipe** scores well on concept and tuning workflow: mic-first UI, VST2/VST3, meters, panic mute, presets, logs, auto-start, and recording. It scores low on community proof because public adoption and independent reports are tiny. It still needs VB-CABLE for Teams/Zoom/Discord.

**Pedalboard3** is not ready for daily ranking. It is real source code and potentially useful, but current public evidence shows weak packaging, tiny adoption, and no verified rnnoise VST3 chain through VB-CABLE.

## Candidate Placement

### Top-level architectures

These should be compared at the same level:

- **Wave Link 3** as an integrated audio stack.
- **VST host + VB-CABLE** as the flexible plugin-host architecture.
- **VoiceMeeter Potato** as a virtual mixer stack.
- **Equalizer APO** as a kernel APO stack.
- **DirectPipe** as an emerging mic-specific stack.
- **Pedalboard3** as a conditional VST3-only host candidate, not a mature architecture.

### Candidates inside VST host + VB-CABLE

Cantabile and Element are not separate architectures. They are host choices inside the host+cable architecture.

**Cantabile** should be benched first because it has stronger Windows live-host maturity, VST2/VST3 support, diagnostics, visible meters, bypass controls, and command-line session loading. The key blocker is routing: Cantabile documents ASIO as full input/output and WASAPI as output-only, so a simple "Windows mic in, VB-CABLE out" path may need ASIO or bridge glue.

**Element** should be benched second because it is modern, flexible, and supports VST/VST3/CLAP. Its risks are fresh v1.0 maturity, scanner issues, and relevant Windows audio/VB-CABLE endpoint reports.

**DirectPipe** overlaps with host+cable but should be tracked separately as emerging because it is mic-specific rather than a generic host. It still needs VB-CABLE for meeting apps.

**Pedalboard3** should not be treated like Cantabile or Element until it has packaged Windows releases and verified rnnoise VST3 behavior.

## Architecture Judgments

### Best first trial: Wave Link 3

Use Wave Link 3 first if the priority is "normal human being can understand this before a call." It has the best chance of becoming a visible, one-app daily stack.

Validation focus:

- third-party interface/mic capture;
- VST3 chain stability;
- whether required VST2 plugins are still usable or avoidable;
- virtual mix visibility in Teams/Zoom/Discord;
- startup restore;
- Windows endpoint persistence after reboot, sleep/resume, USB reconnect, and driver repair.

### Best plugin-control trial: VST host + VB-CABLE

Use this first if exact plugin choice matters more than one-app simplicity. It is the most future-proof path for rnnoise/TDR-style processing.

Validation focus:

- 48 kHz across interface, host, `CABLE Input`, `CABLE Output`, and meeting apps;
- conservative VB-CABLE latency before chasing low delay;
- host auto-start and session loading;
- input/output meter visibility;
- a fast before-call recording from `CABLE Output`;
- whether the chosen host can open the physical mic and output to VB-CABLE without fragile aggregation.

### Secondary routing choice: VoiceMeeter Potato

Use Potato if routing is part of the actual problem: multiple sources, multiple virtual outputs, or an always-on mixer workflow. Judge it as a complete mixer product with built-in DSP, not only by whether it can be bridged to VSTs.

Validation focus:

- whether built-in gate, compressor, denoiser, EQ, C5, and limiter are good enough;
- whether B1/B2/B3 outputs persist in meeting apps;
- A1 clocking and 48 kHz discipline;
- whether sleep/wake or USB changes require restarting the audio engine;
- whether external VST Insert is actually needed.

### Fallback: Equalizer APO

Use Equalizer APO if the user values low latency, minimal background footprint, and no virtual mic more than visibility. It remains technically capable for a VST2 chain, but the current Windows 11 evidence argues against making it the default daily setup.

Validation focus:

- attaching to the capture device, not playback;
- VST2 versions of rnnoise and TDR plugins;
- pre-call verification recording;
- survival after reboot, sleep/wake, USB reconnect, and Windows/audio-driver changes;
- app-specific bypass risks in Teams or similar apps.

### Emerging: DirectPipe

DirectPipe is worth a short experiment because it maps unusually well to the desired workflow: mic input, VST chain, visible meters, panic mute, presets, logs, auto-start, and VB-CABLE output. It should not displace Wave Link or host+cable until local burn-in proves reliability.

Validation focus:

- unsigned executable / SmartScreen friction;
- auto-start and tray behavior;
- DirectPipe output to `CABLE Input`;
- Teams/Zoom/Discord selection of `CABLE Output`;
- VST3/TDR/rnnoise chain stability;
- XRun and CPU behavior during a 30-minute call-like test.

### Conditional: Pedalboard3

Pedalboard3 should stay out of the main daily decision for now. It is a real project, but it lacks the release packaging and public proof expected for a daily call microphone stack.

Validation focus if revisited:

- normal packaged Windows binary;
- rnnoise VST3 scan and processing;
- full VST3 chain through VB-CABLE;
- auto-load of a saved patch/session;
- device persistence and visible failure state.

## Out of Scope

**Reaper and other full DAWs** are out of scope for daily use. Reaper is a valuable reference host and can probably run the chain well, but it is too broad for this goal.

**Old/minimal hosts** such as VSTHost, SAVIHost, and MiniHost are out of scope as first-line daily tools. They can be useful for isolated plugin tests, but the project needs a maintained daily stack with visible state and repeatable startup.

**SteelSeries Sonar, NVIDIA Broadcast, Krisp, and similar closed processors** are not the target architecture when custom VST chains matter. They may be useful as separate alternatives for noise removal, but they do not replace a VST-capable voice chain.

## Decision Path

1. Run a quick Wave Link 3 trial because it is the most user-operable integrated stack.
2. Run a VST host + VB-CABLE trial because it is the most plugin-flexible stack.
3. Bench Cantabile first, Element second.
4. Try Potato only if built-in DSP or multi-source routing is valuable enough.
5. Keep Equalizer APO as the low-latency fallback.
6. Treat DirectPipe as an emerging experiment.
7. Leave Pedalboard3 conditional until packaging and rnnoise VST3 proof improve.

## Open Questions

- Does Wave Link 3 on the target machine host the exact plugins needed, especially if any must remain VST2?
- Does Wave Link 3 restore the correct input, effects, and virtual mix after reboot, sleep/resume, and USB reconnect?
- Which VST host can open the M-Track Solo input and output to VB-CABLE most reliably on this Windows 11 setup?
- Does Cantabile's ASIO/WASAPI constraint force extra bridge software that removes the simplicity advantage?
- Does Element 1.0.x reliably open Windows audio and VB-CABLE endpoints on this PC?
- Is Potato's built-in DSP good enough to avoid external VST hosting?
- Can a simple pre-call verification ritual make Equalizer APO safe enough despite weak failure visibility?
- Does DirectPipe keep moving after the early 2026 release burst and accumulate real user proof?
- Will Pedalboard3 publish normal Windows releases and prove rnnoise VST3 compatibility?

## Sources

Primary Phase 1 reports:

- [`research-wave-link-2026-05-23.md`](./research-wave-link-2026-05-23.md)
- [`research-voicemeeter-potato-2026-05-23.md`](./research-voicemeeter-potato-2026-05-23.md)
- [`research-vst-host-vb-cable-2026-05-23.md`](./research-vst-host-vb-cable-2026-05-23.md)
- [`research-cantabile-2026-05-23.md`](./research-cantabile-2026-05-23.md)
- [`research-element-2026-05-23.md`](./research-element-2026-05-23.md)
- [`research-directpipe-2026-05-23.md`](./research-directpipe-2026-05-23.md)
- [`research-pedalboard3-2026-05-23.md`](./research-pedalboard3-2026-05-23.md)
- [`research-equalizer-apo-2026-05-23.md`](./research-equalizer-apo-2026-05-23.md)

Additional source checks:

- Elgato, "Wave Link": https://www.elgato.com/ww/en/s/wave-link-app
- Elgato, "Wave Link 3.0 - Software Overview": https://www.elgato.com/uk/en/explorer/products/wave/wave-link-3-0-software-overview/
- Elgato, "How to use Elgato Wave Link without a Wave Microphone": https://www.elgato.com/us/en/explorer/products/wave/which-microphones-work-with-wave-link/
- Cantabile, "Audio Engine Options": https://www.cantabilesoftware.com/guides/audioEngineOptions
- Cantabile, "Download Cantabile": https://www.cantabilesoftware.com/download/
- VB-Audio, "VB-CABLE": https://vb-audio.com/Cable/
- VB-Audio, "VB-CABLE Reference Manual": https://vb-audio.com/Cable/VBCABLE_ReferenceManual.pdf
- LiveTrack-X, "DirectPipe": https://github.com/LiveTrack-X/DirectPipe
- Project12x, "Pedalboard3": https://github.com/Project12x/Pedalboard3
- werman, "noise-suppression-for-voice": https://github.com/werman/noise-suppression-for-voice
