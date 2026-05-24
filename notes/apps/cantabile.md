# Cantabile

Cantabile is the first VST host to bench inside the VST host + VB-CABLE architecture. It is a mature Windows live host with strong visibility and startup controls, but its audio I/O path must be proven locally.

Deep research: [`../../research/research-cantabile-2026-05-23.md`](../../research/research-cantabile-2026-05-23.md).

## Current Status

**First host candidate, not yet a proven daily stack.** Cantabile looks strong as a host. The open question is whether it can capture the M-Track Solo and output to VB-CABLE without fragile ASIO/WDM bridge glue.

## Role In The Architecture

Cantabile is not the virtual microphone. It is the processor.

```text
M-Track Solo mic -> Cantabile VST chain -> CABLE Input -> CABLE Output -> Teams / Zoom / Discord
```

VB-CABLE, or another virtual device, still exposes the processed signal to meeting apps.

## Fit For This Use Case

Cantabile fits the desired processing workflow well:

- active Windows 10/11 64-bit maintenance;
- VST2 and VST3 support;
- visible engine state, meters, routes, plugin state, and bypass;
- performance diagnostics and logs;
- command-line session loading;
- free Lite tier that likely covers one fixed mic chain.

The deciding issue is routing. Cantabile's documentation says ASIO provides full input/output, while WASAPI is output-only in Cantabile. A direct "Windows mic in, VB-CABLE out" route may therefore need the M-Track Solo ASIO driver, ASIO4ALL aggregation, Hi-Fi Cable + ASIO Bridge, VoiceMeeter Virtual ASIO, or another bridge. That extra layer may erase the simplicity advantage.

## Processing Support

Cantabile supports VST2 and VST3. That is ideal for a mixed chain:

```text
rnnoise (VST3 or VST2) -> TDR Nova VST3 -> TDR Kotelnikov VST3
```

Use 64-bit plugins. Cantabile 4 is 64-bit only; 32-bit plugins require jBridge and should not be part of the first daily test.

**Lite** is the edition for this stack. Solo/Performer are optional upgrades only if recording or advanced performance features matter later.

Install runbook: [`../implementation-plans/cantabile-vb-cable.md`](../implementation-plans/cantabile-vb-cable.md).

## Routing Model

Use logical audio ports in Cantabile, then map them to the selected driver. The song can keep stable names such as `Mic In` and `Processed Mic Out` while the driver mapping is adjusted.

Bench order:

1. Try the cleanest ASIO path from the M-Track Solo into Cantabile and from Cantabile to a virtual output.
2. If plain VB-CABLE output is not reachable through the selected driver mode, test ASIO4ALL or Hi-Fi Cable/ASIO Bridge explicitly.
3. Escalate to VoiceMeeter Insert only if the simpler path fails or multi-source routing becomes necessary.

## Daily Operability

Cantabile has one of the best startup surfaces in this candidate set. It can open a `.cantabileSong` or set list from the command line and supports switches such as `/minimized`, `/headless`, `/config`, `/state`, and delayed engine start.

Possible startup shape:

```text
Cantabile.exe "Mic Chain.cantabileSong" /config:"MicStack" /minimized /headless
```

This still needs real validation. Windows login timing, USB readiness, VB-CABLE readiness, ASIO wrapper readiness, and plugin-scan prompts can all break a good command line.

## Failure Visibility

Cantabile is strong here:

- green audio-engine power state;
- input, output, route, and plugin meters;
- per-plugin bypass and run/suspend state;
- wet/dry and gain controls;
- Monitor Panel with CPU, time load, buffer size, sample rate, memory, and driver info;
- Performance Profiler for underruns and plugin cost;
- logs, crash dumps, and diagnostic options.

The weak point is end-to-end visibility. Cantabile can be healthy while the meeting app listens to the wrong Windows input. Always verify `CABLE Output` before a call.

## Footprint And Maintenance

Cantabile itself is lightweight. The current line is actively maintained, with frequent 2025-2026 builds and Windows 10/11 64-bit support. Total footprint depends on bridge software and plugin cost.

For meetings, do not chase live-monitoring latency. Favor stable buffers over the smallest number. Crackle, sync loss, and robotic audio are worse than a few extra milliseconds.

## Bench Checklist

- Install Cantabile Lite and VB-CABLE.
- Confirm the M-Track Solo ASIO driver behavior.
- Build one `.cantabileSong` with logical ports.
- Load the rnnoise/TDR chain.
- Route output to `CABLE Input`; select `CABLE Output` in a recorder.
- Reboot and test a minimized/headless startup shortcut.
- Confirm engine green, Cantabile input/output meters, and Windows `CABLE Output` level.
- Run a 30-minute call-like test while watching Time Load and dropouts.

## Known Risks And Open Questions

- Can the local M-Track Solo setup expose reliable ASIO input while outputting to VB-CABLE?
- Does ASIO4ALL aggregation stay stable at 48 kHz without drift, crackle, or exclusive-device conflicts?
- Does Hi-Fi Cable + ASIO Bridge solve routing more cleanly than plain VB-CABLE?
- Does the startup shortcut load devices and start the engine without prompts?
- Is Lite enough, or does Solo recording / Performer state switching become useful for A/B testing?

## See Also

- [`vst-host-vb-cable.md`](./vst-host-vb-cable.md) - shared architecture.
- [`element.md`](./element.md) - second host candidate.
- [`voicemeeter.md`](./voicemeeter.md) - bridge/mixer option if Insert ASIO is needed.
