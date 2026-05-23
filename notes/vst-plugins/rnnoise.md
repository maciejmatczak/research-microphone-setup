# xiph/rnnoise

> **Status:** placeholder. Populated by Phase 2c research. See [`../../TODO.md`](../../TODO.md).

## What it is

**rnnoise** — recurrent-neural-network-based noise suppression originally from Xiph.Org (the Opus team). Used as a VST plugin via wrappers (most popular: `werman/noise-suppression-for-voice` VST wrapper).

- **Origin:** https://github.com/xiph/rnnoise
- **VST wrapper:** https://github.com/werman/noise-suppression-for-voice
- **License:** BSD (rnnoise) / GPL (wrapper, check)

## Stage in the chain

Replaces (or augments) a traditional noise gate. Suppresses steady-state background noise (fans, AC, hum, distant typing) using a trained ML model. **Exact position in chain TBD by Phase 1b** — typical placements: very early (before HPF) or after HPF / before compressor.

See [`../audio/signal-chain.md`](../audio/signal-chain.md).

## Sections to populate (Phase 2c)

- [ ] Which VST wrapper to use (werman vs alternatives) and how to install in APO
- [ ] Single control: **VAD threshold** — what it does, recommended starting value
- [ ] Why ML denoise > traditional spectral gate (transient preservation, less "underwater" artifacts)
- [ ] When rnnoise *hurts* — unusual voices, music in background, plosives, whispers
- [ ] Whether to use rnnoise *instead of* a traditional gate or *in addition to* one
- [ ] CPU footprint
- [ ] Sample-rate gotchas (rnnoise is trained on 48 kHz)
- [ ] Tuning by ear: turn it up until artifacts appear, then back off one step

## Common mistakes

- [ ] Setting VAD threshold too high → voice gets chopped at sentence beginnings
- [ ] Running at non-48 kHz without resampling → degraded model performance
- [ ] Placing it *after* compression → it has to fight the now-amplified noise floor

## References

- Research report: `research/research-rnnoise-YYYY-MM-DD.md` *(TBD)*
- Paper: Valin, "A Hybrid DSP/Deep Learning Approach to Real-Time Full-Band Speech Enhancement" (TBD link)
