# Dossier data — Concours National Informatique FACOM / SCANDIAG®

Données de référence pour le réemploi RSE du produit FACOM SCANDIAG® (DX.TSCANPB).

## Structure
```
data/
├── docs/
│   ├── SUJET-CONCOURS.pdf      # sujet original du concours
│   ├── SUJET-CONCOURS.txt      # texte extrait
│   ├── FICHE-TECHNIQUE.md      # specs consolidées du SCANDIAG®
│   └── SOURCES.md              # tous les liens + manuel à télécharger
├── datasheets/                 # datasheets des puces (à remplir Phase 1)
└── photos/                     # photos de démontage (à remplir au fil de l'eau)
```

## Le produit en 1 phrase
Analyseur connecté FACOM qui mesure l'usure des disques de frein et pneus au
**laser + caméra**, transmet par **Bluetooth** un rapport au PC/smartphone.
Plus commercialisé → objet du défi RSE : lui trouver une seconde vie.

## Composants exploitables
MCU · Bluetooth · caméra CMOS · diode laser + driver · batterie Li-ion 3,7 V ·
régulateurs/DC-DC · USB Mini-B · bouton · LED RGB · flash. Détail dans FICHE-TECHNIQUE.md.

## Prochaines étapes
1. Télécharger le manuel 107 p. (lien dans SOURCES.md) → `docs/`
2. Ouvrir le produit, photographier (`photos/`), relever les références puces
3. Récupérer les datasheets (`datasheets/`)
4. Schéma fonctionnel + idéation (cf. SUJET-CONCOURS)
