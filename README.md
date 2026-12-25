<!-- phainou · Threnos Games -->
```
ᚠ ᚨ ᛁ ᚾ ᛟ ᚢ   ░▒▓  p h a i n o u  ▓▒░   Threnos Games
ᚠᚨᛁᚾᛟᚢ ░ ᚢ ░ ᚢᚡ ░ ⚡ ♨ ≋ ◴ ▓ ⟁ ↺ ⌬ ░ 1 0 1 1 ░ GA102 ░ 0 1 1 0
```

# ᚠᚨᛁᚾᛟᚢ ░ phainou

**Threnos Games** · RTX 3090 (GA102) için Tensor kilidi açma, undervolt ve kanıtlar

**ᛚ Dil:** Türkçe (bu sayfa) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [Русский](README.ru.md)

## ⌗ Anakart farkı · B360 / B760

Bu depodaki yöntem iki anakartta denendi. Program aynı, resmî nv-uefi-unlocker v2.2.1; değişen anakart ayarı ve yuva hızı. Aşağıdaki eski bölümler B360 kaydıdır ve değiştirilmedi.

|  | ASUS TUF B360-PRO GAMING | MSI PRO B760-P WIFI DDR4 (MS-7D98, BIOS 1.G0) |
|---|---|---|
| Secure Boot | zaten kapalıydı | açıktı, BIOS’tan kapatıldı |
| Yuva | PCIe 3.0 x16 | PCIe 4.0 x16 |
| Açılış menüsü | F8 → USB | F11 → USB |
| Onay | 30 saniye içinde Space ya da Enter | aynı |
| PC → kart aktarımı | 13,1 GB/s | 22,9–24,6 GB/s |
| Sonuç | kilit açıldı (aşağıdaki bölüm) | kilit açıldı (25 Ara 2026) |

### B760 ölçümü (25 Ara 2026)

| Yol | Rol | Kilitli | Kilitsiz | Oran |
|---|---|---:|---:|---:|
| fp16_fp32acc | asıl | 70,06 | 115,56 | ×1,65 |
| bf16_fp32acc | asıl | 69,27 | 131,89 | ×1,90 |
| tf32 | asıl | 35,67 | 65,80 | ×1,84 |
| fp16_fp16acc | ⟁ kontrol | 130,27 | 130,74 | ×1,00 |
| fp32 | ⟁ kontrol | 24,88 | 24,98 | ×1,00 |

✓ `seikilos compare` hükmü: **ayırt edici: EVET**. Aynı kart, sürücü (610.88), betik ve protokol: cuBLAS GEMM, 4096³, 10 ısınma + 100 ölçüm turu, medyan TFLOPS. Bu tur sayısı eski B360 ölçümünden farklı; iki tablonun oranlarını birebir karşılaştırma.

- Yalnız Secure Boot’u kapatmak yetmedi: normal açılışta iki kart da kilitli kaldı.
- Onay ekranında 30 saniye tuşa basılmayınca program hiçbir şey yazmadan Windows’a geçti; kartlar kilitli kaldı.
- Aynı USB açılışında RTX 3090 ve RTX 3060 birlikte açıldı (2 kart denendi, 0 atlandı).
- Undervolt profili bu anakartta yeniden ölçülmedi. Uyku sonrası da denenmedi.
- Secure Boot’u kapatmadan önce BitLocker kurtarma anahtarını ve Secure Boot isteyen oyunları kontrol et.

⌬ Ham kanıt: [`measurements/board-msi-b760/locked.json`](measurements/board-msi-b760/locked.json), [`measurements/board-msi-b760/unlocked.json`](measurements/board-msi-b760/unlocked.json)

## ᛊ Kimlik

| | |
|---|---|
| Kart | Zotac NVIDIA GeForce RTX 3090 Trinity (24 GB) |
| Yonga | GA102 |
| Yuva | PCIe 3.0 x16 |
| Ad | ᚠᚨᛁᚾᛟᚢ `phainou` |

## ᛟ Adın anlamı · Name meaning

Üç depo da adını **Seikilos Yazıtı**'ndan alır. Bu mezar taşı Aydın'da, antik Tralleis yakınında bulundu. Üzerinde, notalarıyla birlikte günümüze tam olarak ulaşmış en eski şarkı yazılıdır (yaklaşık MS 1. yüzyıl). Şarkının ilk dizesi **Ὅσον ζῇς, φαίνου** (*hoson zēs, phainou*): "yaşadıkça parla".

