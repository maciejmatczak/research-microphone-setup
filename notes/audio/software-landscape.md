# Audio Software Landscape (Windows)

> **Status:** placeholder. Populated by Phase 1c research (shallow survey). See [`../../TODO.md`](../../TODO.md).

Shallow comparison of VST-hosting / system-audio-routing solutions on Windows. **Equalizer APO is our chosen primary host.** Other entries exist as documented fallbacks if APO fails on Win11 25H2 or proves limiting later.

## Candidates to survey

| Tool | Type | Free? | Notes |
|---|---|---|---|
| **Equalizer APO** | System APO (kernel-level) | Yes | Our pick. System-wide, very low overhead, but Win11 24H2+ has known issues |
| **VoiceMeeter Banana / Potato** | Virtual audio mixer + VST host | Donationware | Most popular APO alternative; routing-heavy; learning curve |
| **Elgato Wave Link** | Software mixer (tied to Wave mics, but works broadly) | Yes | Easier UI, less flexible than VoiceMeeter |
| **SteelSeries Sonar** | Game-focused EQ + routing | Yes (with account) | Limited VST support; gamer-targeted |
| **Cantabile** | Pro VST live host | Free tier exists | Originally for live music; overkill for voice |
| **Hornet VST Host** | Minimal VST host | Free | Simple wrapper; needs separate routing tool |
| **Reaper (as monitor)** | DAW used as live processor | Cheap, not free | Most flexible but heavy for system audio |

## Comparison axes to fill in

- [ ] System-wide vs per-app routing
- [ ] VST2 / VST3 support
- [ ] CPU overhead
- [ ] Latency added
- [ ] Setup difficulty
- [ ] Win11 25H2 known issues
- [ ] Active maintenance / community
- [ ] License

## Decision criteria for fallback (if APO fails)

1. Works on Win11 25H2 today
2. Hosts VST3 (we need TDR plugins to keep working)
3. Reasonable system-wide capture-device interception (or per-app fallback)
4. Low latency for voice calls (< 20 ms added)
