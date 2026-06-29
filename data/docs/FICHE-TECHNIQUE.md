# SCANDIAG® DX.TSCANPB — Fiche technique consolidée

> Analyseur connecté d'usure des disques de frein et pneus (laser + caméra).
> FACOM (Stanley Black & Decker). **Produit arrêté — défi RSE.**
> OEM : **TEXA S.p.A.** (Italie). Composants relevés physiquement par l'équipe.

---

## Identité

| Champ | Valeur |
|---|---|
| Référence FACOM | DX.TSCANPB (variante DX.TSCANTPF) |
| EAN | 3662424156687 |
| OEM fabricant | TEXA S.p.A., Monastier di Treviso, Italie |
| Produit TEXA v1 | TEXA Laser Examiner (G12550) |
| Produit TEXA v2 | TEXA Laser Examiner 2 (hardware différent — MCU Infineon CYW20706) |
| Fonction | Mesure d'usure disques de frein + pneus sans dépose de roues |
| Précision | **0.1 mm** |

---

## Alimentation

| Champ | Valeur |
|---|---|
| Batterie | **LP602248** — Li-Polymer 3,7 V / ~620 mAh (~2,3 Wh) |
| Format batterie | 60 × 22 × 48 mm |
| Autonomie | ~500 mesures / charge (~60 véhicules) |
| Connecteur charge | USB Mini-B |
| Chargeur externe | SMI10-5-I38 — entrée 100–240 V / sortie 5 V / 2 A |
| Absorption outil | 5 V / 500 mA max |
| Temps de charge | ~4 h |

---

## Microcontrôleur principal

| Champ | Valeur |
|---|---|
| Référence | **STM32F429NIH6** (STMicroelectronics) |
| Architecture | ARM Cortex-M4 @ **180 MHz** avec FPU |
| Flash interne | 2 MB |
| SRAM interne | 256 KB |
| Interface caméra | **DCMI** (Digital Camera Interface, 8/10/12/14 bits) |
| Interface SDRAM | **FMC** (Flexible Memory Controller) → IS42S16400J |
| USB | OTG HS/FS (→ port USB Mini-B) |
| Périphériques | SPI×6, I²C×3, UART×8, Timers→PWM laser |
| Package | BGA 216 (NIH) |
| SDK | STM32CubeIDE (gratuit), HAL/LL, FreeRTOS possible |
| Flash firmware | Via **ST-Link / SWD** (JTAG pads sur PCB) ou USB DFU |

---

## Bluetooth

| Champ | Valeur |
|---|---|
| Module | **WT12A** (Bluegiga / Silicon Labs) |
| Standard | Bluetooth **2.0+EDR** |
| Classe | Class 2 (4 dBm, ~10 m) |
| Firmware | **iWRAP** (pile BT complète embarquée) |
| Interface STM32 | UART (RX/TX) |
| Profils BT | SPP, HID, A2DP... |
| Drivers PC | WIDCOMM™ 1.4.2+, TOSHIBA™ 4.0+, Microsoft™ (tous BT 2.0 EDR) |
| Bande RF | 2,4 GHz (2402–2483,5 MHz) |

---

## Mémoire externe

| Champ | Valeur |
|---|---|
| Référence | **IS42S16400J** (ISSI) |
| Type | SDRAM 64 Mbit = **8 MB** |
| Organisation | 4M × 16-bit × 4 banks |
| Interface | Parallèle 16-bit (FMC du STM32F429) |
| Rôle | Buffer d'images caméra (1 frame ≈ 1 MB pour 1MP) |

---

## Optique

| Champ | Valeur |
|---|---|
| Laser | Diode verte **510–530 nm**, classe **3R** (< 5 mW) |
| Interface driver | PWM via Timer STM32F429 → transistor/driver courant constant |
| Caméra CMOS | **1 Mpx WXGA (1280×800), 30 fps** — module à confirmer (8CO98KAZ87?) |
| Interface caméra | DCMI 8/10-bit sur STM32F429 |

---

## Divers

| Champ | Valeur |
|---|---|
| Diode protection | **9DA15 / RB151** (circuit charge/protection batterie) |
| Inconnu | **8CO98KAZ87** — probablement caméra CMOS ou driver laser (à identifier) |
| UI | 1 bouton multifonction + LED RGB |
| LED | Bleu = pas BT · Vert = connecté/charge |
| Poids outil | ~90 g |
| Dimensions | ~250 × 40 × 20 mm |
| Temp. fonctionnement | 0 à 40 °C |
| Conformité | 2014/53/UE (RED), 2011/65/EU (RoHS), 2014/30/EU (EMC) |

---

## Interfaces disponibles (réemploi)

| Interface | Source | Signal | Potentiel |
|---|---|---|---|
| SWD / JTAG | STM32F429 (pads PCB) | 3,3V debug | Reflash firmware custom |
| USB Mini-B | STM32F429 OTG | 5V / USB | Charge + DFU firmware |
| UART (×8) | STM32F429 | 3,3V | GPS, modules externes, debug |
| SPI (×6) | STM32F429 | 3,3V | Capteurs, SD card, écran |
| I²C (×3) | STM32F429 | 3,3V | OLED, IMU, TOF, capteurs |
| DCMI | STM32F429 → caméra | 3,3V | Flux vidéo custom |
| PWM laser | STM32F429 Timer | 3,3V/5V | Contrôle laser on/off |
| GPIOs | STM32F429 | 3,3V | Bouton, LED, actionneurs |
| UART → WT12 | STM32F429 ↔ WT12 | 3,3V | Protocole BT custom (iWRAP AT) |

---

## Datasheets archivées

| Puce | Fichier |
|---|---|
| STM32F429NIH6 | `datasheets/STM32F429NIH6.pdf` |
| WT12A Bluetooth | `datasheets/WT12A.pdf` |
| IS42S16400J SDRAM | `datasheets/IS42S16400J.pdf` |
| OV9282 caméra (probable) | `datasheets/OV9282.pdf` |
| LM3409 driver laser | `datasheets/LM3409.pdf` |
| BQ24074 chargeur | `datasheets/BQ24074.pdf` |

---

## ⚠️ Sécurité

> **Batterie LP602248 Li-Po** : ne jamais court-circuiter, percer ou chauffer.
> Déconnecter avant manipulation des PCB.
>
> **Laser 520 nm classe 3R** : ne jamais pointer vers les yeux.
> Lunettes de protection 520 nm obligatoires lors des tests avec laser alimenté.