| Depo | Sözcük | Anlamı | İçerik |
|---|---|---|---|
| [seikilos-gpu-bench](https://github.com/threnosgames/seikilos-gpu-bench) | Seikilos | taşı yazdıran kişinin adı | GPU ölçüm ve kanıt denetimi araçları |
| **phainou-rtx3090-unlock** ← | φαίνου · phainou | "parla" | RTX 3090, güçlü kart |
| [hoson-rtx3060-unlock](https://github.com/threnosgames/hoson-rtx3060-unlock) | ὅσον · hoson | "yaşadıkça, süresince" | RTX 3060 |

Ad bir kayıt düzenini anlatır: ölçülen, yazıya geçen ve kalan.

## ᚢ Tensor kilidi

| Yol | Rol | Stok | Kilitsiz | Oran |
|---|---|---:|---:|---:|
| fp16_fp32acc | asıl | 69,42 | 118,79 | ×1,71 |
| bf16_fp32acc | asıl | 69,35 | 129,48 | ×1,87 |
| tf32 | asıl | 33,79 | 65,31 | ×1,93 |
| fp16_fp16acc | ⟁ kontrol | 133,13 | 131,96 | ×0,99 |
| fp32 | ⟁ kontrol | 23,59 | 25,08 | ×1,06 |

✓ Hüküm: **ayırt edici: EVET**, kontrol yolları düz. Araç: nv-uefi-unlocker v2.2.1. Tarih: 2026-12-08. Ölçüm: cuBLAS GEMM, 4096³, 300 tur, medyan TFLOPS.

İki kart birlikte (9 Ara 2026, v2.2.1): asıl yollar ×1,77–1,93, kontroller düz.

⌬ Kanıt JSON dosyaları ve denetim aracı: [seikilos](https://github.com/threnosgames/seikilos-gpu-bench) (`fixtures/phainou/`).

### Nasıl

1. ⌬ Salt-okunur donanım raporu: seikilos `tools/measure/DONANIM_KONTROLU.cmd`.
2. ▓ Stok ölçüm: seikilos `tools/measure/benchmark_baseline.py`.
3. ᚢ Resmî nv-uefi-unlocker sürümünü kendi belgesine göre USB belleğe hazırla, açılışta USB'den onayla.
4. ▓ Aynı betik, aynı protokol ile yeniden ölç.
5. ✓ `python -m seikilos compare` ile karşılaştır. Kontrol yolları düz değilse sonuç geçersiz.

### ⚠ Bilinmesi gerekenler

- ↺ **Kalıcı değildir.** VBIOS'a yazılmaz. Her soğuk açılışta yeniden yapılır. USB'siz açılış ya da uyku (S3) stoka döndürür.
- ⚠ Kazanç yalnız **FP32 biriktirmeli Tensor** işlerinde. Oyunlarda kazanç **yoktur**.
- ⚠ USB'siz otomatik açılış denemesi bir kez `VIDEO_TDR_FAILURE (0x116)` çökmesi verdi. Önerilen yol elle, USB'den açılış.
- ⊘ Bu depoda NVIDIA firmware dosyaları, unlocker ikili dosyaları ve makineye özel açılış yedekleri **yoktur**.
- § Kendi riskinle uygula. Garanti koşullarını kontrol et.

## ᚢᚡ Undervolt profili

| Profil | ⟁ Eğri | ⚡ Güç | ≋ Fan |
|---|---|---|---|
| `phainou-uv-v2` | stok eğri +105 MHz, 875 mV'ta 1800 MHz tavan | %91 = 318,5 W | dokunulmaz (FanControl) |

`profiles/phainou-uv-v2.cfg` MSI Afterburner `[Profile4]` bölümüdür (fan alanları boş). `profiles/phainou-uv-v2_vf.csv` aynı eğrinin okunur hâlidir. Uygulama ve geri alma betikleri: seikilos `tools/tuning/`.

## ⌬ Ölçümler (14 Ara 2026)

| Ayar | ▓ Yük | ♨ max °C | ⚡ W | ◴ MHz | FurMark FPS |
|---|---|---:|---:|---:|---:|
| stock 350 W | FurMark | 75 | 349 | 1535 | 202 |
| v1 350 W* | FurMark | 71 | 349 | 1385 | 186 |
| v2 350 W | FurMark | 72 | 349 | 1590 | 201 |
| **phainou-uv-v2** | FurMark | 69 | 319 | 1409 | 197 |
| **phainou-uv-v2** | GTA 5 min | 54 | 193 | 1785 | — |
| **phainou-uv-v2** | GTA 5 min (2) | 55 | 186 | 1795 | — |

Değerler yük altındaki son 60 saniyenin ortalamasıdır. Ham kayıtlar: `measurements/raw/`.

Fabrikaya göre −%2,5 FPS, −30 W, −5 °C. Oyunda (GTA) ~190 W, 1785–1800 MHz, 55 °C altı.

\* v1 eğrisi hatalıydı (850 mV altı −250 MHz), v2 ile düzeltildi.

⚠ Her kart farklıdır. Önce kendi kartında kararlılığı ve sıcaklığı kontrol et.

## ᛗ İlgili depolar

- [seikilos](https://github.com/threnosgames/seikilos-gpu-bench): GEMM kanıt denetçisi ve ortak araçlar
- [ᚺᛟᛊᛟᚾ hoson](https://github.com/threnosgames/hoson-rtx3060-unlock): RTX 3060 düğümü

## § Lisans

MIT, bkz. [LICENSE](LICENSE). nv-uefi-unlocker ayrı bir projedir (GPL-2.0), bu depoda yoktur.

---
**Threnos Games** · ᚠᚨᛁᚾᛟᚢ · github.com/threnosgames/phainou-rtx3090-unlock
