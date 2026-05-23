# TODO — Microphone Setup Research Plan

Phased plan, executed top-to-bottom. Each phase has clear deliverables and unblocks the next.

---

## Phase 1 — Foundations & landscape (research, parallel)

Goal: build the conceptual map. Confirm/refine the plugin list and chain order before deep dives.

- [x] **1a. Equalizer APO** ✓ `research/research-equalizer-apo-2026-05-23.md`
  - **Result:** APO works on Win11 25H2 capture devices (high confidence; 25H2 is just an enablement-package delta on 24H2). **No native VST3** in APO 1.4 — use **TDR VST2 64-bit builds** + werman rnnoise VST2 mono DLL. Critical install step: click device name white-on-blue in Configurator's Connector column *before* "Install as" becomes editable; may need to cycle SFX/EFX → SFX/MFX → LFX/GFX with reboot. Windows feature updates wipe APO registration — re-open Configurator after each.
- [x] **1b. Voice signal chain** ✓ `research/research-voice-signal-chain-2026-05-23.md`
  - **Result:** final chain is `mic → rnnoise → Nova #1 (HPF+EQ) → Kotelnikov → Nova #2 (de-ess+air) → Limiter 6 GE → app`. Two Nova instances confirmed. rnnoise at very front. Final limiter recommended (cheap insurance for VoIP codec safety).
- [x] **1c. Audio software landscape** ✓ `research/research-audio-software-landscape-2026-05-23.md` → `notes/apps/software-landscape.md`
  - **Result:** if APO fails on 25H2 → **Plan B is VoiceMeeter Banana + Cantabile Lite** (VST3 via Insert ASIO). Plan C is Elgato Wave Link 3 (easiest). **Avoid SteelSeries Sonar** (not a VST host). Standardize on TDR **VST3** builds — supported by every fallback.
- [x] **1d. Hardware** ✓ `research/research-hardware-mtrack-xm8500-2026-05-23.md`
  - **Result:** Solo's preamp adequate for XM8500 at ~10 cm (no Cloudlifter needed). Use **M-Audio driver 1.0.3** on Win11 (not 1.0.4 — breaks 32-bit ASIO). Solo is 16-bit / 48 kHz max. Target peaks at −12 dBFS, gain knob ~11–1 o'clock. Pop filter required (XM8500's built-in foam is weak). Phantom OFF. XM8500 has a ~10 dB peak at 4 kHz to tame in EQ.

**Phase 1 exit criteria:** plugin list confirmed; chain order documented; APO install path known. ✓ **PHASE 1 COMPLETE.**

### Phase 1 consolidated decisions

- **Host:** Equalizer APO (latest 1.4) on the M-Track Solo capture device
- **Plugin format:** **VST2 64-bit** (APO has no native VST3; TDR ships VST2)
- **Final chain order:** `mic → rnnoise → TDR Nova #1 (HPF+EQ) → TDR Kotelnikov → TDR Nova #2 (de-ess+air) → TDR Limiter 6 GE → app`
- **Sample rate:** 48 kHz everywhere (rnnoise native rate; Solo's max)
- **Bit depth:** 16-bit (Solo max — fine for voice)
- **Gain target:** peaks at −12 dBFS, gain knob ~11–1 o'clock, phantom OFF, pop filter ON
- **Fallback (deferred):** VoiceMeeter Banana + Cantabile Lite if `audiodg.exe` crashes recur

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

## Phase 1.5 — Alternative stack bench (parallel, user-driven)

Goal: compare user-mode stacks against APO maintenance risk. Pattern: **VST host + VB-CABLE** (or Wave Link integrated).

- [ ] **1.5a Cantabile Lite + VB-CABLE** — baseline host+cable stack
- [ ] **1.5b Element 1.0.0 + VB-CABLE** — modular host alternative
- [ ] **1.5c Pedalboard3 + VB-CABLE** — VST3-only, crash-isolated scanner
- [ ] **1.5d DirectPipe + VB-CABLE** — mic-native host (optional)
- [ ] **1.5e Wave Link 3** — integrated stack (no Cantabile)
- [ ] Document results back into `research/research-audio-software-landscape-2026-05-23.md` and `notes/apps/`

---

## Deferred / conditional

- **Equalizer APO bring-up** — parallel track; not blocked on 1.5
- **Wider plugin evaluation** (Analog Obsession, Voxengo, ReaPlugs, etc.) — only if TDR + rnnoise prove insufficient after Phase 4
- **Acoustic treatment** (room reflections, desk reflections, mic shock mount, pop filter) — out of scope for software-focused research, but flag if it materially affects results
- [ ] **mic-positioning. Microphone positioning** — Research distance, height, angle, plosive control, and setup consistency using the JustAskJimVO article as the seed source: https://justaskjimvo.studio/well-positioned-microphone/
