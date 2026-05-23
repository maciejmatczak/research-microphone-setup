# Element as a VST host candidate - 2026-05-23

Research for the **VST host + VB-CABLE** architecture. Element is evaluated here only as the standalone host that would run the voice-processing chain and send the processed signal to VB-CABLE, which meeting apps would then see as a normal Windows recording device.

## Bottom line

Element is modern, flexible, actively maintained, and unusually broad in plugin-format support for a lightweight modular host. It reached **v1.0.0 on 2026-02-12**, with Windows builds, CLAP support, WinSparkle update support, reusable graphs, subgraphs, plugin UI embedding, JACK support, and an explicit push to stabilize the long-running pre-1.0 codebase.[^release][^v1]

For this microphone use case, the concern is not processing capability. Element can host the chain. The concern is **daily Windows reliability**: a current GitHub issue reports Element 0.46.6 failing to open Windows audio / VB-CABLE inputs and crashing when switching protocols, and post-1.0 reports still show plugin-scanner fragility around VST3/AU/CLAP validation.[^win-audio][^scan-1069][^scan-1024] Element looks promising as a flexible experimental host, but it is weaker than a mature live host if the main requirement is "start Windows, join call, processed mic just works."

## Scope and architecture fit

This report assumes the shared architecture is:

1. Hardware mic/interface -> Element standalone input.
2. Element graph runs the voice chain.
3. Element output -> VB-CABLE input.
4. Meeting apps select VB-CABLE output as microphone.

That means Element is responsible for plugin hosting, audio-device selection, graph/session restoration, and monitoring/bypass while tuning. VB-CABLE remains responsible for exposing the processed stream to Teams/Zoom/Discord. Element does **not** replace the virtual-device layer.

## Facts from official sources

- Element is a modular audio plugin host for Linux, macOS, and Windows. Official pages describe it as a standalone app and DAW plugin that routes audio/MIDI between nodes and creates reusable instruments/effect graphs.[^product][^manual-intro]
- Current Element 1.x Windows compatibility is listed as **VST/VST3/LV2/CLAP** on the product page; the repository README similarly lists Windows support for **VST/VST3/LV2/CLAP**.[^product][^repo]
- Element v1.0.0 was published on GitHub on **2026-02-12**. The Windows installer asset was `element-1.0.0-win64.exe`, about **38 MB**, with thousands of downloads at time of research.[^release]
- The v1.0.0 release notes include CLAP host work, Windows WinSparkle updater work, async file chooser fixes, session-save prompt fixes, script reload crash fixes, plugin parameter sync fixes, and a working build/test workflow across Mac/PC/Linux.[^release]
- The official v1.0 announcement says the release "moves beyond its long beta history" and establishes a more stable foundation, but that is vendor/project positioning, not independent proof.[^v1]
- Preferences include **Open last used Session**, **Ask to save sessions on exit**, **Default new Session**, **Show system tray**, **Scan plugins at startup**, and update-channel settings.[^prefs]
- The plugin manager supports scanning plugin formats and configuring VST/VST3 paths.[^plugin-manager]
- The UI supports automatic connection gestures when dropping plugins into graphs, graph switching, MIDI program changes, subgraphs, placeholder nodes, plugin UI embedding, and OSC commands for graph open/save and UI views.[^auto-connect][^graph-options][^osc][^product]

## v1.x maturity and maintenance

**Facts:** Element is not abandonware. It has a 2026 v1.0.0 release, a public GitHub repository, public issues, build/test automation work in the release notes, and an active commercial/update-channel story around 1.x.[^release][^download] GitHub search/indexing showed roughly 1.5k stars, 17 releases, 20 contributors, and recent 2026 repository activity.[^repo]

**User/project reports:** The maintainer responds in issue threads and triages reports. Issue #1069, opened after 1.0.0, is assigned to the maintainer and marked for a 1.0.x patch release after users reported widespread VST3/AU scan failures.[^scan-1069] Issue #819 shows direct maintainer engagement on a high-CPU report, but it was closed as not reproducible.[^cpu-819]

**Assumption:** v1.0.0 is best treated as "newly stabilized" rather than "battle-hardened." The long pre-1.0 history is a positive for code maturity, but the first stable major release still has fresh scanner and platform reports. For a daily mic chain, this matters more than it would for occasional studio experimentation.

## Plugin format support

Element is one of the strongest candidates on paper for plugin flexibility:

- **VST2 / VST**: supported on Windows according to product/repository compatibility listings.[^product][^repo]
- **VST3**: supported and central to current Element positioning.[^product][^manual-intro]
- **CLAP**: listed for Windows in 1.x compatibility, and v1.0.0 release notes call out initial CLAP host support and CLAP time-to-plugin work.[^product][^release]
- **LV2**: listed for Windows, though less relevant for this mic chain.[^product]
- **AU**: macOS only.

