# Microphone Setup — Research & Knowledge Base

Curated research and notes for setting up a dynamic-mic voice chain on Windows for daily PC use (meetings, calls, occasional recording).

## Hardware

- **Audio interface:** M-Audio M-Track Solo
- **Microphone:** Behringer XM8500 (dynamic, cardioid)
- **OS:** Windows 11 25H2

## Software (current plan)

- **Active install track:** Cantabile Lite + VB-CABLE — see [`notes/implementation-plans/cantabile-vb-cable.md`](./notes/implementation-plans/cantabile-vb-cable.md)
- **Architecture comparison:** Wave Link 3, VoiceMeeter, Equalizer APO, and other hosts — [`notes/apps/software-landscape.md`](./notes/apps/software-landscape.md)
- **Target chain:** rnnoise → TDR Nova → TDR Kotelnikov @ 48 kHz (no dedicated limiter)

## Repository layout

| Path | Purpose |
|---|---|
| [`TODO.md`](./TODO.md) | Phased research & implementation plan |
| [`AGENTS.md`](./AGENTS.md) | Repo conventions for AI agents |
| [`research/`](./research/) | Deep research reports (web/forum sourced, dated) |
| [`notes/`](./notes/) | Curated reference notes synthesized from research |

## Start here

1. Read [`TODO.md`](./TODO.md) for the current phase.
2. Browse [`notes/README.md`](./notes/README.md) for the knowledge index.
3. When ready to set up, follow [`notes/implementation-plans/cantabile-vb-cable.md`](./notes/implementation-plans/cantabile-vb-cable.md).

## Status

**Phase:** Phase 5 complete for the Cantabile + VB-CABLE runbook. Execute that plan on hardware; compare other architectures in [`notes/apps/software-landscape.md`](./notes/apps/software-landscape.md) if the active track fails.
