# TDR Nova — Single-Instance Voice EQ Research

*Date: 2026-05-24*  
*Scope: One Nova before Kotelnikov: HPF + static corrective EQ + dynamic de-esser; XM8500 voice.*

---

## TL;DR

- **One Nova instance** after rnnoise, **before** TDR Kotelnikov.  
- **HPF** 24 dB/oct @ 80–100 Hz; **static** mud/nasal/harshness cuts; **dynamic** de-esser ~6–8 kHz with **Split** enabled.  
- De-essing runs **pre-compression** (simplicity tradeoff — documented in `notes/audio/signal-chain.md`).  
- Tokyo Dawn Nova manual: Split mode = band uses its own detector on that bandwidth — https://docs.tokyodawn.net/nova-manual/

---

## What it is

TDR Nova (free GE) is a **parallel dynamic equalizer**: parametric EQ plus per-band dynamics (compress/expand). Includes dedicated HPF/LPF (6–24 dB/oct).

- Product: https://www.tokyodawn.net/tdr-nova/  
- Manual: https://docs.tokyodawn.net/nova-manual/ , PDF https://www.tokyodawn.net/labs/Nova/Manual.pdf

---

## Role in our chain

All tonal and sibilance control in **one plugin** at one signal point:

```
rnnoise → Nova [HPF | static EQ | de-esser] → Kotelnikov
```

We **do not** use a second Nova after the compressor (see Phase 4 grill decision).

---

## Band allocation (starting points)

| Use | Setting |
|-----|---------|
| HPF | 24 dB/oct @ **90 Hz** |
| Mud cut | −3 dB @ **280 Hz**, Q ~1.0, static |
| Nasal (optional) | −2 dB @ **900 Hz**, narrow, static |
| Harshness (optional) | −1.5 dB @ **3.2 kHz**, narrow, static |
| De-esser | Dynamic band @ **7 kHz**, Q ~4, **Split ON**, threshold for ~3–5 dB GR on “s” |
| Air (optional) | +2 dB shelf @ **11 kHz**, static |

Enable dynamics on de-esser band (Threshold button). **Split** = independent sidechain on that band’s bandwidth; without Split, band follows W-Band detector.

---

## De-esser as dynamic EQ

Static cut at 7 kHz dulls all content in that band. Dynamic mode ducks gain only when the band level exceeds threshold — same idea as a de-esser.

**Pre-compression caveat:** After Kotelnikov, sibilance can rise relative to vowels. Mitigation: gentle de-esser threshold; conservative compressor ratio/attack.

### Web check: is pre-comp de-essing still defensible? (2026-05-24)

Sources **disagree** — both orders are widely used:

| Position | Who says so |
|----------|-------------|
| **Before compressor** (our stack) | [Splice](https://splice.com/blog/what-is-a-de-esser/) — de-esser after EQ, before compressor so comp doesn’t smooth ess peaks first; [Creators of Sound](https://creatorsofsound.com/how-to-use-a-de-esser) — de-ess before heavy compression. |
| **After compressor** | [The Vocal Market (2026)](https://thevocalmarket.com/blogs/how-to/how-to-de-ess-vocals-settings-plugins-2026) — HPF → subtractive EQ → **comp → de-esser**; broadcast-style chains in prior repo research. |
| **Either / A-B** | [Indie Song Makers](https://indiesongmakers.com/what-is-the-best-order-of-plugins-for-vocals/) — try both; put de-esser after whatever plugin exaggerates sibilance. |

**Conclusion for this project:** one-Nova simplicity keeps de-essing **pre-Kotelnikov**. Valid per current tutorials; if sibilance pops after comp, lower de-esser threshold slightly or add light post-comp control later (would require a second dynamics/EQ stage — out of scope until you change the grill decision).

---

## Tuning by ear

1. Bypass dynamics — set HPF and static cuts until rumble/mud gone without thinness.  
2. Enable de-esser band; speak “ss” test phrases; lower threshold until sibilants dip, then back off slightly.  
3. A/B bypass Nova with Kotelnikov off, then tune Kotelnikov with Nova on.

Use Nova’s equal-loudness aids when comparing boosts.

---

## Common mistakes

| Mistake | Effect |
|---------|--------|
| HPF @ 200 Hz+ | Thin, weak voice |
| +6 dB presence boost | Harsh, more sibilance |
| De-esser too aggressive | Lisping, dull consonants |
| Split off on de-esser band | Wrong detector behavior |
| Two Novas assumed in presets | Over-complexity — not our stack |

---

## CPU / instances

Nova is lightweight; one instance is negligible CPU for meetings.

---

## Product version note (2026-05-24)

Tokyo Dawn changelog lists **Nova 2.2.2** (hotfix) with recent maintenance on VST3, grouped-band UI, and W-Band controls ([product page](https://www.tokyodawn.net/tdr-nova/)). No change to Split-mode de-esser workflow; install latest free GE from vendor.

---

## Sources

1. TDR Nova manual — https://docs.tokyodawn.net/nova-manual/  
2. TDR Nova changelog — https://www.tokyodawn.net/tdr-nova/  
3. Splice — de-esser placement — https://splice.com/blog/what-is-a-de-esser/  
4. Voice chain research — `research/research-voice-signal-chain-2026-05-23.md` (two-Nova section superseded for this stack)
