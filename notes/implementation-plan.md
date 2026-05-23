# Implementation Plan

> **Status:** placeholder. Populated in Phase 3 after all research completes. See [`../TODO.md`](../TODO.md).

Section 1 below is the checklist (2-level deep). Section 2 below is the elaborated walkthrough for each checklist item.

---

## Section 1 — Checklist

### 1. Hardware bring-up

- [ ] Connect XM8500 to M-Track Solo channel 1 via XLR
- [ ] Plug M-Track Solo USB into PC
- [ ] Confirm Windows recognizes the device as both playback and capture
- [ ] Set gain knob: speak at normal volume, target peaks around -12 dBFS
- [ ] Confirm phantom power is **OFF** (XM8500 is dynamic)

### 2. Driver & sample rate

- [ ] Install M-Audio driver (if needed beyond Windows class-compliant)
- [ ] Set sample rate to 48 kHz, 16/24-bit in Windows Sound settings
- [ ] Set same sample rate in driver control panel (if exists)

### 3. Equalizer APO install

- [ ] Download latest APO
- [ ] Run installer, select **M-Track Solo capture device** (not playback)
- [ ] Reboot
- [ ] Verify APO loaded: open Configurator, confirm capture device listed

### 4. Plugin install

- [ ] Install TDR Nova (VST3 → APO's VST plugins folder)
- [ ] Install TDR Kotelnikov
- [ ] Install rnnoise VST wrapper
- [ ] Install TDR Limiter 6 GE *(if Phase 1 confirms needed)*

### 5. Chain configuration

- [ ] Open APO `config.txt` for the M-Track capture device
- [ ] Add `VSTPlugin:` lines in chain order *(exact order TBD by Phase 1b research)*
- [ ] Save, reload APO

### 6. Plugin tuning

- [ ] TDR Nova #1 (HPF + static EQ): tune per `vst-plugins/tdr-nova.md`
- [ ] TDR Kotelnikov (compressor): tune per `vst-plugins/tdr-kotelnikov.md`
- [ ] TDR Nova #2 (dynamic de-esser): tune per `vst-plugins/tdr-nova.md`
- [ ] rnnoise (denoise): tune per `vst-plugins/rnnoise.md`
- [ ] TDR Limiter 6 GE (brick-wall): tune per `vst-plugins/tdr-limiter-6-ge.md`

### 7. Verification

- [ ] Test in voice meter (Windows Sound → Recording → device → Listen)
- [ ] Test in Discord / Teams / Zoom call
- [ ] Record a short sample, check loudness (~-16 LUFS for voice), no clipping
- [ ] Stress-test: laugh, cough, type loudly — confirm limiter catches peaks
- [ ] Confirm CPU usage acceptable

---

## Section 2 — Elaborated walkthrough

> *To be filled in Phase 3, one subsection per checklist item above. Each subsection links to relevant `notes/audio/` or `notes/vst-plugins/` deep notes.*

### 1.x — Hardware bring-up (TBD)
### 2.x — Driver & sample rate (TBD)
### 3.x — Equalizer APO install (TBD)
### 4.x — Plugin install (TBD)
### 5.x — Chain configuration (TBD)
### 6.x — Plugin tuning (TBD)
### 7.x — Verification (TBD)
