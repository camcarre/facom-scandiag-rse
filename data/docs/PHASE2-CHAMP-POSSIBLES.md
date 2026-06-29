# Phase 2 — Champ des possibles

> Cartographie exhaustive de ce qui peut être réutilisé et de ce qui peut être ajouté.

---

## 1. Fonctions matérielles réutilisables (en l'état)

### 1.1 Optique — caméra CMOS
- **Ce qu'elle fait** : capture d'images / vidéo à courte portée (objectif orienté vers le disque/pneu, soit une focalisation ~5–30 cm)
- **Résolution estimée** : 640×480 à 1920×1080 px (capteur typique pour ce type d'appareil)
- **Interface** : DVP (parallel) ou MIPI CSI → MCU ou directement vers un SoC externe
- **Réutilisations possibles** : inspection visuelle, lecture de codes, mesure optique, streaming vidéo, détection d'objets

### 1.2 Optique — laser vert ~520 nm, classe 3R
- **Ce qu'il fait** : projette une ligne/point sur la surface pour triangulation de distance
- **Puissance** : < 5 mW (classe 3R)
- **Réutilisations possibles** :
  - Triangulation laser (mesure de distance/profondeur)
  - Pointeur lumineux / traceur
  - Activation de capteur réflexion (présence/absence objet)
  - Source lumineuse pour spectroscopie simplifiée
  - Outil pédagogique optique

### 1.3 Bluetooth
- **Ce qu'il fait** : transmet données à un PC/Android (2.0 EDR ou 4.0 BLE)
- **Réutilisations possibles** :
  - Envoi des mesures vers smartphone custom
  - Capteur IoT sans fil
  - Clavier/souris HID
  - Beacon de localisation (BLE advertising)
  - Pont série UART→BT (remplacer le câble USB)

### 1.4 MCU (ARM Cortex-M)
- **Ce qu'il fait** : contrôle tout — acquisition cam, pilotage laser, traitement image, protocole BT
- **Réutilisations possibles** :
  - Reprendre le MCU avec firmware custom (si JTAG/SWD accessible)
  - Servir de coprocesseur pour tâches temps-réel
  - Contrôler de nouveaux capteurs (I²C, SPI)

### 1.5 Batterie Li-ion 3,7 V / 620 mAh (~2,3 Wh)
- **Ce qu'elle fait** : alimentation embarquée autonome
- **Réutilisations possibles** :
  - Source d'énergie pour n'importe quel projet embarqué < 500 mA
  - Alimenter un Raspberry Pi Zero ou ESP32
  - Batterie de secours légère

### 1.6 USB Mini-B + circuit de charge
- **Ce qu'il fait** : recharge + probable UART/TTL vers MCU
- **Réutilisations possibles** :
  - Connexion série vers PC (debug, flash firmware custom)
  - Port de charge pour batterie Li-ion dans un autre montage

### 1.7 Interface utilisateur (bouton + LED RGB)
- **Ce qu'elle fait** : déclenchement mesure + feedback couleur
- **Réutilisations possibles** :
  - Conserver pour n'importe quelle IHM simple
  - LED RGB = indicateur d'état universel
  - Bouton = déclencheur d'action

### 1.8 Mémoire Flash
- **Ce qu'elle fait** : stocke firmware + données de calibration
- **Réutilisations possibles** :
  - Journalisation locale des mesures
  - Stockage d'une petite base de données de références

### 1.9 Boîtier + mallette
- **Ce qu'il fait** : protection mécanique + transport
- **Réutilisations possibles** :
  - Boîtier sur mesure pour nouveau produit (encombrement ≈ 330×215×60 mm)
  - Outil de démonstration "produit fini"

---

## 2. Fonctionnalités ajoutables

### 2.1 Bus et I/O disponibles
| Bus | Dispo probable | Ce qu'on peut y brancher |
|---|---|---|
| I²C | Oui (GPIO MCU) | IMU (MPU-6050), capteur temp (BME280), TOF (VL53L1X) |
| SPI | Oui (MCU) | Écran OLED/LCD, autre mémoire, SD card |
| UART | Oui (USB Mini-B) | GPS (NMEA), module LoRa, Raspberry Pi |
| GPIO libres | Oui (MCU) | Relais, moteur pas-à-pas, servo, buzzer |
| ADC | Oui (MCU) | Capteurs analogiques (pH, gaz, force) |
| PWM | Oui (driver laser) | Réutiliser pour moteur DC, LED PWM |

### 2.2 Modules externes ajoutables facilement
- **Écran** : OLED I²C 128×64 pour affichage local (pin SDA/SCL)
- **IMU** : accéléromètre/gyroscope pour détection de mouvement, orientation
- **Capteur TOF** : VL53L1X (I²C) pour mesure distance précise (< 4m)
- **Micro SD** : via SPI pour journalisation longue durée
- **GPS** : via UART pour géolocalisation
- **Speaker / buzzer** : via GPIO pour alertes sonores
- **Relais** : via GPIO pour actionnement équipement

### 2.3 Logiciel / firmware
- Reflash via JTAG/SWD ou USB-UART si bootloader accessible
- Écrire firmware custom (Arduino/ESP-IDF ou Rust bare-metal)
- App mobile custom (Flutter / React Native) pour remplacer l'app FACOM

---

## 3. Limites fonctionnelles

| Limite | Impact | Contournement |
|---|---|---|
| Laser classe 3R (< 5 mW) | Portée triangulation ~30 cm max fiable | Choisir des usages courte portée |
| Batterie 620 mAh | ~2-4h d'usage intensif | Alimenter en USB si fixe |
| Objectif caméra fixe (court focal) | Champ de vision et mise au point fixés | Usage inspection rapprochée uniquement |
| Poids 1,5 kg | Peu adapté au portable long terme | Usage poste fixe ou véhicule |
| MCU propriétaire (firmware chiffré possible) | Reflash difficile sans debug port | Accès JTAG/SWD obligatoire — ou bypass via USB UART bootloader |
| Bluetooth 2.0 EDR (si vieux modèle) | Bande passante limitée | OK pour données texte/JSON, pas streaming HD |
| Pas de WiFi natif | Pas d'IP direct | Ajouter module ESP8266/ESP32 via UART |

---

## 4. Schéma fonctionnel "réemploi"

```mermaid
graph TD
    subgraph CONSERVÉ["✅ Conservé tel quel"]
        BAT["Batterie Li-ion 3,7V"]
        CAM["Caméra CMOS"]
        LAS["Laser vert 520nm"]
        BT["Module Bluetooth"]
        MCU["MCU ARM"]
        LED["LED RGB + Bouton"]
        FLASH["Flash"]
    end

    subgraph AJOUT["➕ Ajout possible"]
        OLED["Écran OLED I²C"]
        IMU["IMU MPU-6050"]
        TOF["Capteur TOF VL53L1X"]
        SD["Micro SD"]
        GPS["Module GPS"]
        EXT["MCU externe (RPi Zero / ESP32)"]
    end

    subgraph LOGICIEL["💻 Firmware custom"]
        FW["Firmware open-source\n(via JTAG/SWD ou USB UART)"]
        APP["App mobile Flutter\n(remplace app FACOM)"]
    end

    BAT --> MCU
    MCU --> CAM & LAS & BT & LED & FLASH
    MCU -.->|I²C| OLED & IMU & TOF
    MCU -.->|SPI| SD
    MCU -.->|UART| GPS & EXT
    BT -.->|BLE| APP
    FW -.->|flash via JTAG| MCU
```

---

## 5. Résumé : ce qu'on a, ce qu'on peut faire

| Capital disponible | Niveau de réemploi |
|---|---|
| Vision (caméra CMOS + laser) | ★★★★★ Core fonctionnel |
| Connectivité BT | ★★★★☆ Réutilisable direct |
| Puissance de calcul (MCU) | ★★★☆☆ Si firmware accessible |
| Énergie autonome (batterie) | ★★★★☆ Autonomie suffisante |
| IHM minimaliste | ★★★☆☆ Simple mais fonctionnelle |
| Boîtier solide | ★★★☆☆ Réemploi direct |
