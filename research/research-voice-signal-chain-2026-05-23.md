# Voice Processing Signal Chain — Canonical Order, Stage Purposes, and Plugin Mapping

*Date: 2026-05-23*
*Scope: Real-time, system-wide voice processing for daily meetings + occasional recording on Windows 11 via Equalizer APO. Hardware: Behringer XM8500 (dynamic cardioid) → M-Audio M-Track Solo → Windows 11. Plugins: TDR Nova, TDR Kotelnikov, xiph/rnnoise (werman build), optionally TDR Limiter 6 GE.*

---

## TL;DR

- **Canonical chain (broadcast / voice-over consensus):** `HPF → noise reduction (gate or ML denoise) → compressor → tone EQ → de-esser → limiter`. Multiple independent sources converge on this order with only minor variations (sources [1][2][3][5][8]).
- **Recommended final chain for this setup:**
  `mic (XM8500) → M-Track Solo (analog gain) → rnnoise (denoise) → TDR Nova #1 (HPF + subtractive/tone EQ) → TDR Kotelnikov (broadband compressor) → TDR Nova #2 (dynamic de-esser, optional air boost) → TDR Limiter 6 GE (safety limiter, ceiling −1 dBTP) → virtual output → Discord/Teams/Zoom`.
- **rnnoise placement: first**, immediately after the interface, before HPF / EQ / compressor. This is the dominant guidance across forums, GitHub guides, and OBS tutorials, and matches what the rnnoise community itself recommends ([4][6][7]). Putting it after the compressor lets the compressor amplify residual noise into rnnoise's input and degrades its detection.
- **Two Nova instances, not one.** Stage-1 Nova does HPF + static subtractive EQ *before* the compressor. Stage-2 Nova does dynamic de-essing (and optionally an air shelf) *after* the compressor. Trying to fold de-essing into the same Nova instance that does HPF/EQ violates the "de-ess after compression" rule because every band in a Nova instance operates at the same point in the signal flow.
- **Brick-wall limiter: recommended but optional** for this use case. For Discord/Teams/Zoom, the apps and OS will not clip your output the way a DAW master bus might, *but* Equalizer APO operates in floating-point and can pass values >0 dBFS to apps that may then clip on encode. A limiter set to ceiling ≈ −1 to −3 dBFS with ~1–2 dB of expected reduction is cheap insurance. Skip it only if you've verified the compressor + Kotelnikov SAT/output already keep you below −3 dBFS reliably.
- **Loudness target for real-time voice:** aim for peaks around **−3 to −6 dBFS** and a perceived loudness around **−16 to −19 LUFS** (short-term) — the broadcast/podcast sweet spot. Meetings can sit closer to −19 LUFS (more headroom, more natural); streaming/podcast masters lean to −14 to −16 LUFS.

---

## 1. The canonical voice / broadcast vocal chain

Across broadcast engineering references, voice-over guides, podcasting tutorials, and streamer setups, the chain converges on the same skeleton:

```
HPF → gate / denoise → compressor → tone EQ → de-esser → limiter
```

Reputable variations:

| Variation | Source | Rationale |
|---|---|---|
| `HPF → gate → compressor → EQ → de-esser → limiter` | NU9N broadcast tutorial [1]; Cloud Atelier podcast/broadcast guide [8] | Classic broadcast order; EQ is purely tonal after dynamics. |
| `gain → subtractive EQ (incl. HPF) → compressor → de-esser → additive EQ → limiter` | Rys Up Audio [3]; Sean Kim vocal chain guide [2] | Splits EQ into "fix before comp" + "shape after comp". This is the dominant *music vocal* convention. |
| `noise suppression → gate → EQ → compressor → limiter` | Geekine OBS guide [5]; Bossett wiki [4] | Streaming-focused. Puts denoiser first; EQ before compressor is acceptable when EQ is light corrective work. |
| `pitch → corrective EQ → de-esser → compressor → enhancement → reverb` | PluginDrop 2026 vocal chain [9] | Modern music-vocal opinion that puts de-essing *before* the compressor, so the compressor doesn't react to sibilance peaks. Minority view — but a legitimate one. |

