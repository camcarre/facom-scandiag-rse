# Dossier FACOM — Réemploi RSE du SCANDIAG® DX.TSCANPB

> **Concours National Informatique Ynov**
> Livrable officiel transmis à la Direction RSE de FACOM / Stanley Black & Decker.

---

## 1. Membres de l'équipe

| Prénom NOM | Classe | Campus |
|---|---|---|
| _(à compléter)_ | B2/B3/M1/M2 Info | Ynov Campus _(Ville)_ |
| _(à compléter)_ | — | — |
| _(à compléter)_ | — | — |
| _(à compléter)_ | — | — |

---

## 2. Le produit — FACOM SCANDIAG® DX.TSCANPB

### Identité

| Champ | Valeur |
|---|---|
| Référence | DX.TSCANPB |
| Variante | DX.TSCANTPF |
| EAN | 3662424156687 |
| Constructeur | FACOM (Stanley Black & Decker) |
| Fonction | Analyseur d'usure disques de frein + pneus, sans dépose de roues |
| Statut | **Produit arrêté — stock immobilisé → défi RSE** |

### Principe de fonctionnement original

1. L'opérateur introduit le SCANDIAG dans la jante, bouton du côté de la roue.
2. Le laser vert (~520 nm) projette un point/ligne sur le disque de frein ou la bande de pneu.
3. La caméra CMOS capture l'image : le décalage du point laser par triangulation indique l'épaisseur/profondeur.
4. Le MCU calcule l'usure et envoie le résultat par Bluetooth au logiciel PC ou app Android.
5. Un rapport imprimable / email / SMS est généré.

---

## 3. Phase 1 — Rétro-ingénierie

### 3.1 Composants identifiés

| Composant | Référence | Source | Notes |
|---|---|---|---|
| **MCU principal** | **STM32F429NIH6** | ✅ Lu physiquement | ARM Cortex-M4 @ 180MHz, 2MB Flash, DCMI+FMC |
| **Module Bluetooth** | **WT12A** (Bluegiga) | ✅ Lu physiquement | BT 2.0+EDR, iWRAP UART — explique drivers WIDCOMM |
| **SDRAM externe** | **IS42S16400J** (ISSI 8MB) | ✅ Lu physiquement | Buffer frames caméra via FMC du STM32 |
| **Batterie** | **LP602248** Li-Po 3,7V ~620mAh | ✅ Lu physiquement | Format 60×22×48mm |
| **Pont redresseur** | **RB151** (9DA15 = code lot) | ✅ Lu + identifié | Pont redresseur 50V/1.5A — circuit charge batterie |
| **Module caméra** | **8CO98KAZ87** | ✅ Identifié | Numéro assemblage interne FACOM du module caméra CMOS scellé |
| Caméra CMOS | OV9282 ou similaire 1MP DVP | 🟡 Probable | Interface DCMI STM32, spec 1MP 30fps |
| Driver laser | Transistor ou LM3409 (TI) | 🟡 Probable | PWM via Timer STM32F429 |
| Chargeur Li-ion | MCP73831 ou BQ24074 | 🟡 Probable | 5V/500mA USB Mini-B |
| Diode laser | Osram PLT5 510 ou Nichia NDG7116 | 🟡 Probable | ~520nm, classe 3R (<5mW) |
| UI | Bouton multifonction + LED RGB | ✅ Visible | Bleu = pas BT · Vert = connecté/charge |

> **OEM confirmé** : FACOM SCANDIAG = TEXA Laser Examiner (hardware v1).
> La TEXA Laser Examiner **2** (v2) utilise un hardware différent (CYW20706 / BT5).
> Datasheets archivées dans `data/datasheets/`.

### 3.2 Caractéristiques électriques clés

| Paramètre | Valeur |
|---|---|
| Tension batterie | 3,7 V nominal (plage 3,0–4,2 V) |
| Rail logique | 3,3 V (MCU, BT, Flash) |
| Rail optique | ~5 V (laser driver, caméra probable) |
| Charge | 5 V / 0,5 A via USB Mini-B |
| Autonomie | ~500 mesures / charge (~60 véhicules) |

### 3.3 Interfaces disponibles

| Interface | Signal | Niveau | Potentiel |
|---|---|---|---|
| USB Mini-B | UART/TTL (probable) | 3,3V / 5V | Firmware update, debug |
| DVP / MIPI CSI | Données caméra | 3,3V | Acquisition vidéo custom |
| PWM laser | Contrôle diode | 5V | Pointeur, triangulation |
| SPI/QSPI | Flash mémoire | 3,3V | Stockage mesures |
| UART | Module BT | 3,3V | Protocole BT custom |
| GPIO | Bouton + LED | 3,3V | IHM |
| I²C | (MCU probable) | 3,3V | Brancher OLED, IMU, TOF |
| JTAG/SWD | Debug MCU | 3,3V | Reflash firmware custom |

### 3.4 Schéma fonctionnel

Voir fichier `docs/SCHEMA-FONCTIONNEL.md` pour le schéma complet (ASCII + Mermaid).