For our likely chain, VST3 support helps with TDR plugins. VST2 support matters if rnnoise is easier or more reliable as a VST2 DLL. CLAP is a future-proofing bonus, not a requirement.

## Graph templates and auto-load behavior

**Facts:** Element officially supports reusable effect graphs, subgraphs, preloaded plugin graphs, and a **Default new Session** preference.[^product][^prefs] It can open the last used session at startup, and it can automatically save the current session if "Ask to save sessions on exit" is disabled.[^prefs] Sessions and graphs are documented as shareable between standalone and plugin versions.[^manual-intro]

**What I did not find:** I did not find a documented Windows command-line flag such as `Element.exe path\to\session` or `--session`. The OSC command list includes `/element/command/graphOpen`, but the docs do not show a complete headless startup recipe for launching Element, then opening a specific graph before a call.[^osc]

**Assumption:** Daily auto-load is feasible through "Open last used Session" plus a pinned startup shortcut, but less explicit than hosts that support a named startup rack/session or service-like startup profile. For a single fixed mic graph this may be enough; for multiple profiles it could become brittle.

## Daily operability

Element has good ingredients for tuning and live use: a graph editor, plugin windows, reusable graphs, a system tray option, meters/meter bridge work in v1 release notes, graph mixer/patch-bay views, and show/hide plugin-window commands.[^prefs][^release][^osc]

The weak points are:

- No official "virtual microphone setup" path; routing through VB-CABLE is an architecture we provide.
- Device restoration depends on Element remembering the Windows audio input/output choices and VB-CABLE still being available under the same driver endpoints.
- "Scan plugins at startup" should probably be disabled for daily calls. It is useful for discovery, but startup scanning adds delay and exposes the chain to scanner failures at the worst possible time.[^prefs][^scan-1069]
- There is no clear documented pre-call health check beyond visually inspecting Element, meters, and the meeting app input meter.

## Failure visibility

Element is better than hidden APO-style processing because the app window/graph can show whether the chain is loaded, connected, and metering. v1.0.0 added a meter bridge view that displays audio-interface signal-present levels, which is helpful for a before-call check.[^release]

But failure visibility is still not purpose-built for meetings. If Element fails to open the input, if the graph is bypassed, or if VB-CABLE is not receiving output, the meeting app will simply see silence or stale input. Element does not appear to provide a Windows tray warning like "mic processing inactive" or a virtual-device status panel tailored to communications apps.

## Low footprint

**Facts:** The Windows installer is relatively small for a full plugin host, about 38 MB in the v1.0.0 GitHub release.[^release] Official/marketing copy positions Element as a lightweight host without launching a full DAW.[^v1][^product]

**User reports:** Older third-party reviews praised Element as fast and suitable for use without a full DAW, and KVR reviews include positive comments about speed and CPU friendliness.[^kvr-reviews] However, GitHub issue #819 reported 100% CPU in standalone with one plugin on macOS during pre-release 1.0 builds; the maintainer could not reproduce and closed it.[^cpu-819]

**Assumption:** Baseline footprint is probably low enough for a meeting mic chain, but actual CPU/latency will be dominated by the selected plugins, audio driver mode, buffer size, and whether Element behaves well with the chosen Windows endpoints.

## Community proof

Element has credible community proof for an open audio tool: public source, a visible maintainer, GitHub issues/discussions, KVR reviews, forum mentions, and a paid update/support path.[^repo][^kvr-reviews][^harrison]

The community is much smaller than for DAWs, VoiceMeeter, or broad live-performance hosts. KVR reviews average around the middle and include both strong praise and old beta-era complaints about crashes, VST3 behavior, and preset portability.[^kvr-reviews] A Harrison Mixbus forum user praised Element as working better than several commercial plugin-chain alternatives inside Mixbus, but that is DAW-plugin use, not Windows standalone mic routing.[^harrison]

For our use case, the strongest community warning is very specific: a Windows 11 user reported Element failing to open RME and VB-CABLE inputs and crashing around protocol selection.[^win-audio] That issue was originally for 0.46.6, not 1.0.0, but it directly matches the architecture risk.

## Call latency

Element exposes normal audio-device settings including audio device type, input/output, sample rate, and buffer size.[^prefs] In the host+cable architecture, total call latency will be roughly:

- hardware/interface input buffer,
- Element processing buffer,
- plugin latency/lookahead,
- VB-CABLE buffering,
- meeting-app capture and network processing.

Element itself is designed for live performance and real-time plugin hosting, so acceptable meeting latency is plausible with conservative plugins and a stable buffer. The reportable risk is not inherent latency so much as Windows driver mode. A community answer for routing Windows audio through Element recommended VoiceMeeter's virtual ASIO route or virtual audio cable, reflecting the usual Windows problem: WDM/MME/DirectSound and ASIO routing can be awkward when input and output are different devices.[^discussion-776]

