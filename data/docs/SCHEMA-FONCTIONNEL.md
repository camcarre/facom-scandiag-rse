# Schéma fonctionnel — FACOM SCANDIAG® DX.TSCANPB

## Principe de fonctionnement original

Le SCANDIAG mesure l'épaisseur des disques de frein et la profondeur des rainures de pneu **sans déposer les roues**, par triangulation laser + vision CMOS, et envoie le rapport via Bluetooth.

---

## Schéma bloc (alimentations + données)

```
┌─────────────────────────────────────────────────────────────────┐
│                    FACOM SCANDIAG DX.TSCANPB                    │
│                                                                 │
│  ┌─────────────┐                                               │
│  │  Batterie   │  Li-ion 3,7 V / 620 mAh                     │
│  │  (cellule)  │                                               │
│  └──────┬──────┘                                               │
│         │ 3,7 V                                                │
│  ┌──────▼──────┐    ┌─────────────────────┐                  │
│  │  Chargeur   │◄───│  USB Mini-B          │                  │
│  │  Li-ion     │    │  (charge + UART/TTL) │                  │
│  └──────┬──────┘    └─────────────────────┘                  │
│         │                                                      │
│  ┌──────▼──────────────────────────────────────┐             │
│  │          DC-DC / Régulateurs                │             │
│  │  Boost → 5V (laser/cam)  LDO → 3,3V (MCU) │             │
│  └──┬──────────────┬──────────────┬────────────┘             │
│     │ 5V           │ 3,3V         │ 5V                       │
│  ┌──▼──────┐  ┌────▼───────┐  ┌──▼───────────┐             │
│  │ Driver  │  │    MCU     │  │ Module BT    │             │
│  │ laser   │  │ (ARM MCU)  │  │ (Bluetooth)  │◄──────────── ─┐
│  │         │  │            │  │ WIDCOMM/CSR  │              │
│  └──┬──────┘  │  ┌───────┐ │  └──────────────┘              │
│     │PWM/GPIO │  │ Flash │ │                                 │
│  ┌──▼──────┐  │  │ Mem.  │ │  ┌────────────────────┐       │
│  │  Laser  │  │  └───────┘ │  │  Caméra CMOS       │       │
│  │  vert   │  │            ◄──┤  Module + objectif  │       │
│  │ ~520 nm │  │  DVP/MIPI  │  │  DVP ou I2C conf.  │       │
│  │ classe  │  └────────────┘  └────────────────────┘       │
│  │ 3R      │                                                │
│  └─────────┘  ┌────────────────────────────────────┐      │
│               │  Interface utilisateur              │      │
│               │  1× Bouton multifonction            │      │
│               │  1× LED RGB (Bleu/Vert/Rouge)       │      │
│               └────────────────────────────────────┘      │
│                                                             │
│                            ┌──────────────────────────┐   │
│                            │  PC Windows 10 / Android  │◄──┘
│                            │  (via Bluetooth)          │
│                            └──────────────────────────┘
└─────────────────────────────────────────────────────────────────┘
```

---

## Schéma Mermaid (interfaces détaillées)

```mermaid
flowchart TD
    BAT["🔋 Batterie LP602248\nLi-Po 3,7V / 620mAh"]
    USB["🔌 USB Mini-B\n(Charge + DFU firmware)"]
    CHG["Chargeur Li-ion\nMCP73831 / BQ24074"]
    DIODE["Diode 9DA15/RB151\n(protection batterie)"]
    DCDC["DC-DC / LDO\n3,3V pour logique"]
    MCU["STM32F429NIH6\nARM Cortex-M4 @ 180MHz\n2MB Flash · 256KB SRAM"]
    SDRAM["IS42S16400J\nSDRAM 8MB\n(buffer frames)"]
    BT["WT12A\nBluegiga BT 2.0+EDR\niWRAP UART"]
    CAM["Caméra CMOS\n1MP WXGA 30fps\n(8CO98KAZ87 ?)"]
    DRV["Driver Laser\n(PWM Timer STM32)"]
    LAS["Diode Laser\nVerte ~520 nm\nClasse 3R"]
    BTN["Bouton\nMultifonction"]
    LED["LED RGB"]
    HOST["PC Windows / Android\n(WIDCOMM BT 2.0)"]

    USB -->|5V| CHG
    CHG --- DIODE
    DIODE -->|3,7V protégé| BAT
    BAT -->|3,7V| DCDC
    DCDC -->|3,3V| MCU
    DCDC -->|3,3V| BT
    DCDC -->|3,3V/2,8V| CAM
    DCDC -->|5V/3,3V| DRV

    MCU <-->|FMC 16-bit| SDRAM
    MCU <-->|DCMI 8-bit| CAM
    MCU -->|Timer PWM| DRV
    DRV -->|courant constant| LAS
    MCU <-->|UART| BT
    MCU <-->|GPIO| BTN
    MCU -->|GPIO PWM| LED
    USB <-->|USB OTG| MCU

    BT <-.->|Bluetooth 2.0+EDR| HOST
```

---

## Interfaces disponibles (récapitulatif)

| Interface | Signal | Niveau | Usage d'origine |
|---|---|---|---|
| USB Mini-B | UART/TTL (probable) | 3,3V ou 5V | Firmware update |
| DVP / MIPI CSI | Données caméra | 3,3V | Acquisition images |
| PWM laser driver | PWM ou constant current | 5V | Contrôle laser |
| SPI/QSPI | Flash mémoire | 3,3V | Stockage calibration |
| UART | Module BT | 3,3V | Communication BT |
| GPIO | Bouton + LED | 3,3V | UI |
| I²C (probable) | Config caméra | 3,3V | SCCB / I²C cam |

---

## Tensions caractéristiques

| Rail | Valeur | Usage |
|---|---|---|
| Batterie | 3,7 V nominal (3,0–4,2 V) | Source principale |
| MCU / logique | 3,3 V | MCU, BT, Flash, I/O |
| Optique | 5 V (probable) | Laser driver, caméra |
| Charge USB | 5 V / 0,5 A | Via USB Mini-B |

---

## Points d'extension identifiés

| Point | Signal dispo | Potentiel réemploi |
|---|---|---|
| USB Mini-B | UART bidirectionnel | Connecter au Raspberry Pi / PC |
| Pads JTAG/SWD (MCU) | Debug / reflash | Charger un firmware custom |
| GPIO libres (MCU) | I/O 3,3V | Brancher capteurs I²C/SPI |
| Laser ON/OFF | GPIO PWM | Utiliser comme pointeur modulé |
| Sortie vidéo caméra | DVP / MIPI | Flux vidéo vers traitement |
| BT module | UART → air | Remplacer app FACOM par app custom |

---

## Sécurité (rappel obligatoire)

> ⚠️ **Batterie Li-ion** : ne jamais court-circuiter, ne pas percer, ne pas chauffer.
> Déconnecter avant toute manipulation des PCB.
>
> ⚠️ **Laser classe 3R** : ne jamais viser les yeux. Même classe 3R (<5mW) peut
> causer des dommages rétiniens en vision directe. Porter des lunettes de protection
> 520 nm lors des tests laser alimentés.
