# TDR Nova

> **Status:** placeholder. Populated by Phase 2a research. See [`../../TODO.md`](../../TODO.md).

## What it is

Tokyo Dawn Records **Nova** — free parallel dynamic equalizer (VST2/VST3, Windows/macOS/Linux). Can act as static EQ, dynamic EQ, multiband compressor, de-esser, or HPF/LPF — all in one instance.

- **Vendor:** Tokyo Dawn Records
- **License:** Free (GE — Gentleman's Edition)
- **Download:** https://www.tokyodawn.net/tdr-nova/

## Stage in the chain

Likely **two instances** in our voice chain (TBD by Phase 1b):
- **Nova #1** — HPF + static EQ shaping (early in chain)
- **Nova #2** — dynamic de-esser on 5-8 kHz (after compressor)

See [`../audio/signal-chain.md`](../audio/signal-chain.md).

## Sections to populate (Phase 2a)

- [ ] Controls reference (Threshold, Ratio, Attack, Release, Q, Gain, dynamic vs static modes)
- [ ] Starting settings for HPF role (cutoff ~80 Hz, slope, Q)
- [ ] Starting settings for static EQ shaping (typical voice cuts: 200-400 Hz mud; boosts: 3-5 kHz presence, 10 kHz+ air)
- [ ] Starting settings for de-esser role (band 5-8 kHz, dynamic mode, ratio, threshold)
- [ ] Tuning by ear: sweep technique, A/B with bypass
- [ ] Common mistakes: over-EQing, narrow-Q surgical cuts that create artifacts, de-essing the entire vocal instead of just sibilance peaks
- [ ] Why dynamic EQ > static EQ for de-essing
- [ ] CPU footprint, oversampling settings

## References

- Research report: `research/research-tdr-nova-YYYY-MM-DD.md` *(TBD)*
- Official manual: TBD
