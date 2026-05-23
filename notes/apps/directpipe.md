# DirectPipe

DirectPipe is the emerging mic-specific candidate: a purpose-built real-time microphone processor and VST2/VST3 host that still uses a virtual cable for meeting apps.

Deep research: [`../../research/research-directpipe-2026-05-23.md`](../../research/research-directpipe-2026-05-23.md).

## Current Status

**Emerging trial candidate.** DirectPipe maps unusually well to this project's desired workflow, but its public proof is too small for daily-driver trust. Test it only after the established options or as a focused experiment.

## Role In The Architecture

DirectPipe sits between a generic host and an integrated mic app.

```text
M-Track Solo mic -> DirectPipe chain -> CABLE Input -> CABLE Output -> Teams / Zoom / Discord
```

For OBS and DAWs, DirectPipe also has a Receiver plugin that gets audio through shared memory. That does not replace VB-CABLE for Teams, Zoom, Discord, or other meeting apps because those apps cannot load the Receiver plugin as a microphone.

## Fit For This Use Case

The feature fit is strong:

- mic-first workflow;
- VST2/VST3 hosting;
- built-in RNNoise-based noise removal;
- Auto Gain and Safety Guard;
- meters, CPU, XRun count, logs, and notifications;
- panic mute;
- presets;
- WAV recording;
- tray behavior;
- Stream Deck, hotkey, MIDI, HTTP, and WebSocket control;
- auto-start.

The confidence fit is weak. At research time, the project was very young, had tiny public adoption, few downloads, no meaningful independent forum/Reddit proof, and an unsigned Windows build. That is not enough evidence for an always-on meeting microphone.

## Processing Support

DirectPipe can run its built-in `[Auto]` chain or host external VST2/VST3 plugins.

For this project, use DirectPipe primarily as a host for known plugins:

```text
rnnoise or built-in noise removal -> TDR Nova -> TDR Kotelnikov -> TDR Nova -> TDR Limiter 6 GE
```

The built-in chain is useful for a quick first listen, but the durable comparison should use the same plugin stages as other candidates where possible.

## Routing Model

For meeting apps:

1. Select the M-Track Solo as DirectPipe input.
2. Set DirectPipe output to `CABLE Input`.
3. Select `CABLE Output` as the microphone in Teams, Zoom, Discord, and recorders.

DirectPipe can show that it is receiving and outputting audio. It cannot prove that the meeting app selected the virtual cable unless the app or a recorder is checked.

## Daily Operability

DirectPipe is designed for daily operation more directly than generic hosts. It documents tray residency, "Start with Windows", saved settings, preset slots, backup/restore, hotkeys, Stream Deck integration, and device reconnect behavior.

The first-run friction is different from mature apps: the Windows executable is unsigned, so SmartScreen, antivirus, or corporate policy may block it. That matters for a tool meant to start at login.

## Failure Visibility

DirectPipe has strong in-app visibility:

- input and output meters;
- status bar with latency, CPU, XRun count, audio format, limiter state, and update/version state;
- notifications;
- real-time log viewer;
- Receiver connection and sample-rate mismatch indicators;
- tray/menu panic mute state.

End-to-end meeting visibility still depends on checking `CABLE Output` in the meeting app or recorder.

## Footprint And Maintenance

DirectPipe appears lightweight and actively released, with detailed docs and release artifacts. The app also has hardening work around plugin scanning, panic mute, recorder teardown, Stream Deck responsiveness, and IPC/shared-memory behavior.

The maintenance risk is project youth. A fast early release cadence can mean strong momentum, but it can also mean churn before the edge cases settle.

## Bench Checklist

- Download the current Windows build and note any SmartScreen/AV friction.
- Configure M-Track Solo input and `CABLE Input` output.
- Set 48 kHz and a conservative 256 or 512 sample buffer.
- Test the built-in `[Auto]` chain briefly.
- Build the rnnoise/TDR chain.
- Confirm meters, output, and `CABLE Output` recording.
- Reboot and verify auto-start restores input, output, sample rate, buffer, and plugins.
- Test sleep/resume, USB reconnect, and a 30-minute call-like session while watching XRun count.

## Known Risks And Open Questions

- Does DirectPipe keep moving after its early release burst?
- Does the unsigned executable create recurring startup friction?
- Does DirectPipe + VB-CABLE stay stable at 48 kHz during long calls?
- Does its VST3 hosting behave well with the full TDR chain and the chosen rnnoise build?
- Are its warnings enough to catch "meeting app selected physical mic instead of `CABLE Output`"?

## See Also

- [`vst-host-vb-cable.md`](./vst-host-vb-cable.md) - shared virtual-cable architecture.
- [`wave-link.md`](./wave-link.md) - integrated, more mature first trial.
- [`cantabile.md`](./cantabile.md) - established generic host candidate.
