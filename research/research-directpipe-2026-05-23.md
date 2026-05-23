# DirectPipe research - 2026-05-23

Research task: Phase 1, emerging mic-specific candidate. Goal: choose a daily Windows microphone stack that can process a voice chain and expose the result to meeting apps.

## Bottom line

DirectPipe is a new, purpose-built microphone processor: a standalone real-time VST2/VST3 host that captures a mic, runs a chain, and routes the processed output either to a normal virtual audio cable for meeting apps or to OBS/DAWs through its own Receiver plugin.[^repo] It is much closer to the desired workflow than a general DAW or bare VST host.

The weak point is maturity. The project is public, open source, actively released, documented in depth, and has a Stream Deck marketplace plugin. But its public proof is tiny: GitHub shows 8 stars, 0 forks, 0 open issues, 0 discussions, a repo created on 2026-02-24, and only 14 downloads of the latest Windows ZIP at the time checked via GitHub's release API.[^repo-api][^latest-release][^discussions] I found no meaningful independent Reddit/forum usage reports for DirectPipe itself. Treat it as promising but unproven.

Recommendation: keep DirectPipe as a **trial candidate**, not the first default. It deserves a hands-on Windows test because its workflow maps unusually well to this project, but the evidence does not yet justify trusting it as the daily meeting stack over more established architectures.

## What DirectPipe is

Facts:

- DirectPipe describes itself as a "cross-platform real-time microphone processor" and "real-time VST2/VST3 host" for USB microphones, streamers, podcasters, gamers, and voice chat users.[^repo][^user-guide]
- Windows is the stable target; macOS is beta; Linux is experimental.[^repo][^user-guide]
- The Windows audio path supports Windows Audio/WASAPI and ASIO. The docs recommend Windows Audio for a plain USB mic and ASIO for lowest-latency interface setups.[^user-guide]
- Processing supports built-in Filter, RNNoise-based Noise Removal, Auto Gain, Safety Guard/Safety Volume, and arbitrary VST2/VST3 plugins.[^repo]
- Output paths are main output, monitor output, Receiver/IPC output, and WAV recording.[^repo]
- For Discord, Zoom, Teams, Google Meet, and similar apps, the docs still require a virtual cable. On Windows, DirectPipe recommends VB-Audio Virtual Cable.[^quickstart]
- For OBS and DAWs, DirectPipe includes DirectPipe Receiver, an output-only VST2/VST3/AU plugin that receives processed audio through shared memory IPC. OBS setup uses the VST2 Receiver because OBS supports VST2 filters.[^repo][^user-guide]

Forum/user reports:

- I found no substantive independent DirectPipe user reports on Reddit, forums, or OBS/Discord communities. Search results mostly resolve to the official GitHub repository, GitHub commits, and the Elgato marketplace listing.
- There is relevant adjacent OBS evidence: OBS issue #7955 reports that VSTs that generate/receive audio can fail on unused audio channels unless attached to an active source.[^obs-vst-issue] This is not a DirectPipe report, but it matters because DirectPipe Receiver is an output-only VST-style receiver. DirectPipe's docs address this by telling users to add any audio source and noting that the Receiver ignores source audio.[^user-guide]

Assumptions:

- Meeting apps should see the processed DirectPipe output as a normal mic only through a virtual cable, not through DirectPipe Receiver.
- DirectPipe's built-in processing quality is likely good enough for a first-pass call chain only if RNNoise, Auto Gain, and Safety Guard behave as documented on the target hardware. I found no third-party listening tests.
- The very fast release history may reflect active development, but also churn. It should be tested as a moving project, not assumed stable because it has a v4 version number.

## Architecture fit

DirectPipe sits between two TODO architectures:

- As an **emerging mic-specific tool**, it gives a mic-first UI, presets, meters, panic mute, auto-processing, logs, and startup controls in one app.
- As a **VST host + virtual cable stack**, it still needs VB-CABLE or equivalent for Discord, Zoom, Teams, and Google Meet. It does not create a Windows recording device by itself.

That matters for selection. DirectPipe does not remove the virtual-cable risk for meeting apps. It does remove a lot of generic-host friction: chain editing, bypass, monitoring, status, presets, plugin scanning, and call-oriented controls are first-class features instead of things we would assemble from a generic VST host.

## Legitimacy and project maturity