For calls, avoid high-latency plugins and avoid heavy lookahead. The proposed rnnoise -> EQ -> compressor -> EQ -> limiter style chain should be workable if the limiter lookahead is modest and buffer size is kept reasonable.

## Tuning workflow

Element is strong for tuning compared with static config-file approaches:

- Plugins appear as graph nodes with their native UIs.
- Nodes can be connected visually.
- Plugin UIs can be embedded in graphs in v1.x.
- Graph mixer, patch bay, plugin windows, and meter bridge views are available.
- VST native presets can be loaded/saved as FXB/FXP from the node menu.[^vst-presets]

The missing piece is meeting-specific A/B capture. Element can help monitor and adjust the chain, but before/after recording through the final VB-CABLE device still needs an external recorder or the target app's test call/recording feature. It is a flexible audio host, not a communications-mic calibration tool.

## Device behavior

Element does not create a microphone device for meeting apps. It will behave like a host that opens a Windows input and output device. In this architecture, **VB-CABLE** provides the recording endpoint that Teams/Zoom/Discord select.

The daily risk is endpoint handling. Official preferences expose device type, input, output, sample rate, buffer size, and active channels.[^prefs] A relevant Windows report says selecting Windows audio inputs, including VB-CABLE, produced "Couldn't open the input device" and later crashes when switching protocols in 0.46.6.[^win-audio] That does not prove 1.0.0 fails, but it is the exact integration point we need to prove locally before trusting Element.

Assumption: ASIO may be more stable for an interface input, but routing ASIO input to VB-CABLE output may require an aggregate/bridge layer, which defeats the intended simple host+VB-CABLE architecture. If Element cannot reliably open the hardware mic as input and VB-CABLE as output using Windows audio APIs, it should not be the daily candidate.

## Processing quality

Element's processing quality is mostly the quality of the hosted plugins and the audio engine's routing stability. It does not need built-in voice DSP to pass this criterion. For a TDR/rnnoise chain, the important facts are that Element can host VST/VST3 and can build serial/parallel graphs.[^product][^manual-intro]

Potential quality risks:

- mismatched sample rate or buffer settings,
- underruns/crackles if Windows audio routing is unstable,
- plugin scanner/validation problems causing a plugin not to appear,
- accidental graph misrouting.

No source found suggests Element intentionally degrades audio quality when configured correctly.

## Stability risks observed in current reports

- **Windows audio/VB-CABLE input report:** Issue #844 is open/verify and describes Windows 11, RME, and VB-CABLE inputs failing to open, plus crashes around ASIO protocol selection. Version was 0.46.6, so this is not conclusive for 1.0.0, but it is directly relevant.[^win-audio]
- **VST3 scanning report on 1.0.0:** Issue #989 reports VST3 plugins not showing up or being deactivated after failing to initialize on Windows 11 / 1.0.0, with some workaround behavior via unverified plugins.[^scan-989]
- **Post-1.0 scanner report:** Issue #1069 reports nearly all VST3/AU plugins failing validation after updating to 1.0.0, with comments that one failed plugin could cause subsequent plugins to fail and that scanner logging was not always useful. Maintainer marked it for a 1.0.x patch release.[^scan-1069]
- **Scanner improvement work:** Issue #1024 discusses reliability/logging improvements for frozen/crashing VST3 scans, incremental progress saving, worker recovery, and diagnostic information. This is good maintenance evidence but also evidence that scanner reliability was still actively being hardened.[^scan-1024]
- **CPU report:** Issue #819 reported extreme CPU on macOS pre-release 1.0 standalone builds but closed as not reproducible. Treat as low-confidence warning, not a current blocker.[^cpu-819]

## Selection criteria summary

- **Stability and maintainability:** Medium. Active 2026 release and maintainer response are positives; fresh v1.0 scanner and Windows audio reports are negatives.
- **Daily operability:** Medium-low until locally proven. "Open last used Session" and system tray help, but there is no documented dedicated startup profile for a named mic graph.
- **Failure visibility:** Medium. Visible graph/meters are useful; no meeting-oriented health alert.
- **Low footprint:** Medium-high. Lightweight relative to a DAW; actual cost depends on plugins and driver behavior.
- **Community proof:** Medium. Real user base and public issue flow, but smaller and less daily-ops-proven than mainstream alternatives.
- **Call latency:** Unknown-to-medium. Likely acceptable with sane buffers/plugins, but Windows host + VB-CABLE routing must be measured subjectively.
- **Tuning workflow:** High. Visual graph, plugin UIs, presets, meters, and routing make tuning pleasant.
- **Device behavior:** Medium-low. Official device controls exist, but a relevant Windows/VB-CABLE input issue must be treated seriously.
- **Processing quality:** High if plugins load and routing is stable.
- **Plugin flexibility:** High. VST/VST3/LV2/CLAP on Windows, with VST2/VST3 covering the likely chain.

