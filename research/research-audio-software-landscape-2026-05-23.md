# Windows Microphone-Chain Audio Software Landscape — 2026-05-23

> Shallow but rigorous comparative survey of Windows tools that can host VST plugins on the **microphone input** chain. Written as a **fallback / reference landscape** in case the primary chosen tool, **Equalizer APO**, fails on Windows 11 25H2.

---

## TL;DR

- **Plan B (top fallback): VoiceMeeter Banana/Potato + Cantabile (or VSTHost) via the VoiceMeeter Insert ASIO driver.** This is the closest analogue to APO in spirit: virtual mic device that every app can use, with a real VST3 host doing the DSP.
- **Plan C: Reaper as a live monitor**, piping its output to a VB-CABLE / VoiceMeeter virtual input. Most reliable VST3 host of the bunch, but heavier and per-session.
- **Avoid SteelSeries Sonar** for this use case — it is *not* a VST host. It only loads its own built-in mic effects. Treat it as an end-product, not infrastructure.
- **VST3 is universal** across the alternatives we'd actually recommend (Wave Link, VoiceMeeter-via-host, Cantabile, Reaper, Hornet, VSTHost). TDR Nova / TDR Kotelnikov / TDR Limiter (VST3) will load in any of them. Equalizer APO itself is the only odd one out — it can host VST plugins via its bridge, but VST3 support requires extra adapters and is finicky.
- The Win11 25H2 audio stack is the actual risk surface. APO has had repeated breakage on recent 24H2/25H2 cumulative updates (SourceForge ticket #341, Jan 2026). All the alternatives below run as **user-mode apps** and are therefore immune to APO-style breakage.

---

## Intro

The user is on Windows 11 25H2 with a dynamic mic into a USB interface, and the goal is system-wide voice DSP for meetings — TDR plugins (VST3) plus rnnoise — applied before any app (Teams/Zoom/Discord) sees the mic.

The clean way to do this on Windows is **Equalizer APO**, which hooks the capture endpoint via Microsoft's APO/MFX/EFX extension points and processes audio inside the kernel-side audio engine before the mic data reaches user-mode clients. APO is the default plan.

If APO can't be made to work (recent Windows updates have a habit of breaking it), the only other architecturally-clean way to get "system-wide" mic DSP on Windows is: **terminate the real mic into a host app, do the DSP there, and present a virtual microphone device to every other app**. That is what every tool in this survey does in some form — with the exception of Sonar (closed effect chain) and APO itself (kernel-level).

---

## Per-Tool Sections

### 1. Equalizer APO (recap)

- **Type:** System APO (kernel-side, hooks MFX/EFX/SFX extension points)
- **License & cost:** GPL, free
- **VST2 / VST3:** Limited. APO can host VST plugins via the included VST plugin loader, but **VST3 support is partial / via adapter**; many users only run VST2. TDR plugins are shipped as VST3 — works in practice but is the most fragile leg of the APO stack.
- **System-wide vs per-app:** True system-wide. Every app that opens the capture endpoint gets processed audio.
- **Latency:** Very low — sub-5 ms typical, since it runs inside the Windows audio engine.
- **CPU overhead:** Minimal.
- **Setup difficulty:** 2/5 (3/5 if VST loading is needed)
- **Win11 25H2 compatibility:** **Known regressions.** SourceForge ticket #341 (Jan 2026) reports APO 1.4.2 broken after KB5078127 / build 26200.7628; community thread reports breakage after 24H2 update. Workarounds: re-run Configurator, switch installation mode (`SFX_EFX` → `SFX_MFX`), disable audio enhancements, disable Exclusive Mode.
- **Best for:** Truly invisible system-wide capture DSP with negligible latency.
- **Watch out for:** Cumulative Windows updates randomly re-breaking the hook. Treat APO as "works until it doesn't".

### 2. VoiceMeeter Banana / Potato (VB-Audio)

- **Type:** Virtual mixer + virtual audio device + (via Insert ASIO driver) FX bridge
- **License & cost:** Donationware, fully functional unlimited evaluation
- **VST2 / VST3:** **None natively.** VoiceMeeter is not a VST host. You bridge it to an external VST host via the **VoiceMeeter Insert ASIO driver** — your host (Cantabile, VSTHost, Reaper) opens the Insert driver as its ASIO device, receives mic strips pre-fader, processes them with VST2/VST3 plugins, returns them on the same driver. Patch INSERT must be activated per strip; the returned signal *replaces* the original strip audio.
- **System-wide:** Yes — VoiceMeeter exposes "VoiceMeeter Out" virtual microphones that any Windows app can pick as its mic.
- **Latency:** ~7–20 ms typical (Banana), down to ~5 ms (Potato) depending on buffer size and chosen driver (KS/ASIO better than MME). Adds another ~5 ms when an external VST host is bridged via Insert.
- **CPU overhead:** Low for VoiceMeeter itself; depends on the bridged host's plugin load.
- **Setup difficulty:** 3/5 (4/5 with Insert + external host)
- **Win11 25H2 compatibility:** Actively maintained — v2.1.2.2 / v3.1.2.2 (Dec 2025) explicitly list XP→Win11 32/64/ARM64. December 2025 update notes confirm continued development.
- **Best for:** Routing, mixing multiple sources (mic + game + music) into one virtual mic, and being the **stable foundation** for a VST-on-mic chain when paired with a real host.
- **Watch out for:** The Insert "i" button **replaces** strip audio with host return — easy to lose mic entirely. Also, some VST hosts (notably Cantabile) have flaky first-connect behavior with the Insert driver per VB-Audio forum thread #825.

### 3. Elgato Wave Link 3

- **Type:** Per-app virtual-mixer / softmixer with built-in VST hosting
- **License & cost:** Free, no Elgato hardware required (Wave Link 3 dropped that limitation)
- **VST2 / VST3:** **Yes — both.** Wave Link scans VST3 from `C:\Program Files\Common Files\VST3` automatically, and registers VST2 .dll files from a chosen folder. Multiple plugins per channel, no per-channel cap. **ASIO: not supported.**
- **System-wide:** Effectively yes — Wave Link presents virtual mic mixes that any app can select.
- **Latency:** A few ms baseline + per-plugin latency reported to host. Generally good for voice but not "live monitoring" tight.
- **CPU overhead:** Moderate; modern UI is heavier than VoiceMeeter.
- **Setup difficulty:** 1/5 — by far the easiest in this list.
- **Win11 25H2 compatibility:** Current product, actively developed. Wave Link 2 EOL'd; Wave Link 3 is the current line.
- **Best for:** Lowest-friction VST3 mic chain for non-technical users. Honestly the surprise winner of this survey for "user wants to drop TDR Nova on the mic and be done".
- **Watch out for:** Sample-rate gotcha — at 96 kHz some plugins (notably rnnoise) silently kill the channel; stay at 48 kHz. Some mono plugins get auto-upmixed.

### 4. SteelSeries Sonar

- **Type:** Closed all-in-one virtual mixer with built-in mic processing (ClearCast AI, parametric EQ, gate)
- **License & cost:** Free (part of GG suite); no SteelSeries hardware required
- **VST2 / VST3:** **None.** Sonar is *not* a VST host. You only get its built-in effect chain.
- **System-wide:** Yes — exposes Sonar Mic / Chat / Game / Media / Aux virtual devices.
- **Latency:** Low.
- **CPU overhead:** Moderate, but background "GG" service is always-on.
- **Setup difficulty:** 1/5 for built-in features; N/A for our use case.
- **Win11 25H2 compatibility:** Current product, fine on Win11.
- **Best for:** Users who want ClearCast noise removal + light EQ and nothing more.
- **Watch out for:** **Wrong tool for this project.** Sonar cannot host TDR plugins or rnnoise. It's an *end-product*, not infrastructure. Bundles the full GG launcher.

### 5. Cantabile (Topten Software)

- **Type:** VST host (specialized for live performance — was built to host softsynths on stage)
- **License & cost:** Lite (free) hosts VST2/VST3 effects sufficient for a mic chain; Solo / Performer are paid (~€69 / €189).
- **VST2 / VST3:** **Excellent.** Native support for both, including modern VST3.
- **System-wide:** No, by itself. You must bridge it via VoiceMeeter Insert (or ASIO loopback) so other apps can see the processed mic.
- **Latency:** Excellent when driven from ASIO directly (1–5 ms achievable). Adds ~5 ms more when bridged through VoiceMeeter Insert.
- **CPU overhead:** Low to moderate.
- **Setup difficulty:** 4/5. ASIO routing + VoiceMeeter bridging + plugin chain = not for beginners.
- **Win11 25H2 compatibility:** Actively maintained; widely used by live performers on current Windows.
- **Best for:** Stable, no-DAW-overhead VST3 hosting for live voice. The pro-grade Plan B engine room.
- **Watch out for:** Per VB-Audio forum, Cantabile + VoiceMeeter Insert driver can be flaky on first connect (needs restarts). Some users prefer the smaller **Element** or older **VSTHost** for this reason.

### 6. Hornet VST Host

- **Type:** Standalone VST host (also "HoRNet Plugins" makes well-regarded paid VSTs — different product)
- **License & cost:** Note — "Hornet VST Host" specifically as a standalone is not a current first-class product line in 2025-2026 research. HoRNet's own ecosystem is **plugins**, not hosts. The closest "Hornet host" mentions in forums refer to use of their plugins inside other hosts.
- **VST2 / VST3:** Their plugins are VST3 / VST2 / AU / AAX, generally well-maintained.
- **System-wide:** N/A as a host.
- **Latency / CPU:** N/A.
- **Setup difficulty:** N/A.
- **Win11 25H2 compatibility:** HoRNet plugins update regularly through 2024–2025 (MixComp Dec 2024, AnalogStage MK2 v1.0.5 with VST3 mono fix). Windows install tooling ("DoIn" plugin manager) has Trustpilot complaints — flaky on Win11, no proper uninstaller.
- **Best for:** Their plugins, not as a host.
- **Watch out for:** Likely a category error in the original brief. If a true standalone "Hornet" host exists it isn't a serious contender vs Cantabile / Reaper / VSTHost.

### 7. Reaper as a live monitor (DAW-as-host)

- **Type:** Full DAW used as a real-time monitor / VST host
- **License & cost:** ~$60 personal license, unlimited free evaluation.
- **VST2 / VST3:** Best-in-class. Hosts everything: VST2, VST3, CLAP, JS effects, AU on Mac. TDR / rnnoise VST3 — no issues.
- **System-wide:** No. Reaper processes one mic into its master; you route that master to a virtual mic via:
  - WASAPI shared mode → VoiceMeeter virtual input → other apps select VoiceMeeter Out, or
  - VB-CABLE Input as the Reaper output device, or
  - ReaRoute (ASIO virtual cable shipped with Reaper) → OBS / ReaStream plugin.
- **Latency:** With ASIO and small buffers, 5–10 ms total. The DAW itself adds little; latency is driver-bound.
- **CPU overhead:** Moderate. Reaper is efficient but it's a full DAW running for one mic.
- **Setup difficulty:** 3/5 to set up; 2/5 to *operate* once a template project exists.
- **Win11 25H2 compatibility:** Excellent. Reaper 7.x is current as of 2026; ASIO4ALL 2.19 confirmed working with Reaper 7.65 on Win11 in March 2026.
- **Best for:** Maximum plugin reliability and the most powerful routing. The "if it doesn't work in Reaper, it doesn't work" reference platform.
- **Watch out for:** Per-session-ness. Reaper must be running before any voice call, and your project must be loaded with the right template. Heavier UX than a "set and forget" APO.

### 8. ASIO4ALL + VSTHost combo

- **Type:** Generic ASIO wrapper (ASIO4ALL) + a minimalist standalone VST host (Hermann Seib's VSTHost, or successors like SAVIHost, MiniHost Modular, Element)
- **License & cost:** Free.
- **VST2 / VST3:** VSTHost supports VST2 well; VST3 support is patchy depending on version. Element / MiniHost are better for VST3.
- **System-wide:** No. Same constraint as Reaper — you must bridge the host's output to a virtual mic.
- **Latency:** Low when ASIO4ALL is well-configured. ASIO4ALL 2.18/2.19 (2025) explicitly support Win11 and run at 256–512 sample buffers (~10–13 ms RT) comfortably.
- **CPU overhead:** Very low.
- **Setup difficulty:** 4/5. ASIO4ALL device picker is non-obvious; VSTHost UI is from another era.
- **Win11 25H2 compatibility:** ASIO4ALL 2.19 officially supports Win10/11. Caveat: with the Debug + Offline Settings components installed, plugin crashes have been reported in Reaper 7.65 (workaround: reinstall without those components).
- **Best for:** Lightest-weight, lowest-CPU "I just want one VST on my mic" setup if you're comfortable with vintage UIs.
- **Watch out for:** ASIO4ALL claims exclusive access to the audio device — your other Windows apps may lose audio while it's running. Often the wrong abstraction for a *system-wide* mic chain.

### 9. Honorable mentions (end-products, not VST hosts)

- **NVIDIA Broadcast** — RTX-only, single-purpose: AI noise removal, echo removal, Studio Voice. Excellent quality, zero VST hosting. Worth running *in addition to* APO/VoiceMeeter for the noise step, freeing TDR plugins from doing denoise.
- **Krisp standalone** — Same shape. Closed processing, no VSTs. Now mostly a meeting-transcription product; raw mic NS has been commoditized.
- **DirectPipe** (GitHub: LiveTrack-X/DirectPipe) — Newer (2025) lightweight cross-platform VST mic host with a clever "DirectPipe Receiver" VST that lets OBS/DAWs receive its output via shared memory without a virtual cable. Promising but young; Windows is the most stable target.
- **Multiple APO Effect Pack** — Community attempt at extending APO across endpoints on Win11. Per forum coverage: stability concerns, treat as experimental.

---

## Comparison Table

| Tool | Type | Cost | VST2 | VST3 | System-wide mic? | Added latency | CPU | Setup (1-5) | Win11 25H2 status | Best for | Watch out for |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **Equalizer APO** | System APO | Free (GPL) | Yes | Partial / adapter | **Yes (true)** | <5 ms | Minimal | 2 | **Fragile** — repeated breakage on 24H2/25H2 cumulative updates | Invisible OS-level DSP | Windows updates randomly breaking the hook |
| **VoiceMeeter Banana** | Virtual mixer | Donationware | via Insert | via Insert | Yes (virtual mic) | 7–15 ms | Low | 3 | Maintained Dec 2025 | Routing + mixing infrastructure | Insert "i" replaces strip; need external host for VSTs |
| **VoiceMeeter Potato** | Virtual mixer | Donationware (paid for full) | via Insert | via Insert | Yes (virtual mic) | 5–12 ms | Low | 3 | Maintained Dec 2025 | Same as Banana, more strips + Send/Return | Same; license nag after 30 days |
| **Elgato Wave Link 3** | Virtual mixer + built-in VST host | Free | **Yes** | **Yes (native)** | Yes (virtual mic) | ~5–10 ms + plugin LAT | Moderate | 1 | Current, actively developed | Easiest VST3-on-mic setup for non-experts | 96 kHz breaks some plugins (rnnoise); no ASIO |
| **SteelSeries Sonar** | Closed mixer/effects | Free | **No** | **No** | Yes (virtual mic) | Low | Moderate | 1 | Current | ClearCast NS for casual users | **Not a VST host — wrong tool here** |
| **Cantabile Lite/Solo** | Dedicated live VST host | Free / €69+ | Yes | **Yes** | No (bridge required) | 1–5 ms (ASIO) | Low | 4 | Actively maintained | Pro-grade live VST hosting | Insert-driver flakiness; needs VoiceMeeter to be system-wide |
| **Hornet "VST Host"** | (Product line is plugins, not host) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | DoIn installer issues on Win11 | Their plugins, not a host | Likely a category error in brief |
| **Reaper** | DAW-as-host | $60 (free eval) | Yes | **Yes** | No (bridge required) | 5–10 ms | Moderate | 3 | Excellent (Reaper 7.x, ASIO4ALL 2.19, March 2026) | Reference plugin reliability | Heavy for a single mic; per-session |
| **ASIO4ALL + VSTHost** | Generic ASIO + minimal host | Free | Yes | Patchy | No (bridge required) | 10–13 ms | Very low | 4 | ASIO4ALL 2.19 supports Win11 | Lightest setup | Exclusive device access; vintage UI |
| **NVIDIA Broadcast** | Closed AI effects (RTX only) | Free (RTX) | No | No | Yes (virtual mic) | ~5–10 ms | GPU (Tensor) | 1 | Current | Best-in-class denoise/echo | Not a host; RTX-only |
| **DirectPipe** | New lightweight VST host | Free (OSS) | Yes | **Yes** | Via Receiver VST or virtual cable | ~5–10 ms | Low | 2–3 | Windows stable; macOS beta | No-install single-exe modern alternative | Young project; less battle-tested |

---

## Fallback Ranking — If APO Fails on Win11 25H2

User's hard requirements: (a) hosts **VST3** (for TDR), (b) hosts rnnoise (VST2), (c) presents result to *every* meeting app on Windows, (d) low enough latency for voice calls (<30 ms total).

### 🥇 #1 — VoiceMeeter Banana + Cantabile Lite (via Insert ASIO driver)

**Rationale.** This is the closest spiritual replacement for APO: virtual mic that *any* app can pick + a dedicated, stable VST3 host doing the actual DSP. VoiceMeeter is mature, actively maintained (Dec 2025 release), and the Insert workflow is officially supported and documented by VB-Audio. Cantabile is purpose-built for low-latency live VST hosting and handles VST3 cleanly — so TDR Nova / Kotelnikov drop in without drama. Total added latency 10–20 ms is fine for meetings. The only real wart is first-connect flakiness between Cantabile and the Insert driver, well-known and survivable.

### 🥈 #2 — Elgato Wave Link 3

**Rationale.** If the user wants to **stop fighting infrastructure**, Wave Link 3 is the pragmatic choice: native VST3 host inside a virtual mixer, free, no Elgato hardware required, easiest setup on this list (1/5). It loads the user's VST3 chain directly and presents a virtual mic. The trade-off is less routing flexibility than VoiceMeeter, no ASIO (so latency floor is a touch higher), and the 96 kHz / rnnoise gotcha to be aware of. For "TDR + rnnoise on my mic, no fuss", this is probably the best ROI Plan B.

### 🥉 #3 — Reaper + VB-CABLE (or VoiceMeeter virtual input)

**Rationale.** Maximum reliability for the VST3 chain itself — Reaper hosts anything, ASIO4ALL or interface-native ASIO gets you to ~5–10 ms, and routing master to a virtual cable is well-documented. The cost is operational: Reaper must be running with a loaded template before every meeting, and the UX is "DAW for a mic" which is a lot of surface area. Worth the heaviness only if VST3 stability inside Cantabile/Wave Link turns out to be brittle.

> **Honorable Plan B+:** Run **APO for EQ + light dynamics (the parts that work)** alongside **NVIDIA Broadcast for denoise (if RTX present)**. Sometimes the right Plan B is "split the job" rather than replace APO entirely.

---

## Open Questions

- Does **rnnoise** still ship a working VST3 build in 2026, or only VST2? (Affects whether Cantabile / Wave Link / Reaper can run it; for VST2-only, all three still work, just via VST2.)
- Does VoiceMeeter's Insert ASIO driver still have known issues with the host crashing on first connect, or has the Dec 2025 update improved this?
- Is **DirectPipe** mature enough by 2026-Q2 to displace the VoiceMeeter+Cantabile combo? It's architecturally cleaner.
- Are there current TDR-specific compatibility issues with any of these hosts? (Tokyo Dawn plugins are generally rock-solid VST3 — but worth a sanity check.)
- For 25H2 specifically, has VB-Audio published a compatibility statement post the April/May 2026 cumulative updates?

---

## Sources

1. SourceForge — Equalizer APO ticket #341 (Win11 KB5078127 / 26200.7628 breakage, Jan 2026): https://sourceforge.net/p/equalizerapo/tickets/341/
2. SourceForge — Equalizer APO discussion: Peace no longer working after 24H2 (Nov 2025): https://sourceforge.net/p/equalizerapo/discussion/general/thread/7df05ab8b2/
3. DeepWiki — Equalizer APO troubleshooting (installation modes, SFX/EFX vs SFX/MFX): https://deepwiki.com/mirror/equalizerapo/8-troubleshooting
4. VB-Audio — VoiceMeeter Potato product page (v3.1.2.2, Dec 2025): https://vb-audio.com/Voicemeeter/potato.htm
5. VB-Audio — VoiceMeeter Banana product page (v2.1.2.2, Dec 2025): https://vb-audio.com/Voicemeeter/banana.htm
6. VoiceMeeter.com — December 2025 updates: https://voicemeeter.com/voicemeeter-updates-december-2025/
7. VoiceMeeter.com — User Guide: Connect audio apps to the VoiceMeeter Insert Driver: https://voicemeeter.com/user-guide-connect-audio-apps-to-the-voicemeeter-insert-driver/
8. VB-Audio Forums — "Voicemeeter Insert super picky" (Cantabile/VSTHost compatibility): https://forum.vb-audio.com/viewtopic.php?t=825
9. Elgato Help — Wave Link: How to Set Up Audio Effect (VST3/VST2 scanning): https://help.elgato.com/hc/en-us/articles/4416040077069
10. Elgato Help — Wave Link: Troubleshooting VST Audio Effect Plugins (96 kHz / rnnoise note): https://help.elgato.com/hc/en-us/articles/4416028229773
11. Elgato — Wave Link 3 product page (VST3 on Windows, AU on macOS, ASIO not supported): https://www.elgato.com/ww/en/s/wave-link-app
12. SteelSeries — Sonar for Streamers (built-in ClearCast AI, no VST hosting): https://steelseries.com/gg/sonar-for-streamers
13. Cantabile — Working with Plugins guide: https://www.cantabilesoftware.com/guides/workingWithPlugins
14. GitHub — ToH2002/cantabile-for-beginners (live VST host mic chain context): https://github.com/ToH2002/cantabile-for-beginners
15. Cockos forum — Reaper as audio router to OBS / WASAPI / ReaRoute / ReaStream: https://forum.cockos.com/showthread.php?t=181949
16. ASIO4ALL — Version 2.19 release notes (Win11 official support, Reaper 7.65 Win11 March 2026): https://asio4all.org/version-2-19/
17. ASIO4ALL — Version 2.18 (Win11 support confirmation): https://asio4all.org/version-2-18/
18. NVIDIA — Broadcast App FAQ (RTX-only, Noise Removal, Studio Voice): https://www.nvidia.com/en-us/geforce/broadcasting/broadcast-app/faq/
19. GitHub — LiveTrack-X/DirectPipe (modern lightweight mic VST host with Receiver VST): https://github.com/LiveTrack-X/DirectPipe
20. GitHub — rse/audio-setup audio-products.md (Sonar product positioning, VST host taxonomy): https://github.com/rse/audio-setup/blob/master/audio-products.md
21. Trustpilot — HoRNet Plugins reviews (DoIn installer issues on Windows): https://www.trustpilot.com/review/hornetplugins.com
22. Windows Forum — Evaluating the Multiple APO Effect Pack on Windows 11: https://windowsforum.com/threads/system-wide-audio-apos-evaluating-the-multiple-apo-effect-pack-on-windows-11.396483/
