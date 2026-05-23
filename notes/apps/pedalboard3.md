# Pedalboard3

Pedalboard3 is the conditional VST3-only host candidate. It is real source code with a promising visual workflow, but it is not ready to be a daily Windows meeting stack.

Deep research: [`../../research/research-pedalboard3-2026-05-23.md`](../../research/research-pedalboard3-2026-05-23.md).

## Current Status

**Conditional lab candidate.** Keep Pedalboard3 documented, but do not advance it until it has normal Windows release packaging, verified rnnoise VST3 behavior, and a proven reboot/relaunch workflow with VB-CABLE.

## Role In The Architecture

Pedalboard3 fits only the VST host + VB-CABLE branch.

```text
M-Track Solo mic -> Pedalboard3 VST3 graph -> CABLE Input -> CABLE Output -> Teams / Zoom / Discord
```

It does not install a meeting-app-visible virtual microphone. VB-CABLE remains required.

## Fit For This Use Case

The concept fits: visual patching, VU meters, plugin scanning, blacklisting, patch/setlist workflow, and VST3 hosting are all useful for a voice chain.

The current practical fit is poor. Research found no packaged GitHub Releases despite README instructions, very small adoption signals, issues disabled, no normal support trail, no public CI runs, and no independent Pedalboard3 user reports for this topology.

## Processing Support

Pedalboard3 is intentionally VST3-only in the relevant Windows build configuration. That is fine for TDR Nova, TDR Kotelnikov, and TDR Limiter 6 GE.

The blocker is rnnoise. werman's `noise-suppression-for-voice` ships VST3 builds, but its most proven Windows path is still VST2 in Equalizer APO. No source confirmed werman rnnoise VST3 working in Pedalboard3.

Bench chain:

```text
rnnoise VST3 -> TDR Nova VST3 -> TDR Kotelnikov VST3 -> TDR Nova VST3 -> TDR Limiter 6 GE VST3
```

If rnnoise VST3 fails, Pedalboard3 fails this candidate slot.

## Routing Model

The expected path is simple on paper:

1. Pedalboard3 input device: M-Track Solo.
2. Pedalboard3 graph: full VST3 voice chain.
3. Pedalboard3 output device: `CABLE Input`.
4. Meeting apps: `CABLE Output`.

No source confirmed that this exact mic-to-VB-CABLE topology persists across reboot, sleep/wake, and device changes.

## Daily Operability

This is the weakest area. The README documents manual install/build, plugin scan, patch creation, and patch switching. Research did not find a documented auto-start, start-minimized, tray, auto-load-last-session, device-restore, or pre-call health-check workflow.

Windows Task Scheduler could launch the executable, but that is not the same as a proven appliance-like startup flow.

## Failure Visibility

In-app visibility may be decent: VU meters, stage mode, scanner isolation, blacklisting, and logs under `%APPDATA%\Pedalboard3`.

Before-call visibility is unproven. The user needs to know whether the graph loaded, the audio engine is active, rnnoise was not blacklisted, output reaches `CABLE Input`, and the meeting app selected `CABLE Output`.

## Footprint And Maintenance

Pedalboard3 is a young JUCE 8 project with meaningful source-level work: scanner target, plugin protection, graph persistence, metering, tests, and stability/polish notes. Those are positive engineering signals.

They do not compensate for missing daily-use proof. A daily meeting mic stack should not require building a young host from source unless it clearly beats mature alternatives.

## Bench Checklist

Do not run this checklist until a packaged Windows binary exists.

- Install the packaged Windows build.
- Install/extract werman rnnoise VST3.
- Scan rnnoise and TDR VST3 plugins.
- Confirm no plugin is blacklisted.
- Build the full voice graph.
- Route output to `CABLE Input`.
- Record from `CABLE Output`.
- Reboot and confirm the patch/session, devices, and graph restore.
- Run a 30-minute call-like test.

## Known Risks And Open Questions

- Where is the packaged Windows release binary?
- Does Pedalboard3 auto-load the last patch and restore devices?
- Can it start minimized or live in the tray while keeping audio active?
- Does werman rnnoise VST3 scan and process correctly?
- What is the CPU/memory footprint with the full chain?
- Will the maintainer enable issues, publish CI artifacts, or provide signed builds?

## See Also

- [`vst-host-vb-cable.md`](./vst-host-vb-cable.md) - shared architecture.
- [`element.md`](./element.md) - more credible visual/modular host candidate.
- [`cantabile.md`](./cantabile.md) - first host to bench.
