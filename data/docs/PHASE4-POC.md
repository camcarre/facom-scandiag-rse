# Phase 4 — POC : VELOCHECK

> Station autonome de diagnostic vélo en libre-service.
> Réemploi du FACOM SCANDIAG® DX.TSCANPB pour la mobilité douce.

---

## Concept en 1 phrase

Le SCANDIAG devient une **borne de diagnostic rapide** pour vélos :
un cycliste approche sa roue, l'outil mesure automatiquement l'usure
de la bande de roulement et affiche le résultat sur un écran OLED.

---

## Architecture du POC

```
┌─────────────────────────────────────────────┐
│              VELOCHECK (POC)                │
│                                             │
│  SCANDIAG (hardware original) :             │
│  ├── Caméra CMOS ──────────────────────────┐│
│  ├── Laser 520nm ──► triangulation pneu   ││
│  ├── MCU ARM ──────► firmware custom      ││
│  ├── Bluetooth ─────► app mobile          ││
│  ├── LED RGB ───────► feu vert/orange/rouge││
│  └── Batterie Li-ion (+ solaire possible) ││
│                                            ││
│  Ajouts (coût < 15€) :                     ││
│  ├── Écran OLED 128×64 (I²C, 3,3V) ──────┘│
│  └── Boîtier IP54 (impression 3D ou alu)   │
└─────────────────────────────────────────────┘
```

---

## Environnement de développement

Le MCU est le **STM32F429NIH6** (STMicroelectronics) — ARM Cortex-M4 @ 180 MHz.
Le Bluetooth est le **WT12A** (Bluegiga) commandé en UART via protocole iWRAP.

```bash
# 1. SDK : STM32CubeIDE (gratuit, cross-platform)
# https://www.st.com/en/development-tools/stm32cubeide.html

# 2. Repérer les pads SWD sur le PCB du STM32F429
# Pads : SWDCLK (PA14), SWDIO (PA13), GND, NRST, VDD 3.3V
# Souder des fils fins (30AWG) sur ces pads

# 3. Flasher via ST-Link V2 (3€ sur AliExpress) ou Raspberry Pi + OpenOCD
openocd -f interface/stlink.cfg -f target/stm32f4x.cfg \
  -c "program velocheck.elf verify reset exit"

# Alternative : USB DFU via USB Mini-B (si BOOT0 mis à 1 au démarrage)
dfu-util -a 0 -s 0x08000000:leave -D velocheck.bin

# 4. Bluetooth : protocole iWRAP via UART (STM32 USART1 ou 2)
# AT commands : voir WT12 iWRAP manual
```

> Flash firmware via **SWD** (pads sur PCB STM32F429) ou **USB DFU** (BOOT0=1).
> Le WT12 se commande en **UART 115200 bps** avec le jeu de commandes iWRAP.

Interface de debug : **SWD** sur STM32F429 (PA13=SWDIO, PA14=SWDCLK) ou **ST-Link V2**.

---

## Firmware custom (pseudo-code STM32F429 / HAL)

```c
// VELOCHECK — STM32F429NIH6, WT12A Bluetooth iWRAP, caméra DCMI
```

#define SEUIL_USURE_OK_MM      3.0   // > 3mm = OK
#define SEUIL_USURE_WARN_MM    1.5   // 1.5–3mm = Gonfler / surveiller
#define SEUIL_USURE_KO_MM      1.5   // < 1.5mm = Changer

void loop() {
    if (bouton_appuye() || proximite_detectee()) {
        float profondeur_mm = mesurer_triangulation_laser();
        afficher_oled(profondeur_mm);
        led_feedback(profondeur_mm);
        bluetooth_envoyer_json(profondeur_mm);  // vers app mobile
    }
    sleep_low_power();  // économie batterie entre mesures
}

float mesurer_triangulation_laser() {
    laser_on();
    Image img = camera_capture();
    laser_off();
    // Détecter position du point laser dans l'image
    int pixel_y = detecter_centroide_laser(img);
    // Convertir pixel → mm (calibration usine à réutiliser ou re-calibrer)
    return pixel_vers_mm(pixel_y, CALIBRATION_TABLE);
}

void led_feedback(float profondeur) {
    if (profondeur > SEUIL_USURE_OK_MM)
        led_rgb(VERT);
    else if (profondeur > SEUIL_USURE_KO_MM)
        led_rgb(ORANGE);
    else
        led_rgb(ROUGE);
}