Strong signals:

- Public GitHub repo, GPL-3.0 license, C++/JUCE codebase, tests, docs, release artifacts, checksums, and GitHub Actions release packaging are present.[^repo][^workflow]
- Latest release checked: v4.0.6, published 2026-05-19, with Windows, macOS, Linux, Stream Deck plugin, and checksum assets. Release notes specifically mention Stream Deck responsiveness, Panic Mute state consistency, tray visibility, IPC/shared-memory hardening, and docs sync.[^latest-release]
- The Elgato Marketplace lists a DirectPipe Stream Deck plugin, version 4.0.6, dated 2026-05-19, for Windows/macOS and Stream Deck 6.9 or later.[^elgato]
- Documentation is unusually detailed for a young project: Quick Start, User Guide, Platform Guide, Release Notes, Architecture, Build Guide, Control API, API examples, and Stream Deck Guide are linked from the repo.[^repo]

Weak signals:

- The repo is very young: created 2026-02-24.[^repo-api]
- Public community is tiny: 8 stars, 0 forks, 0 open issues, 0 GitHub discussions, and 0 subscribers in the repo API response.[^repo-api][^discussions]
- Contributors are effectively one main account plus a small contribution count from another account. The GitHub contributors API showed LiveTrack-X with 395 contributions and `claude` with 21.[^contributors]
- The latest Windows release asset had 14 downloads when checked. That is not enough to infer broad Windows reliability.[^latest-release]
- The app is unsigned. Official docs warn that Windows SmartScreen may block launch and release notes tell users how to unblock downloaded files.[^quickstart][^latest-release]

Maturity verdict: **legitimate but not proven**. The project has real artifacts, real docs, release discipline, and a plausible technical design. It lacks independent adoption, long-lived issue history, and a public body of user reports.

## Selection criteria

### Stability and maintainability

Evidence is mixed. Active releases and documentation are positive. v4.0.5 and v4.0.6 specifically harden audio callback safety, recorder teardown, Panic Mute behavior, Stream Deck state, and IPC/shared-memory paths.[^latest-release] The repo has tests and CI packaging.[^workflow]

The counterweight is youth and low adoption. A daily meeting stack needs boring reliability. DirectPipe has not yet accumulated the user base that exposes edge cases across USB mics, Windows builds, virtual cables, VST plugins, and meeting apps.

Verdict: **medium technical promise, low public proof**.

### Daily operability

DirectPipe is designed for this. It has tray residency, "Start with Windows" auto-start, preset slots A-E, saved settings, full backup/restore, hotkeys, MIDI, Stream Deck, HTTP, and WebSocket control.[^repo][^user-guide] The app's X button minimizes to tray rather than quits.[^quickstart]

The daily setup for meeting apps still depends on VB-CABLE. A user must set DirectPipe output to `CABLE Input` and the meeting app mic to `CABLE Output`.[^quickstart] That is normal for host+cable architecture but less foolproof than an app that exposes its own virtual microphone device.

Verdict: **good, with virtual-cable dependency**.

### Failure visibility

DirectPipe has better failure visibility than many generic hosts. The UI includes input/output level meters, a status bar with latency, CPU %, XRun count, audio format, limiter indicator, notifications, and version/update state.[^repo] The User Guide describes Receiver indicators: Connected, Disconnected, received format, and sample-rate mismatch warning.[^user-guide] It also includes a real-time log viewer with subsystem tags and export.[^user-guide]

The v4.0.6 release also added a tray/menu-bar Panic Mute indicator, which helps when the window is hidden.[^latest-release]

Unknown: how visible a VB-CABLE routing mistake is before a Zoom/Teams call. DirectPipe can show that it is outputting audio, but the meeting app could still be listening to the wrong Windows input.

Verdict: **good inside DirectPipe, only partial for end-to-end meeting routing**.

### Low footprint

Official claims point toward a lightweight tray app and single-executable Windows distribution with no installer.[^repo] The UI exposes CPU % and XRun count, and release notes mention reducing Stream Deck telemetry load in v4.0.6.[^latest-release]

I found no independent CPU or memory measurements. VST chain cost will depend more on plugins than on DirectPipe itself. VB-CABLE adds a small driver/routing dependency.

Verdict: **promising, unverified**.

### Community proof

