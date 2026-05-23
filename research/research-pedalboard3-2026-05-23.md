# Pedalboard3 as a VST3-only host candidate - 2026-05-23

Research for the **VST host + VB-CABLE** architecture:

`mic -> Pedalboard3 VST3 chain -> CABLE Input -> CABLE Output recording device -> Discord/Teams/Zoom`

Pedalboard3 is being checked only as a conditional VST3-only candidate. It should not be treated like Cantabile or Element unless it proves that it has usable Windows builds, stable VST3 hosting, and a repeatable daily workflow.

## TL;DR

- **Legitimacy:** Pedalboard3 is a real open-source codebase, not just a placeholder. The GitHub repo describes a standalone 64-bit VST3 host based on Pedalboard2, with JUCE 8, visual patching, plugin scanning, blacklisting, VU meters, patch/setlist workflow, and Windows build instructions. [Project12x/Pedalboard3](https://github.com/Project12x/Pedalboard3), [raw readme](https://raw.githubusercontent.com/Project12x/Pedalboard3/main/readme.md)
- **Packaging problem:** the README says to download the latest GitHub Release, but the GitHub Releases page and API currently show **no releases**. Tags exist (`v3.0.0`, `v3.2.0`), but tags are source snapshots, not packaged Windows binaries. [releases page](https://github.com/Project12x/Pedalboard3/releases), [releases API](https://api.github.com/repos/Project12x/Pedalboard3/releases), [tags API](https://api.github.com/repos/Project12x/Pedalboard3/tags)
- **Maintenance:** active, but young and apparently single-maintainer. The repo was created 2026-01-23, last pushed 2026-03-17, has 2 stars, 0 forks, issues disabled, no discussions, and no CI runs exposed. [repo API](https://api.github.com/repos/Project12x/Pedalboard3), [actions API](https://api.github.com/repos/Project12x/Pedalboard3/actions/runs?per_page=5)
- **VST3-only is intentional:** `CMakeLists.txt` enables `JUCE_PLUGINHOST_VST3=1` and disables VST2/AU/LADSPA. That matches the candidate slot, but means rnnoise must work as VST3. [CMakeLists.txt](https://raw.githubusercontent.com/Project12x/Pedalboard3/main/CMakeLists.txt)
- **rnnoise VST3 exists, but Pedalboard3 compatibility is unproven.** werman's `noise-suppression-for-voice` v1.10 ships Windows builds for VST2, VST3, LV2, LADSPA, AU, and AUv3, with `win-rnnoise.zip` showing very large download counts. Its own Windows docs and field usage still emphasize Equalizer APO with VST2, and I found no Pedalboard3-specific rnnoise report. [v1.10 release](https://github.com/werman/noise-suppression-for-voice/releases/tag/v1.10), [project README](https://github.com/werman/noise-suppression-for-voice)
- **Recommendation:** keep Pedalboard3 as a lab-only conditional candidate. Do not advance it as a daily Windows microphone stack until there is a signed or at least packaged Windows release, a verified rnnoise VST3 load test, and a reboot/relaunch test with VB-CABLE.

## Source classification

**Facts from project sources**

- Pedalboard3's README describes it as "a free, open-source VST3 plugin host for live performance and studio workflows" and says it loads VST3 plugins, wires them on a visual canvas, saves/recalls patches, and stores Windows settings under `%APPDATA%\Pedalboard3`. [raw readme](https://raw.githubusercontent.com/Project12x/Pedalboard3/main/readme.md)
- The codebase uses JUCE 8 and builds a GUI app plus a separate `Pedalboard3Scanner` console app. The scanner and app both define `JUCE_PLUGINHOST_VST3=1`; VST2 is disabled with `JUCE_PLUGINHOST_VST=0`. [CMakeLists.txt](https://raw.githubusercontent.com/Project12x/Pedalboard3/main/CMakeLists.txt)
- The repo's own status file says it is in "Phase 6 - Stability & Polish", with plugin scan protection, out-of-process scanner work, graph/persistence work, VU metering, DAW mixer/splitter, and test coverage claimed. [STATE_OF_PROJECT.md](https://raw.githubusercontent.com/Project12x/Pedalboard3/main/STATE_OF_PROJECT.md)
- The README claims 155 test cases and over 2 million assertions; the state file claims 124 tests and 2M+ assertions. That mismatch is minor, but it means test claims should be treated as repo documentation, not externally verified release QA. [raw readme](https://raw.githubusercontent.com/Project12x/Pedalboard3/main/readme.md), [STATE_OF_PROJECT.md](https://raw.githubusercontent.com/Project12x/Pedalboard3/main/STATE_OF_PROJECT.md)
- The GitHub repository has no public releases and no public issues. [releases API](https://api.github.com/repos/Project12x/Pedalboard3/releases), [issues API](https://api.github.com/repos/Project12x/Pedalboard3/issues?state=all&per_page=10)

**Forum/user reports**

- I found useful user reports for the original **Pedalboard2**, not for Pedalboard3. A VGuitar Forums thread praised fast patch switching, flexible AU/VST hosting, MIDI use, and lower perceived latency than VSTHost in one user's side-by-side test. [VGuitar Forums](https://www.vguitarforums.com/smf/index.php?topic=4887.0)
- KVR lists Pedalboard2 as a Windows/macOS plugin chainer/rack host and has a user review saying it worked "seamlessly as a real time VST Host" on Windows. This is lineage evidence only; Pedalboard3 is a modernization with a different codebase surface and VST3-only policy. [KVR Pedalboard 2](https://www.kvraudio.com/product/pedalboard-2-by-niall-moody)
- The original Pedalboard2 author explicitly says he has not updated Pedalboard2 in years and has no intention to support it. Pedalboard3's value is therefore the fork/modernization, not upstream continuity. [Niall Moody Pedalboard2](https://www.niallmoody.com/work/pedalboard2/)

**Assumptions needing bench validation**

- Assumption: Pedalboard3 can select the physical mic as input and `CABLE Input` as output through JUCE's Windows audio device layer. The build enables WASAPI, ASIO, and DirectSound, but I did not find a user report confirming this exact mic-to-VB-CABLE topology. [CMakeLists.txt](https://raw.githubusercontent.com/Project12x/Pedalboard3/main/CMakeLists.txt)
- Assumption: saved patches can become a reliable daily session. The app supports patch saving/loading, but I found no documented "load last patch at startup" or "start minimized to tray with audio engine running" workflow.
- Assumption: werman rnnoise VST3 will scan, instantiate, expose its GUI/parameters, and process mono voice correctly in Pedalboard3. The plugin exists; compatibility with this host is not proven.

## Architecture fit

Pedalboard3 fits only the **VST host + VB-CABLE** branch. It is not an integrated virtual microphone product and does not install its own meeting-app-visible recording endpoint. The expected routing would be:

1. Pedalboard3 input device: the physical microphone/interface.
2. Pedalboard3 graph: rnnoise VST3, TDR Nova VST3, TDR Kotelnikov VST3, TDR Nova VST3, TDR Limiter 6 GE VST3.
3. Pedalboard3 output device: `CABLE Input (VB-Audio Virtual Cable)`.
4. Meeting apps select `CABLE Output` as the microphone.

That keeps the architecture simple: one host and one virtual cable. The risk is not routing complexity; the risk is whether Pedalboard3 is mature enough to be the always-on host.

## Legitimacy and maintenance

Pedalboard3 is real source code with meaningful implementation detail. It has a modern CMake build, a JUCE app target, a separate scanner target, crash-protection classes, logging, plugin blacklisting, tests, and a substantial changelog. The recent commits are not cosmetic only: examples include plugin search, crash fixes, virtual MIDI toggles, UI fixes, and scanner/protection work. [commits API](https://api.github.com/repos/Project12x/Pedalboard3/commits?per_page=5), [BUGFIX_ROADMAP.md](https://raw.githubusercontent.com/Project12x/Pedalboard3/main/BUGFIX_ROADMAP.md)

The maintainability red flags are also real:

- No packaged GitHub releases despite README instructions to use them.
- No visible CI workflow runs.
- Issues are disabled, so there is no normal public support/bug-report trail.
- Community signal is near-zero for Pedalboard3 itself: 2 stars, 0 forks, no discussions, no forum reports found.
- The project is young, created in January 2026.

This makes it a credible experiment or early project, not yet a daily driver.

## Selection criteria

### Stability and maintainability

**Low to medium, pending a release.** The codebase shows active maintenance and explicit stability work, but public maintainability is weak: no releases, no CI, no issue tracker, tiny user base, and no independent bug reports. For daily meetings, source activity alone is not enough.

### Daily operability

**Unknown to low.** The README documents manual installation/build, plugin scan, patch creation, and patch switching. I found no documented autostart, start-minimized, auto-load-last-session, device restore, tray status, or health-check workflow. Windows Task Scheduler could launch the executable, but that would be an external workaround.

### Failure visibility

**Medium in-app, low before calls.** Pedalboard3 has VU meters, stage mode, plugin scanner isolation, blacklisting, and logging under `%APPDATA%\Pedalboard3`. That helps when the window is open. It does not prove a clear "processed mic is live" signal before joining Discord/Teams/Zoom.

### Low footprint

**Unknown.** A JUCE host running a small voice chain should be lighter than a full DAW, but Pedalboard3 also includes live-performance features, NAM/Tone3000 features, UI polish, and optional internal processors. I found no CPU/memory measurements for Windows or for a TDR + rnnoise voice chain.

### Community proof

**Low for Pedalboard3.** The Pedalboard2 lineage has old forum/KVR proof as a free live VST host, but Pedalboard3 itself has almost no visible adoption. Treat any Pedalboard2 praise as historical context, not proof that Pedalboard3 is stable.

### Call latency

**Unknown, likely acceptable only if buffers are tuned.** The app is designed for live performance, and Pedalboard2 users reported acceptable live use. For our stack, total latency depends on Pedalboard3's selected Windows driver mode, buffer size, VB-CABLE buffering, and plugin latency. It still needs a subjective call test.

### Tuning workflow

**Potentially good.** Visual graph wiring, per-plugin nodes, patch saving, VU meters, A/B splitter/mixer, recorder, and plugin GUI support are a strong tuning surface if stable. This could be nicer than a text APO config. The risk is not concept; it is maturity and daily startup behavior.

### Device behavior

**Unknown.** Pedalboard3 uses JUCE audio devices with WASAPI/ASIO/DirectSound enabled, so the expected device model is normal Windows input/output selection. Meeting apps would not see Pedalboard3 directly; they would see VB-CABLE. No source confirmed reliable persistence of the selected mic and `CABLE Input` across reboot/device changes.

### Processing quality

**Potentially high if the chain loads.** Processing quality comes from the VST3 plugins, not from Pedalboard3's built-in DSP. TDR Nova, Kotelnikov, Limiter 6 GE, and rnnoise are the right conceptual chain. Pedalboard3's job is transparent hosting and routing.

### Plugin flexibility

**Narrow by design.** Pedalboard3 is VST3-only on the relevant Windows build configuration. That is good for TDR's current plugin line, but it removes the VST2 escape hatch for rnnoise. If rnnoise VST3 fails, Pedalboard3 fails this candidate slot.

## rnnoise VST3 viability

werman's `noise-suppression-for-voice` is the plausible rnnoise source. Version 1.10 is the latest release I found; it ships `win-rnnoise.zip` and explicitly covers VST2, VST3, LV2, LADSPA, AU, and AUv3. The release has very large Windows asset download counts, so the plugin itself has community proof. [v1.10 release](https://github.com/werman/noise-suppression-for-voice/releases/tag/v1.10)

The weak point is host-specific behavior. The werman README's Windows guide focuses on Equalizer APO with the VST2 DLL, and its tested-host list names Equalizer APO, PipeWire, Carla, and Audacity, not Pedalboard3. [werman README](https://github.com/werman/noise-suppression-for-voice)

Bench requirement:

- Install/extract werman v1.10 Windows VST3.
- Scan it in Pedalboard3.
- Confirm it is not blacklisted by the scanner.
- Confirm the GUI opens and parameters persist.
- Confirm mono mic input produces processed output through `CABLE Input`.
- Confirm no added latency or dropouts unacceptable for a 30-minute call.

## Windows release status

This is the decisive blocker today. Pedalboard3's README presents a normal Windows install path: download release, extract `Pedalboard3.exe`, scan plugins. But GitHub currently has no Releases for the repo. [raw readme](https://raw.githubusercontent.com/Project12x/Pedalboard3/main/readme.md), [releases page](https://github.com/Project12x/Pedalboard3/releases)

There are tags, including `v3.0.0` and `v3.2.0`, but those are source archives. A daily microphone stack should not require locally building a young host from source unless it is clearly better than mature alternatives. [tags API](https://api.github.com/repos/Project12x/Pedalboard3/tags)

## Fit for our use case

Pedalboard3 is a **conditional lab candidate, not a daily recommendation**. It fits the architecture on paper: standalone VST3 host, visual graph, live-performance orientation, Windows audio-device support, and a clean VB-CABLE output path. It is also the only candidate here that directly tests a VST3-only chain.

It should be skipped for the first daily stack unless a packaged Windows build appears and a hands-on test proves: rnnoise VST3 loads, the full TDR chain runs, devices persist after reboot, output reaches `CABLE Input`, and the user can tell before a call that processing is live.

Compared with Cantabile or Element, Pedalboard3 currently has worse public proof and packaging, but a potentially pleasant tuning workflow if it matures.

## Open questions

- Where is the promised Windows release binary? GitHub Releases is empty as of this research pass.
- Does Pedalboard3 auto-load the last patch/session and restore audio devices on launch?
- Can it start minimized or live in the tray while keeping the audio engine active?
- Does werman rnnoise VST3 scan and process correctly in Pedalboard3 on Windows?
- Does the full voice chain stay stable for a 30+ minute meeting test through VB-CABLE?
- What is the real CPU/memory footprint with rnnoise + TDR Nova + Kotelnikov + Nova + Limiter 6 GE?
- How visible is failure when Pedalboard3 is running but a plugin is bypassed, blacklisted, muted, or disconnected?
- Will the maintainer enable issues, publish CI artifacts, or provide signed/packaged Windows builds?