```mermaid
flowchart TD
    BAT["🔋 Batterie Li-ion 3,7V / 620mAh"]
    USB["🔌 USB Mini-B (Charge + UART)"]
    CHG["Chargeur Li-ion CC/CV"]
    DCDC["DC-DC / Régulateurs\nBoost 5V · LDO 3,3V"]
    MCU["MCU ARM Cortex-M\n@ 3,3V"]
    FLASH["Flash Memory"]
    BT["Module Bluetooth\n(2.0 EDR ou 4.0 BLE)"]
    CAM["Caméra CMOS\n(module + objectif court focal)"]
    DRV["Driver Laser PWM"]
    LAS["Diode Laser Verte\n~520 nm · Classe 3R"]
    BTN["Bouton Multifonction"]
    LED["LED RGB"]
    HOST["PC Windows / Android\n(app FACOM)"]

    USB -->|5V| CHG --> BAT
    BAT --> DCDC
    DCDC -->|3,3V| MCU & BT & CAM
    DCDC -->|5V| DRV
    MCU <-->|DVP/MIPI| CAM
    MCU -->|PWM| DRV --> LAS
    MCU <-->|UART/SPI| BT
    MCU <-->|SPI| FLASH
    MCU <--> BTN & LED
    USB <-->|UART TTL| MCU
    BT <-.->|Bluetooth| HOST
```

### 3.5 Point d'entrée firmware

| Méthode | Condition | Procédure |
|---|---|---|
| JTAG/SWD | Pads exposés sur PCB | Connecter J-Link / OpenOCD, read-out, reflash |
| UART Bootloader | Si MCU STM32/NXP avec bootloader ROM | BOOT0=1 au démarrage + USB-UART → STM32CubeProgrammer |
| USB DFU | Si MCU supporte DFU | `dfu-util` directement via USB Mini-B |

> À documenter lors de l'ouverture physique.

---

## 4. Phase 2 — Champ des possibles

Voir `docs/PHASE2-CHAMP-POSSIBLES.md` pour la cartographie complète.

### Résumé exécutif

**Ce qu'on peut réutiliser directement :**
- Vision laser + caméra → mesure de distance / profondeur / usure sur **toute surface**
- Bluetooth → transmission sans fil vers smartphone custom
- Batterie → autonomie terrain 2–4h
- LED RGB → feedback visuel universel
- Boîtier solide → outil professionnel

**Ce qu'on peut ajouter facilement (< 15 €) :**
- Écran OLED I²C (SSD1306) → affichage local
- Capteur TOF (VL53L1X) → distance précise complémentaire
- GPS UART → géolocalisation des mesures
- Module WiFi (ESP32) → connexion internet directe

**Limites à connaître :**
- Portée laser triangulation : ~30 cm fiable en classe 3R
- Poids : 1,5 kg (usage poste fixe ou borne)
- Firmware propriétaire : accès JTAG/SWD obligatoire pour reflash

---

## 5. Phase 3 — Idéation

Voir `docs/IDEATION.md` pour les 8 concepts complets avec notation.

### Récapitulatif des concepts

| # | Concept | Valeur | Difficulté | Réemploi |
|---|---|---|---|---|
| 1 | **KONTROLBOT** — inspecteur qualité surface industrielle | 8/10 | 7/10 | 90% |
| 2 | **VISI-RAIL** — scanner usure rails tramway/métro | 9/10 | 6/10 | 85% |
| 3 | **DENDRO** — dendromètre connecté sylviculture | 7/10 | 5/10 | 80% |
| 4 | **SAFEGUARD** — détecteur de présence périmétrique | 6/10 | 5/10 | 75% |
| 5 | **PHYTO-SCAN** — scanner santé végétale agriculture | 8/10 | 6/10 | 80% |
| 6 | **TRACKPAD** — contrôle usure pistes de sport | 6/10 | 4/10 | 90% |
| 7 | **INKCHECK** — vérificateur film d'encre imprimerie | 5/10 | 8/10 | 75% |
| **8** | **⭐ VELOCHECK** — borne diagnostic vélo libre-service | **8/10** | **6/10** | **85%** |

---

## 6. Concept retenu — VELOCHECK

### Justification du choix

| Critère | Évaluation |
|---|---|
| Cohérence matériel | ✅ Usure pneu vélo = même principe que pneu auto (usage original) |
| Réemploi | ✅ 85% du hardware utilisé sans modification |
| Impact RSE | ✅ Mobilité douce + réduction abandons de vélos |
| Faisabilité POC 7h | ✅ Firmware minimal + OLED + app BT réalisables en session |
| Marché | ✅ Collectivités, opérateurs vélo-partage, hôtels |
| Industrialisable | ✅ Stock SCANDIAG → flotte de bornes VELOCHECK |

### Description

Le SCANDIAG DX.TSCANPB devient une **borne de diagnostic rapide pour vélos en
libre-service**. Le cycliste approche sa roue à 5–15 cm de la borne, appuie sur
le bouton, et reçoit en 2 secondes :

- La profondeur de la bande de roulement (en mm)
- Un code couleur : ✅ Vert / ⚠️ Orange / ❌ Rouge
- L'affichage sur l'écran OLED local
- Un résumé sur son smartphone via Bluetooth