This is the weakest criterion. The public project metrics are too small to count as community proof: 8 stars, 0 forks, no open issues, empty discussions, and low latest-release downloads.[^repo-api][^discussions][^latest-release] The Elgato listing is a legitimacy signal, but not a usage signal by itself.[^elgato]

Verdict: **low**.

### Call latency

For normal meeting apps, latency is DirectPipe audio buffering plus VB-CABLE plus the meeting app. The docs give buffer examples: DirectPipe audio buffers from 128 samples at about 2.7 ms to 1024 samples at about 21.3 ms at 48 kHz.[^user-guide] Receiver IPC presets range from 256 samples at about 5 ms to 4096 samples at about 85 ms, with the default Low preset at about 10 ms.[^repo]

For Discord/Zoom/Teams via VB-CABLE, there is no DirectPipe-provided end-to-end measurement. For calls, this is probably acceptable if run at 256 or 512 samples and not monitored live through a separate device. The docs warn monitor output through a separate audio device adds about 15-20 ms beyond main output; ASIO or hardware direct monitoring is recommended for low-latency self-monitoring.[^user-guide]

Verdict: **likely acceptable for calls, needs local test**.

### Tuning workflow

This is one of DirectPipe's strongest areas. It offers:

- Built-in [Auto] chain for noise removal, auto volume, and filter.[^quickstart]
- VST2/VST3 scanning, drag-and-drop ordering, plugin GUI editing, bypass, and chain presets.[^repo][^user-guide]
- Master bypass and per-plugin bypass hotkeys for A/B checks.[^repo]
- Monitor output for hearing the processed voice, with latency caveats.[^quickstart][^user-guide]
- Post-chain WAV recording to `Documents/DirectPipe Recordings`.[^repo]
- Plugin scanner isolation, retry, blacklist, and scanner logs for problematic plugins.[^repo][^user-guide]

Verdict: **strong**.

### Device behavior

DirectPipe itself is not a Windows virtual microphone. It captures a chosen input and outputs to a selected output. For meetings, the selected output should be a virtual cable input, and meeting apps should select the virtual cable output as their microphone.[^quickstart]

Positive facts: Windows Audio shared mode is documented as non-exclusive, and DirectPipe says it waits for the selected USB device to return rather than falling back to another device.[^repo] That avoids silent capture from the wrong mic. It also has device reconnect notifications and preserves sample rate, buffer, and channel settings.[^repo]

Risk: users must keep Windows/app input selections straight. If Teams or Zoom selects the physical mic instead of `CABLE Output`, DirectPipe can be working while the call is unprocessed.

Verdict: **reasonable, but not as simple as a native virtual mic**.

### Processing quality

DirectPipe's built-ins cover the basic call chain: filter, RNNoise AI noise removal, Auto Gain with LUFS AGC and limiter, Safety Guard, and Safety Volume.[^repo] It can also host established external plugins, including ReaPlugs, TDR Nova, and RNNoise variants recommended by the docs.[^quickstart][^user-guide]

I found no third-party DirectPipe quality comparisons or listening tests. The best quality path is likely to use DirectPipe as the host for known plugins rather than rely only on marketing claims about the one-click Auto chain.

Verdict: **potentially good, third-party evidence absent**.

### Plugin flexibility

DirectPipe supports VST2 and VST3 on Windows, plus VST2/VST3/AU receiver formats across platforms.[^repo] The release workflow notes that VST2 and ASIO SDKs are restored from GitHub secrets and skipped/disabled if unavailable in the build environment, but the published Windows release includes DirectPipe plus Receiver assets.[^workflow][^latest-release]

The plugin scanner is designed to isolate crashes and blacklist bad plugins.[^repo] That matters for daily use because a single unstable VST should not take down the main app during scanning.

Verdict: **strong on paper**.

## Specific focus checks

Mic-focused workflow: **yes**. The whole UX is built around selecting a USB mic, pressing [Auto], adding VSTs if needed, and routing to Discord/Zoom/OBS.[^quickstart]

Releases: **active**. Latest checked was v4.0.6 on 2026-05-19; repo API showed last push on 2026-05-19.[^latest-release][^repo-api]

Docs: **strong**. Quick Start and User Guide are detailed and bilingual. The repo also links architecture, build, API, examples, and Stream Deck docs.[^repo][^quickstart][^user-guide]