[^product]: Kushview, "Element" product/details page, https://kushview.net/element/ and https://kushview.net/product/element/
[^repo]: `kushview/element` GitHub repository, https://github.com/kushview/element
[^release]: `kushview/element` release "Element v1.0.0", published 2026-02-12, https://github.com/kushview/element/releases/tag/1.0.0
[^v1]: Kushview, "Element v1.0.0", https://kushview.net/article/element-v1-0-0/
[^manual-intro]: Element 1.0.0 User Manual, "Introduction", https://element.readthedocs.io/en/latest/chapters/introduction.html
[^prefs]: Element 1.0.0 User Manual, "Preferences", https://element.readthedocs.io/en/latest/chapters/preferences.html
[^plugin-manager]: Element 1.0.0 User Manual, "Plugin Manager", https://element.readthedocs.io/en/latest/chapters/ui/plugin-manager.html
[^auto-connect]: Element 1.0.0 User Manual, "Automatic Connections", https://element.readthedocs.io/en/latest/chapters/ui/automatic-connections.html
[^graph-options]: Element 1.0.0 User Manual, "Setting A Graph's MIDI Channel / Switching Graphs", https://element.readthedocs.io/en/latest/chapters/ui/graph-options.html
[^osc]: Element 1.0.0 User Manual, "OSC Commands", https://element.readthedocs.io/en/latest/appendix/osc-commands.html
[^download]: Kushview, "Download Element", https://kushview.net/element/download/
[^win-audio]: GitHub issue `kushview/element#844`, "[BUG] Element can't use Windows audio", https://github.com/kushview/element/issues/844
[^scan-989]: GitHub issue `kushview/element#989`, "[Bug]: Not able to load vst3", https://github.com/kushview/element/issues/989
[^scan-1069]: GitHub issue `kushview/element#1069`, "[Bug]: All VST3 and AU plugins fail scan", https://github.com/kushview/element/issues/1069
[^scan-1024]: GitHub issue `kushview/element#1024`, "[Bug]: Scanner restarting at the begining after timeout or crash", https://github.com/kushview/element/issues/1024
[^cpu-819]: GitHub issue `kushview/element#819`, "Element CPU Pegged At or Nearly At 100%", https://github.com/kushview/element/issues/819
[^discussion-776]: Kushview GitHub discussion #776, Windows audio routing through Element, https://github.com/orgs/kushview/discussions/776
[^kvr-reviews]: KVR Audio, "Element by Kushview - Reviews", https://www.kvraudio.com/product/element-by-kushview/reviews
[^harrison]: Harrison Mixbus Forum, "Kushview Element: Plugin Swiss Army Knife", https://forum.harrisonconsoles.com/thread-9825.html
[^vst-presets]: Element 1.0.0 User Manual, "Native VST Presets", https://element.readthedocs.io/en/latest/chapters/ui/vst-presets.html

## Fit for our use case

Element is a **credible second-line VST host candidate**, especially if plugin flexibility and graph editing matter more than appliance-like reliability. It is modern, maintained, compact, and well matched to building a reusable voice-processing graph. It is much more attractive than old minimal hosts.

I would not pick it as the first daily Windows meeting stack without a local proof test. The exact failure mode we cannot tolerate is "the host started, but the mic or VB-CABLE endpoint did not open." Existing reports do not prove this still happens in 1.0.0, but they are close enough to our architecture that Element needs a short burn-in: auto-start Windows, auto-open last session, confirm input meter, confirm VB-CABLE output meter, join a test call, sleep/wake, reboot, and repeat.

Recommendation: keep Element on the shortlist for **VST host + VB-CABLE**, but rank it below a host with stronger Windows live-use evidence unless local testing shows that 1.0.0 reliably restores the M-Track input and VB-CABLE output.

## Open questions

- Does Element 1.0.0 on this machine reliably open **M-Track Solo input -> VB-CABLE output** using Windows audio without ASIO aggregation?
- Does "Open last used Session" restore the correct audio devices and graph after reboot, sleep/wake, USB reconnect, and Windows audio-device renaming?
- Can a specific session/graph be launched from a Windows shortcut or command line, or is "last used session" the only practical auto-load path?
- Do the exact plugins in the proposed chain scan and reload cleanly in Element: rnnoise, TDR Nova, TDR Kotelnikov, and TDR Limiter 6 GE?
- What is the subjective call latency at 48 kHz with 128/256/512-sample buffers through VB-CABLE?
- Does Element expose enough metering/tray visibility to catch a dead chain before joining a call?
- Is startup plugin scanning disabled cleanly, and does disabling it avoid scanner-related startup risk?
