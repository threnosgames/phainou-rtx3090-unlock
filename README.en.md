<!-- phainou · Threnos Games -->
```
ᚠ ᚨ ᛁ ᚾ ᛟ ᚢ   ░▒▓  p h a i n o u  ▓▒░   Threnos Games
ᚠᚨᛁᚾᛟᚢ ░ ᚢ ░ ᚢᚡ ░ ⚡ ♨ ≋ ◴ ▓ ⟁ ↺ ⌬ ░ 1 0 1 1 ░ GA102 ░ 0 1 1 0
```

# ᚠᚨᛁᚾᛟᚢ ░ phainou

**Threnos Games** · Tensor unlock, undervolt and evidence for RTX 3090 (GA102)

**ᛚ Language:** [Türkçe](README.md) · English (this page) · [简体中文](README.zh-CN.md) · [Русский](README.ru.md)

## ⌗ Motherboard differences · B360 / B760

The method in this repository has been tried on two motherboards. The program is the same, the official nv-uefi-unlocker v2.2.1; the board settings and slot speed differ. The older sections below are the B360 record and are unchanged.

|  | ASUS TUF B360-PRO GAMING | MSI PRO B760-P WIFI DDR4 (MS-7D98, BIOS 1.G0) |
|---|---|---|
| Secure Boot | already off | was on, turned off in BIOS |
| Slot | PCIe 3.0 x16 | PCIe 4.0 x16 |
| Boot menu | F8 → USB | F11 → USB |
| Confirmation | Space or Enter within 30 seconds | same |
| PC → card transfer | 13.1 GB/s | 22.9–24.6 GB/s |
| Result | unlocked (section below) | unlocked (25 Dec 2026) |

### B760 measurement (25 Dec 2026)

| Path | Role | Locked | Unlocked | Ratio |
|---|---|---:|---:|---:|
| fp16_fp32acc | primary | 70.06 | 115.56 | ×1.65 |
| bf16_fp32acc | primary | 69.27 | 131.89 | ×1.90 |
| tf32 | primary | 35.67 | 65.80 | ×1.84 |
| fp16_fp16acc | ⟁ control | 130.27 | 130.74 | ×1.00 |
| fp32 | ⟁ control | 24.88 | 24.98 | ×1.00 |

✓ `seikilos compare` verdict: **discriminative: YES**. Same card, driver (610.88), script and protocol: cuBLAS GEMM, 4096³, 10 warm-up + 100 measured iterations, median TFLOPS. The iteration count differs from the older B360 run, so do not compare the ratios of the two tables one to one.

- Turning Secure Boot off was not enough: after a normal boot both cards were still locked.
- With no key pressed for 30 seconds at the confirmation screen, the program went on to Windows without writing anything; the cards stayed locked.
- The RTX 3090 and the RTX 3060 were unlocked together in the same USB boot (2 attempted, 0 skipped).
- The undervolt profile has not been measured again on this board. Behaviour after sleep has not been tested either.
- Before turning Secure Boot off, check your BitLocker recovery key and any games that require Secure Boot.

⌬ Raw evidence: [`measurements/board-msi-b760/locked.json`](measurements/board-msi-b760/locked.json), [`measurements/board-msi-b760/unlocked.json`](measurements/board-msi-b760/unlocked.json)

## ᛊ Identity

| | |
|---|---|
| Card | Zotac NVIDIA GeForce RTX 3090 Trinity (24 GB) |
| Chip | GA102 |
| Slot | PCIe 3.0 x16 |
| Name | ᚠᚨᛁᚾᛟᚢ `phainou` |

## ᛟ Name meaning

All three repositories take their names from the **Seikilos epitaph**. This tombstone was found in Aydın, near ancient Tralles. It carries the oldest complete surviving song with its musical notation (c. 1st century AD). The first line of the song is **Ὅσον ζῇς, φαίνου** (*hoson zēs, phainou*): "while you live, shine".

