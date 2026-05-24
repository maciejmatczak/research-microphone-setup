# Cantabile Lite + VB-CABLE — Implementation Runbook

**Architecture:** VST host + virtual cable. **Host:** Cantabile Lite (free). **Chain:** rnnoise → TDR Nova → TDR Kotelnikov @ **48 kHz**. **Meeting mic device:** `CABLE Output`.

Deep context: [`../apps/cantabile.md`](../apps/cantabile.md), [`../apps/vst-host-vb-cable.md`](../apps/vst-host-vb-cable.md), [`../audio/signal-chain.md`](../audio/signal-chain.md).

---

## Section 1 — Checklist

### 1. Hardware bring-up

- [ ] Connect XM8500 to M-Track Solo channel 1 (XLR)
- [ ] Phantom power **OFF**
- [ ] Pop filter mounted; mic ~10 cm, slightly off-axis
- [ ] USB to rear port (avoid flaky hubs)
- [ ] Gain: loudest speech peaks ~**−12 dBFS** (see [`../hardware.md`](../hardware.md))

### 2. Driver and sample rate

- [ ] Install M-Audio ASIO driver **1.0.3** (not 1.0.4 on Win11)
- [ ] Windows recording device: **48 kHz, 16-bit**
- [ ] ASIO buffer: start **256** samples (raise to 512 if dropouts)

### 3. VB-CABLE

