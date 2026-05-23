# Cantabile as VST Host Candidate — 2026-05-23

Scope: Cantabile is evaluated only as a candidate inside the **VST host + VB-CABLE** architecture:

`physical mic -> Cantabile VST chain -> CABLE Input -> CABLE Output recording device -> Discord / Teams / Zoom`

This report does not treat Cantabile as its own architecture. Cantabile is the host; VB-CABLE or a related virtual driver must expose the processed signal to meeting apps.

## Bottom line

Cantabile is a credible, actively maintained Windows VST host with strong live-performance roots, current VST2/VST3 support, visible meters, per-plugin bypass, routing diagrams, performance diagnostics, and command-line session loading. It is a good host candidate **if** the audio I/O path is solved cleanly.

The main risk is architectural: Cantabile's official audio-engine docs say ASIO provides full input/output, while WASAPI is **output-only** in Cantabile. That means a direct "Windows mic in, VB-CABLE out" setup is not just a normal WASAPI shared-device configuration. It likely needs an ASIO path such as the hardware ASIO driver plus an ASIO/WDM bridge, ASIO4ALL-style aggregation, Hi-Fi Cable + ASIO Bridge, VoiceMeeter Virtual ASIO, or another router. That extra glue may erode the simplicity advantage of the host + VB-CABLE architecture. [Cantabile Audio Engine Options](https://www.cantabilesoftware.com/guides/audioEngineOptions), [VB-CABLE product page](https://vb-audio.com/Cable/)

## Evidence type key

- **Fact**: official documentation, release notes, or vendor pages.
- **User report**: forum/community experience; useful but not controlled.
- **Assumption**: reasonable inference that still needs local testing.

## Official status and maintenance

