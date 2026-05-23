# Windows Microphone-Chain Audio Software Landscape — 2026-05-23

> Comparative survey of Windows audio stacks for **system-wide voice DSP** (TDR VST3 chain + rnnoise) on Win11 25H2. **Updated:** parallel architecture research — **alternative stacks are co-equal with Equalizer APO**, not mere fallbacks. APO remains documented for low-latency kernel hooking but is deprioritized due to maintenance and Windows-update fragility.

---

## TL;DR

### Research focus (May 2026)

- **Primary pattern under review:** `VST host + virtual recording device` — first candidate **Cantabile Lite + VB-CABLE**; open to **Element**, **Pedalboard3**, **DirectPipe**, and integrated hosts.
- **Equalizer APO:** valid option (lowest latency, true system-wide) but **not the top priority** — repeated Win11 24H2/25H2 breakage and slow maintenance.
- **Integrated alternative (no separate host):** **Wave Link 3** — one app, native VST3, own virtual mic driver.
- **VAIO and VB-CABLE share the same VB-Audio virtual-driver class** — same tuning (48 kHz, `VBCABLE_ControlPanel`); difference is topology (one hop vs chained), not immunity.
- **Avoid SteelSeries Sonar** — not a VST host.

### Stack families

| Family | Example | Best when |
|---|---|---|
| **A — Kernel APO** | Equalizer APO | You accept Windows-update risk for &lt;5 ms latency |
| **B — Host + VB-CABLE** | Cantabile, Element, Pedalboard3, DirectPipe → CABLE Output | You want a dedicated VST host and minimal glue |
| **C — Integrated mixer+host** | Wave Link 3 | You want one app, fewest processes |
| **D — Host + VoiceMeeter** | Cantabile Insert, Reaper → VM | You need multi-source mixing |

---

## Intro

The user is on Windows 11 25H2 with a dynamic mic (M-Track Solo + XM8500), targeting system-wide voice DSP for meetings:

`mic → rnnoise → TDR Nova #1 → TDR Kotelnikov → TDR Nova #2 → TDR Limiter 6 GE → app`

### Plugin format policy (resolved)

- **Prefer VST3** for TDR Nova, Kotelnikov, Limiter 6 in all user-mode hosts.
- **rnnoise (werman)** stays in the chain — best denoise option from Phase 1b research. werman **v1.10** ships **both VST2 and VST3** in the same release; Windows + APO docs emphasize the **VST2 mono** build (`librnnoise_vst.dll`), which is the most field-tested path on Windows.
- **Bench order for rnnoise:** try **VST3 first** in each host; if load fails, latency is wrong, or quality differs, fall back to **VST2 mono** without changing hosts.
- **Host implication:** Cantabile and Element support a **mixed** chain (rnnoise VST2 + TDR VST3) — no blocker. Pedalboard3 and an all-VST3 stack depend on rnnoise VST3 behaving in that host — validate in 1.5c, not assumed.

**Target chain (user-mode hosts):**

`mic → rnnoise (VST3 or VST2) → TDR Nova #1 → Kotelnikov → Nova #2 → Limiter 6 GE → VB-CABLE / virtual mic`

**Two architectural paths** deliver "every app sees the processed mic":

1. **Kernel APO** — Equalizer APO hooks the capture device in the Windows audio engine (low latency; Windows-update fragile).
2. **User-mode stack** — A VST host (or integrated product) captures the mic, runs the chain, exposes a **virtual recording device** (VB-CABLE, Wave Link mix, VoiceMeeter VAIO, etc.) that meeting apps select as their microphone.

This document surveys path (2) in depth and keeps path (1) as a documented option, not the default research direction.

---

## Alternative stack research program

Hands-on evaluation order for Phase 4 / parallel bench work. Same plugin chain and **48 kHz / 16-bit** everywhere (M-Track Solo max).