- [ ] Install [VB-CABLE](https://vb-audio.com/Cable/) (Pack45+), reboot
- [ ] `CABLE Input` and `CABLE Output` Advanced → **48000 Hz**
- [ ] Control panel: `Internal SR` = **48000**, `Max Latency` = **7168** initially
- [ ] Do **not** leave VB-CABLE as global default mic/speakers unless intentional

### 4. Cantabile Lite

- [ ] Install [Cantabile Lite](https://www.cantabilesoftware.com/free-vst-host) (64-bit)
- [ ] Scan VST2/VST3 folders; confirm 64-bit plugins only
- [ ] Create song `Mic Chain.cantabileSong` with logical ports `Mic In` → chain → `Processed Mic Out`

### 5. Routing (bench matrix)

- [ ] **Path A** — M-Track Solo ASIO (see below)
- [ ] If fail: **Path B** — ASIO4ALL or Hi-Fi Cable + ASIO Bridge
- [ ] If fail: **Path C** — VoiceMeeter Virtual ASIO / Insert (last resort)

### 6. Plugins

- [ ] Install rnnoise, TDR Nova, TDR Kotelnikov (64-bit VST3 preferred)
- [ ] Chain order in Cantabile: **rnnoise → TDR Nova → TDR Kotelnikov**
- [ ] Engine sample rate **48000 Hz**

### 7. Plugin tuning

- [ ] rnnoise — [`../vst-plugins/rnnoise.md`](../vst-plugins/rnnoise.md)
- [ ] TDR Nova — [`../vst-plugins/tdr-nova.md`](../vst-plugins/tdr-nova.md)
- [ ] TDR Kotelnikov — [`../vst-plugins/tdr-kotelnikov.md`](../vst-plugins/tdr-kotelnikov.md)

### 8. Daily operability and verification

- [ ] Startup shortcut / Task Scheduler loads song minimized or headless
- [ ] After reboot: engine green, meters move, `CABLE Output` works
- [ ] Pre-call checklist (below) passes
- [ ] 30-minute idle + short call test: no crackle, Time Load stable
- [ ] Meeting app + external recorder capture processed voice
- [ ] Document winning routing path and any deviations in research/notes

---

## Section 2 — Elaborated walkthrough

### 1.x — Hardware bring-up

Connect the XM8500 to input 1 with phantom **off**. Use a boom or stand with a real pop filter — the stock foam is weak.

Set gain with **Direct** monitoring first: speak at normal call volume, then louder (“hey everyone”). Adjust the input knob so peaks land near **−12 dBFS** in any meter you have (Windows level, Cantabile later). Typical knob position is ~11–1 o'clock at 10 cm. If you need the top 15% of the knob, move closer or accept more noise.

Details: proximity, plosives, shock mount — [`../hardware.md`](../hardware.md). Gain theory — [`../audio/fundamentals.md`](../audio/fundamentals.md#gain-staging).

### 2.x — Driver and sample rate

Download the M-Track driver from M-Audio. On Windows 11, prefer **version 1.0.3**; 1.0.4 has broken 32-bit ASIO for some hosts.

Windows **Settings → Sound → Input → M-Track / USB Audio Codec → Properties → Advanced**: **2 channel, 16 bit, 48000 Hz**.

Open the ASIO control panel (from Cantabile when driver is selected) and set **48 kHz** and buffer **256**. Increase to **512** if you hear dropouts or see Cantabile Time Load pegged with red profiler bars.

### 3.x — VB-CABLE

Download `VBCABLE_Driver_Pack45.zip` from VB-Audio, run `VBCABLE_Setup_x64.exe` as administrator, reboot.

**Naming trap:** the host sends audio to **`CABLE Input`** (playback device). Meeting apps use **`CABLE Output`** (recording device).

1. Windows Sound → both cable devices → Properties → Advanced → **48000 Hz**.
2. Run `C:\Program Files\VB\CABLE\VBCABLE_ControlPanel.exe` as administrator.
3. Set **Internal SR** to **48000**. Leave **Max Latency** at **7168** until stable; lower only after everything works.

If Windows sets VB-CABLE as default playback/mic after install, reset defaults so system audio does not route into the cable by accident.

Reference: [`../apps/vst-host-vb-cable.md`](../apps/vst-host-vb-cable.md).

### 4.x — Cantabile Lite

Install Cantabile Lite (64-bit). Cantabile 4 is 64-bit only — use 64-bit VST3 plugins; no jBridge in the first build.

1. **Options → Plugin files** — scan standard VST3 (and VST2 if needed for rnnoise fallback).
2. Create a new **song** (`.cantabileSong`), save as `Mic Chain.cantabileSong`.
3. **Audio ports:** define `Mic In` (input) and `Processed Mic Out` (output). Map them to the ASIO driver channels in **Audio Engine** after routing Path A/B/C works.
4. Insert plugins in order: **rnnoise → TDR Nova → TDR Kotelnikov** between input and output.
5. Set engine sample rate **48000 Hz** in the audio engine settings.

Cantabile **WASAPI is output-only** — you cannot rely on “Windows mic in, cable out” via WASAPI. You need an **ASIO** path with input + output ([Cantabile audio engine guide](https://www.cantabilesoftware.com/guides/audioEngineOptions)).

Paid tiers (Solo/Performer) are optional; Lite is enough for one fixed chain.

### 5.x — Routing bench matrix (S2)

Try paths in order. **Stop at the first path that passes all gates** and document it in your notes.

#### Path A — M-Track Solo native ASIO

**Setup**

1. Cantabile **Audio Engine** → driver: **M-Audio M-Track Solo ASIO**.
2. Map `Mic In` → Solo input 1 (mic channel).
3. Map `Processed Mic Out` → whichever ASIO output feeds **`CABLE Input`**.
   - Some drivers expose a WDM/CABLE pair; some do not. If Cantabile cannot see `CABLE Input` on the Solo driver, Path A fails — go to Path B.

**Pass gates (all required)**

| # | Check |
|---|--------|
| A1 | Cantabile engine power **green** |
| A2 | **Input meter** moves when you speak |
| A3 | **Output meter** moves; Windows **Recording** tab shows level on **`CABLE Output`** |
| A4 | Listen or record `CABLE Output`: processed voice audible (plugins engaged) |
| A5 | Bypass one plugin (e.g. rnnoise): audible/visible change |
| A6 | **48 kHz** on engine, Solo ASIO, and both cable endpoints |
| A7 | 10-minute speak test: no crackle; Time Load stays **under 100%** |

#### Path B — ASIO4ALL or Hi-Fi Cable + ASIO Bridge

**When:** Solo ASIO cannot reach `CABLE Input`, or exclusive-device conflicts block both.

**Setup (conceptual)**

1. Install [ASIO4ALL](https://www.asio4all.org/) *or* VB-Audio **Hi-Fi Cable** + **ASIO Bridge** per VB-Audio docs.
2. Enable **M-Track Solo input** and **CABLE Input** (or Hi-Fi playback) in the aggregator.
3. Cantabile uses the **aggregator ASIO** driver; map `Mic In` / `Processed Mic Out` accordingly.

**Pass gates:** same as A1–A7. Watch for sample-rate drift — all devices must stay at **48 kHz**.

#### Path C — VoiceMeeter Virtual ASIO / Insert

**When:** A and B are unstable (sync loss, underruns, distorted until engine restart).

**Warning:** This adds a second routing app — higher daily fragility ([VB-Audio forum reports](https://forum.vb-audio.com/viewtopic.php?t=825)). Use only if A/B fail.

**Setup (high level)**

1. VoiceMeeter Potato (or Banana) with **Virtual ASIO** or **Insert** routing Cantabile ↔ bus → VAIO or physical out → `CABLE Input`.
2. Cantabile ASIO device = VoiceMeeter Virtual ASIO; map ports per VoiceMeeter’s insert documentation.

**Pass gates:** A1–A7 plus reboot test — engine and VM must start in reliable order.

**After a path wins:** save the song, export a screenshot of port mapping, and note the driver name in [`../apps/cantabile.md`](../apps/cantabile.md) open questions (or a short dated note in `research/`).

### 6.x — Plugins

Install Tokyo Dawn and rnnoise builds as **64-bit VST3** where available.

| Order | Plugin | Role |
|-------|--------|------|
| 1 | rnnoise | Denoise |
| 2 | TDR Nova | HPF, EQ, de-esser |
| 3 | TDR Kotelnikov | Compression |

If rnnoise VST3 fails to scan, use VST2 in Cantabile (supported). Do not add a limiter unless you revisit [`../audio/signal-chain.md`](../audio/signal-chain.md).

### 7.x — Plugin tuning

Tune with **USB** monitoring or headphones from the interface while watching Cantabile meters.

Work through each plugin note in order. Re-check peaks after Nova and Kotelnikov: target **~−6 to −3 dBFS** peaks after makeup on loud speech; **~4–6 dB** gain reduction on peaks.

If voice sounds thin/choppy in Discord/Teams, try turning **off** that app’s noise suppression (double processing with rnnoise).

Discord: disable **“Bypass System Audio Input Processing”** so the client does not skip your processed path ([rnnoise issue #201](https://github.com/werman/noise-suppression-for-voice/issues/201)).

### 8.x — Daily operability and verification (O1)

#### Auto-start and auto-load

Cantabile supports command-line session load ([command line guide](https://www.cantabilesoftware.com/guides/commandLineOptions)):

```text
"C:\Program Files\Cantabile Software\Cantabile 4\Cantabile.exe" "C:\Path\Mic Chain.cantabileSong" /minimized /headless
```

Adjust path to your install and song file. Optional: `/config:"ProfileName"`, `/dontstartengine:3000` if USB devices appear late after login.

**Startup options**

1. **Startup folder** — `Win+R` → `shell:startup` → shortcut to the command above.
2. **Task Scheduler** — trigger at logon, delay **30–60 s** if the M-Track is often unplugged at boot; run only when on AC power if on a laptop.

**Requirements**

| Requirement | How to verify |
|-------------|----------------|
| Auto-start | Reboot → Cantabile running minimized without prompts |
| Auto-load | Correct song and plugins load |
| Device restore | `Mic In` and `Processed Mic Out` map to correct ASIO channels after reboot |
| Engine on | Green power button; no “scan plugins” or missing-device dialog |
| Failure visibility | Input/output/plugin meters; bypass toggles work |

If Cantabile is already running, most CLI flags are ignored and the existing window activates — avoid duplicate shortcuts.

#### Pre-call checklist (60 seconds)

- [ ] Cantabile engine **green**
- [ ] Input meter moves when you speak
- [ ] Output meter moves; **`CABLE Output`** level in Windows or app
- [ ] Meeting app input = **`CABLE Output`** (not the raw M-Track)
- [ ] Quick bypass test on one plugin — audible change
- [ ] Time Load **< 100%** in Monitor Panel

#### Verification tests

| Test | Pass criteria |
|------|----------------|
| Windows Listen | Recording devices → `CABLE Output` → Listen — processed voice clear |
| Recorder | Audacity/OBS records `CABLE Output` — no clipping |
| Meeting | Teams/Zoom/Discord test call — remote side hears you; no robotic audio |
| Stress | Laugh, cough, type — peaks ~−6 to −3 dBFS; no harsh clip |
| CPU | Time Load stable; no fan spike from plugin oversampling |
| Soak | **30 minutes** idle then speak — no crackle or sync loss |
| Reboot | Full pre-call checklist passes without manual rerouting |

#### Capture deviations

If a path fails or behavior differs from this doc, add a dated entry to `research/` and update [`../apps/cantabile.md`](../apps/cantabile.md) **Known risks**. Note winning ASIO path in the song filename or a one-line comment in this file’s checklist.

---

## See also

- [`README.md`](./README.md) — implementation plans index
- [`../hardware.md`](../hardware.md)
- [`../audio/fundamentals.md`](../audio/fundamentals.md)
- [`../vst-plugins/`](../vst-plugins/)
