# Phase 3 — Idéation : concepts de réemploi RSE

> 8 concepts générés par divergence large, puis notés pour convergence.
> Notation : **Valeur** (1-10) · **Difficulté** (1-10) · **Taux réemploi** (0-100%)

---

## Méthode

Divergence d'abord : explorer sans filtrer, chercher des territoires différents.
Convergence ensuite : noter chaque concept sur les 3 axes FACOM.

Composants disponibles : caméra CMOS + laser triangulation + Bluetooth + MCU ARM
+ batterie Li-ion + LED RGB + bouton + flash + boîtier solide.

---

## Concept 1 — KONTROLBOT : Inspecteur qualité surface industrielle

### Description
Outil de contrôle qualité de surface (détection de fissures, rayures, irrégularités)
pour lignes de production industrielles légères. La triangulation laser mesure la
planéité et la caméra capture les défauts visuels. L'opérateur voit les résultats
en temps réel sur son smartphone via Bluetooth.

### Problématique / enjeux RSE
Les PME industrielles n'ont pas accès aux machines de vision industrielle coûteuses.
Un outil portatif BT évite les rebuts de pièces défectueuses non détectées.
Réemploi d'un appareil automobile → outil industriel universel.

### Fonctionnalités utilisées
- Laser triangulation → mesure de déformation/planéité
- Caméra CMOS → détection visuelle de défauts
- Bluetooth → transmission résultat opérateur
- MCU → traitement d'image embarqué (seuillage, détection contours)
- LED RGB → feu vert/rouge qualité (pass/fail)
- Batterie → autonomie terrain sans câble

### Ajouts nécessaires
- Firmware custom (PWM laser + acquisition cam + algorithme CV simple)
- Application Android/iOS custom (affichage pass/fail + photo défaut)
- Optionnellement : objectif macro ou bague d'espacement pour calibrer la distance

| Valeur | Difficulté | Taux réemploi |
|---|---|---|
| **8/10** | **7/10** | **90%** |

> Justification valeur : marché PME réel, différenciateur fort, direct RSE.
> Difficulté : firmware custom + algo CV embarqué non trivial.

---

## Concept 2 — VISI-RAIL : Scanner usure rails ferroviaires & tramway

### Description
Adaptation directe du SCANDIAG à l'inspection des rails de tramway et métro léger.
Le laser + caméra mesurent l'usure du champignon du rail (creux, ondulations).
L'opérateur promène l'outil le long du rail, les mesures s'accumulent avec
coordonnées GPS optionnelles.

### Problématique / enjeux RSE
Les réseaux de transport urbain doivent surveiller l'usure des rails pour éviter
les incidents. Les outils actuels sont coûteux et lourds. Réemploi SCANDIAG
automobile → maintenance infrastructure transport.

### Fonctionnalités utilisées
- Laser triangulation → profil rail (usure latérale + creux)
- Caméra → détection fissures, rails oxydés
- Bluetooth → export données vers tablette opérateur
- Batterie → autonomie tournée inspection

### Ajouts nécessaires
- Firmware custom avec accumulation mesures + timestamp
- Support mécanique pour poser l'outil sur le rail à la bonne distance
- Module GPS (UART) pour géolocaliser les défauts

| Valeur | Difficulté | Taux réemploi |
|---|---|---|
| **9/10** | **6/10** | **85%** |

> Valeur : enjeu sécurité fort, niche réelle, proche métier d'origine.
> Difficulté modérée : même principe physique, firmware à adapter.

---

## Concept 3 — DENDRO : Dendromètre connecté pour sylviculture

### Description
Outil de mesure du diamètre des arbres et de l'épaisseur de l'écorce par scan
laser en forêt. Le forestier pointe le SCANDIAG horizontalement vers le tronc,
le laser + caméra mesurent le diamètre et la texture de l'écorce. Résultats
synchronisés en Bluetooth vers une tablette pour cartographie forestière.

### Problématique / enjeux RSE
La sylviculture durable requiert un suivi précis des stocks de bois.
Les dendromètres manuels sont lents et peu précis. Réemploi SCANDIAG
automobile → outil de gestion de forêts durables.

