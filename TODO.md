# TODO — Microphone Setup Research Plan

Phased plan, executed top-to-bottom. Each phase has clear deliverables and unblocks the next.

---

## Phase 1 — Foundations & landscape (research, parallel)

Goal: build the conceptual map. Confirm/refine the plugin list and chain order before deep dives.

- [ ] **1a. Equalizer APO**
  - Research report: `research/research-equalizer-apo-YYYY-MM-DD.md`
  - Covers: install on Win11 25H2, `config.txt` syntax, VST loading (`VSTPlugin:`), capture-device selection, common gotchas, troubleshooting if APO fails to load
  - Output: populates `notes/apps/equalizer-apo.md`
- [ ] **1b. Voice signal chain**
  - Research report: `research/research-voice-signal-chain-YYYY-MM-DD.md`
  - Covers: canonical stages (HPF → gate → de-esser → compressor → EQ → limiter), purpose of each stage, recommended order, where rnnoise fits (replaces gate? sits before/after compressor?), whether a final brick-wall limiter is needed
  - Output: populates `notes/audio/signal-chain.md`, confirms/revises plugin list
- [ ] **1c. Audio software landscape**
  - Research report: `research/research-audio-software-landscape-YYYY-MM-DD.md`
  - Covers (shallow survey only): Equalizer APO, VoiceMeeter Banana/Potato, Elgato Wave Link, SteelSeries Sonar, Cantabile, Hornet VST Host, others
  - Output: populates `notes/audio/software-landscape.md`. Reference doc for if-APO-fails fallback.
- [ ] **1d. Hardware**
  - Research report: `research/research-hardware-mtrack-xm8500-YYYY-MM-DD.md`
  - Covers: M-Track Solo gain staging, USB driver, monitor mix; XM8500 polar pattern, proximity effect, placement, plosive/wind handling; XLR + phantom power (XM8500 is dynamic, no phantom needed)
  - Output: populates `notes/hardware.md`

**Phase 1 exit criteria:** plugin list confirmed; chain order documented; APO install path known.

---

## Phase 2 — Plugin deep dives (research, sequential by chain order)

Goal: per-plugin methodology — what it does, what each control means, recommended starting settings, how to tune by ear, common mistakes.

- [ ] **2a. TDR Nova** → `research/research-tdr-nova-YYYY-MM-DD.md` → `notes/vst-plugins/tdr-nova.md`
- [ ] **2b. TDR Kotelnikov** → `research/research-tdr-kotelnikov-YYYY-MM-DD.md` → `notes/vst-plugins/tdr-kotelnikov.md`
- [ ] **2c. xiph/rnnoise** → `research/research-rnnoise-YYYY-MM-DD.md` → `notes/vst-plugins/rnnoise.md`
- [ ] **2d. TDR Limiter 6 GE** *(conditional — only if Phase 1b confirms a brick-wall limiter is needed)* → `research/research-tdr-limiter-6-ge-YYYY-MM-DD.md` → `notes/vst-plugins/tdr-limiter-6-ge.md`

**Phase 2 exit criteria:** every plugin in the chain has a notes file with: stage in chain, control reference, starting settings, tuning by ear, common mistakes.

---

## Phase 3 — Synthesis (writing only, no new research)

Goal: distill research into the user-facing deliverables.

- [ ] Write `notes/audio/fundamentals.md` (dB scales, gain staging, attack/release semantics, voice frequency ranges, what "ratio" means, true-peak vs sample-peak)
- [ ] Write `notes/implementation-plan.md`:
  - Section 1: 2-level checklist (install order, configure order, verification)
  - Section 2: elaborated notes per checklist item
- [ ] Finalize `notes/hardware.md` (gain staging walkthrough specific to M-Track)
- [ ] Refresh root `README.md` status + all folder `README.md` indexes

**Phase 3 exit criteria:** a stranger could follow `implementation-plan.md` end-to-end with no other context.

---

## Phase 4 — Bring-up (hands-on, user-driven)

Goal: execute the plan on the actual machine, capture deviations.

- [ ] Follow `notes/implementation-plan.md` step-by-step
- [ ] Tick checklist as you go
- [ ] Capture deviations / discoveries back into the relevant notes (especially Win11 25H2 quirks)
- [ ] If APO fails to load on the M-Track capture device → trigger **fallback research**: pick the most promising alternative from `notes/audio/software-landscape.md` and run a Phase 1.5 deep dive on it

---

## Deferred / conditional

- **Fallback host research** (VoiceMeeter / Wave Link / Sonar deep dive) — only if APO fails in Phase 4
- **Wider plugin evaluation** (Analog Obsession, Voxengo, ReaPlugs, etc.) — only if TDR + rnnoise prove insufficient after Phase 4
- **Acoustic treatment** (room reflections, desk reflections, mic shock mount, pop filter) — out of scope for software-focused research, but flag if it materially affects results