void afficher_oled(float profondeur) {
    oled_clear();
    oled_print_large("%.1f mm", profondeur);
    if (profondeur > SEUIL_USURE_OK_MM)
        oled_print("✓ Pneu OK");
    else if (profondeur > SEUIL_USURE_KO_MM)
        oled_print("⚠ Surveiller");
    else
        oled_print("✗ Changer pneu");
}
```

---

## Application mobile (Bluetooth)

```javascript
// App React Native / Flutter (remplacement app FACOM)
// Protocole BT : SPP (Serial Port Profile) via WT12 iWRAP — pas BLE, mais BT Classic
// Sur Android : BluetoothSocket (SPP UUID = 00001101-0000-1000-8000-00805F9B34FB)

async function connecterScandiag() {
    const device = await RNBluetoothClassic.pairDevice('XX:XX:XX:XX:XX:XX');
    const socket = await device.connect();
    const data = await socket.read();  // données JSON série via SPP
    const mesure = JSON.parse(data);
    
    afficherResultat({
        profondeur: mesure.depth_mm,
        statut: mesure.status,   // "ok" | "warn" | "replace"
        timestamp: Date.now(),
        histoVelo: await chargerHistorique(mesure.bike_id)
    });
}

// Format JSON émis par le firmware :
// {"depth_mm": 2.4, "status": "warn", "bike_id": "auto", "temp_c": 22}
```

---

## Démonstration POC en 7h (plan de session)

| Heure | Action | Livrable |
|---|---|---|
| 0h–1h | Ouvrir le SCANDIAG, relever les références puces, photographier | Photos + tableau puces |
| 1h–2h | Identifier le port JTAG/SWD ou UART bootloader | Procédure de flash |
| 2h–3h | Brancher OLED I²C sur les pads disponibles | OLED allumé |
| 3h–4h | Écrire firmware minimal : laser ON → capture → centroïde → affichage | Mesure fonctionnelle |
| 4h–5h | Calibration avec étalons connus (épaisseurs mesurées au pied à coulisse) | Table de calibration |
| 5h–6h | App BT simple (lecture + affichage sur smartphone) | App fonctionnelle |
| 6h–7h | Démo complète + rédaction dossier final | Dossier prêt |

---

## Matériaux nécessaires pour le POC

| Matériel | Coût | Usage |
|---|---|---|
| Écran OLED 128×64 I²C (SSD1306) | ~3 € | Affichage résultat |
| Câbles dupont / soudure | ~2 € | Connexion OLED |
| Étalons d'épaisseur (plastique) | ~0 € (imprimé 3D) | Calibration |
| Smartphone Android | ~0 € (équipe) | App BT |
| PC Linux/Windows + OpenOCD | ~0 € (logiciel) | Flasher firmware |
| **Total** | **< 5 €** | — |

---

## Risques et plans B

| Risque | Probabilité | Plan B |
|---|---|---|
| JTAG/SWD inaccessible (pads cachés) | Moyen | Tester UART bootloader via USB Mini-B |
| Firmware chiffré / secure boot | Faible | Démo avec MCU externe (Arduino Nano) + caméra OV7670 reconstituée |
| Coupure laser en dehors du cycle normal | Faible | Forcer via GPIO direct (pontage) |
| Centroïde laser difficile (fond blanc) | Moyen | Ajouter filtre passe-bande vert en post-traitement |
| OLED incompatible I²C niveau 3,3V | Faible | Niveaux 5V via adaptateur I²C ou SSD1306 compatible 3,3V |

---

## Impact RSE du concept VELOCHECK

1. **Réemploi à 85%** : quasi aucun composant jeté
2. **Mobilité douce** : incite à maintenir les vélos en bon état → moins d'abandons
3. **Durabilité** : une borne VELOCHECK évite 200+ diagnostics manuels/an
4. **Scalabilité** : le stock FACOM permet de déployer des bornes à grande échelle
5. **Collectivités** : marché B2B direct (villes, opérateurs vélo-partage, hôtels)

---

## Extension possible (post-POC)

- **VELOCHECK Pro** : ajout GPS + LoRa pour réseau de bornes connectées
- **Fleet API** : agrégation des données de flotte vélo (opérateurs partage)
- **Batterie solaire** : panneau 5W + circuit de recharge pour autonomie totale
- **Détection crevaison** : pression estimée par déformation du pneu au laser
