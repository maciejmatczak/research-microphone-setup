# TDR Limiter 6 GE

> **Status:** placeholder, **conditional**. Populated by Phase 2d research only if Phase 1b confirms a brick-wall limiter is needed on a system-wide APO output. See [`../../TODO.md`](../../TODO.md).

## What it is

Tokyo Dawn Records **Limiter 6 GE** — free 6-module mastering limiter with high-pass filter, compressor, peak clipper, true-peak limiter, and protection clipper. Often used as the final stage of a mastering / broadcast chain.

- **Vendor:** Tokyo Dawn Records
- **License:** Free (GE — Gentleman's Edition)
- **Download:** https://www.tokyodawn.net/tdr-limiter-6-ge/

## Stage in the chain

**Final stage — brick-wall ceiling on output.** Job: guarantee no sample (or true peak) exceeds a configured ceiling (typically -1 dBFS), regardless of what laughter / coughs / mic bumps do upstream.

See [`../audio/signal-chain.md`](../audio/signal-chain.md).

## Open question for Phase 1b

> Is a final brick-wall limiter actually needed for a system-wide APO output that feeds Windows → Discord/Teams/Zoom? Or do those apps + the OS handle peak protection adequately? If **no**, drop this plugin and this file.

## Sections to populate (Phase 2d, conditional)

- [ ] The six modules: HPF, Compressor, Peak Clipper, True Peak Limiter, Protection Clipper, Saturation
- [ ] Which modules to enable for voice (likely: True Peak Limiter + Protection Clipper only)
- [ ] Setting the ceiling (-1 dBFS for voice; why not 0)
- [ ] What "true peak" means vs sample peak — link to [`../audio/fundamentals.md`](../audio/fundamentals.md)
- [ ] Lookahead and added latency
- [ ] Why a limiter ≠ a compressor with high ratio — link to discussion in [`../audio/signal-chain.md`](../audio/signal-chain.md)
- [ ] Common mistakes: ceiling too high (downstream distortion), aggressive limiting on quiet voice (audible "pumping")

## References

- Research report: `research/research-tdr-limiter-6-ge-YYYY-MM-DD.md` *(TBD, conditional)*
- Official manual: TBD
