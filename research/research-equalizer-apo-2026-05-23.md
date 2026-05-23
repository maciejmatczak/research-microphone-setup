# Equalizer APO on Win11 25H2 for Mic Capture VST Chain — 2026-05-23

Research for: M-Audio M-Track Solo (USB, mono mic input, Behringer XM8500) on Windows 11 25H2, target chain rnnoise → TDR Nova → TDR Kotelnikov → TDR Nova → TDR Limiter 6 GE for Discord/Teams/Zoom + recording.

## TL;DR

- Equalizer APO **works on capture devices on Win11 24H2/25H2** when installed via the Configurator/Device Selector against the specific USB capture endpoint with the right "Install as" mode (default `SFX/EFX (experimental)` works for most USB interfaces; fall back to `SFX/MFX` or `LFX/GFX` if not).
- **No first-class VST3 host** in upstream Equalizer APO 1.4 (SF ticket #275 still open, last touched 2025-03-29). Use the **VST2** builds — TDR Nova / Kotelnikov / Limiter 6 GE all ship VST2, and werman rnnoise ships a VST2 DLL. Forks (`TheFireKahuna/equalizerAPO64`, `CXVUSER/EqualizerAPO`) only add partial / no-GUI VST3.
- Biggest gotchas: (1) **driver updates / Windows feature updates silently remove the APO** from the device — you must reopen the Configurator and re-tick the device; (2) you must click the **device name itself** (white-on-blue) in the Configurator left column to expose the "Troubleshooting options" and the "Install as" dropdown — clicking the row alone doesn't reveal them.
- Mono mic: APO sees the capture endpoint as **mono** (channel `1` / `L` only). Stereo-only VSTs may misbehave; use `Channel: L` (or `Channel: 1`) to scope the chain. Switching Channel Configuration to "mono" in the Configuration Editor also reduces CPU and crackles.
- Recommendation: **proceed with Equalizer APO**. It's the lowest-friction free option for a TDR + rnnoise voice chain on a USB capture device. Keep VoiceMeeter+Cantabile as a fallback if `audiodg.exe` crashes recur or a TDR plugin refuses to load through APO's host.

---

## 1. Win11 25H2 / 24H2 compatibility on capture devices

**Verdict: works, with the same caveats as Win10/Win11 22H2.** No new 25H2-specific blocker has surfaced in upstream tracker, GitHub forks, or community threads as of mid-2026. 25H2 is an enablement-package delta on top of the 24H2 servicing branch, so the audio engine / APO ABI is the same as 24H2 — anything documented for 24H2 applies.

What *did* change recently and why people search for "APO broken on 24H2":

- **24H2 reorganised the Sound control panel** and removed/hid the per-device "Audio enhancements" toggle on some endpoints (notably Intel SST mic arrays). When that toggle is hidden or stuck "Off", APO appears installed but no processing happens. Workaround: re-tick the device in Configurator (it force-enables enhancements via registry), or pick a different "Install as" mode.
- **Intel SST driver bug** on 24H2 produces very quiet mic capture independently of APO. Not relevant to a USB-class M-Track, but it dominates the "APO doesn't work on 24H2" search results — don't be misled.
- **Driver / feature-update wipe**: every time Windows replaces the audio driver INF (cumulative updates, driver refreshes, 23H2→24H2→25H2 enablement), the APO registration on that device is removed. You must rerun the Configurator. This is the single most common "stopped working" complaint in 2024-2026 threads. (Bossett wiki, DeepWiki troubleshooting, SourceForge Peace thread.)

Recent forum signal (2024–2026): the SourceForge tickets and Peace troubleshooting thread keep getting hits from Win11 users; the recommended fix is always the same — Configurator, click the device, **Troubleshooting options → uncheck Auto → cycle "Install as" modes**, reboot. No 25H2 regression report stands out.

Confidence: **high** for "it works"; **medium** for "every USB interface works on the default mode" — M-Track Solo specifically is not enumerated in any APO compatibility list I found, but generic USB-Audio-Class endpoints are routinely confirmed working.

## 2. VST3 support

- **Upstream Equalizer APO 1.4.x: VST2 only.** SourceForge ticket #275 ("Support for VST3 plugins", created 2024-03-28) is still open and the only public update is "2025-03-29" with no commit. Author jthedering has not announced a VST3 host.
- **`TheFireKahuna/equalizerAPO64`** (active 2024-2026 fork, double-precision + AVX-512, currently 1.4.2-release-5): improved VST2 handling, experimental `initialDelay`/lookahead support, but **no VST3 host yet** — issue threads acknowledge "VST3 would be the best route" without an ETA.
- **`CXVUSER/EqualizerAPO`** fork: claims "partial (not UI) support for VST3" — usable only for plugins that don't need a GUI to configure, which excludes TDR's whole point. Skip.
- No standard VST2→VST3 shim is recommended for in-APO use. The historic "VSTHost-inside-APO" path is obsolete and brittle.

**TDR plugins specifically**: Tokyo Dawn Labs ship every free plugin as **both VST2 and VST3** (32/64-bit), unchanged through 2025. The recommended path is **drop the VST2 (`*.dll`) builds into a folder APO can read and load them directly with `VSTPlugin:`** — no wrapper, no fork required. **rnnoise** by werman: build artifacts include both `librnnoise_vst.dll` (VST2) and a VST3; use the VST2 inside APO for parity with the rest of the chain.

## 3. Installation walkthrough

1. Download the latest **1.4 installer** from [equalizerapo.com](https://equalizerapo.com/) (`EqualizerAPO64-1.4.exe`). For wider format/CPU support, the `TheFireKahuna/equalizerAPO64` 1.4.2 AVX2 build is a drop-in replacement (recommended if you have AVX2 — almost any post-2014 CPU).
2. Run as admin. Accept defaults until the **Device Selector** dialog appears.
3. Switch to the **Capture Devices** tab (this is the critical step — APO defaults to the Playback tab).
4. Tick the M-Track Solo input. It will appear as something like `Input 1 (2- M-Track Solo)` or `Microphone (M-Track Solo)` — pick the **input**, not any "monitor" endpoint.
5. Tick **"Troubleshooting options"** (bottom of dialog). To expose the dropdown you must first **click the device name itself in the left "Connector" column** so it goes white-on-blue. Then:
   - Leave "Use original APOs" **unchecked** initially (you don't want any pre-existing M-Audio APO chaining in).
   - Leave "Install as" on **Auto** for the first attempt. Auto selects `SFX/EFX` on Win 8.1+ which is correct for a standard USB Audio Class endpoint.
   - If "Test" fails or the post-reboot config does nothing, return and cycle: `SFX/EFX (experimental)` → `SFX/MFX` → `LFX/GFX`, rebooting between each.
6. Click OK. **Reboot** (the audio service must restart with the APO registered; Win10/11 will not pick it up live).
7. Post-install verification:
   - Start menu → **Equalizer APO → Configurator** → the M-Track Solo input should show a check.
   - Start menu → **Equalizer APO → Configuration Editor** → top-of-window device dropdown should list the M-Track input. The default `config.txt` (`Preamp: -3 dB`, no filters) should be active.
   - In Sound settings → Recording → M-Track properties → **Advanced** tab, leave "Allow applications to take exclusive control of this device" **unchecked** (Discord/Teams sometimes grab exclusive and bypass APO). Enhancements tab: do **not** check "Disable all enhancements".

## 4. `config.txt` syntax essentials

`C:\Program Files\EqualizerAPO\config\config.txt` is the master file; APO reloads on save. Keys you'll touch:

- `Device: <pattern>` — scope everything after this line to capture/playback endpoints whose `name connection guid` string matches all space-separated tokens. Multiple alternatives with `;`. `Device: all` matches everything. The Configuration Editor has a "Capture device" picker that writes the right token list for you — use it; don't hand-craft GUIDs.
- `Channel: <list>` — scope subsequent `Filter`/`Preamp` lines to channel names (`L R C LFE SL SR SBL SBR`) or numbers (`1 2 3 …`). `Channel: all` resets to all. **Mono devices expose only channel `1` (alias `L`).**
- `Preamp: <n> dB` — gain stage.
- `Filter: ON <type> Fc <hz> Gain <dB> Q <q>` — IIR filter (PK, LP, HP, LS, HS, NO, BP, AP). Not used for our voice chain except optional cleanup.
- `VSTPlugin: Library "<path>" [param value]…` or `… ChunkData "<base64>"` — see §5.
- `Include: <file>` — splice another config file (relative to the `config/` dir). Good for keeping per-app or per-scene chains separate.
- `If: <expr>` … `EndIf:` — conditional block; rarely needed for a fixed mic chain.
- `Stage: <stage>` — multi-stage routing (pre/post mix). Default stage is fine for capture.
- Comments: `#` or `;`.

**Minimal mono capture example** (single VST):

```
# Mic-only chain on the M-Track input
Device: Microphone (2- M-Track Solo) {GUID-here}
Channel: L
Preamp: -3 dB
VSTPlugin: Library "C:\Program Files\EqualizerAPO\VSTPlugins\rnnoise\librnnoise_vst.dll"
```

The Configuration Editor will fill in the GUID for you when you pick the device — copy-paste the resulting `Device:` line verbatim.

## 5. `VSTPlugin:` line specifics

- **Syntax**: `VSTPlugin: Library "<absolute path to .dll>" [<paramName> <value>]… [ChunkData "<base64 blob>"]`
  - `Library` is a path to a **VST2 DLL** (32-bit DLL won't load in the 64-bit APO host; use the 64-bit build).
  - Per-parameter syntax (`Thresh 0 Output 0.5`) works for simple plugins whose parameters are stable. Quote names containing spaces (`"Fader Link" 0`).
  - **`ChunkData`** is base64 of the plugin's opaque state chunk — used by complex/state-heavy plugins (TDR plugins, rnnoise's XML state, ReaPlugs). When you open the plugin's GUI from the Configuration Editor and tweak controls, the editor writes `ChunkData` back into `config.txt` on save. **Do not hand-edit ChunkData.**
- **Path conventions**: APO recommends a directory readable by the `Windows Audio` service (NT SERVICE\Audiosrv). Safest location: `C:\Program Files\EqualizerAPO\VSTPlugins\` (created by the installer; service has read+execute by default). The widely cited error *"The library is not readable by the audio service"* is fixed by either moving the DLL here or granting `NT SERVICE\Audiosrv` Read+Execute on the file. Avoid `%APPDATA%`, user profile, OneDrive paths.
- **State files**: there are no separate `.fxp`/`.fxb` files written by APO — all per-instance state lives **inline in `config.txt` as `ChunkData`**. This is good (one file to back up) and bad (your full plugin chain settings are textually merged into a single file).
- **GUI access**: in Configuration Editor, each VSTPlugin row has a small **"E" / spanner icon** that opens the plugin's native GUI. Tweak, then click "Save" in the GUI's host frame; APO serialises the new chunk into `config.txt`. The GUI is hosted in the Configuration Editor process, not `audiodg.exe`, so a GUI crash will not kill audio — but a *processing* crash can take down `audiodg.exe`.

## 6. Common failure modes & fixes

| Symptom | Likely cause | Fix |
|---|---|---|
| Configurator says "APO not enabled for device" / Test fails | Wrong "Install as" mode for that endpoint, or audio enhancements forced off by driver | Configurator → click device name (white-on-blue) → Troubleshooting → uncheck Auto → cycle SFX/EFX → SFX/MFX → LFX/GFX, reboot each |
| No audio at all from mic after install | Exclusive mode held by an app; or APO crashed `audiodg.exe` once and Windows quarantined it | Sound → mic Advanced → uncheck "Allow exclusive". Then `services.msc` → restart **Windows Audio** + **Windows Audio Endpoint Builder**. If still dead, re-run Configurator |
| Processing was working, stopped after Windows / driver update | Driver INF replaced → APO registry entries wiped | Re-open Configurator, re-tick the device, reboot. Happens after most cumulative updates and **always** after 23H2→24H2→25H2 enablement |
| `audiodg.exe` crashes when a specific plugin loads | VST2 plugin incompatible with APO's host (32-bit, MFC dependency, missing VC++ runtime) | Use the 64-bit VST2 build; install latest VC++ x64 redist; if it's a free plugin, try a fork build. Worst case: remove the VSTPlugin line, restart audio service, reboot |
| Windows Audio service refuses to start after edit | Malformed `config.txt` (rare) **or** APO DLL signature check tripped | Boot → safe mode if needed → delete/rename `config.txt` to the stock template; reboot. If service still fails, run Configurator → uninstall APO from device |
| Distortion / clicks / crackles | Sample-rate mismatch, or chain too heavy at small buffer | In Configuration Editor set Channel Configuration to **mono** for a mono mic (halves CPU). Lower `Preamp:` to avoid intersample clipping. Match Windows mic format (Sound → mic Advanced) to 48000 Hz 1ch 24-bit. Reboot |
| "The library is not readable by the audio service" when adding a VST | DLL in a path `Audiosrv` cannot read | Move DLL to `C:\Program Files\EqualizerAPO\VSTPlugins\`, or grant `NT SERVICE\Audiosrv` Read+Execute on the file (right-click → Security → Edit → Add → `NT SERVICE\Audiosrv`) |
| Plugin appears but processing does nothing | "Disable all enhancements" ticked on device | Sound → mic Properties → Enhancements tab → untick. (On 24H2/25H2 the tab may be hidden — re-tick the device in Configurator, which force-enables enhancements via registry.) |

## 7. Mono capture handling

- The M-Track Solo exposes its mic input as a **1-channel (mono) WASAPI endpoint**. Windows does **not** duplicate to stereo before APO sees it — APO receives a single-channel buffer.
- APO's channel addressing is by numeric index when no named layout matches. For a 1-channel endpoint, only channel `1` (alias `L`) exists. `Channel: L` and `Channel: 1` both work; `Channel: R` would be a no-op.
- **Stereo VSTs on a mono bus**: APO's VST host promotes the channel count to whatever the plugin reports. Most TDR plugins handle 1-in/1-out cleanly. **rnnoise**: werman ships separate `librnnoise_vst.dll` (mono) and `rnnoise_stereo.dll` — use the **mono** build for a mono mic; the stereo build will internally up-mix and waste CPU. If you stick with the stereo build, set the Windows mic format to 2-channel in Sound → Advanced so APO sees a stereo bus end-to-end.
- For minimum CPU and least surprise, in the Configuration Editor's top bar set **Channel Configuration: Mono**. This pins the internal pipeline to 1 channel and avoids the engine re-allocating buffers per plugin.

---

## Concrete setup for this user

- **Version**: install upstream **Equalizer APO 1.4** from equalizerapo.com (stable, supported by every guide). Optional upgrade later: `TheFireKahuna/equalizerAPO64` 1.4.2-AVX2 build for double-precision + faster FFTs — drop-in compatible.
- **Install options**:
  - Device Selector → **Capture Devices** tab.
  - Tick the M-Track Solo input endpoint.
  - Click the device name (white-on-blue).
  - Troubleshooting options → leave **Auto** on first try; if it doesn't bite, cycle to `SFX/EFX (experimental)`, then `SFX/MFX`, rebooting each time.
  - Do **not** tick "Use original APOs" (M-Audio class driver has none worth chaining).
  - Reboot.
- **Plugin layout** (put VST2 DLLs here so the audio service can read them):
  - `C:\Program Files\EqualizerAPO\VSTPlugins\rnnoise\librnnoise_vst.dll` (mono build from werman releases)
  - `C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Nova.dll` (VST2 64-bit from Tokyo Dawn Labs installer — pick VST2, not VST3)
  - `C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Kotelnikov.dll`
  - `C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Limiter 6 GE.dll`
- **VST2 vs VST3 for TDR**: **use VST2.** Upstream APO has no VST3 host. TDR's VST2 builds are first-class, identical DSP, and identical UI. Run the TDR installers and tick "VST2 (64-bit)"; point the install path at the folder above (or copy DLLs afterward).
- **Minimal `config.txt`** for the chain (replace the `Device:` line with the one the Configuration Editor generates after you pick the M-Track):

```
# M-Track Solo mic chain — rnnoise -> Nova (subtractive) -> Kotelnikov -> Nova (tonal) -> L6GE
Device: Microphone (2- M-Track Solo) {REPLACE-WITH-REAL-GUID}
Channel: L
Preamp: -3 dB

VSTPlugin: Library "C:\Program Files\EqualizerAPO\VSTPlugins\rnnoise\librnnoise_vst.dll"
VSTPlugin: Library "C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Nova.dll"
VSTPlugin: Library "C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Kotelnikov.dll"
VSTPlugin: Library "C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Nova.dll"
VSTPlugin: Library "C:\Program Files\EqualizerAPO\VSTPlugins\TDR\TDR Limiter 6 GE.dll"
```

Open each VST's GUI from the Configuration Editor, configure, save — APO will populate `ChunkData "..."` on each line automatically. Back up `config.txt` once tuned.

- **Discord/Teams/Zoom**: in each app, set the input device to the M-Track input (the *same* endpoint APO is attached to). Disable in-app noise suppression / AGC / echo cancellation so it doesn't double-process and fight rnnoise.

---

## Open questions

- Does the M-Track Solo Windows driver enumerate the mic as a **single endpoint** or as part of a stereo pair (channels 1–2 = mic + instrument)? If the latter, APO will see a stereo bus and you'll need `Channel: 1` only — confirm at install time.
- Does the `TheFireKahuna/equalizerAPO64` double-precision pipeline materially help TDR Nova/Kotelnikov on voice? Worth a benchmark if CPU permits.
- TDR Limiter 6 GE lookahead: APO's VST host historically ignored `initialDelay`; FireKahuna's fork added experimental support. Validate ISP overshoots once chain is live.
- Behaviour across 25H2 cumulative updates: monitor whether monthly LCUs trigger an APO re-registration loss (no evidence yet, but precedent from 24H2 suggests yes).

---

## Sources

- Equalizer APO Configuration reference (official): https://sourceforge.net/p/equalizerapo/wiki/Configuration%20reference/
- Equalizer APO SF ticket #275 — VST3 support (last touched 2025-03-29): https://sourceforge.net/p/equalizerapo/tickets/275/
- DeepWiki — Equalizer APO Troubleshooting: https://deepwiki.com/mirror/equalizerapo/8-troubleshooting
- DeepWiki — Equalizer APO Windows Audio Integration (install modes, registry): https://deepwiki.com/mirror/equalizerapo/6.1-windows-audio-integration
- Bossett Wiki — "Getting professional-sounding microphone processing across your whole system" (EqualizerAPO + ReaPlugs + rnnoise guide, updated for Win11): https://wiki.bossett.io/books/general/page/getting-professional-sounding-microphone-processing-across-your-whole-system
- SourceForge Peace forum — "try all Install as troubleshooting options" (Win10/11 install-mode cycling, 2024–2025 replies): https://sourceforge.net/p/peace-equalizer-apo-extension/discussion/general/thread/e7c2ac2925/
- werman/noise-suppression-for-voice — RNNoise VST2/VST3/LV2/LADSPA + EqualizerAPO instructions: https://github.com/werman/noise-suppression-for-voice
- werman issue #207 — "rnnoise not working" on Win11 incl. `NT SERVICE\Audiosrv` ACL fix and Audio Enhancements toggle (2024-2025): https://github.com/werman/noise-suppression-for-voice/issues/207
- TheFireKahuna/equalizerAPO64 — active 2024-2026 fork, double-precision, VST status: https://github.com/TheFireKahuna/equalizerAPO64
- TheFireKahuna issue #14 — VST lookahead / initialDelay and VST3 discussion (2025): https://github.com/TheFireKahuna/equalizerAPO64/issues/14
- CXVUSER/EqualizerAPO — fork with partial (no-UI) VST3 support: https://github.com/CXVUSER/EqualizerAPO
- Intel community thread — 24H2 Intel SST mic compatibility, with EqualizerAPO preamp workaround (2025): https://community.intel.com/t5/Processors/Compatibility-Issue-with-Intel-SST-Drivers-and-Windows-11/m-p/1659038
- Microsoft Q&A — 24H2 mic volume / Audio Enhancements missing (2025): https://learn.microsoft.com/en-us/answers/questions/3912458/issue-with-microphone-volume-with-intel-sst-on-win
- Microsoft Learn — Windows 11 APIs for Audio Processing Objects (APO model changes): https://learn.microsoft.com/en-us/windows-hardware/drivers/audio/windows-11-apis-for-audio-processing-objects
- William Ashley — "Windows 11 25H2: What Music-Makers Should Know" (2025, 25H2 audio-stack notes): https://medium.com/@12264447666.williamashley/windows-11-25h2-what-music-makers-should-know-5695d74a34a0
- M-Audio M-Track Solo user guide (driver / device enumeration): https://cdn.inmusicbrands.com/m-audio/maudio_documentation/M-Track%20Solo%20-%20User%20Guide%20-%20v1.6.pdf