The "broadcast/streamer/podcast" cluster (relevant to this user) is more uniform than the "music vocal production" cluster. The points of true disagreement are: (a) does corrective EQ go before or after the compressor, (b) does the de-esser go before or after the compressor. We resolve both below.

## 2. Purpose of each stage

### High-pass filter (HPF)
Cuts everything below ~80–120 Hz (12–24 dB/oct). Removes mic-stand rumble, HVAC, footsteps, plosives, proximity-effect boom, and DC offset. Voice fundamentals for adults sit roughly **85 Hz (male low) – 255 Hz (female high)**, so an HPF at 80–100 Hz is safe; 100–120 Hz is common for spoken voice where you want a thinner, more intelligible tone [2].

### Noise gate vs ML denoiser (rnnoise) — complementary, not equivalent
- A **noise gate** is amplitude-based: below a threshold, signal is attenuated or muted entirely. It does nothing while you're speaking — only between phrases. Crude but cheap.
- **rnnoise** is a recurrent-neural-network denoiser trained on what voice vs. noise sounds like. It works *during* speech: it predicts a per-band gain (22 Bark bands, 10 ms frames) that suppresses noise components even while you're talking [6].

They solve overlapping but different problems. In practice you typically **use rnnoise instead of a gate**, because rnnoise already attenuates between phrases. Stacking a hard gate *after* rnnoise frequently causes audible tail-chopping on quiet word endings — multiple sources warn against this explicitly [6][10]. If you keep a gate at all, set it gently (threshold low, hold long) or place it *before* rnnoise to mute outright silence.

### Broadband compressor
Reduces the dynamic range of speech: loud syllables come down, quiet syllables can be brought up via makeup gain. For real-time meeting use, ratios of **2:1 to 4:1** with **3–6 dB gain reduction on peaks** sit in the "consistent but natural" zone. Higher ratios → "radio voice" character but listener fatigue. TDR Kotelnikov is well-suited here: it's a transparent, modern broadband compressor with separate peak/RMS detection, low distortion, and zero-cost CPU.

### EQ — subtractive vs additive, voice-specific moves
- **Subtractive** (cuts) before dynamics: pull problems out so the compressor doesn't amplify them.
- **Additive** (boosts) after dynamics: add character once levels are even.

Common voice EQ moves [2][3]:
- **80–120 Hz HPF** — rumble removal (covered by HPF stage).
- **200–400 Hz, −2 to −4 dB, wide Q** — "mud" / boxiness from small rooms and proximity effect.
- **800 Hz–1 kHz, narrow, −1 to −2 dB** — nasal / honky resonances if present.
- **2.5–4 kHz, narrow, −1 to −3 dB** — harshness if mic+voice combine sharply (XM8500 has a modest presence bump here).
- **3–5 kHz, +1 to +3 dB, wide** — *presence/intelligibility* boost (speech consonants live here).
- **10–12 kHz, shelf, +1 to +3 dB** — "air" / openness. Many cardioid dynamics roll off above 10 kHz, so a gentle shelf can wake the top end up.

### De-esser (and why dynamic EQ is the modern approach)
Sibilance ("s", "sh", "t", "ch") concentrates energy in 5–10 kHz (male voices ~5–7 kHz, female ~7–10 kHz). A static EQ cut at 7 kHz would dull *every* sound in that band, not just sibilants. A **de-esser** is a frequency-selective compressor whose sidechain listens only to the sibilant band — it ducks 7 kHz only when 7 kHz exceeds a threshold. A **dynamic EQ** band (like a TDR Nova band with dynamics enabled) is functionally the same thing with a more transparent filter shape, and it lets you tune the band Q and center frequency precisely. That's why "dynamic EQ as de-esser" is the modern preference [11].

