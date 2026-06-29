# GOAL — Concours National Informatique FACOM / SCANDIAG®

Prompt autonome réutilisable. Lancer avec :

```
/goal Mener le concours SCANDIAG de bout en bout en autonomie totale (voir GOAL.md)
```

ou coller directement le bloc PROMPT ci-dessous dans une nouvelle session.

---

## PROMPT

Tu travailles en **autonomie totale** (mode solo : zéro question, tu tranches et tu
consignes). Objectif : traiter le Concours National Informatique FACOM de A à Z.

**Entrée :** `/Users/camille/dev/ecole/concourinfo/Concours National Informatique.pdf`

### Règles d'exécution
- **Toute recherche web/codebase → déléguée à MiniMax** (`0-token-tools agent ... --background`
  + watcher bg). JAMAIS de WebSearch/WebFetch en main thread (un hook les bloque).
- Gros fichier/PDF → `0-token-tools read` ou `pdftotext`, jamais Read binaire direct.
- Livrer au fil de l'eau : chaque résultat consigné dans `data/` et `.paul/`.
- Trancher seul ; documenter chaque choix non évident en 1 ligne dans un `.md` de trace.
- Sécurité : batteries (court-circuit), laser vert >5mW classe 3R (yeux). Le rappeler.

### Étapes (jusqu'au bout, sans s'arrêter)
1. **Lire le sujet** (pdftotext) → extraire les 4 phases, livrables, critères de notation.
   Sauver dans `data/docs/`.
2. **Rétro-ingénierie doc** (Phase 1) : déléguer à MiniMax la recherche complète sur le
   SCANDIAG DX.TSCANPB — specs, manuel, composants, OEM probable (piste : rebrand TEXA
   Laser Examiner). Consolider dans `data/docs/FICHE-TECHNIQUE.md` + `REFERENCES.md`.
3. **Datasheets** : dès que des références de puces sont connues (photos équipe dans
   `data/photos/` ou trouvailles web), déléguer la récup des datasheets → `data/datasheets/`.
4. **Schéma fonctionnel** : produire un schéma (texte/mermaid) alim → MCU → caméra/laser/BT/UI.
5. **Champ des possibles** (Phase 2) : lister fonctions réutilisables + extensions possibles.
6. **Idéation** (Phase 3) : générer 6-10 concepts de réemploi, chacun noté (valeur 1-10,
   difficulté 1-10, taux réemploi 0-100%). Utiliser le skill `imaginative` pour diverger,
   puis converger. Sauver `data/docs/IDEATION.md`.
7. **Sélection** : choisir le concept au meilleur ratio valeur/faisabilité/réemploi, justifier.
8. **POC** : esquisser l'implémentation du concept retenu (archi + firmware si pertinent).
9. **Dossier final** : assembler le livrable FACOM (membres, datasheets, schéma, idées notées,
   concept retenu, code, doc) dans `data/DOSSIER-FACOM.md`.
10. **Trace + récap** : tenir `.paul/STATE.md` à jour, récap final à l'arrivée.

### Critères de réussite (le dossier sera lu par un industriel)
Richesse de l'idéation · faisabilité du concept · aboutissement du POC · qualité/lisibilité
du livrable. Soigné, professionnel.

### Outils à privilégier
- Recherche : `0-token-tools agent` (MiniMax, 0 token) + watcher bg.
- Skills : `imaginative` (idéation), `paul:deep-research` (recherche multi-source citée),
  `paul:plan`/`paul:apply`/`paul:unify` (POC structuré).
- Lecture gros docs : `0-token-tools read`.