**Fact.** Cantabile 4 is current. The 4300-series release notes show frequent 2025-2026 builds, including build 4343 on 2026-05-06, build 4337 improving handling for WASAPI devices that change ID when replugged, and build 4332 improving crash reporting so the crash reporter displays the module causing a crash. The 4300 line moved to .NET 8 and Visual Studio 2022, dropped Windows 7/8, and is Windows 10/11 64-bit only. [Release notes](https://www.cantabilesoftware.com/support/releasenotes), [Download page](https://www.cantabilesoftware.com/download/)

**Fact.** Cantabile 2 and 1.x are explicitly "no longer supported nor recommended." That is good maintenance hygiene: the project points users to the current line instead of leaving old builds as first-line options. [Download page](https://www.cantabilesoftware.com/download/)

**Assessment.** Maintenance looks strong for a niche Windows audio tool. The risk is not abandonment; the risk is whether the chosen virtual-audio I/O path is stable enough for daily meetings.

## Licensing and tier constraints

**Fact.** Cantabile Lite is free and officially supports real-time VST2/VST3 hosting, multicore processing, multichannel audio, touch-friendly UI, jBridge integration if installed, and saved configurations. [Cantabile Lite](https://www.cantabilesoftware.com/free-vst-host), [Edition comparison](https://www.cantabilesoftware.com/compare)

**Fact.** Solo costs USD 69 and Performer costs USD 199. The purchase includes one year of updates. After that, updates are USD 39/year for Solo and USD 99/year for Performer, but the subscription is only for updates; licensed builds keep running without renewal. [Purchase page](https://www.cantabilesoftware.com/purchase/), [Subscription model](https://www.cantabilesoftware.com/guides/subscriptions)

**Fact.** Relevant tier differences:

- Lite has the core VST host, routing, meters, multichannel audio, and saved configurations.
- Solo adds automatic recording, set lists, embedded racks, MIDI filters, and bindings.
- Performer adds rack/song states, Live Mode, shared racks, pre-loaded set lists, Web UI, network API, and Stream Deck integration. [Edition comparison](https://www.cantabilesoftware.com/compare)

**Assessment.** Lite appears sufficient for a single fixed mic chain if manual/plugin UI control is acceptable. Solo becomes relevant if we want built-in before/after recording. Performer is only justified if we want fast state-based A/B switching, a dedicated live display, remote control, or hardware/control-surface integration.

## Plugin support and processing quality

**Fact.** Cantabile officially hosts VST2 and VST3 instruments/effects in real time. VST3 hosting was introduced in build 3616 and marked stable starting with build 3680. The VST3 support notes say Cantabile can scan standard VST3 folders, marks whether a plugin is VST2 or VST3, and can upgrade some VST2 instances to VST3 when the plugin supports it. [VST3 support note](https://www.cantabilesoftware.com/blog/vst-3-support/), [Edition comparison](https://www.cantabilesoftware.com/compare)

**Fact.** Cantabile 4 build 4300 and later is 64-bit only. The download page says 64-bit Cantabile requires 64-bit audio drivers and 64-bit plugins; 32-bit plugins require jBridge if used from the 64-bit host. [Download page](https://www.cantabilesoftware.com/download/)

**Assumption.** The target chain should be tested first as:

`rnnoise VST3 or VST2 -> TDR Nova VST3 -> TDR Kotelnikov VST3 -> TDR Nova VST3 -> TDR Limiter 6 GE VST3`

Cantabile's mixed VST2/VST3 support should allow rnnoise VST2 if rnnoise VST3 has host-specific trouble. The DSP quality is determined mostly by the plugins, not Cantabile.

## Audio I/O and device behavior

**Fact.** Cantabile supports ASIO for full input/output and WASAPI for output only. The docs recommend the interface vendor's ASIO driver where available, ASIO4ALL if no reliable ASIO driver exists, and warn that most audio drivers take exclusive control for best latency/performance. [Audio Engine Options](https://www.cantabilesoftware.com/guides/audioEngineOptions)

**Fact.** VB-CABLE is a virtual Windows audio driver. Audio sent to **CABLE Input** as a playback device is forwarded to **CABLE Output** as a recording device. VB-Audio says it works with MME, KS, Direct-X, and WASAPI clients. [VB-CABLE product page](https://vb-audio.com/Cable/)

**Fact.** Cantabile maps songs to abstract audio ports, and each selected audio driver has its own port assignments. This is good for maintainability because a song can keep stable logical port names while the underlying driver mapping changes. [Configuring Audio Ports](https://www.cantabilesoftware.com/guides/configuringAudioPorts)

**User report.** In a Cantabile community thread about real-time microphone processing for gaming, a user asked why they saw no mic input in WASAPI. The reply was direct: "WASAPI is output only. You'll need to use ASIO to have input and output." The same thread suggests VoiceMeeter can bridge Cantabile through ASIO, but sometimes the Cantabile audio engine must be cycled if sync breaks and distorted sound appears. [Cantabile community thread](https://community.cantabilesoftware.com/t/in-real-time-microphone-processing-for-gaming/2710)

**User report.** VB-Audio forum users report that Cantabile with VoiceMeeter Insert can be picky on startup: sometimes the host must be restarted or the audio engine reset until it syncs cleanly; once synced, users report it can be stable. This report is specifically about VoiceMeeter Insert, not plain VB-CABLE, but it matters because it shows how extra ASIO/WDM glue can become the daily weak point. [VB-Audio forum: VoiceMeeter Insert super picky](https://forum.vb-audio.com/viewtopic.php?t=825)

**Assessment.** Device behavior is the largest open issue. For meetings, the desired endpoint behavior is simple: meeting apps see only `CABLE Output` as a normal microphone. Cantabile can supply the processing, and VB-CABLE can expose the endpoint, but the input/output bridge inside Cantabile must be proven locally.

## Daily operability

**Fact.** Cantabile supports opening a `.cantabileSong` or `.cantabileSetList` from the command line. It also supports `/config`, `/state`, `/headless`, `/minimized`, `/maximized`, `/driver`, and `/dontstartengine[:milliseconds]`. The docs note that if Cantabile is already running, most command-line commands are ignored and the existing window is activated. [Command line options](https://www.cantabilesoftware.com/guides/commandLineOptions)

**Fact.** The main window shows an audio-engine power button; glowing green indicates the engine is running. [Main window controls](https://www.cantabilesoftware.com/guides/mainWindowControls)

**Assumption.** A practical daily startup shortcut can launch something like:

`Cantabile.exe "Mic Chain.cantabileSong" /config:"MicStack" /minimized /headless`

This should auto-load the right chain, but Windows login startup timing, driver readiness, VB-CABLE readiness, and ASIO-device availability still need local validation.

**Assessment.** Cantabile has enough command-line surface for auto-start and auto-load. It does not by itself guarantee device restoration if an ASIO wrapper or virtual driver starts late.

## Monitoring, meters, bypass, and A/B workflow

**Fact.** Cantabile's main UI includes audio input meters, audio output meters, per-route meters, plugin output meters, plugin run/suspend indicators, per-plugin bypass mode, gain, wet/dry, balance, and fade controls. Bypass passes input audio directly to output, equivalent to fully dry wet/dry. [Main window controls](https://www.cantabilesoftware.com/guides/mainWindowControls)

**Fact.** The Monitor Panel displays audio and MIDI activity for active ports and key performance metrics: Time Load, Cantabile CPU load, system CPU load, page faults, memory, working set, running/loaded racks, audio driver name/type, buffer size, sample rate, version, and build number. [Monitor Panel](https://www.cantabilesoftware.com/guides/monitorPanel)

**Fact.** The Performance Profiler records recent audio-engine processing history, marks red bars where time load exceeded 100%, shows when the engine stopped, and can break down work by operation/plugin over the selected interval. [Performance Profiler](https://www.cantabilesoftware.com/guides/profiler)

**Fact.** Diagnostic options include log files, a console logger, verbose logging, VST MIDI logging, crash dumps, recovery after unclean shutdown, and an ASIO reset-request workaround. Some diagnostic options can affect performance and should be disabled after troubleshooting. [Diagnostic Options](https://www.cantabilesoftware.com/guides/diagnosticOptions)

**Assessment.** Failure visibility is much better than minimal VST hosts. A user can see whether the engine is on, whether audio reaches the input/output ports, whether plugins are running, whether a plugin is bypassed, and whether time load is too high. The weak point is still outside Cantabile: meeting apps will only see the virtual cable, so the user needs a pre-call ritual that checks `CABLE Output` level in Windows or the meeting app.

For tuning, Lite supports per-plugin bypass and wet/dry, which is enough for local before/after checks. Performer states would make structured A/B testing much cleaner, but they are not essential for a single fixed chain.

## Latency and footprint

**Fact.** Cantabile recommends 44.1 kHz and 256-sample buffers for live performance as a balance between latency and dropout headroom. Higher buffers reduce dropout risk at the cost of latency. Double buffering can help poor drivers but effectively doubles buffer latency. [Audio Engine Options](https://www.cantabilesoftware.com/guides/audioEngineOptions)

**Fact.** The download page says hard disk space is about 8 MB, while CPU and memory depend on the plugins. [Download page](https://www.cantabilesoftware.com/download/)

**Fact.** Cantabile exposes "Time Load" rather than relying only on generic CPU utilization. Time Load measures how much of the audio buffer cycle is consumed by processing and is the better indicator for dropouts. [Understanding performance metrics](https://www.cantabilesoftware.com/guides/understandingPerformanceMetrics)

**User report.** A Cantabile community thread involving VoiceMeeter Potato and MOTU ASIO describes startup buffer-underrun/glitch behavior. A community reply recommends matching sample rates and cycling Cantabile's power button until the programs sync. [Buffer underrun thread](https://community.cantabilesoftware.com/t/buffer-underrun-issues/6524)

**User report.** Older third-party reviews and forum comments often describe Cantabile Lite as stable and light, including successful use on low-end systems. These reports are dated and mostly about instrument hosting, but they support Cantabile's reputation as a lightweight live host. [Cakewalk forum](http://forum.cakewalk.com/Anyone-have-any-experience-with-Cantabile-m3198241.aspx), [Audiofanzine user reviews](https://en.audiofanzine.com/virtual-rack-host-for-plug-in/topten-software/Cantabile-2-0-Lite-Freeware/user_reviews/0/)

**Assessment.** Cantabile itself is likely low footprint. The total stack footprint and latency depend on the bridge:

- Best case: one stable ASIO path into Cantabile and one reliable virtual-cable output, with a 256-sample-ish buffer.
- Worse case: ASIO4ALL or VoiceMeeter/ASIO Bridge aggregation adds buffers, sync issues, and startup order sensitivity.

For calls, the target is "feels normal in conversation," not live vocal monitoring. A few tens of milliseconds may be acceptable; instability, crackle, or occasional robotic audio is not.

## Community proof

**Fact.** Cantabile has an official Discourse community with long-running support discussions, official documentation, and frequent release notes. [Cantabile Community](https://community.cantabilesoftware.com/), [Release notes](https://www.cantabilesoftware.com/support/releasenotes)

**User report.** Community posts show Cantabile being used with VoiceMeeter, OBS, Band-in-a-Box, game/streaming setups, and live VST rigs. They also show recurring troubleshooting around sample rates, ASIO routing, and sync. [ASIO input/output thread](https://community.cantabilesoftware.com/t/asio-input-output-problem/993?page=3), [microphone processing thread](https://community.cantabilesoftware.com/t/in-real-time-microphone-processing-for-gaming/2710)

**Assessment.** Community proof is strong for "Cantabile is a serious Windows live VST host." Community proof is weaker for "Cantabile + plain VB-CABLE is a simple daily virtual microphone stack." Many real-world voice-routing examples drift toward VoiceMeeter or other routing tools, which changes the architecture cost.

## Selection criteria assessment

- **Stability and maintainability:** high for Cantabile itself; medium for the full host + cable stack until the ASIO/WDM bridge is proven.
- **Daily operability:** medium. Command-line session loading and minimized/headless startup are good; device readiness and bridge sync remain practical risks.
- **Failure visibility:** high inside Cantabile. Engine state, meters, bypass indicators, monitor panel, profiler, logs, and crash dumps are all available.
- **Low footprint:** likely high for Cantabile; unknown for the complete stack with ASIO aggregation or bridge software.
- **Community proof:** high for live VST hosting; medium for daily meeting-mic use through VB-CABLE.
- **Call latency:** probably acceptable if buffers are moderate and the bridge is stable; unknown until local test.
- **Tuning workflow:** good in Lite for manual bypass/wet-dry/meter-based tuning; better in Solo/Performer if recording, bindings, or states matter.
- **Device behavior:** medium-low until tested. Meeting apps will see VB-CABLE normally, but Cantabile needs an input-capable ASIO path and may hold devices exclusively.
- **Processing quality:** high, assuming the chosen VST chain loads correctly. Cantabile is not the quality bottleneck.
- **Plugin flexibility:** high. VST2 and VST3 are supported; mixed-format chains should be possible.

## Recommended bench test

1. Install Cantabile Lite and VB-CABLE.
2. Confirm whether the M-Audio M-Track Solo ASIO driver exposes both the physical mic input and any usable output path that can feed a Windows virtual cable. If not, test ASIO4ALL aggregation or Hi-Fi Cable/ASIO Bridge explicitly.
3. Build one `.cantabileSong` with logical ports:
   - `Mic In` -> rnnoise -> Nova -> Kotelnikov -> Nova -> Limiter 6 GE -> `Processed Mic Out`
4. Route `Processed Mic Out` to `CABLE Input`; set Discord/Teams/Zoom input to `CABLE Output`.
5. Reboot and test a startup shortcut that opens the song minimized/headless.
6. Before a call, verify:
   - Cantabile power button is green.
   - Cantabile input and output meters move.
   - `CABLE Output` meter moves in Windows or the meeting app.
   - Bypass one obvious stage and confirm audible/visible change.
7. Run a 30-minute call-like test at 48 kHz. Watch Cantabile Time Load, dropouts, device changes, and whether the meeting app ever receives crackle/robotic audio.

## Sources

- Cantabile home page: https://www.cantabilesoftware.com/
- Cantabile Lite page: https://www.cantabilesoftware.com/free-vst-host
- Cantabile edition comparison: https://www.cantabilesoftware.com/compare
- Cantabile download/system requirements: https://www.cantabilesoftware.com/download/
- Cantabile 4300 release notes: https://www.cantabilesoftware.com/support/releasenotes
- Cantabile VST3 support note: https://www.cantabilesoftware.com/blog/vst-3-support/
- Cantabile audio engine options: https://www.cantabilesoftware.com/guides/audioEngineOptions
- Cantabile command-line options: https://www.cantabilesoftware.com/guides/commandLineOptions
- Cantabile main window controls: https://www.cantabilesoftware.com/guides/mainWindowControls
- Cantabile audio ports: https://www.cantabilesoftware.com/guides/configuringAudioPorts
- Cantabile Monitor Panel: https://www.cantabilesoftware.com/guides/monitorPanel
- Cantabile Performance Profiler: https://www.cantabilesoftware.com/guides/profiler
- Cantabile Diagnostic Options: https://www.cantabilesoftware.com/guides/diagnosticOptions
- Cantabile subscription model: https://www.cantabilesoftware.com/guides/subscriptions
- Cantabile purchase page: https://www.cantabilesoftware.com/purchase/
- VB-CABLE product page: https://vb-audio.com/Cable/
- Cantabile community: microphone processing with WASAPI/ASIO: https://community.cantabilesoftware.com/t/in-real-time-microphone-processing-for-gaming/2710
- Cantabile community: buffer underrun issues with VoiceMeeter: https://community.cantabilesoftware.com/t/buffer-underrun-issues/6524
- Cantabile community: ASIO input/output routing discussion: https://community.cantabilesoftware.com/t/asio-input-output-problem/993?page=3
- VB-Audio forum: VoiceMeeter Insert picky with Cantabile: https://forum.vb-audio.com/viewtopic.php?t=825
- VB-Audio forum: VB-CABLE latency notes: http://forum.vb-audio.com/viewtopic.php?p=476
- Cakewalk forum user reports: http://forum.cakewalk.com/Anyone-have-any-experience-with-Cantabile-m3198241.aspx
- Audiofanzine user reviews: https://en.audiofanzine.com/virtual-rack-host-for-plug-in/topten-software/Cantabile-2-0-Lite-Freeware/user_reviews/0/

## Fit for our use case

Cantabile is a strong **host** candidate but not yet a proven **daily stack** candidate. It fits the desired VST chain well: active maintenance, VST2/VST3 support, good meters, visible bypass/run state, performance diagnostics, command-line session loading, and a free Lite tier that likely covers a fixed mic chain.

The deciding issue is routing. Because Cantabile's WASAPI support is output-only, the simple architecture is only simple if we can create a stable ASIO route from the M-Track Solo mic into Cantabile and from Cantabile into VB-CABLE without adding fragile glue. If that requires VoiceMeeter or another router, Cantabile may still be useful, but the architecture shifts toward a virtual mixer/bridge stack rather than clean VST host + VB-CABLE.

Provisional rating: **worth benching, not yet the default**. Test Cantabile Lite first because it has the core host features for free. Upgrade only if local testing proves the stack stable and we need Solo recording or Performer states/remote control for daily A/B and monitoring.

## Open questions

- Can the local M-Track Solo + Windows 11 setup expose a reliable ASIO input path to Cantabile while also letting Cantabile output to VB-CABLE?
- Does ASIO4ALL aggregate the M-Track input and VB-CABLE output stably at 48 kHz without crackle, drift, or exclusive-device conflicts?
- Does Hi-Fi Cable + ASIO Bridge solve the routing more cleanly than plain VB-CABLE, or does it add too much complexity for daily calls?
- Does the rnnoise build we choose behave better as VST3 or VST2 inside Cantabile?
- After reboot/login, does the Cantabile shortcut load the right song, start the engine, find all devices, and feed `CABLE Output` without manual intervention?
- Is Lite enough for day-to-day tuning, or do we need Solo recording or Performer states for practical A/B checks?
- What is the real call latency with the full chain and the chosen bridge at 48 kHz?