### Brick-wall limiter
A look-ahead compressor with infinite ratio and a hard ceiling. Catches isolated transient peaks (laugh, cough, "P!" plosive) that the broadband compressor's attack time missed. Set ceiling at **−1 dBTP** for delivery, or **−3 dBFS** for safety in a real-time chain that feeds OS-level encoders. You should never see more than 1–2 dB of limiting on a well-set chain [3].

## 3. Order rationale

### Why HPF first?
Low-frequency garbage (rumble, plosives, AC hum) carries a lot of *energy* relative to its perceived loudness. If you feed it into a compressor, the compressor's level detector responds to that low-end energy and pulls down the whole signal — your voice ducks every time you exhale near the mic. Removing the sub-100 Hz junk before the compressor lets the compressor see only the meaningful speech band. Same logic applies to the de-esser sidechain later: clean inputs → predictable behavior. (Bossett wiki and NU9N both make this explicit [1][4].)

### Should rnnoise go before or after HPF? Before or after the compressor?
Consensus across the Bossett wiki, OBS streamer guides, the werman/noise-suppression-for-voice GitHub discussions, and the rnnoise community guides:

**rnnoise belongs at the very front of the chain**, before HPF, EQ, and compressor [4][5][6][7].

Reasons:
1. **rnnoise was trained on raw mic input**, not on EQ'd/compressed signals. Pre-processing changes the spectral statistics it expects and degrades its classification.
2. **Compressors amplify residual noise** during pauses (makeup gain × noise floor = louder noise). If rnnoise sits *after* the compressor, it has more noise to work against and the signal-to-noise ratio it sees is worse.
3. **Stacking a downstream gate on rnnoise's output causes word-tail clipping** — rnnoise's smooth attenuation between words confuses an amplitude gate, which then chops syllables [6].

The minority position (denoise *after* compressor) appears occasionally in music-mix contexts where the denoiser is iZotope RX-style spectral repair, not rnnoise. For rnnoise specifically the placement guidance is unambiguous: **front of chain**.

A subtle question: rnnoise before or after HPF? Both work; **rnnoise first** is the more common recommendation because rnnoise will attenuate sub-100 Hz noise as a side effect anyway, and the HPF then guarantees nothing low-frequency survives. In Equalizer APO this is also the simpler config.

### Where does the de-esser sit?
**After the compressor.** A compressor reduces overall dynamic range, which makes *relative* sibilance louder — the "s" sounds were already shorter and sharper than vowels, and after compression they pop out even more [2][3]. De-essing after compression catches the actual ratio the listener will hear.

A minority view (PluginDrop [9]) puts the de-esser before the compressor on the grounds that "the compressor shouldn't react to sibilance peaks." This is a defensible engineering choice if the compressor has a slow attack and you don't want it pumping on "s" sounds — but with a modern transparent compressor like Kotelnikov set to vocal-appropriate timings, after-compressor de-essing remains the broadly accepted default.

### Is the brick-wall limiter actually needed for a system-wide voice chain feeding Discord/Teams/Zoom?
**Opinions split.**

**For a limiter:**
- Equalizer APO operates in floating-point internally. It can pass samples >0 dBFS to the next stage. The OS audio engine and most VoIP codecs (Opus, Satin, etc.) accept that float, but the moment they convert/encode they may clip or distort.
- Catches plosives and isolated transients that the compressor's attack missed.
- Cheap to add; near-zero CPU; doesn't degrade anything when not active.
- Recommended by every broadcast / OBS / streamer guide reviewed [1][3][5][8].

