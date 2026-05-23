# Audio Software Landscape (Windows)

> **Status:** placeholder. Populated from `research/research-audio-software-landscape-2026-05-23.md` during Phase 3 synthesis. See [`../../TODO.md`](../../TODO.md).

Shallow comparison of VST-hosting / system-audio-routing solutions on Windows. **Equalizer APO is our chosen primary host** (see [`equalizer-apo.md`](./equalizer-apo.md)). Other entries exist as documented fallbacks if APO fails on Win11 25H2 or proves limiting later.

## Candidates to survey

| Tool | Type | Free? | Notes |
|---|---|---|---|
| **Equalizer APO** | System APO | Yes | Our pick. System-wide, very low overhead. VST2-only host (no native VST3) |
| **VoiceMeeter Banana / Potato** | Virtual audio mixer | Donationware | Plan B — pair with Cantabile via Insert ASIO for VST3 hosting |
| **Cantabile Lite** | Dedicated VST host | Free tier | Hosts VST3 cleanly; pairs with VoiceMeeter for routing |
| **Elgato Wave Link 3** | Virtual mixer + native VST3 host | Yes | Plan C — easiest setup; 96 kHz silently breaks rnnoise, no ASIO |
| **SteelSeries Sonar** | Game-focused mic chain | Yes (account) | **NOT a VST host** — cannot load TDR or rnnoise. Avoid for this project |
| **Hornet VST Host** | Minimal VST host | Free | Simple wrapper; needs separate routing tool |
| **Reaper (as monitor)** | DAW used as live processor | Cheap, not free | Most flexible but heavy for system audio |
| **NVIDIA Broadcast / Krisp** | Standalone denoise app | Free (NV GPU req'd for Broadcast) | End-product, not VST host — competes *with* our chain, not hosts it |

## Comparison axes to fill in (Phase 3)

- [ ] System-wide vs per-app routing
- [ ] VST2 / VST3 support
- [ ] CPU overhead
- [ ] Latency added
- [ ] Setup difficulty
- [ ] Win11 25H2 known issues
- [ ] Active maintenance / community
- [ ] License

## Fallback ranking (resolved by Phase 1c)

1. **VoiceMeeter Banana + Cantabile Lite** — closest spiritual replacement for APO (virtual mic + VST3 host via Insert ASIO), actively maintained
2. **Elgato Wave Link 3** — native VST3 host inside virtual mixer; easiest setup (1/5); no Elgato hardware needed
3. *Anything else only if both above fail*

## Decision criteria for fallback (if APO fails)

1. Works on Win11 25H2 today
2. Hosts VST2 (our current TDR build) **and** VST3 (futureproofing)
3. Reasonable system-wide capture-device interception (or per-app fallback)
4. Low latency for voice calls (< 20 ms added)

## Why this lives under `apps/`

This survey is about *applications you install* to host VST plugins, alongside `equalizer-apo.md`. It's not audio theory — it sits next to its siblings.
