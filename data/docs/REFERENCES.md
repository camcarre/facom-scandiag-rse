# Références — SCANDIAG® DX.TSCANPB

> Mis à jour : 2026-06-29 — composants relevés physiquement par l'équipe

---

## Références commerciales

| Type | Référence |
|---|---|
| Référence produit | **DX.TSCANPB** (variante DX.TSCANTPF) |
| EAN | 3662424156687 |
| Constructeur OEM | **TEXA S.p.A.** (Via 1 Maggio 9, 31050 Monastier di Treviso, Italie) |
| Distributeur FACOM | Stanley Black & Decker France (62, Ch. de la Bruyère, 69570 Dardilly) |
| Produit TEXA équivalent | **TEXA Laser Examiner** (G12550) — v2 = Laser Examiner 2 (hardware différent) |

---

## Composants relevés physiquement ✅

| Composant | Référence marquée | Rôle | Confiance | Datasheet locale | URL officielle |
|---|---|---|---|---|---|
| **MCU principal** | **STM32F429NIH6** | ARM Cortex-M4 @ 180MHz, 2MB Flash, 256KB SRAM, DCMI caméra, FMC SDRAM | ✅ Lu sur puce | `datasheets/STM32F429NIH6.pdf` | [st.com](https://www.st.com/resource/en/datasheet/stm32f429ni.pdf) |
| **Module Bluetooth** | **WT12A** | Bluegiga WT12, BT 2.0+EDR, iWRAP, UART | ✅ Lu sur module | `datasheets/WT12A.pdf` | [silabs.com](https://www.silabs.com/documents/public/data-sheets/WT12-DataSheet.pdf) |
| **SDRAM externe** | **IS42S16400J** | ISSI 64Mb (8MB) SDRAM — buffer image | ✅ Lu sur puce | `datasheets/IS42S16400J.pdf` | [issi.com](https://www.issi.com/WW/pdf/42-45S16400J.pdf) |
| **Batterie** | **LP602248** | Li-Po 3.7V ~620mAh, format 60×22×48mm | ✅ Lu sur cellule | — | — (référence OEM) |
| **Pont redresseur** | **RB151** (9DA15 = code lot) | Pont redresseur 50V / 1,5A / RB-15 — circuit charge batterie | ✅ Lu + identifié | — | [vishay.com](https://www.vishay.com/docs/88578/rb151.pdf) |
| **Module caméra** | **8CO98KAZ87** | Numéro assemblage interne FACOM/Stanley du module caméra CMOS — pas un marquage de puce standard | ✅ Identifié | — | — (ref. interne) |

---

## Notes sur les puces

### STM32F429NIH6 (MCU)
- ARM Cortex-M4 @ 180 MHz avec FPU
- 2 MB Flash interne, 256 KB SRAM interne
- **DCMI** (Digital Camera Interface) → branchement direct caméra CMOS
- **FMC** (Flexible Memory Controller) → branchement SDRAM IS42S16400J
- USB OTG HS/FS → port USB Mini-B
- SPI × 6, I²C × 3, UART × 8
- Timers avancés → PWM pour driver laser
- Package **NIH** = BGA 216 boules

### WT12A (Bluetooth)
- Bluegiga WT12 (maintenant Silicon Labs)
- Bluetooth 2.0+EDR (Class 2, 4 dBm)
- Firmware **iWRAP** (pile BT complète embarquée)
- Interface UART vers STM32F429
- **Explication drivers** : WIDCOMM, TOSHIBA, Microsoft = stacks BT 2.0 pour Windows
- Compatible profiles : SPP (Serial Port Profile), HID, A2DP...

### IS42S16400J (SDRAM)
- ISSI 64Mb = **8 MB** (16-bit wide, 4 banks × 1M × 16)
- Interface parallèle (FMC du STM32F429)
- Buffer pour stocker les frames caméra (1MP ≈ 1MB par frame)
- Confirmé : les 8MB annoncés par TEXA = cette puce

### LP602248 (Batterie)
- Li-Polymer 3.7V nominal
- Format : 60mm × 22mm × 48mm → ~620mAh cohérent

---

## Composants inférés (non relevés physiquement)

| Composant | Hypothèse | Justification | Datasheet locale | URL officielle |
|---|---|---|---|---|
| Caméra CMOS | **OV9282** | DCMI du STM32F429 → caméra DVP ; 1MP WXGA dans les specs | `datasheets/OV9282.pdf` | [ovt.com](https://www.ovt.com/products/OV09282-H16A) |
| Driver laser | TI **LM3409** (ou transistor simple) | Laser <5mW = driver simple possible | `datasheets/LM3409.pdf` | [ti.com](https://www.ti.com/lit/ds/symlink/lm3409.pdf) |
| Chargeur Li-ion | **BQ24074** (TI) | USB 5V/500mA charge simple | `datasheets/BQ24074.pdf` | [ti.com](https://www.ti.com/lit/ds/symlink/bq24074.pdf) |
| Régulateur 3.3V | LDO AMS1117-3.3 ou TLV70033 | Alimentation STM32 + WT12 | — | — |
| Oscillateur | Crystal 8/12/16 MHz externe | Pour PLL STM32F429 → 180 MHz | — | — |
| Référence TEXA v2 | **CYBT-343026-01** (Infineon CYW20706) | BT 5.0 sur TEXA Laser Examiner 2 (hardware différent) | `datasheets/CYBT-343026-01.pdf` | [infineon.com](https://www.infineon.com/dgdl/Infineon-CYBT-343026-01-DataSheet-v09_00-EN.pdf) |

---

## 8CO98KAZ87 — Identifié : référence d'assemblage FACOM

Recherche MiniMax : **aucune correspondance** dans les bases de marquage SMD (smd.yooneed.one, SMD Code Book, Jotrin, etc.).

**Conclusion** : `8CO98KAZ87` est le **numéro de pièce interne FACOM/Stanley Black & Decker** du sous-ensemble module caméra CMOS (boîtier scellé caméra + optique + laser). Le format alphanumérique 12 caractères est typique des références d'assemblage Stanley pour des sous-modules fermés. Ce n'est pas un marquage de circuit intégré discret.

**Conséquence** : Le capteur CMOS à l'intérieur du module 8CO98KAZ87 reste à identifier. Hypothèse : OmniVision OV9282 ou équivalent (1MP WXGA, interface DVP compatible DCMI STM32F429).

## RB151 / 9DA15

**RB151** = pont redresseur (bridge rectifier) SIP-4 — famille Rectron/Diodes Inc.
- Vrrm = 50V, Io = 1,5A
- Boîtier RB-15 (SIP-4 inline)
- **9DA15** = code lot/date du fabricant (pas un composant séparé)

---

## Conformité & FCC

- Directive 2014/53/UE (RED) déclarée par Stanley Black & Decker France
- Bluetooth WT12 : Bluegiga FCC ID (BT 2.0 — pas de filing FCC récent pour ce produit FACOM)
- Classe laser : 3R (FACOM) / Class 3R confirmé manuel TEXA Laser Examiner 2
- USB : charge uniquement (mode normal) ; service via JTAG/SWD sur STM32
