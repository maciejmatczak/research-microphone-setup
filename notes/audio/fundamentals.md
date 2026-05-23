# Audio Fundamentals

> **Status:** placeholder. Populated in Phase 3 by synthesizing concepts encountered during Phase 1/2 research. See [`../../TODO.md`](../../TODO.md).

Shared reference for concepts that recur across plugins. Each plugin note will link here instead of re-explaining the basics.

## Planned sections

- [ ] **dB scales** — dBFS vs dBu vs dBV; the digital ceiling at 0 dBFS; why -12 to -18 dBFS is the target for recording
- [ ] **Gain staging** — keeping headroom across the analog→digital→plugin chain; what clipping sounds like and why it's unrecoverable
- [ ] **Frequency ranges of voice** — fundamentals ~85-180 Hz (male) / ~165-255 Hz (female); presence ~2-5 kHz; sibilance ~5-8 kHz; air ~10 kHz+
- [ ] **Attack & release** — what they do in a compressor/gate, how the ear perceives fast vs slow envelopes
- [ ] **Ratio, threshold, knee** — compressor parameter semantics
- [ ] **Static EQ vs dynamic EQ** — when to cut/boost always vs when to do it only "when needed"
- [ ] **Sample peak vs true peak** — why digital ceilings ≠ analog ceilings; why limiters need lookahead
- [ ] **LUFS & broadcast loudness** — what -16 LUFS means and why voice targets vary by platform
- [ ] **Latency** — buffer size, plugin delay, what's tolerable for live conversation (~20 ms total round-trip)

## How this doc is used

Plugin notes (`../vst-plugins/*.md`) link to specific sections here instead of re-explaining. Keep this doc tight; deep theory belongs in dedicated reading, not here.
