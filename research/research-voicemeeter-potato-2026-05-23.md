# VoiceMeeter Potato as a Virtual Mixer Stack - 2026-05-23

Research target: choose a daily Windows microphone stack that can process a voice chain and expose the result to meeting apps. This report covers **VoiceMeeter Potato** as the virtual mixer architecture: mic into Potato, processing/routing inside Potato, and meeting apps selecting a VoiceMeeter virtual recording device.

## TL;DR

VoiceMeeter Potato is a mature and actively maintained virtual mixer, not a native VST host. It can expose a processed mic to Zoom, Teams, Discord, OBS, and similar apps through its VAIO virtual recording devices, and its built-in DSP is enough for basic voice shaping: gate, compressor, denoiser, parametric EQ, C5 multiband compressor/limiter, bus EQ, and output limiting. Official current release material lists Potato 3.1.2.2 as a Dec 2025 package supporting Windows XP through Windows 11, including ARM64, with 5 physical inputs, 3 virtual inputs, 5 physical outputs, and 3 virtual outputs ([VB-Audio Potato page](https://vb-audio.com/Voicemeeter/potato.htm)).

For this project's target chain, Potato alone is weaker than a VST host stack because it cannot load rnnoise, TDR Nova, TDR Kotelnikov, or TDR Limiter directly. It can be paired with a DAW or VST host through the VoiceMeeter Insert ASIO driver, but that changes the architecture into "external host plus mixer" and adds setup and failure points ([Insert Driver guide](https://voicemeeter.com/user-guide-connect-audio-apps-to-the-voicemeeter-insert-driver/)).

The best role for Potato is a fallback or advanced-routing option when we need multi-source mixing. It is not the cleanest daily mic-processing stack if the core requirement is a stable, simple, VST-quality voice chain into meeting apps.

## Architecture

**Fact:** Potato is a PC-core virtual mixing console with virtual audio devices. Windows apps see its VAIO outputs as recording devices, so a meeting app can select "Voicemeeter Out B1/B2/B3" as a microphone-like input. Potato provides three virtual input strips and three virtual output busses without optional VAIO extensions ([Virtual I/O guide](https://voicemeeter.com/quick-tips-voicemeeter-virtual-inputs-and-outputs-windows-10-and-up/)).

**Fact:** Output A1 is the clocking anchor. The main output device selected as A1 determines the main sample rate and buffer size, and Potato's virtual ASIO configuration follows A1. VB-Audio recommends ASIO first, then WDM or KS, for best latency and stability ([latency guide](https://voicemeeter.com/how-to-optimize-your-latency-in-voicemeeter/); [Potato manual PDF](https://vb-audio.com/Voicemeeter/VoicemeeterPotato_UserManual.pdf)).

**Fact:** Potato does not host VST plugins natively. External plugins require another ASIO application, DAW, or VST host connected through the VoiceMeeter Insert Driver. The guide states that the Insert Driver replaces the selected input signal with the audio returning from the external ASIO app; the "i" indicator controls that return per strip ([Insert Driver guide](https://voicemeeter.com/user-guide-connect-audio-apps-to-the-voicemeeter-insert-driver/)).

**Assumption for this report:** The daily use case is one physical mic, one processed virtual mic for calls, and minimal extra routing. If the user also needs game, browser, music, stream, and chat mixing, Potato's value rises substantially.

## Built-in DSP

**Fact:** Potato's hardware input strips include simplified compressor, gate, and denoiser controls. The manual says the compressor uses auto make-up gain, the denoiser can reduce the noise floor from 0 to 10, and non-zero denoiser settings add latency to that strip ([Potato manual PDF](https://vb-audio.com/Voicemeeter/VoicemeeterPotato_UserManual.pdf)).

**Fact:** Right-clicking the compressor or gate opens detailed parameters: compressor input gain, ratio, threshold, attack, release, knee, output gain, and auto make-up; gate threshold, damping, sidechain band-pass, attack, hold, and release ([Potato manual PDF](https://vb-audio.com/Voicemeeter/VoicemeeterPotato_UserManual.pdf)).

**Fact:** Potato adds a 6-band full parametric stereo EQ on every hardware input and a 6-cell master parametric EQ on each bus. The product page also lists strip limiting and bus limiting/peak removal ([VB-Audio Potato page](https://vb-audio.com/Voicemeeter/potato.htm)).

**Fact:** Potato includes C5, a 5-band multiband compressor/limiter. VB-Audio describes C5 as a multiband compressor for "radio voice" style processing; each band has compressor controls and an integrated limiter. C5 is routed as an aux send/return, so using it as a full insert requires turning off direct bus assignment for that strip to avoid mixing compressed and dry copies ([C5 guide](https://voicemeeter.com/c5-a-professional-multiband-compressor-for-potato/)).

**Assessment:** The built-in DSP can stand alone for coarse meeting-voice work: noise floor reduction, gating, compression, EQ, and output limiting. It is not a replacement for a tuned rnnoise plus TDR chain. It lacks native VST processing, a dedicated de-esser, dynamic EQ comparable to Nova, and a normal insert-chain workflow for the full mic path.

## Routing Model

**Fact:** A simple call path is:

`Mic hardware input -> strip DSP/EQ/C5 routing -> bus B1/B2/B3 -> VoiceMeeter virtual output -> meeting app mic selection`

**Fact:** If an external VST host is used, the path becomes:

`Mic hardware input -> VoiceMeeter Insert ASIO send -> external host/DAW -> Insert ASIO return -> strip/bus routing -> VoiceMeeter virtual output -> meeting app`

The Insert Driver supports all Potato input strips across up to 34 channels, but only a single Insert ASIO client. The Insert Driver does not appear in Windows Sound settings because it is for ASIO applications only ([Insert Driver guide](https://voicemeeter.com/user-guide-connect-audio-apps-to-the-voicemeeter-insert-driver/)).

**User-report implication:** The routing model is powerful but easy to misconfigure. The Insert return replaces the strip signal; if the external host is closed, misrouted, or not returning audio, the mic can disappear even though the original hardware input is still selected.

## Auto-start and Daily Operability

**Fact:** Potato has menu options for System Tray, Run at Startup, Show App on Startup, and startup preset/scene behavior. The manual says current settings are stored in `Documents\Voicemeeter` XML files, with "today" and "yesterday" copies; each VoiceMeeter version also has a 64-entry preset scene list ([Potato manual PDF](https://vb-audio.com/Voicemeeter/VoicemeeterPotato_UserManual.pdf)).

**Fact:** VoiceMeeter can be launched with a predefined configuration file and can restart its audio engine from the command line with `Voicemeeter.exe -R` or `-r`. The manual frames this as useful after replugging a known USB headset or device ([Potato manual PDF](https://vb-audio.com/Voicemeeter/VoicemeeterPotato_UserManual.pdf)).

**Fact:** If Windows default playback or recording devices point to VoiceMeeter, VoiceMeeter must be running. The manual compares it to a physical mixing console: if the console is off, the system may have no sound ([Potato manual PDF](https://vb-audio.com/Voicemeeter/VoicemeeterPotato_UserManual.pdf)).

**Assessment:** Daily operability is acceptable for a user willing to treat Potato as always-on infrastructure. It is less appliance-like than Wave Link or a direct host-plus-cable stack because the whole Windows audio graph can depend on a running mixer, a correct A1 device, and preserved routing state.

## Failure Visibility

**Fact:** Potato exposes live meters, bus routing buttons, insert indicators, and system settings that show sample rate, buffer size, channel count, bit depth, and WDM shared/exclusive status. The manual says a stopped audio stream can appear as "no more sound, no meter display" and can be fixed by restarting the audio engine or reselecting a device ([Potato manual PDF](https://vb-audio.com/Voicemeeter/VoicemeeterPotato_UserManual.pdf)).

**Fact:** The VAIO Control Panel can show statistics in red when latency is too small for the current stream. VAIO latency is stored and recalled on each audio-engine start ([Potato manual PDF](https://vb-audio.com/Voicemeeter/VoicemeeterPotato_UserManual.pdf)).

**Fact:** The Dec 2025 release notes say warning messages are no longer displayed in auto-restart mode because repeated audio-engine restart attempts could show multiple warning dialogs ([Dec 2025 update notes](https://voicemeeter.com/voicemeeter-updates-december-2025/)).

**Assessment:** Failure visibility is better than invisible kernel APO processing because the mixer has meters and device status. It is still not ideal before a call: a meeting app may show input activity from the wrong bus, an Insert return can silently replace the mic with silence, and auto-restart behavior can hide repeated restart attempts.

## Footprint

**Fact:** VB-Audio lists Potato's minimum PC configuration as Celeron/Duo Core 1.8 GHz, 512 MB RAM, and less than 100 MB disk, while the Dec 2025 ZIP package is 71.6 MB ([VB-Audio Potato page](https://vb-audio.com/Voicemeeter/potato.htm)).

**Fact:** Built-in DSP cost should be low on a modern PC, but denoiser settings add latency on the strip, and smaller buffers increase CPU pressure. VB-Audio recommends avoiding unnecessary background work for low latency and warns that smaller buffers trade stability for latency ([latency guide](https://voicemeeter.com/how-to-optimize-your-latency-in-voicemeeter/)).

**Assumption:** For one mic strip, one virtual output, and modest built-in DSP, Potato's footprint should be acceptable. The footprint becomes less attractive if we add an external VST host for rnnoise and TDR, because then Potato is no longer the only always-on audio process.

## VAIO Stability and Device Behavior

**Fact:** The Dec 2025 update reworked VAIO driver clocking and synchronization so VAIOs can strictly sync to the VoiceMeeter main stream through a VAIO sync option. VB-Audio calls this "even more stable with hard sync" ([Dec 2025 update notes](https://voicemeeter.com/voicemeeter-updates-december-2025/)).

**Fact:** VAIO latency should be at least three times the buffer size used by VoiceMeeter's engine and connected applications. VB-Audio says 7168 samples is expected to work, while lower values such as 3072 can reduce latency but may be less stable ([Potato manual PDF](https://vb-audio.com/Voicemeeter/VoicemeeterPotato_UserManual.pdf)).

**Fact:** Official troubleshooting says crackles, dropouts, stutters, and robot voice can happen immediately or after hours. It points users to restart the audio engine, choose the best A1 device, avoid selecting the same audio device twice, check with the integrated recorder, adjust VAIO internal latency, raise `audiodg.exe` priority, or reinstall drivers ([stutter troubleshooting](https://voicemeeter.com/quick-tips-stutters-crackling-sound-robot-voice/)).

**Forum/user reports:** VB-Audio forum threads include users reporting Zoom/VoIP crackling that returns after restarting the engine, Windows 11 systems where WDM faded into crackling until ASIO4ALL was used, and setups that require manual restart after devices appear or disappear. VB-Audio support generally treats these as configuration, driver, buffer, or device-availability problems rather than core VoiceMeeter defects ([stutter forum](https://forum.vb-audio.com/viewtopic.php?t=451), [auto-restart/device forum](https://forum.vb-audio.com/viewtopic.php?t=1819), [wake-from-sleep forum](https://forum.vb-audio.com/viewtopic.php?t=488)).

**Security/maintenance fact:** A 2026 CVE lists VoiceMeeter Potato versions ending in 3.1.1.9 and earlier as affected by a local denial-of-service driver crash; the recommended action is to upgrade to latest releases. This argues against installing stale builds and in favor of 3.1.2.2 or newer ([CVE-2026-23762](https://app.opencve.io/cve/CVE-2026-23762)).

**Assessment:** VAIO stability appears actively maintained, and the 2025 hard-sync update is directly relevant. Still, the official troubleshooting burden is real: stable daily use depends on sample-rate discipline, buffer sizing, a stable A1 device, correct driver installation, and avoiding device conflicts.

## Latency

**Fact:** VB-Audio says a 256-sample buffer at 44.1 or 48 kHz is about 5 ms and is basically the lowest reliable Windows target; below 256 samples, dropout and distortion risk rises. It usually recommends ASIO around 256 samples, WDM/KS if no ASIO is available, and 512 samples as a stable default ([latency guide](https://voicemeeter.com/how-to-optimize-your-latency-in-voicemeeter/)).

**Fact:** The manual says WDM and KS buffering can go down to 256 samples, default WDM is 512 samples, virtual ASIO adds a single buffer to global latency, and reducing virtual I/O latency can produce discontinued or non-working streams in some cases ([Potato manual PDF](https://vb-audio.com/Voicemeeter/VoicemeeterPotato_UserManual.pdf)).

**Assessment:** Call latency should be acceptable at stable settings. It will not be as direct as a kernel APO. With an external Insert VST host, the path adds more buffering and more places where latency compensation or host settings can matter. For meetings, this is probably fine; for live sidetone monitoring, it needs hands-on testing.

## Tuning Workflow

**Fact:** Potato has visible input and bus meters, per-strip mute/solo, EQ dialogs, compressor/gate detail views, C5 meters, C5 A/B comparison, integrated recorder/player, and monitor-on-select options. VB-Audio explicitly recommends using the integrated recorder/player in Banana/Potato to test that the main stream is stable ([stutter troubleshooting](https://voicemeeter.com/quick-tips-stutters-crackling-sound-robot-voice/)).

**Assessment:** Tuning built-in DSP is workable but mixer-oriented. The UI is dense, C5 routing is not intuitive for a simple mic insert, and comparing against a dry mic requires careful routing to avoid double signals. A dedicated VST host is clearer for a linear chain with per-stage bypass.

## Selection Criteria

- **Stability and maintainability:** Good current maintenance signal: Dec 2025 release, Windows 11 support, VAIO hard-sync update, active official forum. Risk remains in virtual driver/configuration complexity and older-driver CVE exposure.
- **Daily operability:** Good if always-on and pinned to startup. We must validate reboot, sleep/wake, USB replug, and meeting-app device persistence.
- **Failure visibility:** Medium. Meters and status dialogs help; Insert returns and auto-restart behavior can still fail in ways a call app may not explain.
- **Low footprint:** Good for built-in DSP alone. Medium if paired with an external host, because then Potato is extra routing infrastructure.
- **Community proof:** Strong. VoiceMeeter is widely used by streamers, VoIP users, and audio-routing hobbyists; official docs and forums are active.
- **Call latency:** Likely acceptable at 48 kHz and stable 256-512 sample buffers. Lower-latency tuning increases dropout risk.
- **Tuning workflow:** Medium. Powerful, but not as clean as a linear VST rack.
- **Device behavior:** Medium. It behaves like normal Windows recording devices, but using it as default audio means the mixer must be running and configured.
- **Processing quality:** Medium for built-in voice cleanup; good enough for gate/EQ/compression, not equivalent to rnnoise plus TDR.
- **Plugin flexibility:** Low for Potato alone. External Insert allows plugins only through another ASIO application.

## Facts, reports, and assumptions

**Facts from official sources:** Potato 3.1.2.2 is current Dec 2025 software; it supports Windows 11; it exposes VAIO virtual devices; it includes built-in compressor, gate, denoiser, parametric EQ, C5, bus EQ, and limiters; it can run at startup; it stores settings; it supports command-line restart and config load; it does not present the Insert Driver in Windows Sound settings.

**Forum/user reports:** Crackling/stuttering can occur after minutes or hours, often fixed temporarily by restarting the audio engine or changing driver/buffer choices. Sleep/wake, USB device availability, Bluetooth/VR devices, Zoom/Discord, and Windows update changes appear repeatedly in support threads.

**Assumptions to validate locally:** M-Track Solo's driver is stable as A1 or as a hardware input; 48 kHz across Windows, Potato, and meeting apps will be accepted; built-in denoiser is acceptable on the XM8500; the user does not need a full TDR/rnnoise chain if choosing Potato standalone.

## Fit for our use case

VoiceMeeter Potato is a credible virtual mixer stack when routing is the main problem. It can produce a system-visible processed mic without VB-CABLE, it is maintained, and it has enough built-in DSP to create a basic meeting voice chain. The practical daily path would be: run Potato at startup, keep the M-Track Solo and VoiceMeeter VAIOs at 48 kHz, route the mic strip to B1, select `Voicemeeter Out B1` in meeting apps, and keep a visible meter/recorder check before calls.

It is not the best first choice for this project's preferred voice chain. Potato alone cannot host VSTs, and using Insert ASIO with Cantabile, Reaper, or another host makes the setup more complex than a direct VST-host-plus-VB-CABLE architecture. Its built-in DSP may be acceptable for calls, but it is a compromise if we already know we want rnnoise and TDR-style processing.

Recommendation: keep Potato as a **secondary candidate** for cases where multi-source mixing matters. Do not choose it as the primary daily mic chain unless the built-in DSP proves good enough in a short bench test and the user accepts mixer-style operation.

## Open questions

- Does the M-Track Solo work more reliably as Potato's A1 clock source, or should A1 be a stable playback device while the M-Track is only a hardware input?
- How does Potato's built-in denoiser sound on the XM8500 compared with rnnoise in the same room?
- After reboot and sleep/wake, do `Voicemeeter Out B1` and the selected hardware input persist correctly in Teams, Zoom, Discord, and Windows Sound settings?
- Does VAIO hard sync in 3.1.2.2 eliminate the stutter/crackle class of issues on this PC at 48 kHz and 512-sample WDM or ASIO buffering?
- Is the C5 routing too awkward for a one-mic daily setup, or can a saved preset make it safe enough?
- If external VSTs are still required, is there any reason to keep Potato in the chain instead of using a simpler VST host plus VB-CABLE path?