| Priority | Stack | Host | Virtual mic glue | Review depth |
|---|---|---|---|---|
| **1** | Cantabile Lite + VB-CABLE | Cantabile | CABLE Output | **First** — baseline "host + cable" |
| **2** | Kushview Element + VB-CABLE | Element 1.0.0 | CABLE Output | **Worth reviewing** — modular host, now stable release |
| **3** | Pedalboard3 + VB-CABLE | Pedalboard3 | CABLE Output | **Conditional** — VST3-only; only if rnnoise VST3 passes bench |
| **4** | DirectPipe + VB-CABLE | DirectPipe 4.0.x | CABLE Output (+ Receiver for OBS only) | Mic-first; young project |
| **5** | Wave Link 3 | Built-in | Wave Link virtual mix | Different architecture — no Cantabile |
| **6** | Reaper + VB-CABLE | Reaper 7.x | CABLE Output | Reference reliability; heavy |
| **—** | VoiceMeeter + Cantabile Insert | Cantabile | VAIO Out | Only if mixing required |
| **—** | Equalizer APO | APO VST bridge | None (kernel) | Parallel track; VST2 TDR builds |

**Pass criteria (each stack):** full chain loads; stable 30+ min VoIP test; no `audiodg.exe` crashes; acceptable latency (&lt;30 ms added); survives reboot + relaunch.

**Skip for this project:** SAVIHost (one plugin per exe), MinimalVst3HostForWindows (toy), minihost (headless/dev), Hornet (plugins not host).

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

User's hard requirements: (a) hosts **VST3** (for TDR), (b) hosts rnnoise (VST2), (c) presents result to *every* meeting app on Windows, (d) low enough latency for voice calls (<30 ms total), (e) **robust — no chronic crashes/stutter** (settings tuning OK).

> **Ranking revised 2026-05-23** after virtual-cable architecture review. Previous ranking weighted routing flexibility; this ranking weights **stability and minimum virtual-driver hops**.

### 🥇 #1 — Elgato Wave Link 3 (integrated Tier A)

**Rationale.** For crash-averse fallback, **one app beats two**. Wave Link 3 hosts VST3 natively, presents its own virtual mic mixes, and never touches VB-CABLE or the VoiceMeeter Insert bridge. Fewer processes, fewer clock domains, fewer "first connect" failure modes. Setup is 1/5. Hard rules: lock **48 kHz** (rnnoise dies at 96 kHz), verify virtual endpoints appear in `mmsys.cpl` after Win updates. Trade-offs: no ASIO, less routing than VoiceMeeter, shared effect stack across mixes.

### 🥈 #2 — VoiceMeeter Banana + Cantabile Lite (via Insert ASIO driver)

