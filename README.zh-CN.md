<!-- phainou · Threnos Games -->
```
ᚠ ᚨ ᛁ ᚾ ᛟ ᚢ   ░▒▓  p h a i n o u  ▓▒░   Threnos Games
ᚠᚨᛁᚾᛟᚢ ░ ᚢ ░ ᚢᚡ ░ ⚡ ♨ ≋ ◴ ▓ ⟁ ↺ ⌬ ░ 1 0 1 1 ░ GA102 ░ 0 1 1 0
```

# ᚠᚨᛁᚾᛟᚢ ░ phainou

**Threnos Games** · RTX 3090（GA102）的 Tensor 解锁、降压与证据

**ᛚ 语言:** [Türkçe](README.md) · [English](README.en.md) · 简体中文（本页） · [Русский](README.ru.md)

## ⌗ 主板差异 · B360 / B760

本仓库的方法已在两块主板上试过。程序相同，都是官方 nv-uefi-unlocker v2.2.1；不同的是主板设置和插槽速度。下方较早的章节是 B360 的记录，未作改动。

|  | ASUS TUF B360-PRO GAMING | MSI PRO B760-P WIFI DDR4（MS-7D98，BIOS 1.G0） |
|---|---|---|
| Secure Boot | 原本已关闭 | 原本开启，已在 BIOS 中关闭 |
| 插槽 | PCIe 3.0 x16 | PCIe 4.0 x16 |
| 启动菜单 | F8 → U 盘 | F11 → U 盘 |
| 确认 | 30 秒内按 Space 或 Enter | 相同 |
| PC → 显卡传输 | 13.1 GB/s | 22.9–24.6 GB/s |
| 结果 | 已解锁（见下方章节） | 已解锁（2026 年 12 月 25 日） |

### B760 测量（2026 年 12 月 25 日）

| 路径 | 角色 | 锁定 | 解锁 | 比值 |
|---|---|---:|---:|---:|
| fp16_fp32acc | 主要 | 70.06 | 115.56 | ×1.65 |
| bf16_fp32acc | 主要 | 69.27 | 131.89 | ×1.90 |
| tf32 | 主要 | 35.67 | 65.80 | ×1.84 |
| fp16_fp16acc | ⟁ 对照 | 130.27 | 130.74 | ×1.00 |
| fp32 | ⟁ 对照 | 24.88 | 24.98 | ×1.00 |

✓ `seikilos compare` 结论：**能有效区分：是**。显卡、驱动（610.88）、脚本和协议均相同：cuBLAS GEMM，4096³，10 次预热 + 100 次测量，TFLOPS 中位数。迭代次数与较早的 B360 测量不同，请勿将两张表的比值直接一一对比。

- 仅关闭 Secure Boot 并不够：正常启动后两张卡仍处于锁定状态。
- 在确认界面 30 秒内没有按键时，程序未写入任何内容便进入 Windows，显卡保持锁定。
- RTX 3090 和 RTX 3060 在同一次 U 盘启动中一起解锁（尝试 2 张，跳过 0 张）。
- 降压配置尚未在这块主板上重新测量，睡眠后的情况也未测试。
- 关闭 Secure Boot 之前，请确认 BitLocker 恢复密钥，以及是否有游戏要求开启 Secure Boot。

⌬ 原始证据: [`measurements/board-msi-b760/locked.json`](measurements/board-msi-b760/locked.json), [`measurements/board-msi-b760/unlocked.json`](measurements/board-msi-b760/unlocked.json)

## ᛊ 基本信息

| | |
|---|---|
| 显卡 | Zotac NVIDIA GeForce RTX 3090 Trinity (24 GB) |
| 芯片 | GA102 |
| 插槽 | PCIe 3.0 x16 |
| 名称 | ᚠᚨᛁᚾᛟᚢ `phainou` |

## ᛟ 名称含义

三个仓库的名称都来自**塞基洛斯墓志铭**。这块墓碑发现于土耳其艾登（古城特拉勒斯附近），上面刻有现存最古老的完整歌曲及其乐谱（约公元 1 世纪）。歌曲第一句是 **Ὅσον ζῇς, φαίνου**（*hoson zēs, phainou*）："活着的时候，就要闪耀"。

