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

- [ ] Rewrite `notes/apps/software-landscape.md` as the reader-friendly architecture decision note.
- [ ] Restructure `research/research-audio-software-landscape-2026-05-23.md` to match the same architecture-first model, or replace it with a new dated landscape report if rewriting becomes messy.
- [ ] Build a scorecard with qualitative values (`high`, `medium`, `low`, `unknown`) for:
  - [ ] stability / maintainability,
  - [ ] daily operability and auto-start,
  - [ ] failure visibility,
  - [ ] footprint,
  - [ ] community proof,
  - [ ] call latency,
  - [ ] tuning workflow,
  - [ ] processing quality,
  - [ ] plugin flexibility.
- [ ] Update `notes/apps/README.md` and `notes/README.md` if their reading order or descriptions are stale.

Synthesis acceptance criteria:

- [ ] Equalizer APO, Wave Link 3, VoiceMeeter Potato, and VST host + VB-CABLE appear at the same architecture level.
- [ ] Cantabile and Element appear as candidates inside VST host + VB-CABLE, not as separate architectures.
- [ ] DirectPipe is marked emerging.
- [ ] Pedalboard3 is marked conditional until legitimacy and rnnoise VST3 are proven.
- [ ] Reaper / full DAWs and old hosts are explicitly out of scope for daily use.
- [ ] Integrated and mixer stacks are judged as complete products, not only by VST support.

---

## Phase 3 — Application Notes

Goal: create synthesized, reader-friendly notes for each serious software application or stack. These are the app-level "end nodes" that sit under the architecture overview.

The landscape note answers **which architecture and why**. Each app note answers **what this tool is, how it fits, what to watch for, and whether it remains a candidate**.

Create or update:

- [ ] `notes/apps/equalizer-apo.md` — Kernel APO stack.
- [ ] `notes/apps/wave-link.md` — Integrated audio stack.
- [ ] `notes/apps/voicemeeter.md` — VoiceMeeter Potato / virtual mixer stack.
- [ ] `notes/apps/vst-host-vb-cable.md` — Shared architecture note for host + cable.
- [ ] `notes/apps/cantabile.md` — VST host candidate.
- [ ] `notes/apps/element.md` — VST host candidate.
- [ ] `notes/apps/directpipe.md` — emerging mic-specific candidate, if still credible after research.
- [ ] `notes/apps/pedalboard3.md` — conditional VST3-only candidate, if still credible after research.

Each app note should include:

- [ ] **Role in the architecture** — complete stack, routing layer, host candidate, or emerging tool.
- [ ] **Fit for our use case** — why it may or may not work for daily meeting mic processing.
- [ ] **Processing support** — built-in DSP and/or VST2/VST3/CLAP support.
- [ ] **Routing model** — how audio reaches Teams/Zoom/Discord.
- [ ] **Daily operability** — auto-start, auto-load config/session, tray/minimized behavior.
- [ ] **Failure visibility** — meters, status indicators, obvious broken states.
- [ ] **Footprint and maintenance** — resource risk, background services, update cadence, community proof.
- [ ] **Known risks and open questions** — concise and actionable.
- [ ] **Current status** — serious candidate, lower-priority candidate, emerging, conditional, or out of scope.

Update indexes:

- [ ] Update `notes/apps/README.md` with every app note that exists.
- [ ] Update `notes/README.md` if the reading order changes.

Exit criteria: each serious option in `notes/apps/software-landscape.md` links to a dedicated app note, or is explicitly marked as not worth an app note yet.

---

## Phase 4 — Plugin and Signal-Chain Notes

Goal: keep plugin decisions separate from host architecture.

- [ ] Rewrite `notes/audio/signal-chain.md` around generic stages first:
  - [ ] denoise,
  - [ ] EQ / HPF / tonal shaping,
  - [ ] compression,
  - [ ] de-essing,
  - [ ] limiting.
- [ ] Then map current candidate plugins to those stages.
- [ ] Research per-plugin methodology:
  - [ ] `research/research-rnnoise-YYYY-MM-DD.md` → `notes/vst-plugins/rnnoise.md`
  - [ ] `research/research-tdr-nova-YYYY-MM-DD.md` → `notes/vst-plugins/tdr-nova.md`
  - [ ] `research/research-tdr-kotelnikov-YYYY-MM-DD.md` → `notes/vst-plugins/tdr-kotelnikov.md`
  - [ ] `research/research-tdr-limiter-6-ge-YYYY-MM-DD.md` → `notes/vst-plugins/tdr-limiter-6-ge.md`
- [ ] Track plugin format needs:
  - [ ] VST3 preferred in user-mode hosts.
  - [ ] VST2 allowed for rnnoise if it is the stable path.
  - [ ] Mixed VST2/VST3 chains allowed where the host supports them.

---

## Phase 5 — Final Synthesis

Goal: turn research into reader-friendly notes and an implementation plan.

- [ ] Finalize `notes/apps/software-landscape.md` as the architecture decision note.
- [ ] Finalize app notes created in Phase 3.
- [ ] Write `notes/audio/fundamentals.md`.
- [ ] Finalize `notes/hardware.md`.
- [ ] Write `notes/implementation-plan.md` only after a preferred architecture is chosen.
- [ ] Refresh `README.md` and folder indexes.

Exit criteria: a reader can understand the architecture choices before installing anything.

---

## Phase 6 — Hands-On Validation

Goal: validate only the strongest candidates on the real machine.

- [ ] Pick candidates based on architecture research.
- [ ] Validate daily operability:
  - [ ] auto-start,
  - [ ] auto-load config,
  - [ ] device restore,
  - [ ] failure visibility,
  - [ ] low footprint.
- [ ] Validate call usability:
  - [ ] acceptable subjective latency,
  - [ ] no crackle/stutter,
  - [ ] meeting app sees the processed mic,
  - [ ] external recorder can capture the processed mic.
- [ ] Capture deviations back into the relevant research and notes.

---

## Deferred

- [ ] Wider plugin alternatives only if current processing quality is not good enough.
- [ ] Acoustic treatment and mic positioning after software architecture is clearer.
- [ ] Microphone positioning research seeded by JustAskJimVO: https://justaskjimvo.studio/well-positioned-microphone/