Community size: **very small**. 8 stars, 0 forks, empty discussions, latest Windows asset at 14 downloads when checked.[^repo-api][^discussions][^latest-release]

Virtual cable output: **required for meeting apps**. Windows recommendation is VB-Audio Virtual Cable; Receiver is for OBS/DAWs and other VST hosts, not for Zoom/Teams as a selectable mic.[^quickstart][^user-guide]

Auto-start: **yes**. Settings include auto-start in system tray/menu bar; Windows uses registry startup.[^user-guide]

Failure visibility: **good inside app**. Meters, status bar, XRun count, notifications, Receiver connection state, sample-rate mismatch warnings, logs, and tray Panic Mute indicator are documented.[^repo][^user-guide][^latest-release]

[^repo]: LiveTrack-X/DirectPipe GitHub repository, README and feature overview: https://github.com/LiveTrack-X/DirectPipe
[^repo-api]: GitHub repository API for LiveTrack-X/DirectPipe, checked 2026-05-23: https://api.github.com/repos/LiveTrack-X/DirectPipe
[^latest-release]: GitHub latest release API for DirectPipe v4.0.6, checked 2026-05-23: https://api.github.com/repos/LiveTrack-X/DirectPipe/releases/latest
[^quickstart]: DirectPipe Quick Start guide: https://raw.githubusercontent.com/LiveTrack-X/DirectPipe/main/docs/QUICKSTART.md
[^user-guide]: DirectPipe User Guide: https://raw.githubusercontent.com/LiveTrack-X/DirectPipe/main/docs/USER_GUIDE.md
[^workflow]: DirectPipe GitHub Actions build workflow: https://github.com/LiveTrack-X/DirectPipe/blob/main/.github/workflows/build.yml
[^contributors]: DirectPipe contributors API, checked 2026-05-23: https://api.github.com/repos/LiveTrack-X/DirectPipe/contributors
[^discussions]: DirectPipe discussions API, checked 2026-05-23: https://api.github.com/repos/LiveTrack-X/DirectPipe/discussions?per_page=10
[^elgato]: Elgato Marketplace listing for DirectPipe Stream Deck plugin: https://marketplace.elgato.com/product/directpipe-29f7cbb8-cb90-425d-9dbc-b2158e7ea8b3
[^obs-vst-issue]: OBS Studio issue #7955, "Vst's that generate audio don't function/immediately stop functioning": https://github.com/obsproject/obs-studio/issues/7955

## Fit for our use case

DirectPipe is a good match to the desired **human-operable mic processing workflow**: mic in, VST chain, live meters, bypass/A-B controls, presets, panic mute, recording, monitoring, auto-start, and output to meeting apps through VB-CABLE. It is more purpose-built than Cantabile/Element-style generic hosting and much less broad than a DAW.

It is not yet a good match to the desired **daily-driver confidence level**. The project is too young and too lightly used in public to trust without a burn-in. Its own docs are credible, but there is almost no independent evidence that it survives daily Windows startup, USB device churn, VB-CABLE routing, meeting app updates, and real VST chains.

Use it as a Phase 1 experiment if we want a mic-specific app in the candidate set. Do not make it the default architecture unless a local trial proves: auto-start restores the exact mic/output/chain, VB-CABLE routing is stable in Teams/Zoom/Discord, failure states are obvious before joining a call, and CPU/XRun behavior stays quiet during normal work.

## Open questions

- Does DirectPipe restore the exact selected input, VB-CABLE output, sample rate, buffer size, and VST chain after Windows login without manual clicks?
- Does it behave well across sleep/resume, USB mic disconnect/reconnect, and Windows audio service restarts?
- Does the unsigned Windows executable create recurring SmartScreen, antivirus, or enterprise policy friction?
- Does VB-CABLE plus DirectPipe stay in sync without crackles at 48 kHz / 256 or 512 samples during long calls?
- Does DirectPipe's VST3 hosting work reliably with the intended TDR chain and rnnoise plugin on this machine?
- Does the [Auto] chain sound better than meeting-app built-in suppression, and does it avoid pumping or clipping on normal speech?
- Are DirectPipe logs and UI warnings enough to catch "meeting app selected the physical mic instead of CABLE Output" before a call starts?
- Will the project keep moving after its early 2026 burst, or is the release history mostly launch-period activity?