### Fonctionnalités utilisées
- Laser triangulation → distance au tronc, calcul diamètre
- Caméra → texture écorce, identification essence possible (ML)
- Bluetooth → envoi données cartographie
- Batterie → autonomie terrain

### Ajouts nécessaires
- Firmware custom + modèle ML léger (TinyML) pour identification essence
- Application de cartographie (carte + données par arbre)

| Valeur | Difficulté | Taux réemploi |
|---|---|---|
| **7/10** | **5/10** | **80%** |

> Valeur : fort ancrage RSE/environnement, marché forestier réel.
> Difficulté faible : triangulation identique, pas besoin de haute précision.

---

## Concept 4 — SAFEGUARD : Détecteur de présence / sécurité périmétrique

### Description
Capteur de surveillance périmétrique sans fil pour chantiers, entrepôts,
musées. Le laser détecte tout objet franchissant le faisceau, la caméra prend
une photo de l'intrus, et une alerte est envoyée par Bluetooth à un boîtier
relais (puis internet via ESP32 ajouté).

### Problématique / enjeux RSE
Systèmes de surveillance existants chers et non réutilisables. Donner une
seconde vie à un outil automobile → sécurité de sites industriels.

### Fonctionnalités utilisées
- Laser → coupure du faisceau = détection intrusion
- Caméra → photo de l'intrus à la détection
- Bluetooth → alerte vers boîtier hub
- Batterie → autonomie sans câble

### Ajouts nécessaires
- Module WiFi/LoRa (ESP32 via UART) pour envoi alerte internet
- Firmware événementiel : mode veille + réveil sur coupure laser

| Valeur | Difficulté | Taux réemploi |
|---|---|---|
| **6/10** | **5/10** | **75%** |

> Valeur : marché large mais concurrentiel.
> Difficulté faible : logique simple, pas d'algo complexe.

---

## Concept 5 — PHYTO-SCAN : Scanner santé végétale (agriculture de précision)

### Description
Outil d'analyse de l'état des cultures : le laser mesure la géométrie des feuilles
(épaisseur, courbure), la caméra détecte la couleur et les taches (maladies).
L'agriculteur scanne les plantes rangée par rangée, et l'app identifie les zones
malades pour un traitement ciblé (réduction pesticides).

### Problématique / enjeux RSE
L'agriculture de précision réduit les pesticides. Les outils actuels coûtent
plusieurs milliers d'euros. Réemploi SCANDIAG → agriculture durable accessible.

### Fonctionnalités utilisées
- Caméra CMOS → analyse couleur/texture des feuilles
- Laser → mesure géométrie (courbure = stress hydrique)
- Bluetooth → export vers app terrain
- Batterie → autonomie terrain (toute la journée)

### Ajouts nécessaires
- Capteur spectral (simple bande verte/rouge) via I²C pour NDVI simplifié
- Firmware avec histogramme couleur + seuillage maladies
- App mobile avec cartographie parcelle

| Valeur | Difficulté | Taux réemploi |
|---|---|---|
| **8/10** | **6/10** | **80%** |

> Valeur : fort impact RSE (réduction pesticides), marché agricole en demande.
> Difficulté : algo de détection maladie demande validation terrain.

---

## Concept 6 — TRACKPAD : Outil de mesure usure pistes de sport (pédestre / cycliste)

### Description
Outil de contrôle de l'usure et de la planéité des pistes d'athlétisme, vélo,
skateparks. Les gestionnaires d'infrastructures sportives scannent la surface pour
détecter nids-de-poule, déformations, usure anormale, et planifier la maintenance.

### Problématique / enjeux RSE
Démarche identique à l'origine automobile mais étendue aux infrastructures sportives.
Réemploi direct du principe de mesure, nouveau marché.

### Fonctionnalités utilisées
- Laser + caméra → mesure déformation surface + texture
- Bluetooth → rapport sur tablette
- LED RGB → indicateur pass/warning/fail rapide

### Ajouts nécessaires
- Firmware avec profils surface (tartan, béton, macadam)
- Support mécanique roulant (type pied de mesure)

| Valeur | Difficulté | Taux réemploi |
|---|---|---|
| **6/10** | **4/10** | **90%** |