| Repository | Word | Meaning | Contents |
|---|---|---|---|
| [seikilos-gpu-bench](https://github.com/threnosgames/seikilos-gpu-bench) | Seikilos | the man who had the stone inscribed | GPU measurement and evidence audit tools |
| **phainou-rtx3090-unlock** ← | φαίνου · phainou | "shine" | RTX 3090, the stronger card |
| [hoson-rtx3060-unlock](https://github.com/threnosgames/hoson-rtx3060-unlock) | ὅσον · hoson | "while, as long as" | RTX 3060 |

The names describe a record: measured, written down, kept.

## ᚢ Tensor unlock

| Path | Role | Stock | Unlocked | Ratio |
|---|---|---:|---:|---:|
| fp16_fp32acc | primary | 69.42 | 118.79 | ×1.71 |
| bf16_fp32acc | primary | 69.35 | 129.48 | ×1.87 |
| tf32 | primary | 33.79 | 65.31 | ×1.93 |
| fp16_fp16acc | ⟁ control | 133.13 | 131.96 | ×0.99 |
| fp32 | ⟁ control | 23.59 | 25.08 | ×1.06 |

✓ Verdict: **discriminative: YES**, control paths flat. Tool: nv-uefi-unlocker v2.2.1. Date: 2026-12-08. Measurement: cuBLAS GEMM, 4096³, 300 iterations, median TFLOPS.

Both cards together (9 Dec 2026, v2.2.1): primary paths ×1.77–1.93, controls flat.

⌬ Evidence JSON files and the audit tool: [seikilos](https://github.com/threnosgames/seikilos-gpu-bench) (`fixtures/phainou/`).

### How

1. ⌬ Read-only hardware report: seikilos `tools/measure/DONANIM_KONTROLU.cmd`.
2. ▓ Stock measurement: seikilos `tools/measure/benchmark_baseline.py`.
3. ᚢ Prepare the official nv-uefi-unlocker release on a USB stick as its own documentation describes; confirm from the USB stick at boot.
4. ▓ Measure again with the same script and protocol.
5. ✓ Compare with `python -m seikilos compare`. If the control paths are not flat, the result is rejected.

### ⚠ Know before you try

- ↺ **Not persistent.** Nothing is written to the VBIOS. Repeat on every cold boot. Booting without USB, or sleep (S3), returns to stock.
- ⚠ The gain appears only in **FP32-accumulate Tensor** work. Games gain **nothing**.
- ⚠ One attempt to automate boot without USB crashed with `VIDEO_TDR_FAILURE (0x116)`. Recommended: manual boot from USB.
- ⊘ This repository contains **no** NVIDIA firmware files, unlocker binaries or machine-specific boot backups.
- § Use at your own risk. Check your warranty terms.

## ᚢᚡ Undervolt profile

| Profile | ⟁ Curve | ⚡ Power | ≋ Fan |
|---|---|---|---|
| `phainou-uv-v2` | stock curve +105 MHz, 1800 MHz from 875 mV | 91 % = 318.5 W | untouched (FanControl) |

`profiles/phainou-uv-v2.cfg` is an MSI Afterburner `[Profile4]` section (fan fields empty). `profiles/phainou-uv-v2_vf.csv` is the same curve in readable form. Apply and rollback scripts: seikilos `tools/tuning/`.

## ⌬ Measurements (14 Dec 2026)

| Setting | ▓ Load | ♨ max °C | ⚡ W | ◴ MHz | FurMark FPS |
|---|---|---:|---:|---:|---:|
| stock 350 W | FurMark | 75 | 349 | 1535 | 202 |
| v1 350 W* | FurMark | 71 | 349 | 1385 | 186 |
| v2 350 W | FurMark | 72 | 349 | 1590 | 201 |
| **phainou-uv-v2** | FurMark | 69 | 319 | 1409 | 197 |
| **phainou-uv-v2** | GTA 5 min | 54 | 193 | 1785 | — |
| **phainou-uv-v2** | GTA 5 min (2) | 55 | 186 | 1795 | — |

Values are averages of the last 60 s under load. Raw logs: `measurements/raw/`.

vs stock: −2.5 % FPS, −30 W, −5 °C. In game (GTA): ~190 W, 1785–1800 MHz, below 55 °C.

\* The v1 curve was faulty (−250 MHz below 850 mV); fixed in v2.

⚠ Every card is different. Check stability and temperature on your own card first.

## ᛗ Related repositories

- [seikilos](https://github.com/threnosgames/seikilos-gpu-bench): GEMM evidence auditor and shared tools
- [ᚺᛟᛊᛟᚾ hoson](https://github.com/threnosgames/hoson-rtx3060-unlock): RTX 3060 node

## § License

MIT, see [LICENSE](LICENSE). nv-uefi-unlocker is a separate project (GPL-2.0) and is not in this repository.

---
**Threnos Games** · ᚠᚨᛁᚾᛟᚢ · github.com/threnosgames/phainou-rtx3090-unlock
