# TODO — Microphone Setup Research Plan

Forward-only plan from the current strategy discussion. Past research remains in `research/`, but this file tracks what to do next.

---

## Strategy

Goal: choose a daily Windows microphone stack that can process a voice chain and expose the result to meeting apps.

Compare **architectures first**, then the software candidates inside each architecture. Do not treat every app as the same kind of thing.

Top-level architectures:

- **Integrated audio stack** — one app handles capture, processing, and virtual mic output.
- **Virtual mixer stack** — mixer app handles routing and built-in DSP.
- **VST host + VB-CABLE** — standalone host runs the chain; VB-CABLE exposes the processed mic.
- **Kernel APO** — Windows APO hooks the capture device directly.
- **Emerging mic-specific tools** — purpose-built mic processors with limited maturity.

Out of scope for daily use:

- Full DAWs such as Reaper: too broad and heavy for this goal.
- Old/minimal hosts such as VSTHost, SAVIHost, MiniHost: not modern enough for first-line research.

---

## Selection Criteria

Use these criteria for every architecture and candidate.

- [ ] **Stability and maintainability** — current development, active support, credible user base, low crash risk.
- [ ] **Daily operability** — auto-start at login, auto-loads the right config/session, restores devices, no manual rerouting before calls.
- [ ] **Failure visibility** — obvious when processing is off, bypassed, or broken before joining a call.
- [ ] **Low footprint** — low CPU/background usage, no fan ramp, no broad vendor suite unless it clearly earns its place.
- [ ] **Community proof** — established, maintained, and used by real users; experimental tools must prove themselves.
- [ ] **Call latency** — subjectively acceptable for meetings; no need for lab measurement.
- [ ] **Tuning workflow** — temporary monitoring, per-stage bypass, A/B checks, easy before/after recording through the processed mic device.
- [ ] **Device behavior** — behaves like a normal Windows recording device; no confusing default-device hijack in normal use.
- [ ] **Processing quality** — built-in DSP quality for integrated/mixer stacks; VST chain quality for VST-capable stacks.
- [ ] **Plugin flexibility** — VST3 preferred; VST2 acceptable where needed, especially for rnnoise.

Resolved constraints:

- [ ] Prefer VST when it is stable and human-operable; do not make VST purity sacred.
- [ ] Prefer VST3, but allow VST2 for rnnoise if needed.
- [ ] Use **VB-CABLE** as the default virtual cable for host+cable research.
- [ ] Treat paid **VAC** as an escalation only if VB-CABLE has stutter or driver problems.
- [ ] Avoid chained virtual routing unless a simpler architecture fails.

---

## Phase 1 — Research Refresh Before Synthesis

Goal: gather current, architecture-specific evidence before rewriting the landscape notes. Do not synthesize from the existing landscape report alone.

Create one focused research report per serious architecture or branch:

- [x] **Integrated audio stack: Wave Link 3** → `research/research-wave-link-2026-05-23.md`
  - Built-in processing quality, VST support, third-party mic/interface support, auto-start, footprint, virtual devices, Windows 11 issues.
- [x] **Virtual mixer stack: VoiceMeeter Potato** → `research/research-voicemeeter-potato-2026-05-23.md`
  - Built-in DSP, routing model, auto-start, failure visibility, footprint, VAIO stability, whether it can stand alone without VSTs.
- [x] **VST host + VB-CABLE architecture** → `research/research-vst-host-vb-cable-2026-05-23.md`
  - VB-CABLE setup, sample-rate/latency tuning, exclusive mode, stutter causes, auto-start requirements shared by all hosts.
- [x] **VST host candidate: Cantabile** → `research/research-cantabile-2026-05-23.md`
  - Maintenance, community, VST2/VST3 support, auto-load sessions, monitoring, bypass/A-B, meters, footprint.
- [x] **VST host candidate: Element** → `research/research-element-2026-05-23.md`
  - v1.x maturity, maintenance, community, VST2/VST3/CLAP support, graph templates, auto-load behavior, footprint.
- [x] **Emerging mic-specific candidate: DirectPipe** → `research/research-directpipe-2026-05-23.md`
  - Mic-focused workflow, releases, docs, community size, virtual cable output, auto-start, failure visibility.
- [x] **Conditional VST3-only candidate: Pedalboard3** → `research/research-pedalboard3-2026-05-23.md`
  - Legitimacy check: real app vs experiment, Windows releases, active maintenance, community, rnnoise VST3 viability.
- [x] **Kernel APO status update: Equalizer APO** → updated `research/research-equalizer-apo-2026-05-23.md` because new evidence changed the current lower-priority assessment.

Research acceptance criteria:

- [x] Each report answers the selection criteria from this TODO.
- [x] Each report distinguishes facts, forum reports, and assumptions.
- [x] Each report cites sources.
- [x] Each report ends with "fit for our use case" and "open questions".

---

## Phase 2 — Architecture Synthesis

Goal: turn the refreshed research into a concise architecture-first landscape.

- [x] Rewrite `notes/apps/software-landscape.md` as the reader-friendly architecture decision note.
- [x] Replace the old app-by-app landscape with a new architecture-first report: `research/research-windows-microphone-software-architecture-2026-05-23.md`.
- [x] Build a scorecard with qualitative values (`high`, `medium`, `low`, `unknown`) for:
  - [x] stability / maintainability,
  - [x] daily operability and auto-start,
  - [x] failure visibility,
  - [x] footprint,
  - [x] community proof,
  - [x] call latency,
  - [x] tuning workflow,
  - [x] processing quality,
  - [x] plugin flexibility.
- [x] Update `notes/apps/README.md` and `notes/README.md` if their reading order or descriptions are stale.

Synthesis acceptance criteria:

- [x] Equalizer APO, Wave Link 3, VoiceMeeter Potato, and VST host + VB-CABLE appear at the same architecture level.
- [x] Cantabile and Element appear as candidates inside VST host + VB-CABLE, not as separate architectures.
- [x] DirectPipe is marked emerging.
- [x] Pedalboard3 is marked conditional until legitimacy and rnnoise VST3 are proven.
- [x] Reaper / full DAWs and old hosts are explicitly out of scope for daily use.
- [x] Integrated and mixer stacks are judged as complete products, not only by VST support.

---

## Phase 3 — Application Notes

Goal: create synthesized, reader-friendly notes for each serious software application or stack. These are the app-level "end nodes" that sit under the architecture overview.

The landscape note answers **which architecture and why**. Each app note answers **what this tool is, how it fits, what to watch for, and whether it remains a candidate**.

Create or update:

- [x] `notes/apps/equalizer-apo.md` — Kernel APO stack.
- [x] `notes/apps/wave-link.md` — Integrated audio stack.
- [x] `notes/apps/voicemeeter.md` — VoiceMeeter Potato / virtual mixer stack.
- [x] `notes/apps/vst-host-vb-cable.md` — Shared architecture note for host + cable.
- [x] `notes/apps/cantabile.md` — VST host candidate.
- [x] `notes/apps/element.md` — VST host candidate.
- [x] `notes/apps/directpipe.md` — emerging mic-specific candidate, if still credible after research.
- [x] `notes/apps/pedalboard3.md` — conditional VST3-only candidate, if still credible after research.

Each app note should include:

- [x] **Role in the architecture** — complete stack, routing layer, host candidate, or emerging tool.
- [x] **Fit for our use case** — why it may or may not work for daily meeting mic processing.
- [x] **Processing support** — built-in DSP and/or VST2/VST3/CLAP support.
- [x] **Routing model** — how audio reaches Teams/Zoom/Discord.
- [x] **Daily operability** — auto-start, auto-load config/session, tray/minimized behavior.
- [x] **Failure visibility** — meters, status indicators, obvious broken states.
- [x] **Footprint and maintenance** — resource risk, background services, update cadence, community proof.
- [x] **Known risks and open questions** — concise and actionable.
- [x] **Current status** — serious candidate, lower-priority candidate, emerging, conditional, or out of scope.

Update indexes:

- [x] Update `notes/apps/README.md` with every app note that exists.
- [x] Update `notes/README.md` if the reading order changes.

Exit criteria: each serious option in `notes/apps/software-landscape.md` links to a dedicated app note, or is explicitly marked as not worth an app note yet.

---

## Phase 4 — Plugin and Signal-Chain Notes

Goal: keep plugin decisions separate from host architecture.

- [x] Rewrite `notes/audio/signal-chain.md` around generic stages first:
  - [x] denoise,
  - [x] EQ / HPF / tonal shaping,
  - [x] compression,
  - [x] de-essing (single Nova, pre-compressor — see signal-chain tradeoffs),
  - [x] ~~limiting~~ — **dropped**; Kotelnikov handles peaks conservatively.
- [x] Map plugins: `rnnoise → TDR Nova → TDR Kotelnikov` @ 48 kHz.
- [x] Research per-plugin methodology:
  - [x] `research/research-rnnoise-2026-05-24.md` → `notes/vst-plugins/rnnoise.md`
  - [x] `research/research-tdr-nova-2026-05-24.md` → `notes/vst-plugins/tdr-nova.md`
  - [x] `research/research-tdr-kotelnikov-2026-05-24.md` → `notes/vst-plugins/tdr-kotelnikov.md`
  - [x] ~~TDR Limiter 6 GE~~ — removed from stack; note deleted.
- [x] Plugin formats: documented as host-dependent in `notes/vst-plugins/README.md` (out of scope for plugin-only phase).

---

## Phase 5 — Final Synthesis

Goal: turn research into reader-friendly notes and an active implementation runbook (Cantabile Lite + VB-CABLE). Other architectures stay comparative in the landscape until hands-on proof says otherwise.

- [x] Sync `notes/apps/software-landscape.md` (chain string, links; neutral architecture narrative).
- [x] Sync app notes (chain order, limiter removed, links to `implementation-plans/`).
- [x] Write `notes/audio/fundamentals.md`.
- [x] Write `notes/hardware.md`.
- [x] Add `notes/implementation-plans/` (`README.md` + `cantabile-vb-cable.md`); remove `notes/implementation-plan.md`.
- [x] Refresh `README.md` and folder indexes.

Exit criteria: a reader can understand architecture choices and execute the Cantabile runbook (including routing matrix, daily operability, and verification) before treating the stack as production-ready.

---

## Phase 6 — Hands-On execution (optional label)

Goal: run the active runbook on the real machine. Daily operability and verification checklists live in [`notes/implementation-plans/cantabile-vb-cable.md`](./notes/implementation-plans/cantabile-vb-cable.md) §8 — not a separate doc phase.

- [ ] Execute [`notes/implementation-plans/cantabile-vb-cable.md`](./notes/implementation-plans/cantabile-vb-cable.md) end-to-end.
- [ ] Record winning ASIO routing path (A, B, or C).
- [ ] Capture deviations back into `research/` and relevant `notes/`.
- [ ] If Cantabile + VB-CABLE fails daily tests, revisit [`notes/apps/software-landscape.md`](./notes/apps/software-landscape.md) for the next architecture trial.

---

## Deferred

- [ ] Wider plugin alternatives only if current processing quality is not good enough.
- [ ] Acoustic treatment and mic positioning after software architecture is clearer.
- [ ] Microphone positioning research seeded by JustAskJimVO: https://justaskjimvo.studio/well-positioned-microphone/