**Aucun composant n'est jeté.** La batterie peut être rechargée par panneau
solaire (ajout optionnel). Le boîtier d'origine est réutilisé.

### Schéma du concept

```
┌────────────────────────────────────────────┐
│               VELOCHECK                    │
│                                            │
│   [Roue vélo approche]                     │
│        │                                   │
│   Laser 520nm ──► point sur bande roulement│
│   Caméra CMOS ──► capture triangulation    │
│        │                                   │
│   MCU : calcul profondeur (mm)             │
│        │                                   │
│   ├── LED RGB : Vert/Orange/Rouge          │
│   ├── OLED 128×64 : "2.4 mm — Surveiller" │
│   └── BT : JSON → app mobile              │
│                                            │
│   Batterie Li-ion (+ solaire optionnel)    │
└────────────────────────────────────────────┘
```

---

## 7. Phase 4 — POC VELOCHECK

Voir `docs/PHASE4-POC.md` pour le code complet et le plan de session.

### Code firmware (extrait)

```c
void loop() {
    if (bouton_appuye()) {
        float profondeur_mm = mesurer_triangulation_laser();
        afficher_oled(profondeur_mm);   // OLED I²C ajouté
        led_feedback(profondeur_mm);    // RGB existant
        bluetooth_envoyer_json(profondeur_mm);  // BT existant
    }
    sleep_low_power();
}

float mesurer_triangulation_laser() {
    laser_on();
    Image img = camera_capture();
    laser_off();
    int pixel_y = detecter_centroide_laser(img);
    return pixel_vers_mm(pixel_y, CALIBRATION_TABLE);
}

void led_feedback(float mm) {
    if (mm > 3.0) led_rgb(VERT);
    else if (mm > 1.5) led_rgb(ORANGE);
    else led_rgb(ROUGE);
}
```

### App mobile (extrait)

```javascript
// Flutter / React Native — remplacement app FACOM
const mesure = await scandiag.readMesure();  // BT
afficher({
    profondeur: `${mesure.depth_mm.toFixed(1)} mm`,
    statut: mesure.status === "ok" ? "✅ Pneu OK" : "⚠️ Surveiller"
});
```

### Matériaux POC

| Matériel | Coût | Source |
|---|---|---|
| Écran OLED 128×64 (SSD1306 I²C) | ~3 € | Aliexpress / Amazon |
| Câbles dupont | ~1 € | Partout |
| Étalons calibration (plastique 1/2/3/4mm) | 0 € (imprimé 3D) | — |
| **Total ajouts** | **< 5 €** | — |

---

## 8. Datasheets (archive)

> Les datasheets sont archivées dans `data/datasheets/` selon les références
> relevées lors de l'ouverture physique.

| Composant | Fichier | Confiance |
|---|---|---|
| SoC+BT : CYBT-343026-01 / CYW20706 | `datasheets/CYBT-343026-01.pdf` | ✅ Certaine (FCC WAP3026) |
| Caméra CMOS : OV9282 | `datasheets/OV9282.pdf` | 🟡 Probable |
| PSRAM 8MB : APS6404L-3SQR | `datasheets/APS6404L.pdf` | 🟡 Probable |
| Driver laser : LM3409 (TI) | `datasheets/LM3409.pdf` | 🟡 Probable |
| Chargeur Li-ion : BQ24074 (TI) | `datasheets/BQ24074.pdf` | 🟡 Probable |

---

## 9. Sécurité (obligatoire)

> **Batterie Li-ion** : ne jamais court-circuiter, ne pas percer, ne pas chauffer.
> Déconnecter avant toute manipulation des PCB.
> En cas d'échauffement, boursouflure ou odeur : éloigner immédiatement de toute
> source de chaleur, placer dans un bac de sable, alerter l'encadrant.

> **Laser classe 3R (~520 nm, < 5 mW)** : ne jamais pointer vers les yeux, même
> brièvement. Porter des lunettes de protection 520 nm lors de tous les tests avec
> laser alimenté. Ne jamais regarder directement dans l'axe optique.

> Tout composant sorti du produit reste dans la zone de travail (règle RSE).

---

## 10. Conclusion

Le FACOM SCANDIAG® DX.TSCANPB contient un ensemble remarquable de composants
réutilisables : laser de triangulation, caméra CMOS, Bluetooth, MCU et batterie
autonome. Ce matériel, conçu pour le diagnostic automobile, est directement
transposable à d'autres domaines de mesure optique.

Le concept **VELOCHECK** exploite 85% du matériel d'origine pour créer une borne
de diagnostic rapide pour vélos, répondant à un besoin réel des collectivités
et opérateurs de mobilité douce. Il est faisable en une journée, scalable sur le
stock existant, et porte un message RSE fort : d'outil de garage à borne de
mobilité verte.

**FACOM a la capacité de commercialiser ce produit dès demain, sans aucune
nouvelle fabrication.**

---

*Document produit par l'équipe _(à compléter)_ — Campus Ynov _(Ville)_*
*Concours National Informatique FACOM — Juin 2026*