**Rationale.** Still the most *flexible* Plan B: virtual mic + dedicated live VST3 host. VoiceMeeter VAIO is the virtual mic — **do not add VB-CABLE in series**. Cantabile handles VST3 cleanly. Total latency 10–20 ms is fine for meetings. Warts: Insert-driver first-connect flakiness (forum #825), two apps must stay running, Insert "i" replaces strip audio. Choose this over Wave Link only if you need multi-source mixing (mic + game + music) or Insert-level routing control.

### 🥉 #3 — Reaper → VoiceMeeter Input (not VB-CABLE)

**Rationale.** Maximum VST3 plugin reliability — Reaper is the reference host. Route Reaper master to a **VoiceMeeter hardware input**, pick VoiceMeeter VAIO Out as mic in meeting apps. Avoids VB-CABLE entirely. Cost: DAW must run with loaded template before every call; heavy UX for a single mic.

### Honorable #4 — DirectPipe → VB-CABLE

**Rationale.** Modern mic-first host (v4.0.3, Mar 2026) with drift compensation and crash-safe plugin scanning. Still needs VB-CABLE for meeting apps. Promising architecture, **insufficient production history** to rank above Wave Link/VoiceMeeter today. Worth a Phase 4 trial if Wave Link VST hosting misbehaves with the full TDR chain.

> **Honorable Plan B+:** Run **APO for EQ + light dynamics (the parts that work)** alongside **NVIDIA Broadcast for denoise (if RTX present)**. Sometimes the right Plan B is "split the job" rather than replace APO entirely.

---

## Virtual Audio Architecture — Do You Really Need VB-CABLE?

**Short answer:** Every fallback that presents a "virtual microphone" to Teams/Zoom/Discord needs *some* virtual audio endpoint — but **not all setups need a separate VB-CABLE install**, and **chained virtual cables are where stutter problems concentrate**.

### Three architecture tiers

| Tier | Pattern | Virtual-cable hops | Examples |
|---|---|---|---|
| **A — Integrated** | One app owns mic capture, VST DSP, *and* the virtual recording device | **0 extra cables** | Wave Link 3, VoiceMeeter Banana/Potato (VAIO Out), NVIDIA Broadcast |
| **B — Bridge** | Standalone VST host processes mic → output routed into a virtual mixer/cable → apps pick virtual mic | **1 bridge hop** | Reaper → VoiceMeeter Input; Cantabile → VoiceMeeter Insert; DirectPipe → VB-CABLE |
| **C — Chained** | Multiple virtual drivers in series (cable → cable → mixer) | **2+ hops** | Reaper → VB-CABLE → VoiceMeeter → another VB-CABLE — **avoid** |

**Key correction to common lore:** Standalone VST hosts (Cantabile, Reaper, VSTHost, Element) do not *inherently* require VB-CABLE. They require **some** way to expose processed audio as a Windows recording device. That can be:

- VoiceMeeter's built-in VAIO (no separate VB-CABLE package),
- Wave Link's built-in virtual mixes (no VB-CABLE),
- VB-CABLE alone (minimal but no VST hosting),
- DirectPipe Receiver VST in OBS/DAW only (shared memory — **does not help Teams/Zoom**, which cannot load VSTs).

For **meeting apps**, Tier A (integrated) or Tier B with **one** virtual endpoint hop is the robust target — whether that endpoint is VAIO or VB-CABLE.

### Correction: VAIO is virtual audio too (same vendor, same failure modes)

**You are correct.** VAIO (Virtual Audio I/O) is not a separate, safer technology than VB-CABLE. VB-Audio's own site describes **"VB-CABLE Technology"** as the engine that powers virtual I/O in their other apps, including VoiceMeeter's VAIO endpoints. Both are Windows kernel audio endpoints implemented by VB-Audio; both appear in `mmsys.cpl`; both use `VBCABLE_ControlPanel.exe` for internal sample rate and latency; both were implicated in Win11 24H2 driver-store / compatibility holds (`vbvoicemeetervaio64_win10.inf`).

What differs is **role and topology**, not immunity:

| | **VB-CABLE** | **VoiceMeeter VAIO** |
|---|---|---|
| **What it is** | Pass-through wire: CABLE Input → CABLE Output | Virtual I/O ports owned by VoiceMeeter's mixer engine |
| **Software in path** | None (driver only) | VoiceMeeter.exe always running |
| **Tuning surface** | Sample rate, internal latency, multichannel | Same + mixer buffers, strip routing, Insert ASIO bridge |
| **Stutter causes** | SR mismatch, buffer too low, exclusive mode | **Same** + mixer/Insert misconfiguration |

Saying "use VAIO instead of VB-CABLE for stability" was **misleading** for a Cantabile-centric stack. The honest comparison for Cantabile is:

1. **Cantabile + VB-CABLE only** — fewest moving parts (see below).
2. **Cantabile + VoiceMeeter Insert** — more routing power, **extra** failure surface (Insert ASIO + two apps), not fewer virtual-audio risks.
3. **Cantabile + VoiceMeeter hardware input** — Cantabile master → VM strip → VAIO Out; still VAIO, still two apps, no Insert flakiness.

### Cantabile Lite — three Windows output paths (parallel research)

User intent: **Cantabile Lite as fixed VST host** + minimal virtual-audio glue for meeting apps.

```
Path 1 — Cantabile + VB-CABLE only (simplest virtual layer)

  M-Track mic ──WASAPI/ASIO──► Cantabile (VST chain) ──playback──► "CABLE Input"
                                                                    │
                                                            [VB-CABLE driver]
                                                                    │
  Teams/Zoom/Discord ◄──recording── "CABLE Output"

  • One VB-Audio virtual driver pair; VoiceMeeter not required.
  • Cantabile: input = M-Track, output = CABLE Input (playback device).
  • Meeting apps: microphone = CABLE Output (recording device).
  • Same 48 kHz + VBCABLE_ControlPanel tuning as VAIO.
  • Best match for "I want Cantabile; add only what's necessary."

Path 2 — Cantabile + VoiceMeeter Insert (documented VB-Audio workflow)

  M-Track ──► VoiceMeeter strip ──Insert ASIO──► Cantabile (VST) ──returns──► strip
                      │
                      └──► B1 / "VoiceMeeter Output" ──► meeting apps

  • Still VAIO virtual mic at the end — same driver family as above.
  • Adds Insert ASIO bridge (forum #825: first-connect flakiness).
  • Justified when you need VM mixing (mic + game + music) or strip-level routing.

Path 3 — Cantabile + VoiceMeeter hardware input (no Insert)

  M-Track ──► Cantabile (VST) ──master out──► VoiceMeeter Hardware Input strip
                      │
                      └──► VAIO Out ──► meeting apps

  • Avoids Insert driver; still two apps + VAIO.
  • Extra mixer buffer vs Path 1; only worth it if you already run VoiceMeeter.
```

**Recommendation for Cantabile-first parallel research:** prototype **Path 1** first. If stable at 48 kHz with your full TDR + rnnoise chain, you may never need VoiceMeeter. Escalate to Path 2 only if you need multi-source mixing.

**Wave Link vs Cantabile+VB-CABLE:** Wave Link is still Tier A (host + virtual mic in one app). Cantabile+VB-CABLE is Tier B with a **simpler** virtual layer than Cantabile+VoiceMeeter, but **two** processes (Cantabile + driver) vs one (Wave Link). Trade-off: best VST host control vs fewest apps.

### Why virtual audio stutters on Windows — and what actually fixes it

Stutter/crackle/robot voice with virtual audio is **common enough to plan for**, but usually **configuration-driven**, not random driver corruption. VB-Audio's own troubleshooting doc and forum threads converge on the same causes:

1. **Sample-rate mismatch** — virtual device internal rate (often 96 kHz default) differs from host app or physical interface (your chain is **48 kHz** on M-Track Solo). Fix: set VB-CABLE / VoiceMeeter VAIO internal rate to **48000 Hz** via `VBCABLE_ControlPanel.exe` (run as admin).
2. **Buffer / internal latency too low** — default VAIO internal latency is **7168 samples** (~150 ms at 48 kHz). Lower values reduce latency but increase dropouts under CPU load. Fix: increase internal latency in VBCABLE_ControlPanel if crackling persists after rate match.
3. **Device conflicts** — another app holds exclusive mode on the same physical output VoiceMeeter uses as A1 hardware out. Fix: disable *Exclusive Mode* on all Windows audio devices; ensure VoiceMeeter A1 goes to a physical device no other app shares.
4. **Chained virtual drivers** — routing through standalone VB-CABLE *into* VoiceMeeter *into* another cable multiplies clock-drift and buffer mismatch risk. Fix: pick **one** virtual endpoint (CABLE Output *or* VAIO Out), not both in series.
5. **Windows feature-update driver ghosts** — 24H2 blocked updates when `vbvoicemeetervaio64_win10.inf` lingered in Driver Store after uninstall; 24H2/25H2 also hide disabled virtual endpoints aggressively. Fix: `pnputil /enum-drivers`, clean stale OEM INF, reinstall latest drivers; re-enable devices in legacy `mmsys.cpl`.

**Paid alternative:** Eugene Muzychenko's **Virtual Audio Cable (VAC)** — more granular buffer/clock control than VB-CABLE, actively maintained (RT Audio packet mode, glitch detection icons in control panel). Used by pro streamers who outgrow VB-CABLE. Adds cost (~$30) and another driver layer; only worth it if free stack still glitches after tuning.

### Robustness lens — re-ranking for "no crashes, willing to tune settings"

User constraint: **tinker with audio settings OK; crashes and chronic stutter not OK.**

| Rank | Stack | Why for robustness | Virtual-cable risk | Main wart |
|---|---|---|---|---|
| **1** | **Wave Link 3** (solo) | Single maintained app; native VST3 host + own virtual mic driver; no Insert-bridge, no second host process | **Low** — one integrated driver, no VB-CABLE | 96 kHz kills rnnoise (stay 48 kHz); Win11 24H2 virtual endpoints sometimes vanish until re-enabled; no ASIO; shared effect stack across mixes |
| **2** | **Cantabile Lite + VB-CABLE** | Cantabile-first; one virtual driver pair; no VoiceMeeter/Insert | **Medium** — same VB-Audio virtual driver class as VAIO; 48 kHz + ControlPanel tuning | Two apps (Cantabile + driver); no built-in mixer; Cantabile must stay running |
| **2b** | **VoiceMeeter Banana + Cantabile** (Insert) | Maximum routing flexibility | **Medium–high** — VAIO *plus* Insert ASIO bridge | Insert first-connect flakiness; strictly more complex than Cantabile+VB-CABLE alone |
| **3** | **DirectPipe → VB-CABLE** | Purpose-built mic VST host (v4.0.3, Mar 2026); out-of-process plugin scanner with crash blacklist; clock-drift compensation; portable single exe | **Medium** — still needs VB-CABLE (or similar) for Discord/Zoom; Receiver VST only helps OBS/DAW | **Young project** (~4 GitHub stars, Feb 2026); not battle-tested at VoiceMeeter scale; GPL, Korean/English docs |
| **4** | **Reaper → VoiceMeeter Input** (not VB-CABLE) | "If it doesn't work in Reaper, the plugin is broken" — best VST3 reliability | **Medium** — one VoiceMeeter hop, avoid VB-CABLE | DAW overhead; must load template each session; overkill for meetings-only |
| **5** | **Reaper → VB-CABLE** | Well-documented | **Higher** — standalone cable driver, no mixer buffering | Same Reaper overhead + cable buffer tuning |
| **6** | **ASIO4ALL + VSTHost/Element** | Lightweight | **High** — ASIO4ALL exclusive mode fights Windows audio; Element still beta (1.0.0b1) | Wrong abstraction for system-wide mic |

**Wave Link 3 moves to #1 for robustness** (vs the earlier #2 ranking that weighted routing flexibility). The VoiceMeeter+Cantabile combo is still the most *flexible* Plan B, but adds process count and Insert-driver fragility — exactly the kind of "works until it doesn't on first connect" behavior the user wants to avoid.

### Additional candidates surveyed (2026-05-23 extension)

#### 10. DirectPipe (expanded)

- **Type:** Standalone mic-first VST2/VST3 host (JUCE, GPL-3.0)
- **Latest:** v4.0.3 (Mar 22, 2026); Windows marked **stable**
- **VST3:** Native; out-of-process scanner with auto: retry + blacklist
- **System-wide mic:** **Requires virtual cable** for Teams/Zoom/Discord. DirectPipe Receiver (shared-memory VST) works for OBS/DAW hosts only — **not** a meeting-app workaround
- **Built-in DSP:** Optional Filter + RNNoise + Auto Gain via `[Auto]` button (overlaps with user's chain — use VST slots for TDR instead)
- **Latency:** WASAPI shared (non-exclusive mic) + ASIO option; Safety Guard limiter at chain end
- **Setup:** 2/5 — single exe, no installer; still need VB-CABLE or VoiceMeeter for meeting apps
- **Robustness verdict:** Architecturally modern (drift compensation, panic mute, auto-reconnect on USB unplug). **Insufficient field history** to trust over Wave Link / VoiceMeeter for daily meetings. Good **Phase 4 experiment**, not default Plan B.

#### 11. Kushview Element

- **Type:** Modular graph-based VST/VST3/CLAP/LV2 host (node/patchbay UI)
- **License & cost:** GPLv3 community build free; Kushview shop sells stable/nightly channel access
- **Latest:** **v1.0.0** (Feb 12, 2026) — exited long beta; Win64 installer `element-1.0.0-win64.exe`, WinSparkle updates
- **VST2 / VST3:** Yes (+ CLAP, LV2 on Windows). jBridge 32-bit integration.
- **System-wide mic:** No — **Element + VB-CABLE** same pattern as Cantabile: graph output → CABLE Input → meeting apps use CABLE Output
- **Audio I/O:** ASIO, WASAPI, WDM; JACK on Windows/Linux/macOS. Graph routing "audio from anywhere to anywhere" — overkill for a linear mic chain but useful if you later split/monitor branches
- **Latency:** Driver/buffer dependent; graph adds modest overhead vs linear rack hosts
- **CPU:** Moderate; modular graph + embedded plugin UIs
- **Setup difficulty:** 4/5 for mic-only chain (build Audio Input → effect nodes → Audio Output targeting CABLE Input; save graph as template)
- **Win11 25H2:** v1.0.0 built for current Windows; CMake CI on Win/Mac/Linux; **108 open GitHub issues** — active but not enterprise polish
- **Maintenance:** Small team (Kushview); dev paused 2022–2023 per their download page; 1.0.0 release suggests renewed momentum
- **vs Cantabile for this project:**

| | Cantabile Lite | Element 1.0.0 |
|---|---|---|
| UI model | Linear song/rack, live-performance focused | Modular nodes / patchbay |
| VST3 + VST2 | Both | Both + CLAP |
| Mic chain setup | Straightforward effect rack | More clicks; graph mental model |
| Live stability rep | Stage musicians, "battle tested" | 1.0.0 new; graph-edge bugs reported in betas |
| Plugin crash isolation | Standard in-process | Out-of-process scan in betas; in-process at runtime |
| **Review verdict** | **First benchmark** | **Second benchmark** — worth hands-on if Cantabile + VB-CABLE works but you want CLAP/modular graphs or dislike Cantabile UX |

- **Watch out for:** Complexity tax for a serial voice chain; rnnoise is VST2 — confirm Element loads werman DLL cleanly; beta-era bugs (Audio Router mute, latency reporting during graph edits) may linger in edge cases

#### 12. Virtual Audio Cable (VAC, Eugene Muzychenko)

- **Type:** Paid virtual audio driver (not a VST host)
- **Role:** Replace VB-CABLE in Tier B setups when free cable glitches persist
- **Advantages over VB-CABLE:** RT Audio packet mode, clock correction, stream problem icons, configurable buffer sizes, 3 ms default timer period
- **Robustness verdict:** More tunable than VB-CABLE; still a virtual driver with same Windows-update exposure. Use only if Tier A/B with VB-Audio VAIO is already tuned and still glitches.

#### 13. Pedalboard3 (Project12x fork)

- **Type:** Open-source visual patch-bay VST3 host (fork of abandoned Pedalboard2 / JUCE 1.x)
- **License & cost:** Free (open source)
- **Latest:** Active development 2025–2026; "stability and polish" phase per README
- **VST2 / VST3:** **VST3 only** — rnnoise must be a VST3 build (or use VST2 elsewhere)
- **System-wide mic:** **Pedalboard3 + VB-CABLE** — Audio Input node → effect chain → Audio Output → CABLE Input
- **Robustness features:** Out-of-process plugin scanner with timeout; auto-blacklist on crash; glitch-free patch crossfade (Stage Mode) — same *class* of protection as DirectPipe
- **Latency:** Buffer-configurable; visual canvas adds modest UI overhead
- **Setup difficulty:** 3/5 — drag-cable graph; familiar if you've used modular synths
- **Win11 25H2:** Windows 64-bit standalone exe from GitHub Releases
- **vs Cantabile / Element:**

| | Pedalboard3 | Cantabile | Element |
|---|---|---|---|
| VST2 | No | Yes | Yes |
| UI | Patch canvas | Rack/song | Modular graph |
| Maturity | Young fork, polishing | Established | 1.0.0 Feb 2026 |
| **Review verdict** | **Third benchmark** if standardizing on VST3 only | First | Second |

- **Watch out for:** No VST2 — confirm rnnoise VST3 path; smaller community than Cantabile; not mic-specific (general live host)

#### 14. SAVIHost / VSTHost / MiniHost Modular (Hermann Seib ecosystem)

- **SAVIHost 1.43:** VST3 variant exists (`savihost3x64.zip`); loads **one** plugin per exe — impractical for a 5-plugin chain unless scripted
- **VSTHost 1.57:** Multi-plugin, vintage UI, VST3 support improved but not Cantabile-class
- **Robustness verdict:** Fine for single-effect tests; **wrong tool** for full TDR chain. Cantabile Lite is strictly better for multi-plugin live hosting.

#### 15. NVIDIA Broadcast (split-job fallback)

- Not a VST host, but relevant to robustness: if the goal is **stability over purity**, running Broadcast for denoise (RTX) + Wave Link for EQ/dynamics removes rnnoise VST fragility entirely. Hybrid Plan B+ already noted; worth elevating if rnnoise VST2 causes host-specific crashes.

### Architecture diagram — robust Tier A vs fragile Tier C

```mermaid
flowchart LR
  subgraph tierA ["Tier A — Integrated (preferred)"]
    Mic1[USB Mic] --> WL[Wave Link 3\nVST3 chain]
    WL --> VMic1[Wave Link Virtual Mix]
    VMic1 --> Apps1[Teams / Zoom / Discord]
  end

  subgraph tierB ["Tier B — Host + VB-CABLE (primary research)"]
    Mic2[USB Mic] --> Host[Cantabile / Element / Pedalboard3]
    Host --> VBC[VB-CABLE Input]
    VBC --> VMic2[CABLE Output]
    VMic2 --> Apps2[Teams / Zoom / Discord]
  end

  subgraph tierC ["Tier C — Chained (avoid)"]
    Mic3[USB Mic] --> Rep[Reaper VST chain]
    Rep --> VBC[VB-CABLE]
    VBC --> VM2[VoiceMeeter]
    VM2 --> VMic3[Another virtual out]
    VMic3 --> Apps3[Meeting apps]
  end
```

---

## VST host comparison — `host + VB-CABLE` pattern

| Host | Ver. (research date) | VST2 | VST3 | CLAP | Linear mic chain | Crash isolation | Maintenance | Hands-on priority |
|---|---|---|---|---|---|---|---|---|
| **Cantabile Lite** | 4.x | Yes | Yes | No | Excellent (purpose-built live FX) | In-process | Active (Topten) | **1** |
| **Element** | 1.0.0 (Feb 2026) | Yes | Yes | Yes | Good (more setup) | Scan OOP; runtime in-process | Small team, 1.0 renewed | **2** |
| **Pedalboard3** | 2026 active | No | Yes | No | Good (canvas) | OOP scan + blacklist | Fork, polishing | **3** |
| **DirectPipe** | 4.0.3 (Mar 2026) | Yes | Yes | No | Excellent (mic-native UI) | OOP scan + blacklist | Very new (Feb 2026) | **4** |
| **Reaper** | 7.x | Yes | Yes | Yes | Excellent (DAW) | In-process | Excellent (Cockos) | Reference only |
| **VSTHost** | 1.57 | Yes | Partial | No | Poor (vintage UI) | In-process | Hermann Seib, slow | Skip |
| **Wave Link 3** | 3.0 | Yes | Yes | No | N/A (integrated, no VB-CABLE) | Closed source | Elgato, active | Separate track |

---

## Open Questions

- **rnnoise VST3 on Win11 25H2:** does werman VST3 from v1.10 load and match VST2 quality in Cantabile / Wave Link? (VST3 exists in release; Windows testing is thinner than VST2+APO.)
- **Element 1.0.0:** does a minimal `Audio In → 5× VST → Audio Out (VB-CABLE)` graph run stable for 30+ min with TDR VST3 + rnnoise (VST3 or VST2)?
- **Pedalboard3:** full VST3 chain including rnnoise VST3 — PDC/latency reporting on Windows?
- Does VoiceMeeter's Insert ASIO driver still have known issues with the host crashing on first connect, or has the Dec 2025 update improved this?
- Is **DirectPipe** mature enough by 2026-Q2 to displace Wave Link 3? It's architecturally cleaner but unproven at scale.
- Are there current TDR-specific compatibility issues with any of these hosts? (Tokyo Dawn plugins are generally rock-solid VST3 — but worth a sanity check.)
- For 25H2 specifically, has VB-Audio published a compatibility statement post the April/May 2026 cumulative updates?
- **Wave Link 3 on M-Track Solo without Elgato hardware:** does the third-party mic path expose the same 48 kHz lock as Wave devices, or can Windows/Wave Link silently negotiate 96 kHz?
- **DirectPipe + full TDR chain:** does the out-of-process scanner handle 5 sequential TDR VST3 plugins without latency-reporting issues?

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
23. VoiceMeeter.com — Quick Tips: Stutters, Crackling Sound, Robot Voice: https://voicemeeter.com/quick-tips-stutters-crackling-sound-robot-voice/
24. VB-Audio Forums — Audio Choppy when using Virtual Cables (sample rate / latency tuning): https://forum.vb-audio.com/viewtopic.php?t=1563
25. VB-Audio Forums — Update Windows 11 24H2 (driver store / pnputil cleanup): https://forum.vb-audio.com/viewtopic.php?t=1928
26. Microsoft Q&A — Windows 11 24H2 Elgato Wave Link virtual audio devices not showing: https://learn.microsoft.com/en-us/answers/questions/5529586/windows-11-24h2-elgato-wave-link-virtual-audio-dev
27. Elgato — Wave Link 3.0 Software Overview (virtual mixes, VST3, no hardware required): https://www.elgato.com/uk/en/explorer/products/wave/wave-link-3-0-software-overview/
28. Virtual Audio Cable — Release history (RT Audio, buffer tuning): https://vac.muzychenko.net/en/history.htm
29. GitHub — kushview/element v1.0.0 release (Feb 2026): https://github.com/kushview/element/releases/tag/1.0.0
30. Kushview — Element v1.0.0 announcement: https://kushview.net/article/element-v1-0-0/
31. GitHub — Project12x/Pedalboard3 (VST3 host, crash-isolated scanner): https://github.com/Project12x/Pedalboard3
32. GitHub — LiveTrack-X/DirectPipe v4.0.3 release (Mar 2026): https://github.com/LiveTrack-X/DirectPipe/releases/latest
33. VB-Audio — VB-CABLE product page ("VB-CABLE Technology"): https://vb-audio.com/Cable/
34. VB-Audio — VB-CABLE reference manual (CABLE Input/Output routing): https://vb-audio.com/Cable/VBCABLE_ReferenceManual.pdf