> Valeur correcte, marché niche mais réel (collectivités, clubs sportifs).
> Difficulté très faible : principe identique à l'original.

---

## Concept 7 — INKCHECK : Vérificateur de niveau d'encre / toner pour imprimeries

### Description
Outil de vérification optique du niveau d'encre dans les cartouches et du dépôt
d'encre sur les rouleaux d'imprimante industrielle. La caméra + laser mesurent
l'épaisseur du film d'encre et détectent les zones sèches.

### Problématique / enjeux RSE
Réduction du gaspillage d'encre dans les imprimeries (milliers de litres/an).
Optimiser les changements de cartouche → RSE imprimerie.

### Fonctionnalités utilisées
- Laser → mesure épaisseur film (triangulation micrométrique)
- Caméra → analyse optique couleur/texture du dépôt
- Bluetooth → connexion RIP de l'imprimerie

| Valeur | Difficulté | Taux réemploi |
|---|---|---|
| **5/10** | **8/10** | **75%** |

> Valeur marché imprimerie limitée. Difficulté haute : précision micrométrique requise.

---

## Concept 8 — VELOCHECK : Station autonome de diagnostic vélo en libre-service

### Description
Borne de diagnostic rapide pour vélos en libre-service (tuyaux, pistes cyclables,
parkings vélos). L'usager approche sa roue, le SCANDIAG mesure la pression des
pneus (via triangulation de la déformation) et l'usure de la bande de roulement.
Un écran OLED affiche le résultat "OK / Gonfler / Changer".

### Problématique / enjeux RSE
Promotion du vélo urbain. Borne low-cost autonome (batterie solaire possible).
Réemploi SCANDIAG automobile → mobilité douce.

### Fonctionnalités utilisées
- Laser + caméra → usure bande de roulement
- LED RGB → signal visuel rapide
- Bluetooth → connexion app cycliste pour historique
- Batterie → autonomie (recharge solaire possible)

### Ajouts nécessaires
- Écran OLED I²C 128×64
- Panneau solaire (6V) + module de recharge
- Boîtier IP65 (résistant pluie)
- Firmware avec base de données profils pneu

| Valeur | Difficulté | Taux réemploi |
|---|---|---|
| **8/10** | **6/10** | **85%** |

> Valeur : fort ancrage RSE mobilité douce, visibilité publique.
> Difficulté modérée : firmware + mécanique d'adaptation.

---

## Tableau de synthèse

| # | Concept | Valeur | Difficulté | Réemploi | Score (V/D×R) |
|---|---|---|---|---|---|
| 2 | VISI-RAIL (rails tramway) | 9 | 6 | 85% | **1,28** |
| 1 | KONTROLBOT (qualité industrielle) | 8 | 7 | 90% | **1,03** |
| 5 | PHYTO-SCAN (agriculture) | 8 | 6 | 80% | **1,07** |
| 8 | VELOCHECK (borne vélo) | 8 | 6 | 85% | **1,13** |
| 3 | DENDRO (sylviculture) | 7 | 5 | 80% | **1,12** |
| 4 | SAFEGUARD (sécurité périmètre) | 6 | 5 | 75% | **0,90** |
| 6 | TRACKPAD (pistes sport) | 6 | 4 | 90% | **1,35** |
| 7 | INKCHECK (imprimerie) | 5 | 8 | 75% | **0,47** |

> Score = (Valeur / Difficulté) × (Réemploi/100). Plus haut = meilleur ratio.

---

## Concept retenu : **VELOCHECK** — Station de diagnostic vélo en libre-service

**Justification :**
- Score équilibré (valeur 8, difficulté 6, réemploi 85%)
- Fort ancrage RSE : mobilité douce, borne publique visible
- **Cohérence avec le matériel** : usure pneu vélo = même principe que pneu automobile
- **Réemploi maximal** : le laser + caméra + BT + batterie sont tous utilisés directement
- **POC faisable en 7h** : l'équipe peut simuler la mesure, coder l'app BT simple, monter l'OLED
- **Industrialisable** : FACOM (Stanley Black & Decker) peut imaginer une offre B2B collectivités

> Voir Phase 4 pour le POC de VELOCHECK.