**Against a limiter (or argument that it's redundant):**
- Discord/Teams/Zoom each have their own internal AGC and peak protection. They will not let your signal physically clip the other listener's playback.
- If your compressor is set correctly with conservative makeup gain, peaks should already sit ≤ −3 dBFS, and there's nothing for a limiter to do.
- A limiter adds processing — if mis-set (ceiling too low, release too fast), it can introduce pumping artifacts that are worse than occasional peaks.

**Verdict for this setup:** include the limiter, set it conservatively (ceiling −3 dBFS, 1 ms attack, ~50 ms release, expect 0–2 dB of activity). Treat it as insurance. If you observe it never activates over a week of normal use, you can remove it.

## 4. TDR Nova specifically as a multi-role plugin

TDR Nova (free) provides 4 parametric/dynamic bands plus dedicated HPF and LPF sections. TDR Nova GE (paid) provides 6 bands plus more features. Each band can be static (pure EQ) or dynamic (compresses/expands around the band's center frequency, driven by either the wideband signal or the band's own bandwidth via "split" mode).

**Can one Nova do HPF + static EQ + dynamic de-essing simultaneously?**
Technically yes. You could enable the HPF, use bands 1–3 for static cuts/boosts, and put band 4 in dynamic mode with split detection at 7 kHz to act as a de-esser.

**But this is the wrong architecture for a voice chain**, because every band in one Nova instance sits at *the same point in the signal flow*. The de-esser band would be working on the *uncompressed* signal — not on the signal the listener will actually hear. The whole point of the canonical chain is that de-essing happens after compression, where sibilance has been brought up relative to vowels.

**Better practice: two Nova instances.**
- **Nova #1** — placed *before* the compressor. Job: HPF (24 dB/oct at 80–100 Hz), subtractive static EQ (200–400 Hz mud cut, optional nasal cut, optional harshness cut). All bands static.
- **Nova #2** — placed *after* the compressor. Job: dynamic de-esser band centered at 6–8 kHz in split mode with downward compression, plus optionally one static "air" shelf around 10–12 kHz.

CPU cost of two Nova instances is negligible (Nova is very efficient).

## 5. xiph/rnnoise placement controversy

Searches across Reddit, GitHub issues, and audio forums show the controversy is **less polarized than expected**: the dominant recommendation is "front of chain, before any other processing." Documented voices:

- **xiph/rnnoise community + werman build issues** [7]: setup examples place rnnoise as the first VST in Equalizer APO, before any gate, EQ, or compressor.
- **Bossett wiki** [4]: explicit ordering "First — Noise reduction, Second — ReaGate, Third — ReaComp." Notes that putting a gate after rnnoise is acceptable only if used gently.
- **Geekine OBS guide** [5]: "Noise Cancellation → Noise Gate → Equalizer → Compressor → Limiter. Altering this order can ruin your final mix."
- **noisereducerai.com rnnoise guide** [6]: "Don't chain it with a noise gate" after rnnoise; the gate ends up chopping word tails.
- **ahrbe1/DiscordDenoiseYourFriends** [10]: rnnoise as the only mic processing step, with Krisp explicitly *disabled* to avoid double processing.

The closest thing to a dissenting opinion is **music-production de-noising** (RX, Cedar) which is sometimes applied after dynamics. But that's spectral repair on recorded tracks, not real-time speech enhancement, and it's not what rnnoise is for.

## 6. Loudness targets for voice in real-time use

Broadcast/streaming loudness is measured in **LUFS** (Loudness Units Full Scale, ITU-R BS.1770) — a perceptual integrated loudness, not a peak meter. For voice:

| Use case | Integrated LUFS | True peak (dBTP) | Notes |
|---|---|---|---|
| **Voice meetings (Zoom/Teams/Discord)** | −19 to −23 (short-term) | −3 to −6 dBFS | Conservative; lets the platform AGC do its work without fighting it. |
| **Streaming (Twitch/YouTube Live)** | −16 to −14 (short-term) | −1 to −3 dBTP | Hot enough to compete with game audio. |
| **Podcast delivery (Apple)** | −16 integrated | −1 dBTP | Industry recommendation [8][12]. |
| **Podcast delivery (Spotify/YouTube)** | −14 integrated | −1 dBTP | Spotify normalizes to −14; if you upload louder you get penalized [12]. |
| **EBU R128 broadcast (EU radio/TV)** | −23 integrated | −1 dBTP | Strict regulatory target. |
| **Mono podcast** | −19 integrated | −1 dBTP | Mono LUFS is measured 3 LU lower than stereo for the same perceived loudness. |

For *real-time* voice (which is what Equalizer APO is doing), you can't see integrated LUFS — only short-term. Aim for **short-term LUFS around −19 to −16** while speaking and **peaks at −3 to −6 dBFS**. That gives the platform AGC room to nudge without pushing you to clipping.

## 7. Common chain mistakes

- **Over-compression.** Ratios above 6:1 with >8 dB of gain reduction sound "radio" at first but cause listener fatigue and crush room tone unnaturally.
- **Over-EQ.** Boosting presence (3–5 kHz) by 6+ dB is harsh and exaggerates sibilance. Most useful boosts are 1–3 dB.
- **Gating too aggressively.** Set threshold too high and you chop the soft starts of words; set release too short and you hear pumping. With rnnoise in the chain, you usually don't need a hard gate at all.
- **Killing room tone entirely.** Some background ambience is normal and signals "the line is live" to the listener. Total silence between phrases sounds robotic and triggers "is the call frozen?" reactions.
- **Double noise suppression.** Discord's Krisp + rnnoise in Equalizer APO is the classic mistake. Either Krisp processes the already-denoised signal (artifacts compound) or it doesn't see your raw mic. Disable Krisp ([Discord settings → Voice & Video → Noise Suppression → None] and disable "Bypass System Audio Input Processing" so Equalizer APO actually reaches the input pipeline) [10][13].
- **Same applies to Teams/Zoom built-in noise suppression** — turn it down or off when running an external chain.
- **HPF too high.** Cutting at 200 Hz strips warmth from the voice. 80–120 Hz is the right range for adult speech.
- **Limiter doing too much work.** If the limiter shows >2 dB of consistent reduction, the compressor before it is under-doing its job — fix the compressor, don't lean on the limiter.
- **No gain staging.** Plugins set sensibly but the interface gain is wrong (clipping or way too low). Plugins can't recover what isn't there.

## 8. Pre-conditioning matters (gain staging and mic technique)

Every plugin in the chain is doing *less work* if the input is already good. Specifically:

- **Set interface gain so peaks hit around −12 to −6 dBFS at normal speaking volume.** Too low → noise floor close to voice → rnnoise has more work and you get pumping. Too high → clipping at the ADC, which no downstream plugin can undo.
- **The XM8500 is a dynamic mic with low output (~−54 dBV/Pa).** On the M-Track Solo you'll typically need 50–70% gain. If you can't get to −12 dBFS without the gain knob being maxed, an inline preamp (Klark Teknik CM-1, Cloudlifter) is the right fix, *not* makeup gain in the compressor.
- **Mic technique:** XM8500 is cardioid — speak on-axis at ~10–15 cm. Off-axis introduces tone shift; too close exaggerates proximity boom and plosives. A pop filter and slight off-axis angle (mic pointing at chin or above the mouth) reduces plosive load on the HPF.
- **Acoustic conditioning:** soft furnishings, books, sofa, curtains — these reduce reflections that rnnoise sometimes misclassifies as voice. A dead-ish room makes every plugin sound better.

## Concrete chain for this user's setup

```
[Behringer XM8500]
   │ analog
   ▼
[M-Track Solo: gain ~50–70%, peaks −12 to −6 dBFS]
   │ USB → Windows 11
   ▼
[Equalizer APO chain begins]
   │
   ├─ 1. rnnoise VST (werman build, librnnoise_vst.dll)
   │     - Front of chain, no params; just enable.
   │
   ├─ 2. TDR Nova #1  — "Clean-up Nova"
   │     - HPF: 24 dB/oct @ 90 Hz
   │     - Band 1: −3 dB @ 280 Hz, Q ≈ 1.0  (mud cut, static)
   │     - Band 2: optional −2 dB @ 900 Hz, narrow  (nasal, static)
   │     - Band 3: optional −1.5 dB @ 3.2 kHz, narrow (harshness, static)
   │     - All bands static (no dynamics).
   │
   ├─ 3. TDR Kotelnikov  — broadband compressor
   │     - Threshold so loudest phrases hit 4–6 dB GR
   │     - Ratio 2.5:1 to 3:1
   │     - Attack ~10–20 ms, Release ~80–150 ms (auto-release works)
   │     - Peak crest factor on the slower side for natural speech
   │     - Makeup gain to restore level (−6 to −3 dBFS peaks post-comp)
   │
   ├─ 4. TDR Nova #2  — "Polish Nova"
   │     - Band 1: dynamic, 7 kHz, narrow Q ≈ 4, downward compression,
   │       split mode, threshold tuned for 3–5 dB GR on sibilants  ← de-esser
   │     - Band 2: optional static high shelf +2 dB @ 11 kHz  ← air
   │     - Band 3: optional static +1.5 dB @ 4 kHz, wide  ← presence
   │
   ├─ 5. TDR Limiter 6 GE  — safety limiter (OPTIONAL but recommended)
   │     - Ceiling: −1 dBFS (or −3 if downstream encoder is touchy)
   │     - Mode: clean/transparent (not aggressive)
   │     - Expect 0–2 dB of activity; if more, fix earlier stages
   │
   ▼
[Windows audio engine] → [Discord / Teams / Zoom input device]
```

**Nova-instance count: 2.** Confirmed not 1, for the reasons given in §4.
**rnnoise placement: stage 1, very front.** Confirmed against six independent sources.
**Limiter: yes, include it, but set it as insurance, not as primary level control.**

## Why this order (pedagogical)

Think of the chain as a sequence of operations on a noisy floating-point signal where **each stage must receive what it was designed for**:

1. **rnnoise wants raw mic.** It was trained on mic recordings, not on EQ'd/compressed signals. Anything in front of it changes the spectral statistics and degrades its model.
2. **The HPF cleans the band before energy-based stages.** A compressor's level detector responds to energy, and most energy below 80 Hz is junk. Strip it first or the compressor pumps on plosives.
3. **Static corrective EQ cuts before the compressor**, so the compressor doesn't "fight" resonances. If you have a 250 Hz boom from proximity effect, the compressor will trigger on that boom every time you speak loudly — cut it first and the compressor reacts only to real loud syllables.
4. **The compressor evens out dynamics on a clean, EQ'd signal.** Now its threshold corresponds to actual speech level, not to the loudest junk frequency.
5. **De-essing after compression** catches sibilance at the level the listener will actually hear it. Pre-compression de-essing is possible but you're guessing at how compression will change relative sibilance.
6. **Optional additive EQ (air, presence) after dynamics** is purely tonal — it doesn't interact with energy-based stages because nothing energy-based comes after it (except the limiter, which only responds to peaks).
7. **The limiter is the last line of defense.** It exists for peaks, not for shaping. If it's doing tone-shaping work, an earlier stage is mis-set.

The chain is essentially a pipeline of *narrowing scope*: first remove noise (rnnoise), then remove low-end (HPF), then remove resonances (EQ #1), then control overall level (comp), then control specific frequency excursions (de-esser), then optionally shape the top (additive EQ in Nova #2), then guard the peak ceiling (limiter). Each stage operates on a "cleaner" signal than the one before, and each downstream stage *trusts* the previous one to have done its job.

## Open questions

- **Does the M-Track Solo's instrument/line switch interact with XM8500 output?** The XM8500 should always be on the mic XLR input with phantom power *off* (dynamic mics don't need it; the M-Track Solo's phantom is XLR-only and harmless to a dynamic, but switch it off anyway).
- **Is TDR Limiter 6 GE overkill for this use?** A simpler free brickwall like LoudMax or even Nova's own LPF + soft clip on Nova #2 could fill the role. Worth A/B testing.
- **Should the compressor have parallel/mix?** Kotelnikov has a Dry/Wet knob — running ~70% wet (parallel-style) keeps more of the natural transients. Try 100% wet first, then experiment.
- **Latency.** Each VST adds a small buffer; cumulative latency in Equalizer APO with 4 VSTs is typically 5–15 ms but worth measuring for sync. Live music collaboration may need shorter chains; meetings tolerate 20 ms easily.
- **Sample rate.** Set Windows, the M-Track Solo, and Equalizer APO all to **48 kHz** (matches what Discord/Krisp/most VoIP codecs use natively; 44.1 kHz forces resampling).
- **Does Equalizer APO need the SFX/EFX (experimental) install mode on Win11?** If Teams refuses to find the mic after APO is installed, switch to SFX/EFX during the APO Configurator step [14].

## Sources

1. **NU9N — Broadcast Audio Processor Chain Tutorial** (broadcast engineering reference PDF): <https://www.nu9n.com/images/Broadcast-Chain-Tutorial.pdf>
2. **Sean Kim — Vocal Chain Signal Processing: The Complete Plugin Order and Settings Guide (2025)**: <https://blog.imseankim.com/mix-vocals-chain-signal-processing-tutorial-2025/>
3. **Rys Up Audio — Best Vocal Chain Order 2026 — Correct Plugin Signal Flow**: <https://rysupaudio.com/blogs/news/best-vocal-chain-order>
4. **Bossett Wiki — Getting professional-sounding microphone processing across your whole system** (Equalizer APO + ReaPlugs + rnnoise): <https://wiki.bossett.io/books/general/page/getting-professional-sounding-microphone-processing-across-your-whole-system>
5. **Geekine — How to configure your microphone in OBS to sound like a broadcaster** (OBS streamer chain): <https://geekine.com/en/how-to-configure-your-microphone-in-obs-to-sound-like-a-voice-over-artist-without-spending-a-penny/>
6. **NoiseReducerAI — RNNoise: The Complete Guide to AI Noise Suppression (2026)**: <https://noisereducerai.com/rnnoise/>
7. **werman/noise-suppression-for-voice — GitHub Issues #201, #207** (rnnoise placement in Equalizer APO, Discord interaction): <https://github.com/werman/noise-suppression-for-voice/issues/201> and <https://github.com/werman/noise-suppression-for-voice/issues/207>
8. **Cloud Atelier — Podcast & Broadcast Audio: LUFS, Dynamics, and the Voice Chain**: <https://www.cloudatelier.live/guide/podcast-broadcast>
9. **PluginDrop — Complete Vocal Processing Chain: Best VST Plugins for Every Step (2026)** (representing the de-ess-before-compressor minority view): <https://plugindrop.net/posts/vocal-processing-chain-plugins/>
10. **ahrbe1/DiscordDenoiseYourFriends — GitHub** (rnnoise + Equalizer APO + Discord setup, explicit Krisp disable): <https://github.com/ahrbe1/DiscordDenoiseYourFriends>
11. **Tokyo Dawn Labs — TDR Nova GE Manual** (dynamic EQ as surgical de-esser; multiple instances in series): <https://www.tokyodawn.net/labs/NovaGE/Manual.pdf>
12. **Podtools — Podcast Loudness Standards & Spotify Targets (2026)** (−14/−16/−19 LUFS targets, −1 dBTP): <https://podtools.cc/podcast-loudness-standards-lufs-explained/>
13. **Discord Support — Krisp FAQ** (built-in noise suppression behavior and interaction): <https://support.discord.com/hc/en-us/articles/360040843952-Krisp-FAQ>
14. **SourceForge — Equalizer APO + Teams Win11 SFX/EFX workaround**: <https://sourceforge.net/p/equalizerapo/discussion/general/thread/e9fae4e176/>
15. **Tokyo Dawn Labs — TDR Nova (free) product page**: <https://www.tokyodawn.net/tdr-nova/>
16. **Maxxhaxx — Guide: Separating Discord Audio and Limiting Game Volume** (Equalizer APO + LoudMax limiter pattern): <https://gist.github.com/maxxhaxx/74162cdf6fe95aaa04816bd6e706a596>