| 仓库 | 词语 | 含义 | 内容 |
|---|---|---|---|
| [seikilos-gpu-bench](https://github.com/threnosgames/seikilos-gpu-bench) | Seikilos | 立碑刻歌之人的名字 | GPU 测量与证据审计工具 |
| **phainou-rtx3090-unlock** ← | φαίνου · phainou | "闪耀" | RTX 3090，性能更强的显卡 |
| [hoson-rtx3060-unlock](https://github.com/threnosgames/hoson-rtx3060-unlock) | ὅσον · hoson | "只要……的时候；在……期间" | RTX 3060 |

这些名称代表一种记录：测量、写下、留存。

## ᚢ Tensor 解锁

| 路径 | 角色 | 原厂 | 解锁后 | 倍数 |
|---|---|---:|---:|---:|
| fp16_fp32acc | 主要 | 69.42 | 118.79 | ×1.71 |
| bf16_fp32acc | 主要 | 69.35 | 129.48 | ×1.87 |
| tf32 | 主要 | 33.79 | 65.31 | ×1.93 |
| fp16_fp16acc | ⟁ 对照 | 133.13 | 131.96 | ×0.99 |
| fp32 | ⟁ 对照 | 23.59 | 25.08 | ×1.06 |

✓ 结论：**能有效区分：是**，对照路径持平。工具：nv-uefi-unlocker v2.2.1。日期：2026-12-08。测量：cuBLAS GEMM，4096³，300 次迭代，TFLOPS 中位数。

双卡同时解锁（2026 年 12 月 9 日，v2.2.1）：主要路径 ×1.77–1.93，对照路径持平。

⌬ 证据 JSON 文件与审核工具：[seikilos](https://github.com/threnosgames/seikilos-gpu-bench)（`fixtures/phainou/`）。

### 实施步骤

1. ⌬ 只读硬件报告：seikilos `tools/measure/DONANIM_KONTROLU.cmd`。
2. ▓ 原厂状态测量：seikilos `tools/measure/benchmark_baseline.py`。
3. ᚢ 按官方文档将 nv-uefi-unlocker 官方发布版写入 U 盘，开机时从 U 盘确认解锁。
4. ▓ 用同一脚本、同一协议再测一次。
5. ✓ 用 `python -m seikilos compare` 对比。如果对照路径没有持平，结果作废。

### ⚠ 使用前须知

- ↺ **解锁不是永久性的。** 不写入 VBIOS，每次冷启动都要重新执行。不插 U 盘启动或进入睡眠（S3）会恢复原厂状态。
- ⚠ 性能提升只出现在**以 FP32 累加的 Tensor** 运算中。游戏性能**没有**提升。
- ⚠ 有一次尝试不用 U 盘自动启动时出现了 `VIDEO_TDR_FAILURE (0x116)` 崩溃。推荐手动从 U 盘启动。
- ⊘ 本仓库**不包含** NVIDIA 固件文件、解锁程序二进制文件或特定机器的启动备份。
- § 风险自负。请先查看保修条款。

## ᚢᚡ 降压配置

| 配置 | ⟁ 曲线 | ⚡ 功耗 | ≋ 风扇 |
|---|---|---|---|
| `phainou-uv-v2` | 原厂曲线 +105 MHz，875 mV 起锁定 1800 MHz | 91 % = 318.5 W | 不改动（FanControl） |

`profiles/phainou-uv-v2.cfg` 是 MSI Afterburner 的 `[Profile4]` 配置段（风扇字段为空）。`profiles/phainou-uv-v2_vf.csv` 是同一曲线的可读版本。应用与回滚脚本：seikilos `tools/tuning/`。

## ⌬ 测量数据（2026 年 12 月 14 日）

| 设置 | ▓ 负载 | ♨ max °C | ⚡ W | ◴ MHz | FurMark FPS |
|---|---|---:|---:|---:|---:|
| stock 350 W | FurMark | 75 | 349 | 1535 | 202 |
| v1 350 W* | FurMark | 71 | 349 | 1385 | 186 |
| v2 350 W | FurMark | 72 | 349 | 1590 | 201 |
| **phainou-uv-v2** | FurMark | 69 | 319 | 1409 | 197 |
| **phainou-uv-v2** | GTA 5 min | 54 | 193 | 1785 | — |
| **phainou-uv-v2** | GTA 5 min (2) | 55 | 186 | 1795 | — |

数值为负载下最后 60 秒的平均值。原始日志：`measurements/raw/`。

与原厂相比：FPS −2.5 %，功耗 −30 W，温度 −5 °C。游戏中（GTA）：约 190 W，1785–1800 MHz，低于 55 °C。

\* v1 曲线有误（850 mV 以下 −250 MHz），已在 v2 中修正。

⚠ 每块显卡都不同，请先在自己的显卡上检查稳定性和温度。

## ᛗ 相关仓库

- [seikilos](https://github.com/threnosgames/seikilos-gpu-bench)：GEMM 证据审核工具与共用工具
- [ᚺᛟᛊᛟᚾ hoson](https://github.com/threnosgames/hoson-rtx3060-unlock)：RTX 3060 节点

## § 许可证

MIT，见 [LICENSE](LICENSE)。nv-uefi-unlocker 是独立项目（GPL-2.0），不在本仓库中。

---
**Threnos Games** · ᚠᚨᛁᚾᛟᚢ · github.com/threnosgames/phainou-rtx3090-unlock
