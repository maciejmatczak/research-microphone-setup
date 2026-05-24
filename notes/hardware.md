# Hardware — M-Audio M-Track Solo + Behringer XM8500

Reference for the physical signal path before any VST host or virtual cable. The active install runbook is [`implementation-plans/cantabile-vb-cable.md`](./implementation-plans/cantabile-vb-cable.md); this note goes deeper on equipment, placement, and interface behavior.

Deep research: [`../research/research-hardware-mtrack-xm8500-2026-05-23.md`](../research/research-hardware-mtrack-xm8500-2026-05-23.md).

## Equipment

| Item | Role |
|------|------|
| **M-Audio M-Track Solo** | USB interface — Crystal mic preamp, 48 kHz / 16-bit max, +54 dB gain |
| **Behringer XM8500** | Dynamic cardioid vocal mic (~−50 dBV/Pa effective sensitivity) |
| **XLR cable** | Mic → interface channel 1 (combo XLR input) |

## Quick settings (authoritative)

| Setting | Value |
|---------|--------|
| Phantom power (48 V) | **OFF** — XM8500 is dynamic |
| Sample rate | **48 kHz** everywhere (Windows, ASIO, host, VB-CABLE) |
| Bit depth | **16-bit** (Solo hardware maximum) |
| Mic distance | **~10 cm**, slightly off-axis (capsule toward corner of mouth) |
| Pop filter | **Yes** — external mesh/metal ~5–8 cm in front |
| Peak target into digital chain | **~−12 dBFS** on loudest speech; average ~−18 dBFS |
| Gain knob (typical) | ~11 o'clock–1 o'clock at 10 cm normal voice |
| ASIO driver (Win11) | M-Audio **M-Track Solo & Duo 1.0.3** — avoid **1.0.4** (32-bit ASIO breakage) |
| Direct/USB switch | **USB** to monitor processed voice through the PC; **Direct** for zero-latency raw monitoring while tuning gain |

## M-Track Solo

### Specs that matter

- USB 2.0 bus-powered; 1× XLR/TRS combo (mic/line) + 1× instrument input; RCA main outs; 3.5 mm headphone.
- Preamp **0 to +54 dB**, EIN about **−128 dBu** at max gain — adequate for close-mic XM8500 without a Cloudlifter.
- **No mixer control panel app** — only the ASIO driver settings (buffer, sample rate).
- Front-panel **Signal/Clip LED**: green = signal, red ≈ near clip; not a fine meter. Use Cantabile or Windows levels for dBFS.

### Windows driver

- Install from [M-Audio drivers](https://www.m-audio.com/drivers) for **ASIO** (class-compliant WDM works but adds latency).
- **1.0.4** on Windows 11 breaks some 32-bit ASIO clients; use **1.0.3** ([community report](https://github.com/mdias/rs_asio/issues/577)).
- Installer can fail if MSVC++ 2012 redistributable is broken — uninstall x86/x64 2012 packages, reboot, retry ([Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/3905659/i-cant-install-the-m-audio-m-track-solo-driver)).
- Prefer a **rear motherboard USB-A port**; avoid flaky hubs/adapters if you hear clicks/dropouts.

### Gain staging

- Set input gain so the **loudest realistic speech** peaks around **−10 to −12 dBFS** in the host or Windows meter; normal speech averages near **−18 dBFS**.
- The knob gets aggressive in the **top 10–15%** of rotation — stay around **11–1 o'clock** if possible.
- Headroom matters: EQ and compression add gain; recording hot leaves no margin for boosts.

See [`audio/fundamentals.md`](./audio/fundamentals.md) for dBFS and gain-staging theory.

### Monitor mix (Direct/USB)

- **Direct:** hear the mic preamp with negligible latency — use while setting physical gain.
- **USB:** hear what the PC plays back — use when checking the **processed** chain (adds buffer latency, usually acceptable for meetings).

### Phantom power

- **Off** for XM8500. Modern balanced dynamics tolerate phantom on both legs, but it is unnecessary.
- Toggle phantom **off** before plugging/unplugging XLR to avoid thumps.

### Sample rate in Windows

Recording device → Properties → Advanced → **2 channel, 16 bit, 48000 Hz**.

For Cantabile + VB-CABLE, also match host engine, cable `Internal SR`, and `CABLE Input` / `CABLE Output` advanced formats. See [`implementation-plans/cantabile-vb-cable.md`](./implementation-plans/cantabile-vb-cable.md).

### Common issues

| Symptom | Things to try |
|---------|----------------|
| Clicks / dropouts | Different USB port, larger ASIO buffer (256–512), no hub |
| Ground hum | USB isolator, laptop on battery, separate ground paths |
| Driver won't install | Fix MSVC 2012 redistributable, use driver 1.0.3 |
| Gain feels “touchy” | Back off rotation; verify peaks in software, not only the LED |

## Behringer XM8500

### Character

- Budget cardioid dynamic — often compared to SM58; **warmer low mids**, strong **~4 kHz presence** (benefits from EQ/de-ess in software).
- Cardioid: rejects rear; sides thin past ~45° — point the capsule at your mouth (or slightly off-axis for plosives).

### Placement

| Distance | Effect |
|----------|--------|
| **~10 cm** (sweet spot) | Full body, manageable proximity bass |
| **< 5 cm** | Boomy, more plosives and breath |
| **> 20 cm** | Thinner, more room, more preamp gain (noisier) |

- **Off-axis:** aim past the corner of the mouth so plosive air misses the diaphragm.
- **Pop filter:** built-in foam is weak; use external filter ([Podcastage review](https://podcastage.com/rev/xm8500re)).
- **Shock mount / boom:** recommended if you type on the desk — handling noise is a known weakness.

### Proximity effect

Close placement boosts lows below ~250 Hz. The chain’s **HPF ~80–100 Hz** in TDR Nova tames rumble; you can use distance for “radio warmth” or back off if boomy.

### Gain hunger

Hotter than SM7B; **no Cloudlifter/FetHead** needed for close speech on the Solo. Consider a booster only if you mic far away or run the Solo gain past ~2 o'clock with audible hiss.

## Combined combo

**Preamp adequate?** Yes for 5–15 cm speech. The Solo’s 54 dB is enough for XM8500-level output.

**When to revisit hardware**

- Move to far-field placement or a low-output mic (SM7B, ribbon).
- Hear hiss with gain under ~75% of rotation — try closer mic technique before a booster.
- Need 24-bit headroom for heavy in-the-box gain — M-Track **Duo** is the upgrade path (Solo is 16-bit max).

## See also

- [`audio/fundamentals.md`](./audio/fundamentals.md) — gain staging, voice frequency ranges
- [`audio/signal-chain.md`](./audio/signal-chain.md) — HPF and EQ goals for this mic
- [`implementation-plans/cantabile-vb-cable.md`](./implementation-plans/cantabile-vb-cable.md) — hardware steps in the active runbook
